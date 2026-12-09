# Sales and Customer Performance Dashboard

An interactive **Power BI dashboard** for monitoring sales performance,
profitability, product performance, and regional revenue distribution.
The report brings key business metrics into one place and provides
slicers for focused analysis by customer segment, product category, and
year.

## Dashboard Preview

![Sales and Customer Performance
Dashboard](screenshots/dashboard_preview.png)

> Add your dashboard screenshot to the repository at
> `screenshots/dashboard_preview.png` so the preview above displays
> correctly on GitHub.

## Project Overview

The project addresses a common business reporting challenge: sales,
product, and customer information may be stored in separate CSV or Excel
sources, making it harder for decision-makers to get a consolidated view
of performance.

The dashboard presents key sales and profitability indicators alongside
monthly trends, top-performing products, and regional revenue
distribution. Interactive slicers allow users to explore the report by
**Segment**, **Category**, and **Year**.

## Dashboard at a Glance

The supplied dashboard PDF shows the following KPI values:

  KPI                 Value shown
  ----------------- -------------
  Total Sales            ₹28.965K
  Total Profit             ₹8.12K
  Profit Margin %          28.03%
  Order Count                  40
  YTD Sales              ₹28.965K

*These are the values visible in the provided dashboard snapshot. They
describe that report view and may change when the data or slicer
selections change.*

## Dashboard Features

### 1. Executive KPI cards

The top section provides a quick overview of: - Total Sales - Total
Profit - Profit Margin % - Order Count - YTD Sales

### 2. Monthly Revenue Trends

A line chart displays monthly sales revenue, helping users observe
changes and compare revenue across the months shown in the report.

### 3. Top 5 Products by Revenue

A horizontal bar chart ranks the five products with the highest sales
revenue in the current report view.

### 4. Regional Distribution of Revenue

A donut chart displays the revenue contribution by region. The report
shows: - North - East - South - Unknown - West

### 5. Interactive slicers

The dashboard includes three slicers: - **Segment** --- filter by
customer segment. - **Category** --- filter by product category. -
**Year** --- filter by year.

These controls support interactive exploration of the report.

## Data Sources and Model

The project Business Requirements Document (BRD) identifies three
primary source tables:

  -----------------------------------------------------------------------
  Table                   Key fields              Purpose
  ----------------------- ----------------------- -----------------------
  `Sales_Data`            `TransactionID`,        Transaction-level sales
                          `CustomerID`,           data
                          `ProductID`, `Date`,    
                          `Quantity`,             
                          `UnitPrice`, `Discount` 

  `Products`              `ProductID`,            Product details and
                          `ProductName`,          cost information
                          `Category`, `CostPrice` 

  `Customers`             `CustomerID`,           Customer details and
                          `CustomerName`,         segmentation
                          `Region`, `Segment`     
  -----------------------------------------------------------------------

The BRD also specifies a dedicated `DimDate` table for date-based
analysis and time-intelligence calculations.

## Data Preparation

The supplied BRD specifies the following preparation requirements:

1.  Replace missing values in the customer `Region` field with
    `Unknown`.

2.  Create a `Total Revenue` calculated column in Power Query:

    ``` text
    Total Revenue = Quantity * UnitPrice * (1 - Discount)
    ```

3.  Generate a dedicated Date Dimension (`DimDate`).

4.  Prepare the tables and relationships for reporting.

## Data Modelling

The BRD specifies a Star Schema model, with sales transactions connected
to product, customer, and date dimensions.

Required relationships:

-   `Sales_Data[ProductID]` → `Products[ProductID]`
-   `Sales_Data[CustomerID]` → `Customers[CustomerID]`
-   `Sales_Data[Date]` → `DimDate[Date]`

The specified relationship design is one-to-many with single
cross-filter direction. Confirm the final relationship configuration in
the Power BI model.

## KPI Definitions

The BRD defines the following business metrics:

  KPI               Definition
  ----------------- ---------------------------------------------------------
  Total Sales       Sum of revenue across all orders
  Total Cost        Product costs calculated using the related product cost
  Total Profit      Total Sales minus Total Cost
  Profit Margin %   Profit as a percentage of sales
  YTD Sales         Year-to-date sales using date-based time intelligence
  Order Count       Order count displayed as a dashboard KPI

### Example DAX Measures

These are illustrative measures based on the BRD. Check the actual table
and column names and compare them with the measures in your `.pbix` file
before using them.

``` dax
Total Sales =
SUM(Sales_Data[Total Revenue])
```

``` dax
Total Cost =
SUMX(
    Sales_Data,
    Sales_Data[Quantity] * RELATED(Products[CostPrice])
)
```

``` dax
Total Profit =
[Total Sales] - [Total Cost]
```

``` dax
Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)
```

``` dax
Order Count =
DISTINCTCOUNT(Sales_Data[TransactionID])
```

``` dax
YTD Sales =
TOTALYTD(
    [Total Sales],
    DimDate[Date]
)
```

## Tools and Technologies

-   **Microsoft Power BI Desktop** --- dashboard creation and data
    visualization.
-   **Power Query** --- data cleaning and transformation.
-   **DAX (Data Analysis Expressions)** --- business measures and
    time-intelligence calculations.
-   **CSV / Excel** --- source data formats identified in the BRD.

## Business Value

The dashboard is designed to help business users:

-   Monitor sales, profit, and margin from a consolidated report.
-   Explore performance by customer segment and product category.
-   Compare revenue across regions.
-   Identify the top five products by revenue.
-   Observe monthly revenue trends.
-   Review year-to-date sales performance.

## Repository Structure

Use a structure similar to the one below and adjust filenames to match
the files you actually upload:

``` text
Sales-Customer-Performance-Dashboard/
│
├── README.md
├── dashboard/
│   └── Sales_Customer_Performance_Dashboard.pbix
├── screenshots/
│   └── dashboard_preview.png
└── report/
    └── Executive_Insight_Summary.pdf
```

## How to View the Dashboard

1.  Clone or download this repository.
2.  Open the `.pbix` file in **Power BI Desktop**.
3.  If the source data is not embedded, update the source paths in Power
    Query.
4.  Refresh the data if required.
5.  Use the Segment, Category, and Year slicers to explore the
    dashboard.

## Project Reference

The dashboard preview was provided as
`PowerBI_Assignment4_Singh_Kamal_150826.pdf`. The project scope and
data-model requirements are based on the supplied Sales & Customer
Performance Dashboard BRD.

## Notes

-   KPI values in this README are taken from the supplied dashboard
    screenshot and represent the view shown in that file.
-   The BRD describes intended data preparation and modelling
    requirements; verify the final `.pbix` implementation before
    presenting each requirement as completed.
-   Do not publish confidential or sensitive business data in a public
    repository.

------------------------------------------------------------------------

**Project:** Sales and Customer Performance Dashboard\
**Platform:** Microsoft Power BI\
**Focus:** Sales Analytics \| Customer Performance \| Product Revenue \|
Regional Analysis \| Business Intelligence
