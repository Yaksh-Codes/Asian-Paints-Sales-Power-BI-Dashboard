# 📊 Insights & Analysis

All figures come from the data model inside `dashboard/Asian_Paints_Sales_Dashboard.pbix` (1 Jan 2022 – 31 Dec 2025). Revenue means **Net Sales** (gross sales minus discount). 1 Cr = 10 million ₹.

## 1. Headline numbers

| KPI | Value |
|---|---|
| Gross Sales | ₹758.41 Cr |
| Discounts | ₹56.75 Cr (7.5% of gross) |
| **Revenue (Net Sales)** | **₹701.66 Cr** |
| Cost | ₹473.63 Cr |
| **Profit** | **₹228.03 Cr** |
| **Margin** | **32.5%** |
| Orders (invoices) | 300,000 |
| Units sold | 7,512,245 |
| Active dealers | 5,000 |
| Customers who bought | 95,085 |
| Products sold | 500 |
| Revenue per dealer | ₹14.03 Lakh |

## 2. Trend: stable, but flat

| Year | Revenue (₹ Cr) | Profit (₹ Cr) | Margin | Orders | Revenue YoY |
|---|---:|---:|---:|---:|---:|
| 2022 | 174.42 | 56.64 | 32.5% | 74,381 | – |
| 2023 | 175.27 | 57.00 | 32.5% | 75,120 | +0.5% |
| 2024 | 175.80 | 57.17 | 32.5% | 75,176 | +0.3% |
| 2025 | 176.17 | 57.23 | 32.5% | 75,323 | +0.2% |

- Revenue, profit and margin barely move year to year, so the business is **steady but not growing**.
- Seasonality is mild: **August** is the strongest month and **February** the weakest (it has fewer days). Quarterly revenue stays within about ₹43–44 Cr every quarter.
- ⚠️ Do not read FY-level YoY on the *Trends* page without care: FY 2021-22 holds only Jan–Mar 2022 and FY 2025-26 only Apr–Dec 2025, so fiscal-year comparisons show artificial jumps.

## 3. Product performance

| Category | Revenue (₹ Cr) | Share | Profit (₹ Cr) | Margin | Products |
|---|---:|---:|---:|---:|---:|
| Putty | 115.45 | 16.5% | 37.51 | 32.5% | 82 |
| Interior Emulsion | 113.83 | 16.2% | 37.03 | 32.5% | 81 |
| Wood Finish | 102.16 | 14.6% | 33.18 | 32.5% | 73 |
| Industrial Coating | 102.04 | 14.5% | 33.18 | 32.5% | 72 |
| Primer | 98.96 | 14.1% | 32.11 | 32.5% | 71 |
| Exterior Emulsion | 89.11 | 12.7% | 28.99 | 32.5% | 64 |
| Waterproofing | 80.12 | 11.4% | 26.02 | 32.5% | 57 |

- **Putty and Interior Emulsion** are the two biggest categories (about 33% of revenue together).
- **Waterproofing and Exterior Emulsion** are the smallest, and also have the fewest products. Revenue per product is similar across categories, so category size follows range size.
- **Range:** Premium ₹272.98 Cr (38.9%), Standard ₹221.55 Cr (31.6%), Economy ₹207.13 Cr (29.5%).
- Individual products sit between ₹1.2 Cr and ₹1.7 Cr revenue, and margins between 31.5% and 33.4%. No product is loss-making.

## 4. Regional performance

| Region | Revenue (₹ Cr) | Share | Profit (₹ Cr) | Location IDs | Revenue per location |
|---|---:|---:|---:|---:|---:|
| West | 171.98 | 24.5% | 55.88 | 37 | 4.65 |
| Central | 135.86 | 19.4% | 44.18 | 29 | 4.68 |
| East | 135.81 | 19.4% | 44.16 | 29 | 4.68 |
| North | 131.92 | 18.8% | 42.89 | 28 | 4.71 |
| South | 126.09 | 18.0% | 40.92 | 27 | 4.67 |

- **West leads because it has the most locations, not because each location sells more.** Revenue per location is almost the same everywhere (₹4.65–4.71 Cr).
- By **zone**: C ₹252.74 Cr (36.0%), A ₹228.75 Cr (32.6%), B ₹220.18 Cr (31.4%).
- **Top states:** Mizoram ₹55.47 Cr, Himachal Pradesh ₹51.47 Cr, Rajasthan ₹42.58 Cr, West Bengal ₹41.98 Cr, Uttar Pradesh ₹41.94 Cr.
- **Bottom states:** Nagaland ₹4.75 Cr, Manipur ₹9.02 Cr, Uttarakhand ₹9.28 Cr. State totals follow the number of location IDs mapped to each state (Mizoram 12, Nagaland 1).

## 5. Dealers and customers

| Dealer type | Dealers | Revenue (₹ Cr) | Share |
|---|---:|---:|---:|
| Distributor | 1,020 | 143.73 | 20.5% |
| Retail | 1,019 | 142.57 | 20.3% |
| Silver | 1,002 | 140.18 | 20.0% |
| Premium | 992 | 139.57 | 19.9% |
| Gold | 967 | 135.61 | 19.3% |

- Every dealer sold between ₹7.9 and ₹22.6 Lakh, with an average of ₹14.03 Lakh. Revenue is spread evenly across dealer types.
- **Visits:** 100,000 visits split almost evenly across Sales Visit (25,059), Training (25,232), Collection (25,025) and Demo (24,684). Orders Booked counts only *Sales Visits*.
- **Customers:** the five customer types (Corporate, Builder, Contractor, Individual, Architect) each bring about 20% of revenue.

## 6. Targets

- Targets total **₹7,549.67 Cr** (revenue) and **₹1,520.17 Cr** (profit) against actuals of ₹701.66 Cr and ₹228.03 Cr.
- That gives **Target Achievement of 9.3%** and **Profit Achievement of 15.0%**, and every region and category sits in a narrow band of 9.0–9.6%.
- The targets are about 10× the size of actual sales, so this is most likely a **scale issue in the target data**, not a real shortfall. The report is still useful for comparing regions and categories *against each other*.

## 7. Marketing

- 1,000 campaigns with a combined budget of ₹253.09 Cr and spend of ₹203.97 Cr (80.6% of budget).
- **414 campaigns (41.4%) overspent** their budget. Marketing is not yet linked to sales in the model, so return on spend cannot be measured.

## 8. What the analysis can and cannot tell us

- ✅ It gives a clear, reliable picture of **how much** is sold, **where**, **through whom** and **at what margin**.
- ⚠️ Margin is almost identical (about 32.5%) for every category, region, dealer type and customer type, and the data is synthetic. The dashboard therefore shows *scale* differences much better than *profitability* differences.
- ⚠️ Geography labels are not a strict hierarchy (a state can appear under up to 5 regions), so state-versus-region comparisons should be read with care.

## 9. Recommendations

1. **Find new growth levers:** flat revenue at ~₹175 Cr a year suggests the existing network is saturated.
2. **Extend the range in Waterproofing and Exterior Emulsion,** the smallest categories with the fewest products.
3. **Copy the West region's coverage** in North and South, since revenue per location is already equal.
4. **Test the effect of discounts** (₹56.75 Cr given) on volume before changing policy.
5. **Reset the targets** to a realistic scale so achievement tracking works.
6. **Link marketing spend to sales** and enforce campaign budgets.
