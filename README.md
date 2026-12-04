# Wholesale Net Revenue Analysis: Motorcycle Parts (SQL)

> **Project type:** practice / portfolio case study based on a provided business scenario. It is not client work.

## Business scenario

A company sells motorcycle parts, retail and wholesale, from three warehouses. Customers pay by credit card, cash or bank transfer, and each payment method carries a different fee. The board of directors wants to understand **wholesale revenue by product line**, and how it varies **month to month** and **across warehouses**.

## Task

Calculate **net revenue** (total sales minus payment fees) for each product line, grouped by month and warehouse, for **wholesale orders only**.

## Approach

1. Queried and cleaned the sales data in SQL.
2. Filtered to wholesale orders only.
3. Added two columns: the month name and the month number of each transaction (so results sort correctly).
4. Calculated net revenue as total sales minus the payment fee for the payment method used.
5. Grouped the results by product line, month and warehouse.

## Results

![SQL output: net revenue by product line, month and warehouse](sql%20visuals.png)

![SQL output, continued](sql%20visuals%202.png)

## Key findings

> Fill these in from your query output before sharing this repo.

- Highest net-revenue product line: **[add product line]**
- Best and weakest warehouse: **[add warehouse and net revenue]**
- Month-to-month pattern: **[add what you see, e.g. peak month]**
- Effect of payment fees on net revenue: **[add]**

## Repository contents

| File | Description |
| --- | --- |
| `sql visuals.png`, `sql visuals 2.png` | Screenshots of the query output |
| `motocycle_spareparts.csv` | Source data |

> **Note:** `motocycle_spareparts.csv` is currently empty in this repository. Re-upload the data, or link to where it comes from. Also add your SQL query as a file (for example `net_revenue.sql`) so others can reproduce the results.

## Tools

SQL, Excel, Git/GitHub
