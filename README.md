# Week 3 Task: SQL Analysis of Superstore Dataset

**Celebal Technologies — Internship Submission**

**Name:** Sumit Kumar Singh
**Intern ID:** CT_CSI_DE 1082
**Week:** 3
**Topic:** Subqueries, CTEs & Window Functions

---

## Objective
Use **Subqueries**, **CTEs (Common Table Expressions)**, and **Window Functions** to analyze sales data from the Superstore dataset.

## About This Submission
This project was completed as part of the Week 3 assignment during my Data Engineering internship at **Celebal Technologies**. The goal was to move beyond basic `SELECT`/`WHERE` queries and demonstrate practical use of intermediate-to-advanced SQL techniques — subqueries, CTEs, and window functions — on a realistic, moderately large retail dataset (the Superstore dataset from Kaggle, ~10,000 order records).

The entire workflow was executed in a Jupyter Notebook using Python as the driver, connecting to a locally hosted MySQL 8.0 database via SQLAlchemy and PyMySQL. This mirrors a common real-world data engineering pattern: using Python for orchestration and data loading, while relying on SQL for the actual analytical heavy-lifting inside the database engine.

## Dataset
- Source: [Kaggle - Superstore Dataset Final](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- File used: `Sample - Superstore.csv`
- Rows: 9,994 orders

## Tools Used
- **Database:** MySQL 8.0
- **Environment:** Jupyter Notebook (Python)
- **Libraries:** `pandas`, `sqlalchemy`, `pymysql`

## Project Structure

### Step 1: Setup Data
1. Imported the raw CSV into a table named `superstore_raw` using `pandas.to_sql()`.
2. Created 3 normalized tables from the raw data:
   - `customers` — customer_id, customer_name, segment, country, city, state, postal_code, region
   - `products` — product_id, category, sub_category, product_name
   - `orders` — order_id, order_date, ship_date, ship_mode, customer_id, product_id, sales, quantity, discount, profit
3. Populated each table using `INSERT INTO ... SELECT DISTINCT` to avoid duplicate rows.

**Note:** The raw `order_date` and `ship_date` columns were in `MM/DD/YYYY` text format. Used MySQL's `STR_TO_DATE()` function to convert them into proper `DATE` type during insertion.

### Step 2: Required Queries

| # | Task | SQL Concept Used |
|---|------|-------------------|
| 1 | Orders where sales > average sales | Subquery |
| 2 | Highest sales order per customer | Correlated Subquery |
| 3 | Total sales per customer | CTE |
| 4 | Customers with above-average total sales | CTE + Subquery |
| 5 | Rank all customers by total sales | Window Function (`RANK()`) |
| 6 | Row number per order within each customer | Window Function + `PARTITION BY` |
| 7 | Top 3 customers by total sales | Window Function |

### Step 3: Final Combined Query
A single query combining **JOIN + CTE + Window Function** to display:
- Customer Name
- Total Sales
- Rank (based on total sales, using `RANK() OVER (...)`)

```sql
WITH customer_sales AS (
    SELECT o.customer_id, SUM(o.sales) AS total_sales
    FROM orders o
    GROUP BY o.customer_id
)
SELECT
    c.customer_name AS "Customer Name",
    cs.total_sales AS "Total Sales",
    RANK() OVER (ORDER BY cs.total_sales DESC) AS "Rank"
FROM customer_sales cs
JOIN customers c ON c.customer_id = cs.customer_id
ORDER BY "Rank";
```

**Why this combination is needed:**
- The **CTE** pre-calculates each customer's total sales.
- The **JOIN** brings in the customer's actual name (since `orders` only stores `customer_id`).
- The **Window Function** (`RANK()`) ranks customers by total sales without collapsing rows, so every customer still appears individually with their rank attached.

## Mini Project: Customer Sales Insights

| Question | Approach |
|---|---|
| Top 5 customers | `SUM(sales)` grouped by customer, `ORDER BY ... DESC LIMIT 5` |
| Bottom 5 customers | Same as above, `ORDER BY ... ASC LIMIT 5` |
| Customers who made only one order | `COUNT(order_id)` grouped by customer, `HAVING COUNT(order_id) = 1` |
| Customers with above-average sales | CTE for per-customer totals + subquery for the overall average |
| Highest order value per customer | `MAX(sales)` grouped by customer |

## Key Learnings
- **Subqueries** are useful for comparing a row against an aggregate (like the overall average) or for correlated row-by-row comparisons.
- **CTEs** make multi-step logic (aggregate → filter → join) much more readable than nesting subqueries.
- **Window Functions** (`RANK()`, `ROW_NUMBER()`) let you add analytical context (rank, row position) without collapsing the result set the way `GROUP BY` does.
- Combining all three in one query mirrors how real-world sales dashboards and reports are built.
- Reserved keywords in MySQL (e.g. `rows`) can silently break queries if used as column aliases — always pick unambiguous alias names.
- Correlated subqueries (like finding each customer's max order) can be significantly slower on large tables without an index on the join/filter column.

## Challenges Faced & How They Were Resolved

| Challenge | Resolution |
|---|---|
| MySQL was installed but not accessible from the terminal | Added MySQL's `bin` folder to the Windows System PATH environment variable |
| `order_date` / `ship_date` stored as text (`MM/DD/YYYY`) caused insert failures into `DATE` columns | Used `STR_TO_DATE(column, '%m/%d/%Y')` during the `INSERT` statement |
| Using `rows` as a column alias caused a MySQL syntax error | Renamed the alias to `row_count`, since `rows` is a reserved word in MySQL 8.0 |
| A correlated subquery for "highest order per customer" ran slowly | Added an index on `orders.customer_id` to speed up repeated lookups |
| SQLAlchemy inserts didn't persist after a kernel restart | Learned to explicitly call `conn.commit()` after `INSERT`/`DELETE` statements when using `engine.connect()` |

## Sample Insights from the Data
Running the mini-project queries on the Superstore dataset revealed patterns typical of real retail sales data: a small number of customers contribute disproportionately high total sales (consistent with the classic 80/20 Pareto pattern), while a notable share of customers placed only a single order — useful for identifying one-time buyers who might benefit from re-engagement or loyalty campaigns.

## How to Run
1. Ensure MySQL Server 8.0+ is running locally.
2. Install dependencies: `pip install pandas sqlalchemy pymysql`
3. Open `Week3_Superstore_Analysis.ipynb` in Jupyter Notebook.
4. Update the `username`/`password` variables to match your MySQL credentials.
5. Run all cells in order from top to bottom.
