# Nepal-Rastra-Banks(Data Analysis) - SQL SERVER

## 📌 Project Overview

Practiced SQL on a Nepal banking database (banks, branches, customers, accounts, transactions, loans, employees, remittances) using **Microsoft SQL Server (T-SQL)** from a Jupyter Notebook. The notebook covers 40 questions, from basic filtering to joins, CTEs, recursive CTEs, and set operators.

**Author:** Sudarshan

## 📁 Project Structure

```text
NRB_BANKING_SQL_ANALYSIS/
│
├── dataset/
│   ├── Accounts.csv
│   ├── Banks.csv
│   ├── Branches.csv
│   ├── Customers.csv
│   ├── Employees.csv
│   ├── Loans.csv
│   ├── Remittances.csv
│   ├── Transactions.csv
│   └── nrb_csv.zip
│
├── notebook/
│   └── Nepal_Rastra_Bank_Dataanlysis_Using_SQL.ipynb
│
├── certificate/
│   └── SQL_Certificate.pdf
│
└── README.md
```

## 🛠️ Technologies Used

- Microsoft SQL Server (T-SQL)
- Python
- Jupyter Notebook
- `ipython-sql` (`%sql` / `%%sql` magic)
- `pymssql` and SQLAlchemy

## 🎯 Project Objectives

- Create a relational schema with primary and foreign keys.
- Retrieve and filter records with `SELECT`, `WHERE`, `IN`, `BETWEEN`, `LIKE`, `TOP`.
- Handle `NULL` values and remove duplicates with `DISTINCT`.
- Summarize data with `GROUP BY`, `HAVING`, and aggregate functions.
- Combine tables with `INNER`, `LEFT`, `SELF`, and `CROSS JOIN`.
- Solve problems with `CASE`, subqueries, `EXISTS`, and CTEs (including recursive).
- Work with dates and strings: `DATENAME`, `STRING_AGG`, `CAST`, `CONVERT`.
- Compare result sets with `INTERSECT` and `EXCEPT`.

## 🗄️ Database and Tables

- **Database:** `Data_Analysis_Using_SQL`

| Table | Rows | Description |
|---|---|---|
| `Banks` | 10 | Bank name, type, head office, established year |
| `Branches` | 20 | Branch name, province, district (linked to Banks) |
| `Customers` | 30 | Name, gender, date of birth, province, district, occupation, KYC status |
| `Accounts` | 40 | Savings, Current, Fixed Deposit accounts with balance and status |
| `Transactions` | 100 | Deposits, withdrawals, transfers by channel (Jan - Sep 2026) |
| `Loans` | 25 | Home, Education, Personal, Business, Agriculture loans |
| `Employees` | 16 | Designation, salary, branch, manager (for self join) |
| `Remittances` | 20 | Amount in NPR by sender country |

**Relationships:** Banks → Branches → Accounts / Loans / Employees; Customers → Accounts / Loans / Remittances; Accounts → Transactions; Employees.ManagerID → Employees.EmployeeID.

## 🔍 Topics Covered (40 Questions)

| Phase | Questions | Topics |
|---|---|---|
| 1. Core Querying | Q1 - Q10 | `SELECT`, `ORDER BY`, `WHERE`, `AND`, `IN`, `BETWEEN`, `LIKE`, `NULL`, `DISTINCT` |
| 2. Aggregation | Q11 - Q20 | `COUNT`, `SUM`, `AVG`, `GROUP BY`, `HAVING`, `TOP`, `CAST`, `CONVERT` |
| 2. Joins | Q21 - Q29 | `INNER JOIN`, `LEFT JOIN`, `SELF JOIN`, `CROSS JOIN`, avoiding double counting |
| 3. Intermediate Analysis | Q30 - Q40 | `CASE`, conditional aggregation, subquery, `EXISTS`, string functions, CTE, recursive CTE, date functions, `STRING_AGG`, `INTERSECT` / `EXCEPT` |

## ▶️ How to Run

**1. Install the requirements**
```bash
pip install jupyter ipython-sql sqlalchemy pymssql
```

**2. Start SQL Server** and create a database named `Data_Analysis_Using_SQL`.

**3. Open the notebook**
```bash
jupyter notebook
```

**4. Connect to your database** in the notebook:
```python
%load_ext sql
%sql mssql+pymssql://<username>:<password>@localhost:1433/Data_Analysis_Using_SQL
```

**5. Run the cells from top to bottom.** The setup cells drop old tables, create the 8 tables, and insert the data. Then solve each question in its own SQL cell.

> 🔒 **Security:** never commit your real username or password to GitHub. Replace the connection string with placeholders, or keep credentials in an environment variable or a local config file.

## ⚠️ Notes

- Bank names, provinces, and districts are real. Customer-level data (people, balances, transactions, loans) is **fictional, generated for practice**. Nepal Rastra Bank publishes only aggregate statistics.
- The setup cells drop and recreate the tables, so they are safe to re-run.
- When joining Accounts, Loans, and Transactions together, aggregate first (or use a CTE) to avoid double counting.
- `LEFT JOIN` with `IS NULL` finds gaps, such as customers with no loans.

## 🚀 Future Improvements

- Add window functions (`RANK`, `LAG`, running totals) for transaction trends.
- Add `PIVOT` / `UNPIVOT` questions.
- Build a dashboard in Power BI.
- Add charts of the SQL results using Matplotlib.
