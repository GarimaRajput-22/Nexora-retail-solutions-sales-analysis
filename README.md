# Nexora Retail Solutions: Sales Analysis Dashboard (2020–2026)

An interactive Excel dashboard that analyses seven years of retail sales for **Nexora Retail Solutions**. The workbook is built on a **star schema** data model (Power Pivot / Data Model) and uses DAX measures, PivotTables, slicers, and a timeline to track sales, profit, returns, regional performance, product mix, payment behaviour, and progress against targets.

![Dashboard Preview](Nexora_Analysis_Dashboard.png)

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Business Objectives](#business-objectives)
3. [Data Model (Star Schema)](#data-model-star-schema)
4. [Key Metrics](#key-metrics)
5. [Dashboard Components](#dashboard-components)
6. [Key Insights](#key-insights)
7. [Recommendations](#recommendations)
8. [Tools & Techniques](#tools--techniques)
9. [How to Use the Dashboard](#how-to-use-the-dashboard)
10. [Repository Structure](#repository-structure)
11. [Known Data Notes](#known-data-notes)
12. [Author](#author)

---

## Project Overview

| Item | Detail |
|---|---|
| **Company** | Nexora Retail Solutions |
| **Period covered** | 2020 – 2026 |
| **Volume** | 500K orders · 10,000 customers · 2.75M units sold |
| **Tool** | Microsoft Excel (Power Query, Power Pivot, PivotTables, Slicers) |
| **Data model** | Star schema (one fact table, multiple dimension tables) |
| **Currency** | Indian Rupee (₹) |

The dashboard gives management a single-page view of commercial performance and lets them filter by **Category**, **Sub-Category**, **Region**, and **Date**.

---

## Business Objectives

- Measure overall sales, profit, and profit margin across the period.
- Identify growth trends and year-over-year (YoY) profit movement.
- Compare performance across regions, products, categories, and payment methods.
- Monitor return rate and understand its impact on profitability.
- Evaluate actual sales against annual targets.

---

## Data Model (Star Schema)

The workbook follows a star schema: a central **fact table** holding transactional measures, connected to descriptive **dimension tables** through one-to-many relationships.

```
                    ┌──────────────┐
                    │  Dim_Date    │
                    └──────┬───────┘
                           │
┌──────────────┐    ┌──────┴───────┐    ┌───────────────┐
│ Dim_Customer ├────┤  Fact_Sales  ├────┤  Dim_Product  │
└──────────────┘    └──────┬───────┘    └───────────────┘
                           │
              ┌────────────┴────────────┐
       ┌──────┴───────┐         ┌───────┴────────┐
       │  Dim_Region  │         │ Dim_Payment    │
       └──────────────┘         └────────────────┘
```

> Table and column names below are indicative. Adjust them to match your workbook.

| Table | Type | Description (typical columns) |
|---|---|---|
| `Fact_Sales` | Fact | Order ID, Date Key, Customer Key, Product Key, Region Key, Payment Key, Quantity, Sales, Profit, Return Flag |
| `Dim_Date` | Dimension | Date, Year, Quarter, Month, Month Name |
| `Dim_Product` | Dimension | Product Key, Product Name, Sub-Category, Category |
| `Dim_Region` | Dimension | Region Key, Region (Central, East, North, South, West) |
| `Dim_Customer` | Dimension | Customer Key, Customer attributes |
| `Dim_Payment` | Dimension | Payment Key, Payment Method (UPI, Net Banking, Cash, Card) |
| `Targets` | Supporting | Year, Sales Target |

**Why a star schema?** It keeps the model simple and fast, avoids redundant data, makes DAX measures easier to write, and lets slicers filter every visual consistently.

---

## Key Metrics

| KPI | Value |
|---|---|
| Total Sales | ₹74.48 B |
| Total Profit | ₹14.44 B |
| Profit Margin | 19.38% |
| Average Order Value | ₹33,955.30 |
| Total Orders | 500K |
| Total Customers | 10,000 |
| Total Quantity | 2.75M |
| Total Returns | 166K |
| Return Rate | 33.28% |

Typical DAX measures behind these KPIs:

```DAX
Total Sales    = SUM ( Fact_Sales[Sales] )
Total Profit   = SUM ( Fact_Sales[Profit] )
Profit Margin  = DIVIDE ( [Total Profit], [Total Sales] )
Total Orders   = DISTINCTCOUNT ( Fact_Sales[Order ID] )
Total Returns  = CALCULATE ( [Total Orders], Fact_Sales[Return Flag] = 1 )
Return Rate    = DIVIDE ( [Total Returns], [Total Orders] )
Avg Order Value = DIVIDE ( [Total Sales], [Total Orders] )
```

---

## Dashboard Components

| Visual | Purpose |
|---|---|
| **KPI cards** | Headline metrics at a glance |
| **YoY Growth in Profit** (line chart) | Profit trend from 2020 to 2026 |
| **Sales by Region** (column chart) | Compare Central, East, North, South, West |
| **Sales by Payment Method** (bar chart) | UPI, Net Banking, Cash, Card |
| **Top Products** (column chart) | Chair, Desk, Laptop, Notebook, Pen |
| **Sales vs Target** (bar chart) | Actual sales against annual target |
| **Category Performance** (donut chart) | Share of Electronics, Furniture, Office Supplies |
| **Slicers** | Category, Sub-Category, Region |
| **Timeline** | Filter by year / period |

---

## Key Insights

1. **Healthy profitability:** Profit margin is 19.38%, with ₹14.44 B profit on ₹74.48 B sales.
2. **Large volume base:** 500K orders from 10,000 customers and 2.75M units sold.
3. **Even regional spread:** South and West (~₹14.93 B / ₹14.92 B) and Central (~₹14.92 B) lead; East is ~₹14.88 B and North is lowest at ~₹14.83 B. The gap between best and worst is under 1%.
4. **Top products:** Desk (~₹12.9 B) and Notebook/Pen (~₹12.6 B) lead; **Laptop is the weakest at ~₹6.75 B**, which suggests room to grow.
5. **Balanced category mix:** Office Supplies 34%, Electronics 33%, Furniture 33%, so there is no over-reliance on one category.
6. **Payment methods are nearly equal:** UPI (~₹18.63 B), Net Banking (~₹18.65 B), Cash (~₹18.6 B), Card (~₹18.59 B). Digital payments are strong, but cash remains significant.
7. **Flat profit growth:** Annual profit stays around ₹2.04–2.08 B with minor ups and downs and no clear upward trend.
8. **Targets consistently missed:** Actual sales of ~₹10.5–10.7 B per year against a ~₹13.99 B target, a shortfall of roughly 24%.
9. **High return rate:** 166K returns (33.28%) is a major concern for profitability.

---

## Recommendations

- **Reduce returns:** Investigate return reasons by product, region, and payment method; improve quality checks, product descriptions, and delivery.
- **Grow Laptops:** Review pricing, promotions, and bundling for the weakest top product.
- **Reset or support targets:** Either re-baseline targets to realistic levels or add growth initiatives to close the ~24% gap.
- **Unlock profit growth:** Focus on higher-margin products and cost control, since profit has been flat for seven years.
- **Differentiate regions:** Sales are even everywhere, so test region-specific campaigns, starting with North, the lowest performer.
- **Optimise payments:** Encourage digital payments (UPI, Net Banking, Card) to lower cash-handling costs.

---

## Tools & Techniques

- **Microsoft Excel** (365 / 2019+)
- **Power Query** for data cleaning and transformation
- **Power Pivot / Data Model** for the star schema and relationships
- **DAX** for calculated measures
- **PivotTables & PivotCharts** for analysis and visuals
- **Slicers & Timeline** for interactivity
- **Dashboard design:** KPI cards, consistent colour theme, single-page layout

---

## How to Use the Dashboard

1. Open `Nexora_Analysis_Dashboard.xlsx` in Excel 2016 or later (Excel 365 recommended).
2. Enable **Data Model / Power Pivot** if prompted. Click **Refresh All** if the source data changes.
3. Use the **Category**, **Sub-Category**, and **Region** slicers to filter the dashboard.
4. Use the **Date timeline** to select a year or range.
5. Click **Clear Filter** on any slicer to reset the view.

---

## Repository Structure

```
├── Nexora_Analysis_Dashboard.xlsx     # Main workbook (model + dashboard)
├── Nexora_Analysis_Dashboard.png      # Dashboard screenshot
├── data/                              # Source / raw data files (optional)
└── README.md
```

---

## Known Data Notes

Worth reviewing before sharing the dashboard more widely:

- **Average Order Value:** ₹74.48 B ÷ 500K orders ≈ ₹148,960, which does not match the ₹33,955.30 shown. Check how this measure is defined (for example, per line item or per customer).
- **Profit figure in insights:** ₹14.44 B is about ₹1,444 crore, not "₹14.4 lakh crore" as the original insight text states.
- **Sales vs Target chart:** Target labels show ₹1,399.4 M, while the insights cite ~₹13.99 B. Confirm the unit.
- **Return rate of 33.28%** is unusually high and should be validated against the source data.
- **Chart title typo:** "Category pefomance" should read "Category Performance".

---

## Author

**Your Name**
[LinkedIn](https://linkedin.com/in/garima-rajput-047b61346) · [GitHub](https://github.com/GarimaRajput-22) · garimarajputapril@gmailcom

*If you found this project useful, consider giving it a ⭐.*
