# 📚 Data Dictionary

The Power BI model contains **11 data tables** (stored as CSV files in [`data/`](../data/)) and one measure table. Currency is Indian Rupees (₹). Fiscal year runs April to March.

## Overview

| Table | Type | Rows | Description |
|---|---|---:|---|
| `FactSales` | Fact | 300,000 | One row per sales invoice |
| `FactDealerVisits` | Fact | 100,000 | Sales-rep visits to dealers |
| `FactInventory` | Fact | 100,000 | Stock snapshots by product and region |
| `FactTargets` | Fact | 30,000 | Revenue and profit targets by date, region and product |
| `DimDate` | Dimension | 1,461 | Calendar with fiscal year attributes (1 Jan 2022 – 31 Dec 2025) |
| `DimProduct` | Dimension | 500 | Product, category and range |
| `DimRegion` | Dimension | 150 | Region, zone, state and city |
| `DimDealer` | Dimension | 5,000 | Dealer name, type and location |
| `DimCustomer` | Dimension | 100,000 | Customer name and type |
| `ProductCostMaster` | Lookup | 500 | Unit cost components per product (1:1 with `DimProduct`) |
| `MarketingCampaigns` | Stand-alone | 1,000 | Campaign budget and spend |
| `_Measure` | Measures | – | Empty table that holds all DAX measures |

## FactSales

| Column | Type | Description |
|---|---|---|
| `InvoiceID` | Text | Unique invoice number (primary key) |
| `DateKey` | Integer | Date as `yyyymmdd`, links to `DimDate` |
| `ProductID` | Text | Links to `DimProduct` |
| `DealerID` | Text | Links to `DimDealer` |
| `CustomerID` | Text | Links to `DimCustomer` |
| `RegionID` | Integer | Links to `DimRegion` |
| `Quantity` | Integer | Units sold (1–49) |
| `SalesAmount` | Integer | Gross sales value before discount |
| `DiscountAmount` | Decimal | Discount given (0–15% of gross) |
| `NetSales` | Decimal | `SalesAmount − DiscountAmount`. This is the **Revenue** used in the report |
| `CostAmount` | Decimal | Cost of goods sold |
| `ProfitAmount` | Decimal | `NetSales − CostAmount` |

## FactDealerVisits

| Column | Type | Description |
|---|---|---|
| `VisitID` | Text | Unique visit ID |
| `DateKey` | Integer | Links to `DimDate` |
| `DealerID` | Text | Links to `DimDealer` |
| `SalesRepID` | Integer | Sales representative ID |
| `VisitType` | Text | `Sales Visit`, `Demo`, `Training` or `Collection` |
| `RevenueGenerated` | Integer | Revenue attributed to the visit (₹) |

## FactInventory

| Column | Type | Description |
|---|---|---|
| `InventoryID` | Text | Unique snapshot ID |
| `DateKey` | Integer | Links to `DimDate` |
| `ProductID` | Text | Links to `DimProduct` |
| `RegionID` | Integer | Links to `DimRegion` |
| `OpeningStock` | Integer | Units in stock at start |
| `ClosingStock` | Integer | Units in stock at end |

## FactTargets

| Column | Type | Description |
|---|---|---|
| `DateKey` | Integer | Links to `DimDate` |
| `RegionID` | Integer | Links to `DimRegion` |
| `ProductID` | Text | Links to `DimProduct` |
| `RevenueTarget` | Integer | Revenue target (₹) |
| `ProfitTarget` | Integer | Profit target (₹) |

## DimDate

| Column | Type | Description |
|---|---|---|
| `DateKey` | Integer | `yyyymmdd` key (primary key) |
| `Date` | Date | Calendar date |
| `Year` / `Quarter` / `Month` | Integer | Calendar year, quarter and month number |
| `MonthName` / `Month Short` / `Month Label` | Text | e.g. July, Jul, Jul 22 |
| `FY Start` | Integer | Calendar year in which the fiscal year starts |
| `FY` | Text | Fiscal year label, e.g. `FY 2022-23` |
| `FY Month No` | Integer | Month number within the fiscal year (April = 1) |
| `YearMonth` | Integer | `yyyymm`, used for sorting |

## DimProduct

| Column | Type | Description |
|---|---|---|
| `ProductID` | Text | Primary key |
| `ProductName` | Text | Product name |
| `Category` | Text | Interior Emulsion, Exterior Emulsion, Putty, Primer, Waterproofing, Wood Finish, Industrial Coating |
| `SubCategory` | Text | Product range: Premium, Standard or Economy |

## DimRegion

| Column | Type | Description |
|---|---|---|
| `RegionID` | Integer | Primary key |
| `Region` | Text | North, South, East, West or Central |
| `Zone` | Text | A, B or C |
| `State` | Text | State (28 states) |
| `City` | Text | City |

## DimDealer

| Column | Type | Description |
|---|---|---|
| `DealerID` | Text | Primary key |
| `DealerName` | Text | Dealer name |
| `DealerType` | Text | Distributor, Retail, Gold, Silver or Premium |
| `City` / `State` | Text | Dealer location |

## DimCustomer

| Column | Type | Description |
|---|---|---|
| `CustomerID` | Text | Primary key |
| `CustomerName` | Text | Customer name |
| `CustomerType` | Text | Individual, Builder, Contractor, Corporate or Architect |

## ProductCostMaster

| Column | Type | Description |
|---|---|---|
| `ProductID` | Text | Links 1:1 to `DimProduct` |
| `ManufacturingCost` | Integer | Manufacturing cost per unit (₹) |
| `PackagingCost` | Integer | Packaging cost per unit (₹) |
| `TransportationCost` | Integer | Transportation cost per unit (₹) |

## MarketingCampaigns

| Column | Type | Description |
|---|---|---|
| `CampaignID` | Text | Unique campaign ID |
| `CampaignName` | Text | Campaign name |
| `Budget` | Integer | Planned budget (₹) |
| `Spend` | Integer | Actual spend (₹) |

> ℹ️ `ProductCostMaster` and `MarketingCampaigns` are loaded into the model but are not used by the current report pages.
