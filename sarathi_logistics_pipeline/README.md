# Sarathi Logistics Pipeline — Databricks Practice Examination (Paper PE SL-03 / PE-SL-03_1393)

## Candidate

* **Name:** Mohit
* **Candidate ID:** 1393

## Catalog

All work lives in the Unity Catalog **`sarathi_logistics`**. Every notebook takes the catalog name from a `catalog` widget (default `sarathi_logistics`), so the whole pipeline is re-pointable at run time.

Schemas:

* `landed` — source files in the UC volume `landed.dataset_volume` (structured CSVs, event JSON batches, contract PDFs, eval reference CSVs)
* `raw` — bronze layer (14 tables, kept raw-as-possible: STRING columns + `source_file` / `loaded_at` metadata)
* `trusted` — silver layer (cleaned + validated tables and quarantines)
* `business` — gold star schema, delivery metrics, invoice reconciliation
* `operational` — ingestion log/audit, streaming checkpoints, driver-change audit trail
* `ai` — GenAI outputs (exception intelligence, contract terms/chunks, credit decisions), UC functions and the registered agent model

## Models used

* **`ai_gen`** (Databricks SQL AI function, serverless AI) — Tasks 7 & 8: structured field extraction from free-text driver notes, contract-term extraction, and LLM judging of RAG answers (correctness / groundedness). The workspace account blocks `ai_extract`, `ai_classify`, `ai_parse_document` and `ai_prep_search`, so those were replaced with `ai_gen` strict-JSON prompts plus deterministic `pypdf` parsing.
* **`databricks-gte-large-en`** — embedding model backing the Vector Search index (Delta-sync, managed embeddings) on endpoint `sarathi-contracts-vs-endpoint`.
* **`sarathi_logistics.ai.credit_agent`** — the Task 9 agent registered as a Unity Catalog (MLflow pyfunc) model, deployed to the Model Serving endpoint **`sarathi-credit-agent`**.

## Tasks — where the work and results are

| Task | Notebook(s) | Results
| --- | --- | --- |
| **1. Bronze ingestion** | `src/bronze/00_setup.ipynb`, `src/bronze/01_ingestion.ipynb` | `raw` schema (14 tables: 8 structured CSVs, 2 driver-change snapshots, `shipment_events` via Auto Loader with checkpointing + schema evolution, `delivery_exception_notes`, 3 eval reference tables); ingestion log/audit in `operational.ingestion_log` / `operational.ingestion_audit` |
| **2. Trusted shipments & tracking events** | `src/silver/Task 2. Trusted shipments and tracking events/04_shipments_cleaning.ipynb`, `05_shipments_event_cleaning.ipynb`, `06_shipment_status.ipynb`; reference cleaning in `src/silver/cleaning/01_hubs_cleaning.ipynb`, `02_customer_cleaning.ipynb`, `03_vehicles_cleaning.ipynb`, `07_drivers_cleaning.ipynb`, `09_rate_cards_cleaning.ipynb`, `10_invoices _cleaning.ipynb`; quality gate `src/silver/quality_check.ipynb` | `trusted.shipments` (481) + `shipments_quarantine` (30), `trusted.tracking_events` (3317) + `tracking_events_quarantine` (154), `trusted.shipment_status`, cleaned reference tables; 2% event-quality gate that fails the job when exceeded |
| **3. Driver history (SCD Type 2)** | `src/silver/Task 3. Driver history/08_drivers_history_scd2.ipynb` | `trusted.drivers_history` (52 versions / 42 drivers), audit trail in `operational.driver_changes_applied` / `operational.driver_change_log` |
| **4. Gold: dimensional model, metrics & invoice reconciliation** | `src/gold/Dimensional Model/01_dimensional_model.ipynb`, `src/gold/Metrics & Invoice Reconciliation/02_metrics_and_reconcillation.ipynb` | `business` star schema (`dim_customers`, `dim_hubs`, `dim_vehicles`, `dim_drivers` view, `dim_dates`, `fact_shipments`, `fact_tracking_events`), `business.delivery_metrics`, `business.invoice_reconciliation`, `business.reconciliation_summary`, `business.rate_card_overlaps` |
| **5. Data analytics & dashboard** | `src/gold/Data analytics/01_data_analystics.ipynb`, `src/gold/Data analytics/Sarathi Delivery Performance.lvdash.json` | Ad-hoc SQL analytics over the star schema + the published **Sarathi Delivery Performance** AI/BI dashboard (weekly on-time rate, region-pair late rate, hub dwell, billing reconciliation) |
| **6. Operational audit log** | `src/operational/audit_log.ipynb` | Run summary + row-count snapshots of key tables in `operational.ingestion_log` / `operational.ingestion_audit`, tagged with the delivery number |
| **7. Delivery exception intelligence (GenAI)** | `src/gen-ai/01_delivery_exception_intelligence.ipynb` | `ai.exception_intelligence` (116 notes, 100% extraction success); field accuracy 97.5–100% vs the 40 labeled reference notes; metrics + artifacts in MLflow experiment `mlruns/task7_exception_intelligence` (git-ignored) |
| **8. Contract knowledge base (Vector Search + RAG)** | `src/gen-ai/02_vector_rag.ipynb` | `ai.contract_chunks` (56 clause chunks from 7 contract PDFs), `ai.contract_terms` (7 contracts, LLM-extracted then verified against the PDF text), Vector Search index `ai.contract_chunks_index` (endpoint `sarathi-contracts-vs-endpoint`, embeddings `databricks-gte-large-en`), RAG assistant evaluated on 20 questions (correctness / groundedness / citation metrics in MLflow experiment `mlruns/task8_contract_rag`, git-ignored) |
| **9. Late-delivery credit agent** | `src/gen-ai/03_late_delivery_credit_agent.ipynb` | UC functions `ai.get_shipment_facts`, `ai.get_exception_codes`, `ai.calculate_credit`; `ai.credit_decisions` (12 claims) + `ai.credit_decisions_reference` ground truth; MLflow evaluation (100% decision match, credit-amount and reason-quality accuracy) in experiment `sarathi_credit_agent_eval`; UC model `ai.credit_agent` served on endpoint `sarathi-credit-agent` |

## Orchestration & deployment

* `resources/sarathi_logistics_job.job.yml` — 16-task Lakeflow Jobs definition (bronze → silver cleaning + quality gate → gold → operational audit) running on serverless compute, with job parameters `catalog`, `delivery_number`, `reference_date` pushed down to the notebook widgets.
* `databricks.yml` — Declarative Automation Bundle definition. Deploy from the VS Code extension or the CLI (`bundle deploy`), then run the **Sarathi Logistics ETL Pipeline** job.

## Note on `mlruns/`

The `mlruns/` directory holds the local MLflow experiments for Tasks 7–8. It is listed in `.gitignore` because MLflow experiment folders cannot be committed to a Git folder; all metrics are reproducible by re-running the notebooks.

