# Sales Performance Dashboard

## Project Overview
The Sales Performance Dashboard analyzes retail and e-commerce sales data using Python, Oracle SQL, and Power BI. It presents key performance indicators and interactive visualizations to explore sales trends, regional performance, and top-selling products.

## Dataset
- **Dataset:** Sample Superstore
- **Cleaned records:** 9,994
- **Distinct orders:** 5,009
- **Total Sales:** 2,297,200.86

## Tools and Technologies
- **Python:** Pandas for data cleaning and validation
- **Oracle SQL:** Data storage, querying, aggregation, and analysis
- **Power BI:** KPI cards, charts, and interactive slicers
- **Git and GitHub:** Version control and project hosting

## Dashboard Features
- KPI cards for Total Sales, Total Profit, Total Quantity, Average Discount, Total Orders, and Profit Margin
- Monthly Sales Trend
- Regional Sales Performance
- Top 10 Products by Sales
- Sales by Region funnel chart
- Interactive Region, Category, and Ship Mode slicers

## Data Quality
The dataset was checked for missing values, duplicate rows, negative sales, and date-format issues. The cleaned dataset contains 9,994 records. The CSV and Oracle totals were checked for consistency.

## Project Structure
```text
Sales-Performance-Dashboard/
├── Data/
│   └── Cleaned dataset and related data files
├── Docs/
│   ├── Data Dictionary
│   ├── Problem Statement
│   ├── Project Synopsis
│   ├── SRS
│   ├── Data Quality Report
│   ├── Insights Summary
│   └── Data Model Documentation
├── SQL/
│   └── SQL analysis scripts
├── Sales_Performance_Dashboard.pbix
└── README.md
```

## How to View the Dashboard
1. Download or clone this repository.
2. Open `Sales_Performance_Dashboard.pbix` using Power BI Desktop.
3. Use the Region, Category, and Ship Mode slicers to explore the report.

## Repository
[GitHub Repository](https://github.com/YugMathur05/Sales-Performance-Dashboard)

## Project Status
The data cleaning, SQL analysis, dashboard visuals, and project documentation have been prepared. Further enhancements may include additional analysis and a normalized star-schema model.

## Dashboard Preview

### Dashboard Overview
![Dashboard Overview](docs/screenshots/dashboard-overview.png)

### Monthly Sales Trend
![Monthly Sales Trend](docs/screenshots/monthly-sales-trend.png)

### Regional Sales Analysis
![Regional Sales Analysis](docs/screenshots/regional-sales-analysis.png)

### Top 10 Products
![Top 10 Products](docs/screenshots/top-10-products.png)
