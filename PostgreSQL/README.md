# 🛒 Sales & Customer Analysis (PostgreSQL)

**Where does revenue come from, and what drives it?** This project uses SQL to turn 60,398 sales lines, 18,484 customers and 295 products into answers for sales and marketing decisions (December 2010 to January 2014).

📄 [**Project Report & Queries**](https://drive.google.com/drive/folders/11CAlOKwnzg7R5e2DOUzww1ngxnE2oj3W?usp=drive_link) | 📁 [**Raw Data**](https://drive.google.com/drive/folders/168BSdGhC9sDVe2oQMvVxNndjXxE7d005?usp=drive_link)

## ❓ Questions Solved
| Real-world question | Why it matters | How SQL answers it | Finding |
|---|---|---|---|
| What are total sales? | Measures business size | `SUM`, `COUNT DISTINCT` | **$29.36M** from 27,659 orders |
| Which category drives revenue? | Guides product focus | Join + category share | **Bikes, 96.5%** |
| What was the strongest year? | Tracks growth | Group by year | **2013, $16.34M** |
| Which products sell best? | Informs inventory | Top 5 ranking | **Mountain-200 Black-46, $1.37M** |
| Which products sell least? | Flags weak items | Bottom 5 ranking | **Racing Socks-L, $2,430** |
| Who are the top customers? | Supports retention | Customer revenue ranking | Highest spend: **$13,294** |
| Where are customers located? | Helps target markets | Group by country | United States (7,482), Australia (3,591) |
| Which category costs most? | Supports pricing review | `AVG` cost by category | **Bikes, about $949** |
| How are product costs spread? | Shows cost range | CTE + `CASE` | 110 under $100, 101 from $100–500, 84 above $500 |

## 🧹 Data Cleaning
**Found in the raw data:** 337 missing countries, 15 missing genders, 17 missing birthdates, 7 uncategorized products and 19 sales without an order date.

**Actions:** removed unneeded columns, excluded undated sales from time-based analysis, and practised updates using placeholder countries ("India") and simulated quantities.

## ✨ Features
- **Monthly trends** with running total sales and a running average
- **Year-over-year product comparison** using `LAG` and `LEAD`
- **Above or below average flags** for yearly product sales
- **Reusable views** for metrics, trends, performance and category share
- **Customer history** showing total spending and months active

## 👤 My Contribution
I wrote and ran the SQL queries for table setup, data preparation and analysis.

## 🛠️ Tools
PostgreSQL: joins, CTEs, views, `CASE`, window functions, date functions

