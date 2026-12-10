# Sales Store Analysis — SQL

A retail store chain tracks daily sales transactions — order details, customer info, product categories, order times, and order status — but cannot see which products make money or where operations leak it. This project answers those questions with SQL.

## Questions answered

1. Which products sell the most?
2. What do customers prefer?
3. Which items bring in the most profit?
4. Where do delivery and operations go wrong?

## Approach

- Revenue and profitability analysis by product and category
- Product performance ranking (volume vs. profit)
- Operational issue detection from order and delivery status
- Customer preference patterns
- Techniques: joins, CTEs, subqueries, aggregations, and window functions

## Repository contents

- `Sales_store.sql` — the analysis queries, organized by question
- `sales-store.csv` — the transaction dataset

## How to run

Import `sales-store.csv` into your SQL engine (the queries use standard SQL with window functions — SQL Server, PostgreSQL, and MySQL 8+ all work), then run `Sales_store.sql` section by section. Each section is headed by the business question it answers.

## Why it matters

The store was missing earning chances, losing customers, and making poor decisions without clear reports. These queries turn raw transactions into the four reports management actually needs: what sells, what profits, what customers want, and what is breaking.
