# E-commerce Sales Analysis (MySQL)

Analysis of sales, products and customers for a sample online store selling developer-themed merchandise.

## Database design

```mermaid
erDiagram
    customers ||--o{ orders : places
    orders ||--o{ order\_items : contains
    products ||--o{ order\_items : "appears in"
    orders ||--o{ payments : "paid by"
```

5 tables: `customers`, `products`, `orders`, `order\_items`, `payments`.
Sample size: 20 customers, 20 products, 20 orders.

## Questions answered

1. What is the total revenue?
2. Which products bring in the most revenue?
3. Which customers spend the most?
4. Which products sell the most units?
5. How many orders were cancelled?
6. What are the top 3 products by revenue in each category?

## Key findings

* Total revenue from payments: ₹21,075 across 15 delivered orders.
* Python Hoodie earned the most: ₹3,998 (about 19% of revenue).
* DSA Notebook, SQL Cheat Sheet and Terminal Stickers tied on units sold (3 each).
* Simran Kaur was the highest-spending customer (₹3,198).
* 3 of 20 orders were cancelled and 2 were pending.

## SQL used

Joins across multiple tables, aggregate functions (`SUM`, `COUNT`), `GROUP BY`, `ORDER BY`, filtering with `WHERE`, primary and foreign keys, CTEs, window functions (`RANK`).

## How to run

Run these in MySQL, in order:

1. `Eshop-schema.sql`
2. `Eshop-dataset.sql`
3. `Eshop-analysis.sql`

## Data

Sample data for learning purposes. Customer names and emails do not represent real client records.

