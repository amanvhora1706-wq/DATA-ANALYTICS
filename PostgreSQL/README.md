# 🛒 Sales & Customer Analysis (PostgreSQL)

**Where does revenue come from, and what drives it?** This project uses SQL to turn 60,398 sales lines, 18,484 customers and 295 products into answers a sales or marketing team could use (December 2010 to January 2014).

📄 [**Project Report & Queries**](https://drive.google.com/drive/folders/11CAlOKwnzg7R5e2DOUzww1ngxnE2oj3W?usp=drive_link) | 📁 [**Raw Data**](https://drive.google.com/drive/folders/168BSdGhC9sDVe2oQMvVxNndjXxE7d005?usp=drive_link)

## ❓ Questions Solved
| Real-world question | Why it matters | How SQL answers it | Finding |
|---|---|---|---|
| What are total sales? | Measures business size | `SUM`, `COUNT DISTINCT` | **$29.36M** from 27,659 orders |
| Which category drives revenue? | Guides product focus | Join + category share | **Bikes, 96.5%** |
| What was the strongest year? | Tracks growth | Group by year | **2013, $16.34M** |
| Which product sells best? | Informs inventory | Ranking with `LIMIT` | **Mountain-200 Black-46, $1.37M** |
| Where are customers located? | Helps target markets | Group by country | United States (7,482), Australia (3,591) |
| How are product costs spread? | Supports pricing review | CTE + `CASE` | 110 under $100, 101 from $100–500, 84 above $500 |

## 🧹 Data Cleaning
**Found in the raw data:** 337 missing countries, 15 missing genders, 17 missing birthdates, 7 uncategorized products and 19 sales without an order date.

**Actions:** removed unneeded columns, excluded undated sales from time-based analysis, and practised updates using placeholder countries ("India") and simulated quantities.

## ✨ Features
- **Reusable views** for key metrics, running totals, product performance and category share
- **Year-over-year comparison** of product sales using `LAG` and `LEAD`
- **Customer spending and history** calculated with date functions

## 👤 My Contribution
I wrote and ran the SQL queries for table setup, data preparation and analysis.

## 🛠️ Tools
PostgreSQL: joins, CTEs, views, `CASE`, window functions, date functions

## ⚠️ Limitations
Countries filled as "India" and simulated quantities are not real data. Revenue findings use the original sales amounts. Some scripts are working notes and may need edits to run.
