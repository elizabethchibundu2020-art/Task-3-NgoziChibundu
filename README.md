# Task 3 - SQL Data Analysis of E-Commerce Transactional Data

## Objective
To extract and verify business insights from the e-commerce dataset using structured SQL queries.

## Dataset
1,200 e-commerce transactions imported into SQL Server

## Tools Used
Microsoft SQL Server Management Studio (SSMS)

## SQL Techniques Applied
- SELECT queries to retrieve and explore data.
- WHERE clause to filter specific records (cancelled orders, high value transactions above $2,000).
- GROUP BY to categorise data by product, payment method and order status.
- ORDER BY to sort results for easier interpretation.
- Aggregate functions (COUNT, SUM and AVG) to calculate totals and averages.
- HAVING clause to filter grouped results (products with more than 165 orders).

## Key Findings
- Confirmed Chair and Printer both generate approximately $195,000 in revenue.
- Cancelled orders (250) slightly exceed returned orders (247).
- Credit Card transactions generate the highest total revenue among payment methods.
- Tablet, Chair, Laptop, Desk and Printer all exceeded 165 orders per product.
- All SQL findings matched Excel analysis exactly confirming data integrity across tools.

## Outcome
Successfully verified all EDA findings using SQL, demonstrating ability to extract insights using both spreadsheet and database querying methods.
