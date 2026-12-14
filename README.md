# Excel Based Project: Superstore Retail Analytics & Profit Optimization

## 1. Project Overview
An **8-sheet interactive Excel Business Intelligence workbook** analyzing **9,994 US Superstore retail transactions** (2014–2017) to uncover profitability drivers, quantify discount leakage, segment customers via RFM scoring, and simulate profit recovery using a What-If model.

## 2. Folder Structure
- `Superstore_Retail_Analytics_Project.xlsx` — Multi-sheet Excel workbook with live formulas, conditional formatting, and embedded charts.
- `data/superstore_raw.csv` — Raw downloaded Superstore dataset (10,800 rows including 806 malformed rows).
- `data/superstore_cleaned.csv` — Cleaned dataset (9,994 valid transaction rows, 21 columns).
- `screenshots/` — Visual previews of key workbook analyses.

## 3. Workbook Architecture (8 Sheets)
1. **`Overview`**: Project brief, live record count (`COUNTA`), workbook directory, and data dictionary.
2. **`Data`**: 9,994 cleaned rows with auto-filter, freeze panes, and **7 formula-driven feature columns** (`Order Year`, `Order Month`, `Shipping Days`, `Profit Margin %`, `Discount Tier`, `Order Size`, `Profit Status`).
3. **`Executive_KPIs`**: Executive KPI cards (`SUM`, `AVERAGE`, `COUNTA`, `COUNTIF`), Annual YoY Growth (`SUMIFS`, `COUNTIFS`, `AVERAGEIFS`), Customer Segment breakdown, and embedded Column & Doughnut charts.
4. **`Category_Region_Matrix`**: 2D `Region × Category` cross-tabulation (`SUMIFS` + Color Scales) and a 17 Sub-Category profitability audit with Data Bars and a horizontal Bar Chart.
5. **`Monthly_Trend`**: 48-month time series (`2014-01` to `2017-12`) with a 3-Month Moving Average and Line Chart.
6. **`Customer_RFM`**: Customer-level Recency, Frequency (`COUNTIF`), Monetary (`SUMIF`), and `IF/AND` RFM segmentation (`Champions`, `Loyal Customers`, `Potential Loyalists`, `At Risk`, `Hibernating`).
7. **`Discount_WhatIf_Model`**: Discount Tier performance and a 3-scenario What-If Profit Simulator.
8. **`Insights_Recommendations`**: Quantified findings and strategic recommendations.

## 4. Screenshots
### Executive KPIs & Segment Breakdown
![Executive KPIs Preview](screenshots/01_executive_kpis_preview.png)

### Sub-Category Profitability & Discount Leakage
![Category and Discount Analysis Preview](screenshots/02_category_discount_preview.png)

## 5. How to Use
1. Open `Superstore_Retail_Analytics_Project.xlsx` in **Microsoft Excel**.
2. Navigate through the 8 sheets starting from `Overview`.
3. Adjust scenario inputs on `Discount_WhatIf_Model` to test profit recovery under different discount caps.
