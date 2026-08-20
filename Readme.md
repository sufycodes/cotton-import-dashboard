# 🌾 Cotton Import Dashboard

An end-to-end Power BI dashboard that consolidates 3 years of cotton import trade data into a clean, decision-ready reporting tool — covering trade volumes, pricing trends, and agent/commission performance.

> **Note:** This project uses dummy company names and figures for demonstration purposes.

---

## 📊 Key Numbers

| Metric | Value |
|---|---|
| Total Bales | 237K |
| Total Contracts | 417 |
| Total Value (USD) | $102M |
| Total Commission (USD) | $21.6M |
| Avg Days to Payment | 91 |
| Sea vs. Border Shipments | 85% / 15% |

---

## 🛠️ Tools & Skills Used

- **Power Query** — cleaned and merged 3 years of raw, inconsistently structured Excel exports (varying column names, multi-row headers) into a single unified table
- **Data Modeling** — built a star schema: `Fact_Contracts` (fact table) + `Dim_Date` (date dimension), with a dedicated `_Measures` table for DAX
- **DAX** — measures for totals, averages, rates, and time intelligence (Total Bales, Total Value USD, Commission Rate %, Avg Days to Payment, and more)
- **Power BI** — 3-page interactive report with KPI cards, trend lines, breakdowns, and cross-filtering slicers

---

## 📁 Data Sources

Built from three yearly raw contract export files (2023–24, 2024–25, 2025–26), each containing per-contract trade details: seller, buyer, agent, origin, crop year, grade/type, bales, price, commission, LC dates, shipment dates, and payment dates.

> Raw source files are not included in this repo for data privacy reasons.

---

## 📄 Report Pages

### 1. Executive Summary
High-level KPIs (total bales, contracts, value, commission) with trends by month, origin, supply route, and buyer.

![Executive Summary](screenshots/01-executive-summary.png)

### 2. Trade Analysis
Crop-year volumes, average price trend, quality-band breakdown (Standard/Low/Premium), and top 10 sellers by volume — filterable by Grade/Type, Origin, and Crop Year.

![Trade Analysis](screenshots/02-trade-analysis.png)

### 3. Agent Performance
Commission totals and rate, average days to payment, and average bales per contract — broken down by seller and buyer, with a monthly commission trend.

![Agent Performance](screenshots/03-agent-performance.png)

---

## 🗂️ Repo Structure

```
cotton-import-dashboard/
├── README.md
├── Cotton_Dashboard.pbix
└── screenshots/
    ├── 01-executive-summary.png
    ├── 02-trade-analysis.png
    └── 03-agent-performance.png
```

---

## 🚀 How to Explore

1. Download `Cotton_Dashboard.pbix`
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Use the slicers on each page (Crop Year, Origin, Grade/Type) to filter the data interactively

---

## 📬 Contact

Feel free to reach out if you have questions about the data model, DAX measures, or design choices behind this dashboard.