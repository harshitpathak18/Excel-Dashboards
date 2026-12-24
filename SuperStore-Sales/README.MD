<div align="center">

# 📊 Super-Store Sales Performance

**From raw orders to an interactive Excel dashboard**

![Excel](https://img.shields.io/badge/Excel-365-217346?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-6a32c9?style=for-the-badge)
![Data Model](https://img.shields.io/badge/Data_Model-PivotTables-9b72e6?style=for-the-badge)

[Dashboard](#-dashboard) · [Workflow](#workflow) · [Findings](#key-findings) · [Recommendations](#recommendations) · [How to use](#how-to-use)

</div>

---

## 🖥️ Dashboard

<p align="center">
  <img src="images/dashboard.png" alt="Super-Store sales dashboard" width="100%">
</p>

<div align="center">

| 💰 Sales | 📈 Profit | 🎯 Margin | 🛒 Orders | 🏷️ AOV | ↩️ Returns |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **$2.30M** | **$286K** | **12.5%** | **5,009** | **$459** | **5.9%** |

</div>

## Problem

Sales are growing, but are discounts and returns eating into profit? This project shows where money is made and lost.

## Dataset

A Superstore-style **sample dataset** of US retail orders from 2013 to 2016.

| Sheet | Records | Contents |
| --- | --- | --- |
| Orders | 9,995 | Order lines: dates, customer, location, product, sales, quantity, discount, profit |
| Returns | 296 | Returned order IDs and reasons |
| People | 4 | Regional managers |

## Workflow

`Orders + Returns + People` → **Power Query** → `MergedData` → **Data Model PivotTables** → **Dashboard**

<details>
<summary><b>Cleaning and transformation steps</b></summary>


- Set data types for dates, currency and percentages
- Trimmed and cleaned text columns, and applied proper case to names and ship modes
- Removed the record with a repeated `Row ID`
- Split the returns text into `Order ID` and `Return Reason`
- Fixed spelling errors in return reasons
- Merged returns and regional managers into the orders table
- Added `Days to Ship`, `Profit Margin`, `Discount Band`, `Returned` (1/0) and `Regional Manager`

</details>

## Key findings

- **Growth:** sales dipped 2.8% in 2014, then grew 29.3% in 2015 and 20.6% in 2016. Margin slipped from 13.4% to 12.7% in 2016.
- **Seasonality:** November, December and September are the strongest months. February is the weakest.
- **Discounts:** discounts up to 20% are profitable overall. Lines discounted 30% or more lost about $135K.
- **Sub-categories:** Tables (-$17.7K), Bookcases (-$3.5K) and Supplies (-$1.2K) lose money.
- **States:** ten states are loss-making, led by Texas (-$25.7K).
- **Products:** the Canon imageCLASS 2200 Copier earns the most ($25.2K). The Cubify CubeX Double Head 3D Printer loses the most (-$8.9K).
- **Returns:** the West has the highest return rate (11.7%). "Product Description Inaccurate" accounts for 136 of 296 returned orders.
- **Shipping:** late-delivery returns did not ship more slowly than other returned orders (both about 3.8 days).
- **Managers:** the West leads on sales and margin, while Central has the weakest margin (7.9%).

## Recommendations

1. **Cap discounts at 20%** and require approval above that.
2. **Review pricing for Tables**, the largest loss-making sub-category.
3. **Audit product descriptions**, starting with products sold in the West.

These follow from patterns in historical data. Their effect on sales volume has not been tested.

## Dashboard features

- KPI cards: orders, sales, profit, average order value and return rate
- Charts: monthly trend, regional performance, sales by segment, profit by state, sub-category and discount, and return reasons
- Slicers: Year, Segment, Category and Region
- A summary sentence that updates with the selection

## Tools

Microsoft Excel: Power Query, Data Model, PivotTables, PivotCharts, slicers, map and funnel charts, and formulas.

## Files

```
├── Super-Store_Sales_Performance.xlsx
├── Dataset.xlsx
├── images/
│   └── dashboard.png
└── README.md
```

## How to use

1. Download the files and open the workbook in Excel 365 for Windows.
2. Use the slicers on the `Dashboard` sheet to filter.
3. To refresh the data, go to **Data > Get Data > Data Source Settings** and point it to your copy of `Dataset.xlsx`, then click **Refresh All**.

## Limitations

- The data is a sample, so findings do not describe a real business.
- Orders are loaded from a table inside the workbook. Returns and People are read from `Dataset.xlsx`.
- There is no promised or actual delivery date, so lateness cannot be verified.

## Author

Harshit Kumar Pathak
