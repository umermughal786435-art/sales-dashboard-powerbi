# Sales Performance Dashboard — Power BI 📊

## Overview

Interactive Power BI dashboard built to analyse sales and inventory performance across multiple regions and product categories. Developed during the Data Analytics internship at ESEID AI Business School, Barcelona (Sep–Dec 2025).

The dashboard enables business stakeholders to monitor KPIs, identify trends, and make data-driven decisions without needing technical knowledge.

## Tools Used

| Tool | Purpose |
|------|---------|
| Power BI Desktop | Dashboard development and visualisation |
| Power Query | Data cleaning and transformation |
| DAX | Custom measures and calculated columns |
| Excel / CSV | Raw data source |

## Dashboard Structure

### Page 1 — Executive Summary
High-level KPIs visible at a glance:

- **Total Revenue** — card visual with period comparison
- **Total Profit** — card visual with margin percentage
- **Units Sold** — card visual with trend indicator
- **Return Rate** — card visual with colour-coded alert (red if >5%)

### Page 2 — Regional Performance
- Bar chart: Revenue by region (Barcelona, Madrid, Valencia, Seville, Bilbao)
- Map visual: Sales volume geographically distributed across Spain
- Slicer: Filter by month and product category
- Table: Region-level breakdown with revenue, profit, units sold, and margin

### Page 3 — Product Category Analysis
- Donut chart: Revenue share by category
- Clustered bar chart: Revenue vs Profit by category side by side
- Line chart: Monthly units sold trend per category
- Matrix: Category × Region profit breakdown

### Page 4 — Inventory & Returns
- Bar chart: Low stock alerts by region (items below threshold)
- Scatter plot: Units sold vs stock level — identifies risk zones
- Table: Top 10 highest return rate combinations (category + region)
- KPI card: Average return rate vs target

## Key DAX Measures

```dax
Total Revenue = SUM(Sales[Revenue])

Total Profit = SUM(Sales[Profit])

Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0) * 100

MoM Growth % = 
VAR CurrentMonth = [Total Revenue]
VAR PreviousMonth = CALCULATE([Total Revenue], DATEADD('Date'[Date], -1, MONTH))
RETURN DIVIDE(CurrentMonth - PreviousMonth, PreviousMonth, 0) * 100

Return Rate % = DIVIDE(SUM(Sales[Returns]), SUM(Sales[Units Sold]), 0) * 100

Low Stock Flag = IF(SUM(Inventory[Stock Level]) < 50, "⚠️ Low", "✅ OK")
```

## Data Model

```
Sales Table
├── month
├── region
├── category
├── units_sold
├── unit_price
├── cost_per_unit
├── revenue
├── profit
└── returns

Inventory Table
├── product_id
├── category
├── region
├── stock_level
└── reorder_point

Date Table (for time intelligence)
├── date
├── month
├── quarter
└── year
```

## Key Insights Delivered

- Identified **Barcelona** as highest profit margin region (47.5%) despite not leading in total revenue
- Flagged **Food & Beverage in Bilbao** as highest return rate risk (5.83%)
- Detected mid-year stock shortages in Madrid and Valencia requiring urgent reorder
- Monthly trend showed consistent Q2 growth followed by Q3 volatility

## Skills Demonstrated

- Data modelling and table relationships in Power BI
- Power Query for data cleaning and transformation
- DAX for custom KPIs and time intelligence
- Dashboard design for non-technical stakeholders
- Drill-through and cross-filtering between visuals

## Author

**Umer Farooq** — Data Analyst & IT Support Specialist  
Barcelona, Spain  
📧 umermughal786435@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/umer-mughal-a047762b0)  
🐙 [GitHub](https://github.com/umer675)
