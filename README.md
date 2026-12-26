# Operational SLA & Cohort Allocation Tracker

Automated Google Sheets & Excel workbook for **Data QA**, **SLA adherence monitoring**, **cohort capacity utilization**, and **KPI reporting**.

## Dashboard Preview
![Dashboard](04_Dashboard.png)

## Architecture
The workbook is organized into four sheets:
1. **`01_Raw_Intake`** — Raw request log (42 records) with intentional data quality edge cases (duplicate IDs, missing fields, invalid date sequences, pending items).
2. **`02_Data_QA`** — Automated validation layer using vectorized `ARRAYFORMULA` logic (multiplication/addition for row-level `AND`/`OR`), flagging duplicates, missing values, and date errors before calculating SLA metrics.
3. **`03_Cohort_Capacity`** — Cohort utilization table tracking approved, QA-clean allocations against group capacity (`Overbooked` / `Optimal` / `Underutilized`).
4. **`04_Dashboard`** — Executive KPI view built exclusively on QA-clean records, featuring `Total Records`, `Clean Rate`, `Throughput`, `Rejection Rate`, `SLA Adherence`, `Avg Cycle Time`, and dynamic `QUERY`-based trend reporting.

## Files
* `Operational_SLA_Cohort_Tracker.xlsx` — Complete workbook exported from Google Sheets.
* `dashboard.png` — Visual preview of the KPI dashboard.
