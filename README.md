# hr-payroll-attrition-analytics
End-to-end 2025 HR payroll reconciliation, attrition analysis, compa-ratio pay fairness, and interactive Power Pivot dashboard in Excel.
# 2025 HR Payroll, Attrition & Pay Fairness Analytics (Excel & Power Pivot)

An end-to-end HR analytics review for **Northwind Services (2025)** built in Microsoft Excel using formula-based data cleaning, control-total reconciliation, a Power Pivot star-schema Data Model, DAX measures, and an interactive one-page executive dashboard.

## Project Highlights
- **Data Cleaning & Reconciliation:** Consolidated 12 monthly payroll sheets (`5,305` raw rows) into `5,265` deduplicated records (`40` exact duplicates removed), standardized mixed-case/padded department codes (`TRIM`/`UPPER`), converted text-formatted salaries across Q3 into numeric values (`SUBSTITUTE`/`VALUE`/`ROUND`), mapped 14 exit reason spellings into 4 standard categories, and reconciled all 5 HR control totals (`241,522,790` total payroll; `435` December active headcount; `70` exits).
- **Star-Schema Data Model:** Modeled `tblPayroll` (fact) related to `tblDept` and `tblGrade` (dimensions) with calculated columns for `annual_salary`, `compa_ratio`, and `tenure_band`.
- **DAX Measures:** Built dynamic measures for `Headcount` (`435`), `Avg Headcount` (`432.9`), `Exits` (`70`), `Attrition %` (`16.2%`), `Payroll Cost` (`241,522,790`), `Avg Compa Ratio` (`1.045`), and `Below 0.9` (`37` active employees).
- **Interactive One-Page Dashboard:** Built with 4 slicer-reactive KPI cards, 4 PivotCharts (Attrition % by Department, Exits by Tenure Band, Exits by Reason, Average Compa-Ratio by Grade), and 3 connected slicers (Department, Grade, Location).

## Key Findings
1. **Overall Turnover:** Northwind Services recorded **70 exits (16.2% attrition)** against an average active headcount of **432.9** and **241,522,790** in total gross payroll.
2. **Department Concentration:** Attrition is highest in **Sales (25.9%, 16 exits)**, **Support (23.8%, 16 exits)**, and **Marketing (21.7%, 14 exits)**, compared to **Engineering (8.6%)**, **HR (6.9%)**, and **Finance (6.6%)**.
3. **Pay Fairness & Exit Drivers:** **Resignation** accounts for **46 of 70 exits (65.7%)**, and **37** December active employees sit below a **0.900** compa-ratio—with **Sales (0.926)** and **Support (0.949)** trailing the **1.045** company average.

## Files Included
- `HR_Project_<YourName>.xlsx` — Full workbook (`Payroll`, `Mapping`, `Checks`, `Departments`, `Grades`, `Attrition`, `Pay Fairness`, `Dashboard`, and `Executive Summary`).
