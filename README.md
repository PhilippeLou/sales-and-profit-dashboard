# Finance Expenses Dashboard (Excel)

A personal finance dashboard built in Excel to track income, expenses, and spending patterns across categories and months. Built as a hands-on project to practice data cleaning, pivot tables, and dashboard design — the skills behind real analyst work, not just following along with a tutorial.

![Finance Expenses Dashboard](assets/dashboard-screenshot.png)

## Overview

This project takes raw, messy transaction data and turns it into an interactive dashboard that answers practical questions like:
- Where is money actually going each month?
- How does spending break down by account, category, and sub-category?
- How does income compare to expenses over time?

Dummy data was used for this version. The plan is to plug in real personal transaction data once the workbook is finalized.

## Features

- **KPI Summary Cards** — quick-glance totals for Living Expenses, Discretionary, Transportation, Foods, Charity, and Medical spend
- **Total Spend by Account** — donut chart comparing Checking vs Credit spend
- **Expenses by Category** — waterfall chart showing how salary flows into different expense categories
- **Monthly Net Income vs Expenses** — bar chart comparing income and expenses across all 12 months
- **All Expenses by Category** — detailed sub-category breakdown (Rent, Groceries, Transport, etc.)
- **Total Income vs Expenses** — high-level income vs. expense comparison
- **Month Slicer** — filters all charts dynamically by selected month(s)

## Tools & Techniques Used

- Excel Tables for structured, dynamic data ranges
- Data cleaning: data type correction, removing inconsistencies in raw data
- Formulas: `TEXT()` for month extraction, `GETPIVOTDATA()` with `IFERROR()` wrapping for expense lookups
- Pivot Tables for Key Metrics, Total Spend by Account, Monthly Expenses vs Income, All Expenses, All Expenses by Category, and Total Income vs Expenses
- Pivot Charts: donut chart, waterfall chart, bar chart
- Slicers connected across multiple pivot charts for synchronized filtering
- Dashboard layout and formatting for a clean, presentable single-page view

## Project Structure

```
finance-expense-dashboard/
├── data/
│   └── raw-finance-expenses-data.csv     # Raw dummy transaction data
├── Finance-Expenses-Dashboard.xlsx        # Main Excel workbook (data, pivot tables, dashboard)
├── assets/
│   └── dashboard-screenshot.png           # Dashboard preview image
└── README.md
```

## Data

Headers used in the raw dataset:

`Account | Date | Description | Debit | Credit | Amount | Sub-category | Category | Category Type | Month`

Currently using dummy/sample data. Real personal finance data (currently tracked via the Lemoneyd app) will be substituted in once the app supports data export.

## Process

1. **Data Cleaning** — Structured raw data as an Excel Table, corrected data types, added a `Month` column via `=TEXT([@Date],"mmm")`
2. **Pivot Tables** — Built Key Metrics, Total Spend by Account, and Monthly Expenses vs Income pivots
3. **Formulas** — Built All Expenses breakdown using `GETPIVOTDATA` wrapped in `IFERROR`
4. **More Pivot Tables** — Added All Expenses by Category and Total Income vs Expenses
5. **Dashboard Assembly** — Built pie/donut chart for Total Spend by Account, linked to pivot table
6. **Interactivity** — Added a Month slicer connected to relevant pivot charts

## Known Improvements / Next Steps

- [ ] Fix inconsistent bar rendering in "All Expenses by Category" (some values show no visible bar)
- [ ] Clarify red/green color logic in "Monthly Net Income vs Expenses" chart
- [ ] Widen/adjust labels on the waterfall chart (currently truncated, e.g. "Discretion...")
- [ ] Add a Net Savings / Savings Rate % to the Total Income vs Expenses panel
- [ ] Add a short insights/takeaway callout summarizing key findings (e.g. "Living expenses account for 55% of total spend")
- [ ] Replace dummy data with real personal finance data once exportable from Lemoneyd

## Author

Philippe Lou

---
*This project is part of an ongoing effort to build analytical skills through hands-on practice rather than passive tutorial-watching.*
