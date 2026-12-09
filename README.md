# Sales & Customer Performance Dashboard

An interactive **Power BI dashboard** designed to analyse sales performance, profitability, product revenue, and regional distribution.The report brings key business metrics into one place and provides slicers for focused analysis by customer segment, product category, and year.

## Dashboard Preview

![Sales and Customer Performance Dashboard](https://raw.githubusercontent.com/Kamal516857/Sales-Customer-Performance-Dashboard/main/Screenshots/Preview_Dashboard.jpg)

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Sales | ₹28.965K |
| Total Profit | ₹8.12K |
| Profit Margin | 28.03% |
| Order Count | 40 |
| YTD Sales | ₹28.965K |

*Values represent the dashboard snapshot and may change with filters or data updates.*

## Dashboard Features

- **Monthly Revenue Trends:** Line chart showing monthly sales performance.
- **Top 5 Products by Revenue:** Bar chart identifying the highest-revenue products.
- **Regional Distribution:** Donut chart displaying revenue contribution across regions.
- **Interactive Filters:** Slicers for Customer Segment, Product Category, and Year.
- **KPI Cards:** Quick overview of sales, profit, profit margin, order count, and YTD sales.

## Data Model

The dashboard uses three primary tables:

- **Sales_Data:** Transaction details, quantity, unit price, discount, and date.
- **Products:** Product name, category, and cost price.
- **Customers:** Customer name, region, and segment.

A dedicated Date Dimension (`DimDate`) supports time-based analysis.

The data model follows a **Star Schema** with one-to-many relationships.

## Data Transformation & Analysis

- Data cleaning and transformation using Power Query.
- Handling missing regional values by replacing them with `Unknown`.
- Revenue calculation using Quantity, Unit Price, and Discount.
- DAX measures for Total Sales, Total Cost, Total Profit, Profit Margin, and YTD Sales.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV / Excel

## Business Insights

The dashboard helps identify:
- Overall sales and profitability performance.
- Monthly revenue fluctuations.
- Top-performing products.
- Regional revenue contribution.
- Customer segment and product category performance.

## How to View

1. Clone or download this repository.
2. Open the `.pbix` file using Microsoft Power BI Desktop.
3. Refresh the data if required.
4. Explore the dashboard using the interactive slicers.

---

**Project:** Sales & Customer Performance Dashboard  
**Technology:** Microsoft Power BI  
**Domain:** Data Analytics | Business Intelligence | Data Visualization
