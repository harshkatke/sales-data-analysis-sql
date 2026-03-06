# sales-data-analysis-sql
SQL project analyzing company sales data to generate business insights such as revenue trends, top customers, and regional performance.
# Sales Data Analysis using SQL

## Project Overview
This project analyzes a company's sales dataset using SQL to generate business insights.

## Tools Used
- MySQL
- MySQL Workbench
- SQL

## Key Analysis
- Total Revenue Calculation
- Monthly Sales Trend
- Top 5 Customers
- Best-Selling Products
- Region-wise Performance

## Skills Demonstrated
- SQL Joins
- Aggregation Functions
- Data Analysis
- Business Insights

## Sample Query

SELECT SUM(quantity * price) AS total_revenue
FROM order_details
JOIN products ON order_details.product_id = products.product_id;
