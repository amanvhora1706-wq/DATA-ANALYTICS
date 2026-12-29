# 🚗 Vehicle Sales Analysis (PostgreSQL)

**What affects how much a used vehicle sells for?** This project uses SQL to turn 558,837 vehicle sales records into pricing, brand and condition insights.

📄 [**Project Queries**](https://drive.google.com/drive/folders/1vidtO30sN2HCpeitrnjt761_Lt2akKM6?usp=drive_link) | 📁 [**Raw Data**](https://drive.google.com/drive/folders/1yL0uU6jBhm_KCsuoAPRWVWMOohHHn0Xp?usp=drive_link)

## ❓ Questions Solved
| Real-world question | Why it matters | How SQL answers it | Finding |
|---|---|---|---|
| What is the total sales value? | Measures business size | `SUM` | **$7.61B** selling value vs. $7.69B market value |
| Which brand earns most? | Guides inventory focus | Brand ranking | **Ford, $1.36B** |
| Which brand has the largest share? | Shows demand | `COUNT` + window function | **Ford, 16.7%** of records |
| Do vehicles sell above market value? | Informs pricing | `CASE` segmentation | **51.3% below**, 46.7% above |
| Does condition affect price? | Supports valuation | Condition segments | Excellent: **$19,441**; Average: $7,974 |
| Does usage affect price? | Supports valuation | Distance segments | 5,001–10,000: **$23,085**; over 20,000: $12,223 |

## 🧹 Data Preparation
- **Restructured raw data:** renamed columns and combined year, month and day into one sale date.
- **Handled messy values:** updated missing colours, body types and vehicle IDs.
- **Standardized fields:** adjusted vehicle types and data types.
- **Practised transformations:** added a country column using simulated locations.

## ✨ Analysis Covered
## ✨ Analysis Covered
| Area | Work done | What I found |
|---|---|---|
| Exploration | Distinct values and date ranges | Model years 1982–2015; sales from January 2014 to July 2015 |
| Key metrics | Overview of brands, models and sellers | 96 recorded brand names, 14,263 sellers |
| Brand performance | Revenue rankings and market share | Ford led with $1.36B and 16.7% of records |
| Time trends | Model-year summaries and running totals | 2013 models had the highest sales value, $1.72B |
| Market comparison | Selling vs. market value by brand | Ford had the largest shortfall, about $18.1M below market |
| Vehicle mix | Vehicle and body type ratios | About 85% automatic; sedans were most common, then SUVs |
| Condition | Grouped condition ratings | Excellent averaged $19,441; Good $13,940 |
| Distance | Grouped distance readings | Price was lowest above 20,000, averaging $12,223 |
| Pricing position | Above, below or at market value | 51.3% sold below market value |
| Reporting | Summary and dashboard views | Combined vehicle details and key metrics for reporting |

## 👤 My Contribution
I wrote and ran the SQL queries for data preparation, analysis and reporting views.

## 🛠️ Tools
PostgreSQL: `CASE`, CTEs, views, joins, window functions, `FILTER`, date functions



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

