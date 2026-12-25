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

## Specific Data Quality Checks

### Check 1: `null_check_query` (`qa_test.py`)
* **What it checks:** Validates customer identity in `analytics_ready_data.parquet` by checking `WHERE CustomerID IS NULL OR CustomerID = '' OR CustomerID = '0'` and stopping the pipeline (`assert null_count == 0`) if any invalid row is found.
* **Why it matters:** `transform.py` only filters out SQL `NULL` values (`WHERE CustomerID IS NOT NULL`), so placeholder values like empty strings (`''`) or `'0'` can slip through into `sales_dashboard` and skew `total_unique_customers` in `reporter.py`.
* **Example caught record:** A dummy row such as `InvoiceNo='536365', StockCode='85123A', Quantity=6, UnitPrice=2.55, CustomerID='0', Total_Price=15.30, source_file_name='sample_sales.csv'` passes `transform.py` but is blocked by `null_check_query`, quarantining the file into `rejected/`.

### Check 2: `duplicate_row_query` (`qa_test.py`)
* **What it checks:** Detects exact duplicate transaction rows across the five core business columns (`InvoiceNo`, `StockCode`, `Quantity`, `UnitPrice`, `CustomerID`) using `GROUP BY ... HAVING COUNT(*) > 1`. Checking all five columns instead of `InvoiceNo` alone is deliberate because one valid retail invoice can legitimately contain multiple different products (`StockCode`).
* **Why it matters:** Uncaught duplicate rows silently inflate `total_clean_transactions` and `total_revenue_gbp` calculated by `reporter.py`. Running this check on the existing dataset uncovered **4,812 duplicate transaction groups** (logged as a **soft warning** so analysts can investigate source data before enabling a hard block or deduplication).
* **Example caught record:** A dummy row such as `InvoiceNo='536365', StockCode='85123A', Quantity=6, UnitPrice=2.55, CustomerID='17850'` appearing twice in `analytics_ready_data.parquet` yields `dup_count = 2` (`1` flagged group).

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

