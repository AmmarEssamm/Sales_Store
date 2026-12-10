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

## Key findings (computed from `sales-store.csv`)

- **2,005 transactions** across calendar 2023, from **472 unique customers**
- **Operations leak:** only **478 orders (23.8%)** were delivered; **49.2%** were cancelled or returned and **26.9%** sat pending — the single biggest revenue risk in the data
- **Delivered revenue:** 15,269,896 (dataset currency units), average delivered order value 31,945
- **Top category by delivered revenue:** Furniture (3,221,917), followed by Groceries (2,715,137) and Books (2,699,486)
- **Top products by delivered revenue:** Sofa (729,248), Dining Table (726,617), Wardrobe (714,890)
- **Payment mix (delivered):** EMI leads (97 orders), then Cash (83) and cards/UPI

## Repository contents

- `Sales_store.sql` — the analysis queries, organized by question
- `sales-store.csv` — the transaction dataset

## How to run

Import `sales-store.csv` into your SQL engine (the queries use standard SQL with window functions — SQL Server, PostgreSQL, and MySQL 8+ all work), then run `Sales_store.sql` section by section. Each section is headed by the business question it answers.

## Why it matters

The store was missing earning chances, losing customers, and making poor decisions without clear reports. These queries turn raw transactions into the four reports management actually needs: what sells, what profits, what customers want, and what is breaking.
