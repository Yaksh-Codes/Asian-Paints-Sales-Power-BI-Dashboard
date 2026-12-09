# 🧮 DAX Measures

All 29 measures live in the `_Measure` table. *Cr* = Crore (10,000,000) and *Lakh* = 100,000.

## Core KPIs

| Measure | DAX |
|---|---|
| Revenue | `SUM(FactSales[NetSales])` |
| Revenue Cr | `DIVIDE([Revenue], 10000000)` |
| Profit | `SUM(FactSales[ProfitAmount])` |
| Profit Cr | `DIVIDE([Profit], 10000000)` |
| Margin % | `DIVIDE([Profit], [Revenue])` |
| Orders | `DISTINCTCOUNT(FactSales[InvoiceID])` |
| Total Products | `DISTINCTCOUNT(FactSales[ProductID])` |

## Targets

| Measure | DAX |
|---|---|
| Revenue Target Cr | `DIVIDE(SUM(FactTargets[RevenueTarget]), 10000000)` |
| Profit Target Cr | `DIVIDE(SUM(FactTargets[ProfitTarget]), 10000000)` |
| Target Achievement % | `DIVIDE([Revenue Cr], [Revenue Target Cr])` |
| Profit Achievement % | `DIVIDE([Profit Cr], [Profit Target Cr])` |

## Time Intelligence

| Measure | DAX |
|---|---|
| Revenue PY Cr | `CALCULATE([Revenue Cr], SAMEPERIODLASTYEAR(DimDate[Date]))` |
| Profit PY Cr | `CALCULATE([Profit Cr], SAMEPERIODLASTYEAR(DimDate[Date]))` |
| Orders PY | `CALCULATE([Orders], SAMEPERIODLASTYEAR(DimDate[Date]))` |
| Margin PY % | `CALCULATE([Margin %], SAMEPERIODLASTYEAR(DimDate[Date]))` |
| Revenue YoY % | `DIVIDE([Revenue Cr] - [Revenue PY Cr], [Revenue PY Cr])` |
| Profit YoY % | `DIVIDE([Profit Cr] - [Profit PY Cr], [Profit PY Cr])` |
| Orders YoY % | `DIVIDE([Orders] - [Orders PY], [Orders PY])` |
| Margin Change pp | `[Margin %] - [Margin PY %]` |
| Revenue YTD Cr | `TOTALYTD([Revenue Cr], DimDate[Date], "3/31")` (fiscal year ends 31 March) |
| Revenue YTD PY Cr | `CALCULATE([Revenue YTD Cr], SAMEPERIODLASTYEAR(DimDate[Date]))` |

## Dealers & Visits

| Measure | DAX |
|---|---|
| Total Dealers | `COUNTROWS(DimDealer)` |
| Active Dealers | `DISTINCTCOUNT(FactSales[DealerID])` |
| Revenue per Dealer Lakh | `DIVIDE([Revenue], [Active Dealers]) / 100000` |
| Dealer Revenue Lakh | `CALCULATE(SUM(FactSales[NetSales])) / 100000` |
| Total Visits | `COUNTROWS(FactDealerVisits)` |
| Orders Booked | `CALCULATE(COUNTROWS(FactDealerVisits), FactDealerVisits[VisitType] = "Sales Visit")` |
| Bucket | `SWITCH(TRUE(), [Dealer Revenue Lakh] < 2, "0-2", < 3, "2-3", < 4, "3-4", < 5, "4-5", < 6, "5-6", "6+")` |

## Inventory

| Measure | DAX |
|---|---|
| Inventory Turnover | `DIVIDE(SUM(FactSales[Quantity]), AVERAGE(FactInventory[ClosingStock]))` |

## Notes

- Time intelligence measures use the `DimDate` table, which is related to every fact table through `DateKey`.
- `Bucket` is written in a compact form above for readability. Each condition compares `[Dealer Revenue Lakh]` in the original measure.
