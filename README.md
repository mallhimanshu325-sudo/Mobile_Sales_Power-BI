# Mobile Sales Dashboard \| Power BI

An interactive **Mobile Sales Dashboard** built in Microsoft Power BI to
explore mobile phone sales, customer activity, product performance, and
sales trends.

## Project Overview

This project uses a dataset of **1,000 mobile sales transactions** to
help analyze sales performance across brands, mobile models, cities,
dates, and payment methods. The Power BI report includes KPI cards,
charts, a map, a table, and slicers for interactive filtering.

## Dashboard Features

-   **KPI cards** for key sales metrics, including total sales, total
    quantity/units sold, transaction count, and average value.
-   **Sales trend analysis** using date-based charts.
-   **Brand and mobile model analysis** to compare product performance.
-   **City-wise analysis** using a map visual.
-   **Payment method analysis** to understand payment preferences.
-   **Customer rating analysis**.
-   **Interactive slicers** to filter the report by available fields
    such as date, brand, and other categories.

> The exact figures shown by the dashboard depend on the filters
> selected in Power BI.

## Tools & Technologies

-   Microsoft Power BI Desktop
-   Power Query (for data loading and transformation, where applicable)
-   CSV dataset

## Dataset

**File:** `Mobile_Sales_PowerBI_Dataset(1).csv`

The dataset contains 1,000 records and the following 16 columns:

  Column             Description
  ------------------ --------------------------------------------
  Transaction ID     Unique transaction identifier
  Day                Day of the month
  Month              Month number
  Year               Transaction year
  Day Name           Day of the week
  Brand              Mobile phone brand
  Units Sold         Number of units sold
  Price Per Unit     Price of one unit
  Customer Name      Customer name recorded for the transaction
  Customer Age       Customer age
  City               City associated with the transaction
  Payment Method     Payment method used
  Customer Ratings   Customer rating
  Mobile Model       Mobile phone model
  Date               Transaction date
  Sales Amount       Sales amount for the transaction

## Repository Files

``` text
Mobile-Sales-Dashboard/
├── Mobile_Sales_Dashboard.pbix
├── Mobile_Sales_PowerBI_Dataset(1).csv
└── README.md
```

## How to Open the Dashboard

1.  Download or clone this repository.
2.  Install **Microsoft Power BI Desktop**.
3.  Open `Mobile_Sales_Dashboard.pbix` in Power BI Desktop.
4.  If Power BI asks for the dataset location, select
    `Mobile_Sales_PowerBI_Dataset(1).csv` and update the source path if
    required.
5.  Refresh the data if prompted.
6.  Explore the report using the charts and slicers.

## How to Use

-   Select values in the slicers to filter the report.
-   Select a chart segment or data point to cross-filter other visuals.
-   Use the map to explore city-level sales information.
-   Clear slicer selections to return to the overall view.

## Purpose of the Project

The purpose of this project is to practice data analysis and
visualization with Power BI and present mobile sales information in an
interactive dashboard. It demonstrates the use of KPI cards, charts, map
visuals, tables, and slicers for business reporting.

## Author

**Himanshu Mall**

------------------------------------------------------------------------

If you find this project useful, feel free to ⭐ the repository.
