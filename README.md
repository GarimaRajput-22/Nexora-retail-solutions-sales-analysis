# Sales Analysis Dashboard: Nexora Retail Solutions (2020-2026)
**Excel | Power Query | Power Pivot | DAX**

https://docs.google.com/spreadsheets/d/10BLIhaMWLbU0EEzFjOS9KSkCqQa5henc/edit?usp=sharing&ouid=103163278716960411986&rtpof=true&sd=true 

An interactive Excel dashboard that analyzes six years of retail sales, profit, returns, and target performance for Nexora Retail Solutions. Built with Power Query, Power Pivot (star schema), and DAX.

Dashboard Preview

Table of Contents
Project Overview
Business Questions
Tools and Skills
Data Model
Key DAX Measures
Dashboard Features
Key Insights
Recommendations
Repository Structure
How to Use
Author
Project Overview

Nexora Retail Solutions sells Furniture, Electronics, and Office Supplies across five regions. This project turns raw transactional data into a single-page dashboard so decision-makers can track performance, spot problems, and filter results by category, sub-category, region, and time.

Dataset scope: 500,000 orders | 10,000 customers | 2.75M units sold | 2020-2026

Business Questions
How are sales and profit performing overall, and is profit growing year over year?
Which regions, categories, and products drive the most revenue?
Which payment methods do customers prefer?
How large is the return problem?
Is the business meeting its sales targets?
Tools and Skills
Tool	Used for
Power Query	Data cleaning, transformation, and loading
Power Pivot	Data modeling (star schema) and relationships
DAX	KPI and time-intelligence measures
Excel	PivotTables, charts, slicers, timeline, dashboard layout
Data Model

The data is modeled as a star schema: one central sales fact table linked to dimension tables.

            Product
               |
Region ---- Sales (Fact) ---- Date
               |
            category

Key DAX Measures
DAX
Total Sales    = SUM ( Sales[Sales_Amount] )
Total Profit   = SUM ( Sales[Profit] )
Profit Margin  = DIVIDE ( [Total Profit], [Total Sales] )
Avg Order Value = DIVIDE ( [Total Sales], [Total Orders] )
Total Orders   = DISTINCTCOUNT ( Sales[Order_ID] )
Return Rate    = DIVIDE ( [Total Returns], [Total Orders] )

Dashboard features

9 KPI cards: Total Sales, Total Profit, Average Order Value, Profit Margin, Return Rate, Total Returns, Total Orders, Total Customers, and Total Quantity
Charts for year-over-year profit growth, sales by region, sales by payment method, top products, category performance, and sales vs target
Slicers for Sub-Category, Region, and Category, plus a date timeline, so every chart updates together
A "Key highlights" panel summarizing the findings and recommended actions

Key insights

₹74.5B in sales and ₹14.4B in profit (19.38% margin) from 500K orders, 10K customers, and 2.75M units sold
Profit is flat at about ₹2.0-2.1B per year since 2020, so growth has plateaued
Regions and payment methods are evenly balanced: each region contributes about ₹14.8-14.9B, and each payment method about ₹18.6B
Desk (12.9B), Pen (12.7B), and Notebook (12.6B) lead; Laptop is the weakest at 6.8B, about half the leaders
The 33% return rate (166K returns) is a major drag on margin

Recommendations

Investigate the root causes of returns
Review Laptop pricing, positioning, and demand
Look for new growth drivers beyond the current flat trend

Tools: Excel · Power Query · Power Pivot · DAX · PivotTables · Slicers
