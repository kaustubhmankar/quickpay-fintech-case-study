# QuickPay FinTech Operations Case Study

## Student Information

| Field | Details |
|---|---|
| **Student Name** | Kaustubh Nitin Mankar |
| **Student ID** | bitsom_ftai_2601258 |
| **Public GitHub Repository** | [https://github.com/kaustubhmankar/quickpay-fintech-case-study] |

---

## Project Overview

This project is a complete end-to-end data analytics case study for QuickPay, a fintech company that processes digital payments for merchants. It covers:

1. **Spreadsheet Cleaning & Business Logic** — Raw transaction data cleaned, enriched, and flagged
2. **SQL Business Analysis** — 8 analytical queries answering key business questions
3. **Python Reconciliation Workflow** — Automated ledger vs gateway reconciliation
4. **JSON Normalization** — Flattening of nested settlement API responses
5. **Dashboard Visualization** — Looker Studio dashboard for business monitoring

---

## Tools Used

| Tool | Purpose |
|---|---|
| Python 3.10+ | Data processing pipeline |
| Pandas | Data manipulation and analysis |
| openpyxl | Excel workbook generation |
| DuckDB | SQL query execution on CSV files |
| Jupyter Notebook | Interactive pipeline documentation |
| Google Sheets / Excel | Spreadsheet work |
| Looker Studio | Dashboard visualization |

---

## Repository Structure

```
/
├── README.md
├── 01_data/
│   ├── raw/                        ← Original input files
│   └── processed/                  ← All generated output files
├── 02_spreadsheet/
│   ├── spreadsheet_workbook.xlsx   ← Multi-sheet Excel workbook
│   └── spreadsheet_answers.md      ← Cleaning logic & final answers
├── 03_sql/
│   ├── analysis_queries.sql        ← All 8 SQL queries (Q1–Q8)
│   └── sql_answers.md              ← Query results and explanations
├── 04_python/
│   ├── fintech_pipeline.ipynb      ← Full reconciliation + normalization notebook
│   └── summary_metrics.json        ← Reconciliation metrics
└── 05_visualization/
    └── dashboard_link.txt          ← Public Looker Studio dashboard link
```

---

## Run Instructions

### Prerequisites

```bash
pip install pandas openpyxl duckdb jupyter
```

### Step 1 – Run the Python notebook

```bash
cd <repo-root>
jupyter notebook 04_python/fintech_pipeline.ipynb
```

Run all cells from top to bottom. This generates all processed CSV files in `01_data/processed/`.

### Step 2 – Run SQL queries

The SQL queries in `03_sql/analysis_queries.sql` are written in standard SQL compatible with DuckDB, SQLite, PostgreSQL, and BigQuery.

To run with DuckDB in Python:

```python
import duckdb, pandas as pd
tx = pd.read_csv('01_data/processed/cleaned_transactions.csv')
con = duckdb.connect()
con.register('cleaned_transactions', tx)
result = con.execute("-- paste query here").df()
print(result)
```

### Step 3 – View spreadsheet

Open `02_spreadsheet/spreadsheet_workbook.xlsx` in Excel or Google Sheets. The workbook contains:
- **raw_data** — Original transaction data
- **cleaned_transactions** — Cleaned and enriched transactions
- **merchant_risk_summary** — Merchant-level risk aggregates
- **exchange_rates** — Currency conversion rates
- **flags_summary** — KPI summary table

---

## Key Findings

| Metric | Value |
|---|---|
| Total Transactions | 30 |
| Total GMV (USD) | $115,621.00 |
| Confirmed GMV | $82,010.00 |
| Top Region by GMV | APAC ($82,229) |
| Top Merchant | Beta Stores ($33,141.50 captured) |
| High Value Transactions | 7 |
| High Risk Transactions | 9 |
| Chargeback Count | 4 |
| Reconciliation Issues Found | 6 |
| Amount at Risk | $6,490.00 |

---

## Reconciliation Summary

| Issue Type | Count |
|---|---|
| Missing in Gateway | 2 (R004, R010) |
| Missing in Ledger | 1 (R011) |
| Amount Mismatches | 2 (R002, R008) |
| Status Mismatches | 1 (R005) |
| **Total Issues** | **6** |
