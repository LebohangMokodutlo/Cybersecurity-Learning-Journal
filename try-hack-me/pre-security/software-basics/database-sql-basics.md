# Database SQL Basics

**Path:** Pre Security (Software Basics)
**Date completed:** 
**Time spent:** 30 min

## What this room covered
How computers store and organize information in relational databases, and how SQL (Structured Query Language) is used to ask clear questions about that data. Using a café example, it covered how tables organize orders into rows and columns, and how simple SQL commands can retrieve, filter, and sort data.

## Key concepts

**Databases, tables, rows, and columns**
- A database stores structured information so it can be queried and managed reliably.
- Tables organize related records into rows (individual entries) and columns (specific attributes/fields), such as `Orders (id, drink, price, time)` and `Menu (drink, price)`.

**Core SQL clauses**
- `SELECT`: chooses which columns/data to display (e.g., `*` for all columns, or specific fields like `drink, price`).
- `FROM`: specifies which table the data comes from.
- `WHERE`: filters records based on a condition (e.g., `WHERE price > 2`).
- `ORDER BY`: sorts results in ascending or descending order (e.g., `ORDER BY price desc`).

**Useful query patterns explored in the lab**
- `SELECT * FROM Menu;` — retrieve all rows and columns from the `Menu` table.
- `SELECT drink, price FROM Orders WHERE price > 2;` — filter orders above a certain price.
- `SELECT DISTINCT drink FROM Orders;` — list unique values without duplicates.
- `SELECT COUNT(*) FROM Orders;` — count the total number of rows.
- `SELECT drink, SUM(price) as total FROM Orders GROUP BY drink;` — aggregate totals per group.
- `SELECT * FROM Orders ORDER BY time DESC LIMIT 10;` — retrieve the 10 most recent orders.

## What I did hands-on
Completed **Task 1 (Introduction)**, **Task 2 (Understanding Tables, Rows, and Columns)**, **Task 3 (Writing Your First SQL Query)**, and **Task 4 (Conclusion)** using the **Café SQL — Practice Lab** (`Cafe-SQL-LAB-v07`, read-only `SELECT` environment):
- Explored the `Orders` and `Menu` tables and practiced reading returned query results.
- Ran `SELECT * FROM Orders ORDER BY price desc`, which returned all 50 rows sorted from highest price (`Latte` at `3.1`) down to lowest (`Tea` at `1.8`).
- *Reflection:* I felt very comfortable with this room—and really the whole Software Basics section—and actually enjoyed working through it. Having prior experience building web applications (both frontends and API services) made the concepts around programming logic, data structures, and querying databases feel natural and familiar.

## Going further
- *Question to think about from the room:* What could happen if someone were allowed to change or remove café orders without permission? (Unauthorized modifications or deletions highlight why database access control, least privilege, and input validation matter in real applications.)
- Combining SQL fundamentals with API and backend experience builds a strong foundation for understanding vulnerabilities like SQL injection and improper access control later in the path.
