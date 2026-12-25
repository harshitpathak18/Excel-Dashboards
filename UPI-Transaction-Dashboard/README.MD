# 📊 UPI Transaction Dashboard

**From raw transactions to an interactive Excel dashboard**

![Excel](https://img.shields.io/badge/Excel-365-217346?style=for-the-badge)
![PivotTables](https://img.shields.io/badge/PivotTables-Analysis-9b72e6?style=for-the-badge)
![PivotCharts](https://img.shields.io/badge/PivotCharts-Dashboard-0052cc?style=for-the-badge)

[Dashboard](#dashboard) · [Workflow](#workflow) · [Findings](#key-findings) · [Recommendations](#recommendations)

---

<a id="dashboard"></a>

## 🖥️ Dashboard

<img src="images/dashboard.png" alt="UPI transaction dashboard" width="100%">

| 🔢 Transactions | 💰 Value | 🧾 Average | 🎁 Cashback | ✅ Success | ⚠️ Suspected Fraud |
| --- | --- | --- | --- | --- | --- |
| **502,887** | **₹44.2 Cr** | **₹880** | **₹34.63 L** | **91%** | **3.4%** |

> Value and average include all transaction statuses.

## Problem

How much money moves through UPI in a month, when and where does it move, and how often do transactions fail or look suspicious?

## Dataset

UPI transaction data for May 2026, one row per transaction.

| Group | Columns |
| --- | --- |
| Transaction | ID, date, time, type, payment mode, amount, cashback, fee |
| Customer | ID, age group, gender, state, city, device OS |
| Payee and bank | Merchant name, merchant category, bank, UPI app |
| Outcome | Status, failure reason, risk score, suspected fraud flag |

<a id="workflow"></a>

## Workflow

`Transaction data` → **Hour extraction** → **PivotTables** → **PivotCharts and Slicers** → **Dashboard**

<a id="key-findings"></a>

## Key findings

- **Peak hours:** 5 PM to 8 PM carries about 37% of the value, peaking at 7 PM (₹4.6 Cr).
- **Daily trend:** value stays fairly steady through the month, with a high on 5 May.
- **Age:** the 25–34 group contributes the most (₹16.9 Cr, about 38%).
- **Banks:** HDFC Bank leads (₹5.9 Cr), followed by SBI (₹5.8 Cr).
- **States:** Maharashtra is highest (₹4.54 Cr). Kerala is far lower than the rest (₹13.9 L).
- **Categories:** Shopping is the largest merchant category (₹4.27 Cr).
- **Status:** 91% succeed, 7% fail and 2% are pending.

<a id="recommendations"></a>

## Recommendations

1. **Plan server capacity** around the 5 PM to 8 PM peak.
2. **Investigate failures** such as bank server downtime and timeouts.
3. **Review the 17,089 suspected fraud transactions** by hour, category and amount.

These follow from patterns in one month of data. Their effect has not been tested.

## Dashboard features

- KPI cards: transactions, value, cashback, success rate, average amount and suspected fraud
- Charts: daily trend, transaction status, state map, age group, bank and hour
- UPI app tabs: All UPIs, Google Pay, PhonePe, Paytm, WhatsApp, BHIM, CRED, Amazon Pay
- Slicers: Status, Gender, City and Transaction Type

## Tools

Microsoft Excel: PivotTables, PivotCharts, slicers and map chart.

## Files

📥 [Download the Excel dashboard](https://github.com/harshitpathak18/Excel-Dashboards/releases/download/V1.0/UPI_Transaction_Dashboard.xlsx)

```
├── images/
│   └── dashboard.png
└── README.md
```

## Author

Harshit Kumar Pathak
