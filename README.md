# Data Quality & Automated ETL Pipeline

An end-to-end, idempotent Data Engineering pipeline built with Python and DuckDB. This project automates raw data ingestion, column standardization, anomaly auditing, business transformation, and automated QA testing.

## Business Value
This automated pipeline eliminates manual data QA bottlenecks, catches schema anomalies before downstream failures, and ensures high data freshness using Python, DuckDB, and GitHub Actions.

## System Architecture & Data Flow

```text
[ Input Raw CSV ]
       │
       ▼
[ standardizer.py ]  --> Standardize dynamic schemas
       │
       ▼
[ audit.py ]         --> Isolate corrupt rows to CSV report
       │
       ▼
[ transform.py ]     --> Calculate net sales & export to Parquet
       │
       ▼
[ qa_test.py ]       --> Enforce hard assertions & tripwires
       │
       ▼
[ reporter.py ]      --> Load to DuckDB warehouse & output BI metrics
```

## Key Technical Features

* **Idempotency Engine:** Prevents duplicate processing of incoming CSV files using DuckDB execution logs (`processed_files_log`).
* **Automated Anomaly Isolation:** Filters out invalid customer records, zero/negative pricing, and non-positive quantities into a quarantine reporting layer (`dirty_records_report.csv`).
* **Clean Data Mart Storage:** Transforms valid transactional data into Parquet format (`analytics_ready_data.parquet`) and loads it into the production warehouse (`main_warehouse.duckdb`).
* **Automated QA & Business Tripwires:** Executes hard assertions for structural integrity and soft warnings for potential fraudulent/high-volume transactions before loading to BI tables.

## Specific Data Quality Check Example

In `qa_test.py`, the **`null_check_query`** hard assertion enforces valid customer identity on the transformed Parquet dataset (`analytics_ready_data.parquet`) by checking `WHERE CustomerID IS NULL OR CustomerID = '' OR CustomerID = '0'` and aborting the pipeline (`assert null_count == 0`) if any match is found. This check is critical because `transform.py` only filters out SQL `NULL` values (`WHERE CustomerID IS NOT NULL`), meaning placeholder values like empty strings or `'0'` can slip through into the production `sales_dashboard` table and distort downstream BI metrics such as `total_unique_customers` in `reporter.py`. For example, the dummy row `InvoiceNo='536365', StockCode='85123A', Quantity=6, UnitPrice=2.55, CustomerID='0', Total_Price=15.30, source_file_name='sample_sales.csv'` passes `transform.py` but is immediately caught and blocked by `null_check_query`, isolating the input file into the `rejected/` quarantine folder via `pipeline.py`.

## Project Structure

* `pipeline.py` — Main orchestrator managing execution flow, logging, and warehousing.
* `standardizer.py` — Raw data ingestion and dynamic schema unification.
* `audit.py` — Anomaly isolation and business audit reporting.
* `transform.py` — Metric calculation (`Total_Price`) and Parquet export.
* `qa_test.py` — Automated QA testing suite with hard & soft assertions.
* `reporter.py` — BI layer reporting executive business metrics.

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/xxxx/xxx.git
   cd data-quality-automation-pipeline
2. Create and activate a virtual environment:
    * Windows:
       ```bash
       python -m venv .venv
       .venv\Scripts\activate
    * macOS / Linux:
       ```bash
       python3 -m venv .venv
       source .venv/bin/activate
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
4. Execute the pipeline to process the prepared sample dataset (`input/data.csv`):
   ```bash
   python pipeline.py

