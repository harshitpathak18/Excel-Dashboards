# ⚡ VoltEdge 360: Sales & Profitability Analytics

**From messy monthly sales files to a four-page interactive Excel dashboard**

![Excel](https://img.shields.io/badge/Excel-365-217346?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-Cleaning-F2C811?style=for-the-badge)
![Power Pivot](https://img.shields.io/badge/Power%20Pivot-Data%20Model-9b72e6?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-Measures-0052cc?style=for-the-badge)

[Dashboards](#dashboards) · [Workflow](#workflow) · [Cleaning](#cleaning) · [Data model](#data-model) · [KPIs](#kpis) · [Findings](#key-findings) · [Recommendations](#recommendations)

---

## Problem

An electronics distributor keeps its sales in monthly sheets, with targets, returns and costs stored separately. Management needs one view of sales, profit, team performance and returns.

> The company and data are fictional, created for practice.

| 💰 Net Sales | 📈 Gross Profit | 📊 Gross Margin | 🧾 Orders | 🎯 Target Achieved | ↩️ Return Rate |
| --- | --- | --- | --- | --- | --- |
| **₹49.5 Cr** | **₹7.8 Cr** | **15.7%** | **3,326** | **92.9%** | **1.35%** |

<sub>Figures are for January to November 2026, delivered orders only.</sub>

<a id="dashboards"></a>

## 🖥️ Dashboards

### 1. Executive Sales Overview

<img src="images/01-executive-overview-.png" alt="Executive Sales Overview dashboard" width="100%">

Net sales, orders, profit and margin, with sales against target, sales by region, top products and top sales representatives.

### 2. Revenue & Profitability

<img src="images/02-revenue-profitability.png" alt="Revenue and Profitability dashboard" width="100%">

Profit bridge from gross sales to gross profit, discount impact on margin, lowest-margin products, and profit by category and channel.

### 3. Sales Team Performance

<img src="images/03-sales-team.png" alt="Sales Team Performance dashboard" width="100%">

Rep ranking with achievement %, monthly target against actual, and regional performance.

### 4. Products & Returns

<img src="images/04-products-returns.png" alt="Products and Returns dashboard" width="100%">

Top products, category mix, return reasons, highest return-rate products and monthly returns.

<a id="workflow"></a>

## Workflow

`Excel files` → **Power Query cleaning** → **Data model** → **Relationships** → **DAX measures** → **PivotTables and PivotCharts** → **Dashboards**

## Dataset

January 2024 to November 2026, amounts in INR, across four regions.

| File | Contents |
| --- | --- |
| `Sales_2024.xlsx`, `Sales_2025.xlsx`, `Sales_2026.xlsx` | Order lines in 35 monthly sheets |
| `Master_Data.xlsx` | Customers, products, price and cost history, reps, managers, targets and returns |

<a id="cleaning"></a>

## 🧹 Data cleaning (Power Query)

| Problem | Fix |
| --- | --- |
| Titles, blank rows, repeated headers, totals and test orders | Kept only rows where Order No starts with `SO` |
| Text dates | Converted with the English (India) locale |
| Untidy customer names and old city names | Trimmed, standardised and mapped, for example `Bombay` → `Mumbai` |
| Duplicate customers, some without GSTIN | Sorted, buffered with `Table.Buffer`, then removed duplicates |
| Inconsistent SKU formats | Rebuilt as `ABC-123` |
| Amounts with `₹`, `Rs.`, `INR` and commas | Converted to numbers |
| Discounts in mixed formats | Converted to one decimal format |
| Text, negative and ×100 quantities | Recalculated from Net Amount, price and discount |
| Blank sales rep | Marked `Unassigned` |
| Inconsistent categories, statuses and return reasons | Standardised |
| Wide target sheets | Unpivoted and appended into one table |

**Why `Table.Buffer`:** Power Query does not guarantee that a sort is kept when duplicates are removed. Buffering the sorted table makes sure the row with a GSTIN is the one kept.

**Result:** 15,340 order lines, 381 returns, 570 monthly targets, 170 customers, 30 products and 17 reps.

<a id="data-model"></a>

## 🔗 Data model and relationships

A galaxy schema: three fact tables sharing dimension tables. All relationships are one-to-many.

```mermaid
erDiagram
    Dim_Customer ||--o{ Fact_Sales : "Customer ID"
    Dim_Product  ||--o{ Fact_Sales : "SKU"
    Dim_Product  ||--o{ Fact_Returns : "SKU"
    Dim_Rep      ||--o{ Fact_Sales : "Rep ID"
    Dim_Rep      ||--o{ Fact_Target : "Emp ID"
    Calendar     ||--o{ Fact_Sales : "Order Date"
    Calendar     ||--o{ Fact_Returns : "Return Date"
    Calendar     ||--o{ Fact_Target : "Month"
```

- `Fact_Returns` is not linked directly to `Fact_Sales`, because order numbers repeat in both.
- Target comparisons use the region from `Dim_Rep`, which filters both sales and targets.

<a id="kpis"></a>

## 🧮 KPIs (DAX)

Sales, cost and profit count **delivered orders only**. Returns are not deducted from sales.

| KPI | Logic |
| --- | --- |
| Net Sales | Sum of Net Amount |
| Gross Sales | Quantity × Unit Price |
| Discount Amount | Gross Sales − Net Sales |
| Gross Profit | Net Sales − Cost of goods sold |
| Gross Margin % | Gross Profit ÷ Net Sales |
| Average Order Value | Net Sales ÷ Orders |
| Achievement % | Net Sales ÷ Target |
| Return Rate % | Units Returned ÷ Units Sold |

```DAX
Net Sales := CALCULATE(SUM(Fact_Sales[Net Amount]), Fact_Sales[Status]="Delivered")
Gross Margin % := DIVIDE([Gross Profit], [Net Sales])
Reps On Target := COUNTROWS(FILTER(VALUES(Dim_Rep[Emp ID]), [Achievement %] >= 1)) + 0
```

<a id="key-findings"></a>

## 🔍 Key findings

January to November 2026, compared with the same months of 2025.

- **Growth:** net sales rose 13.5% and gross profit 15.8%.
- **Target:** the team reached 92.9%, and only 1 of 16 reps met target.
- **Region:** West brings about two thirds of net sales.
- **Discounts:** discounts roughly doubled in October and November, and margin fell below 14%.
- **Categories:** Accessories earn about 60% of gross profit. Laptops are the largest by sales but have only a 6.9% margin.
- **Concentration:** two products make up about 45% of net sales.
- **Returns:** the Mobiles return rate rose from 3.16% to 5.00%, and Defective is the top reason.

<a id="recommendations"></a>

## ✅ Recommendations

1. **Review festive-season discounts** and set limits by category.
2. **Promote higher-margin Accessories** alongside Laptops and Mobiles.
3. **Check Mobile quality**, starting with Nimbus Volt M5 (8.6% returns).
4. **Revisit rep targets** and follow up on reps below 90%.
5. **Reduce reliance on West** by growing the other regions.

These follow from patterns in sample data. Their effect has not been tested.

## Dashboard features

- Navigation buttons across all four pages
- Slicers for Year, Month, Region, Category, Channel, Brand and Employee, depending on the page
- KPI cards, trend charts, profit bridge, ranking tables and donut chart

## Tools

Microsoft Excel: Power Query, Power Pivot, DAX, PivotTables, PivotCharts and slicers.

## Files

```
├── images/
│   ├── 01-executive-overview.png
│   ├── 02-revenue-profitability.png
│   ├── 03-sales-team.png
│   └── 04-products-returns.png
└── README.md
```

## Author

Harshit Kumar Pathak
