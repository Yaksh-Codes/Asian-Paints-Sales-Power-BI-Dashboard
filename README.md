<div align="center">

# 🎨 Asian Paints Sales & Dealer Analytics Dashboard

### A 5-page interactive Power BI report that turns 300,000 paint sales invoices into clear, actionable insights on revenue, profit, targets, regions, products and dealers.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-7C09DA?style=for-the-badge)
![Data Modelling](https://img.shields.io/badge/Star%20Schema-E8735A?style=for-the-badge)
![Data Visualization](https://img.shields.io/badge/Data%20Visualization-2E86C1?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**[🎥 Watch the Video Walkthrough](#-video-walkthrough)** · **[📊 View Insights](docs/INSIGHTS.md)** · **[📚 Data Dictionary](docs/DATA_DICTIONARY.md)** · **[🧮 DAX Measures](docs/DAX_MEASURES.md)**

⭐ *If you find this project useful, please give it a star. It really helps!*

</div>

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Dashboard Preview](#️-dashboard-preview)
- [Video Walkthrough](#-video-walkthrough)
- [Business Questions Answered](#-business-questions-answered)
- [Key Insights](#-key-insights)
- [Dataset](#-dataset)
- [Data Model](#-data-model)
- [Dashboard Features](#-dashboard-features)
- [Tools & Skills](#️-tools--skills)
- [Repository Structure](#️-repository-structure)
- [How to Run](#-how-to-run)
- [Recommendations](#-recommendations)
- [Data Notes & Limitations](#️-data-notes--limitations)
- [Author](#-author)

---

## 🎯 Project Overview

This project analyses the sales of a paint manufacturer selling **7 product categories** (Interior and Exterior Emulsion, Putty, Primer, Waterproofing, Wood Finish, Industrial Coating) through **5,000 dealers** across **28 states, 5 regions and 3 zones**, to **95,000+ customers**.

The **5-page Power BI report** lets decision-makers track revenue, profit, margin and **target achievement** at a glance, then drill down by **geography, product and dealer**, and compare performance against the **previous year** with YoY and YTD views.

> 💱 Currency is Indian Rupees. Revenue and profit are shown in **Crore (Cr)**, 1 Cr = 10 million, and dealer revenue in **Lakh**, 1 Lakh = 100,000.

## 🖼️ Dashboard Preview

> 📸 Add one screenshot per page in the `images/` folder using the file names below and they will appear here.

| Page | Preview |
|---|---|
| 1. Overview | ![Overview](images/01_overview.png) |
| 2. Regional Performance | ![Regional Performance](images/02_regional_performance.png) |
| 3. Product Analytics | ![Product Analytics](images/03_product_analytics.png) |
| 4. Dealer Performance | ![Dealer Performance](images/04_dealer_performance.png) |
| 5. Trends & Executive Summary | ![Trends & Executive Summary](images/05_trends_executive_summary.png) |

## 🎥 Video Walkthrough

> 🎬 Replace `https://drive.google.com/file/d/19urcRdXM43Unb6WdLrdJoH1WVKGVx6KV/view?usp=drive_link` with your Google Drive or YouTube link.

**▶️ [Click here to watch the full project walkthrough](https://drive.google.com/file/d/19urcRdXM43Unb6WdLrdJoH1WVKGVx6KV/view?usp=drive_link)**

## ❓ Business Questions Answered

1. How much **revenue and profit** is the company generating, and how does it compare with **targets**?
2. How is performance **trending** month by month, and how does it compare with the **previous year** (YoY, YTD)?
3. Which **regions, zones and states** contribute the most revenue and margin?
4. Which **product categories and products** drive revenue and profit, and how fast does **inventory** turn?
5. Which **dealers, dealer types and cities** perform best, and how do **visits** convert into orders?

## 💡 Key Insights

| Metric | Value |
|---|---|
| 💰 Revenue (Net Sales) | **₹701.66 Cr** |
| 📈 Profit | **₹228.03 Cr** |
| 📊 Profit Margin | **32.5%** |
| 🧾 Orders | **300,000** |
| 📦 Units Sold | **7,512,245** |
| 🏷️ Discounts Given | **₹56.75 Cr (7.5% of gross sales)** |
| 🤝 Active Dealers / Customers | **5,000 / 95,085** |
| 💵 Revenue per Dealer | **₹14.03 Lakh** |

- **Stable but flat:** revenue was ₹174.4 Cr (2022), ₹175.3 Cr (2023), ₹175.8 Cr (2024) and ₹176.2 Cr (2025), only **about 0.2–0.5% growth a year**. Margin held at **32.5%** every year.
- **Best categories:** **Putty** (₹115.5 Cr) and **Interior Emulsion** (₹113.8 Cr) lead on revenue. **Waterproofing** is the smallest (₹80.1 Cr).
- **Premium range** brings in the most revenue (**38.9%**), ahead of Standard (31.6%) and Economy (29.5%).
- **Top region:** **West** contributes **24.5%** of revenue (₹172.0 Cr), mainly because it covers the most locations (37 vs 27–29 elsewhere).
- **Top states:** Mizoram (₹55.5 Cr), Himachal Pradesh (₹51.5 Cr) and Rajasthan (₹42.6 Cr).
- **Dealers:** all five dealer types contribute roughly **19–20%** of revenue each, with Distributors slightly ahead.
- **Targets:** actual revenue is only **9.3%** of the target total in the model, which points to a scale problem in the target data (see [Data Notes](#️-data-notes--limitations)).

👉 Full analysis in [docs/INSIGHTS.md](docs/INSIGHTS.md)

## 📂 Dataset

- **Location:** [`data/`](data/) (11 CSV files, exported from the data model in the `.pbix`)
- **Size:** 300,000 sales invoices, 100,000 dealer visits, 100,000 inventory snapshots, 5,000 dealers, 100,000 customers, 500 products
- **Period:** 1 Jan 2022 – 31 Dec 2025 (fiscal year runs **April to March**)
- **Nature:** synthetic practice dataset (product names are generated, e.g. "Asian Paint Product 4")

See the full [Data Dictionary](docs/DATA_DICTIONARY.md).

## 🧩 Data Model

A **star schema** with 4 fact tables and 5 dimensions, plus a one-to-one product cost table. All other relationships are many-to-one, single direction.

```mermaid
erDiagram
    DimDate ||--o{ FactSales : DateKey
    DimProduct ||--o{ FactSales : ProductID
    DimDealer ||--o{ FactSales : DealerID
    DimCustomer ||--o{ FactSales : CustomerID
    DimRegion ||--o{ FactSales : RegionID
    DimDate ||--o{ FactTargets : DateKey
    DimProduct ||--o{ FactTargets : ProductID
    DimRegion ||--o{ FactTargets : RegionID
    DimDate ||--o{ FactInventory : DateKey
    DimProduct ||--o{ FactInventory : ProductID
    DimRegion ||--o{ FactInventory : RegionID
    DimDate ||--o{ FactDealerVisits : DateKey
    DimDealer ||--o{ FactDealerVisits : DealerID
    DimProduct ||--|| ProductCostMaster : ProductID
```

`MarketingCampaigns` is loaded as a stand-alone table, and `_Measure` is an empty table that holds all DAX measures.

## ✨ Dashboard Features

| Page | What it shows |
|---|---|
| **1. Overview** | KPI cards (Revenue, Profit, Margin, Orders, Target Achievement), monthly revenue line, revenue vs target combo chart, category treemap, state map, category table with margin and achievement %, slicers for Category, Sub-Category, Zone and State |
| **2. Regional Performance** | Revenue by region and state, revenue vs target by region, **heat map** of margin by region and state, state map, slicers for Zone, Region, State and City |
| **3. Product Analytics** | Revenue vs profit scatter by product, top products by revenue and profit, category donut, stock vs **inventory turnover**, product table with margin, slicers for Category, Sub-Category and Product |
| **4. Dealer Performance** | Dealer KPIs (total dealers, revenue per dealer), revenue by dealer type, top dealers and cities, orders booked vs total visits by month, dealer map |
| **5. Trends & Executive Summary** | Revenue and profit vs **previous year**, **YoY %** lines, **YTD** vs prior-year YTD, executive KPI cards |

**Design:** custom *Warm Coral Peach Gradient* theme on the Fluent 2 base theme, background images and navigation icons, 1920 × 1080 canvas (fit-to-page). Includes two custom visuals: **Heat Map** and **Inforiver Filter**.

## 🛠️ Tools & Skills

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Data modelling, visuals, interactivity |
| **DAX** | 29 measures: KPIs, targets, time intelligence (YoY, YTD, PY) |
| **Power Query** | Loading and typing the 11 source CSV files |
| **CSV** | Source data |

**Skills demonstrated:** star-schema data modelling · time intelligence · KPI design · target vs actual analysis · dashboard storytelling · business analysis

## 🗂️ Repository Structure

```
asian-paints-sales-power-bi-dashboard/
├── dashboard/
│   └── Asian_Paints_Sales_Dashboard.pbix
├── data/
│   ├── DimCustomer.csv
│   ├── DimDate.csv
│   ├── DimDealer.csv
│   ├── DimProduct.csv
│   ├── DimRegion.csv
│   ├── FactDealerVisits.csv
│   ├── FactInventory.csv
│   ├── FactSales.csv
│   ├── FactTargets.csv
│   ├── MarketingCampaigns.csv
│   └── ProductCostMaster.csv
├── docs/
│   ├── DATA_DICTIONARY.md
│   ├── DAX_MEASURES.md
│   └── INSIGHTS.md
├── images/
│   └── 01_overview.png
│   └── 02_regional_performance.png
│   └── 03_product_analytics.png
│   └── 04_dealer_performance.png
│   └── 05_trends_executive_summary.png
├── LICENSE
├── .gitignore
└── README.md
```

## 🚀 How to Run

1. **Download** or clone this repository
   ```bash
   git clone https://github.com/Yaksh-Codes/asian-paints-sales-power-bi-dashboard.git
   ```
2. Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free, Windows)
3. Open `dashboard/Asian_Paints_Sales_Dashboard.pbix`. The data is already imported, so the report works straight away.
4. *(Optional, only to refresh the data)* The queries were built on a local folder. Go to **Home → Transform data → Data source settings → Change Source** for each table and point it to the matching file in `data/`, then click **Refresh**.

## ✅ Recommendations

1. **Look for new growth.** Revenue is flat at about ₹175 Cr a year. Growth will need new dealers, new cities or new products rather than more of the same.
2. **Grow Waterproofing and Exterior Emulsion,** the two smallest categories (11.4% and 12.7% of revenue), which have the fewest products in the range (57 and 64).
3. **Use the West region as the template.** It leads because of wider coverage, so extending coverage in North and South could lift totals.
4. **Review discounting.** About ₹56.75 Cr (7.5% of gross sales) is given away. Test whether deeper discounts actually lift volume.
5. **Rebuild the targets.** Targets should be set at a scale that can be met, so that Target Achievement % becomes a usable steering metric.
6. **Tighten campaign spend.** 414 of 1,000 marketing campaigns spent more than their budget.

## ⚠️ Data Notes & Limitations

Being honest about the data makes the analysis more credible:

- **Synthetic data.** Category, segment and dealer-type margins are almost identical (about 32.5%), so the dataset cannot explain *why* one group beats another.
- **Target scale.** `FactTargets` totals ₹7,550 Cr vs ₹702 Cr of actual revenue, so Target Achievement % shows about 9.3%. The targets look overstated, so use the percentage as a relative comparison only.
- **Partial fiscal years.** Data starts in Jan 2022 and ends in Dec 2025, so FY 2021-22 (Jan–Mar) and FY 2025-26 (Apr–Dec) are incomplete. FY-level YoY comparisons look like steep changes (+301%, -24%) but are not real. Calendar-year views are reliable.
- **Geography is not a strict hierarchy.** In `DimRegion`, one state maps to several regions, and `DimDealer` city/state pairs do not always match real geography. Treat region, state and city as separate labels.
- **Dealer bucket.** All 5,000 dealers fall into the top ("6+" Lakh) bucket, so the bucket measure does not separate dealers yet.

## 👤 Author

**Yaksh Patel**
🔗 [LinkedIn](https://www.linkedin.com/in/Yaksh19) 
💻 [GitHub](https://github.com/Yaksh-Codes) 
📧 patelyaksh190@gmail.com

---

<div align="center">

### ⭐ Found this helpful? Give it a star and share it! ⭐

</div>
