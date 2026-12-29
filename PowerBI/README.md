# 🏦 Canadian Big Five Banking Intelligence (Python · PostgreSQL · Power BI)

**How do Canada's Big Five banks compare on transaction value, customers, digital adoption and risk?** This project uses Python, PostgreSQL and Power BI to turn 3 million synthetic transactions and 1 million customer records into an interactive report on RBC, TD, Scotiabank, BMO and CIBC.

> ⚠️ All data is synthetic, created in Python for portfolio practice. It does not describe the real performance of any bank.

📊 [**Power BI File**](https://drive.google.com/file/d/1j8nZ6NQDTLu6WyIwbxnwo4jk61YXoQuD/view?usp=drive_link) | 🖼️ [**Dashboard**](https://drive.google.com/file/d/1hSuEXtOkVcR33McFGCYN0ITg6FlNTz6L/view?usp=sharing) | 📁 [**Raw Data**](https://drive.google.com/drive/folders/1Vhght_YkolbAU4c5r1N7GruiGG10VcGJ?usp=sharing) | 🐍 [**Python Scripts**](https://drive.google.com/drive/folders/1THjUnpNLa0z5ga-F9HZxL6Geljuc2Rwf?usp=sharing)

`Python` → `PostgreSQL (star schema)` → `Power Query` → `Power BI report`

## ❓ Questions Solved
| Real-world question | Why it matters | How Power BI answers it | Finding |
|---|---|---|---|
| How large is the sector? | Sets the scale | KPI cards | **$764.97bn** total assets, **1M** customers |
| Which bank leads transaction value? | Shows market position | Donut chart | **RBC, 27.97%** of $37.58bn |
| How concentrated is the market? | Shows competitive balance | Market share | RBC and TD hold **53.99%** together |
| Are customers using digital banking? | Guides channel investment | KPI card | **63.13%** digital adoption |
| How satisfied are customers? | Flags service gaps | Average rating | **3.25 / 5** on the dashboard¹ |
| How much lending is at risk? | Monitors credit health | Non-performing loan rate | **2.98%** |
| How does risk compare with volume? | Supports risk review | Combo chart with custom score | The score **rises in line with transaction value** |
| Where is activity concentrated? | Guides regional focus | Treemap and maps | **Ontario leads** with $7.89bn |
| Which age group holds the most assets? | Guides customer targeting | RBC asset chart | Ages 40–60 hold **44.66%** of RBC assets |

¹ Missing ratings count as 0 in this figure. The average of submitted ratings is **3.82**.

## 🐍 Python: Data Preparation
| Script | What it does |
|---|---|
| `Customers_Dataset.ipynb` | Generates 1M customers with birth date, region, country and digital flag |
| `Dim_Date.ipynb` | Builds a daily calendar (January 2020 to July 2026) with a simplified interest-rate series |
| `Fact_Banking.ipynb` | Generates 3M transactions with bank, value, asset value, satisfaction score and non-performing loan flag |

**Libraries:** NumPy and pandas

## 🗄️ PostgreSQL and Data Model
| Table | Contents |
|---|---|
| `fact_banking` | Transactions, asset values, satisfaction scores, non-performing flag |
| `dim_customers` | Region, country, age group, digital flag |
| `dim_banks` | Bank name, ticker, brand colour |
| `dim_macro_indicators` | Date, year, quarter, interest rate |
| `rbc_bank`, `td_bank`, `scotia_bank`, `bmo_bank`, `cibc_bank` | Bank-level tables for the individual pages |

The model follows a **star schema** with many-to-one relationships from transaction tables to dimensions. Power BI connects to PostgreSQL and loads the data through Power Query.

## ✨ Report Pages
| Page | Focus | What it shows |
|---|---|---|
| Executive Overview | Big Five benchmark | Sector KPIs, market share, volume vs. risk, asset concentration, interest-rate trend |
| Royal Bank of Canada | Wealth and asset management | $213.92bn assets, $10.51bn inflow, 1.74 risk-adjusted score, 568K customers |
| TD Bank | Retail channels | $9.78bn turnover, 542K customers, digital vs. branch split, volume by age |
| Bank of Montreal | Credit and commercial lending | 2.98% non-performing rate, 362K accounts, regional drawdowns |
| Scotiabank | Forex and trade | $138bn trade assets, 541K transactions, 418K customers |
| CIBC | Digital mortgages and engagement | $99bn funded asset value, 323K customers, funding by age |
| Summary and Insights | Project story | Architecture, business questions and takeaways |

## 🔍 Key Findings
| Area | What I found |
|---|---|
| Market share | RBC $10.51bn (27.97%), TD $9.78bn (26.02%), Scotiabank $6.78bn (18.03%), BMO about $5.6bn (15%), CIBC $4.88bn (12.98%) |
| RBC customers | Ages 40–60 and 26–40 together hold 76.57% of assets |
| RBC in the US | California and New York lead with about $26bn in assets each |
| TD customers | Ages 40–60 generate the most transaction value, followed by 26–40 |
| CIBC in the US | California ($11.93bn) and New York ($11.92bn) lead |

## 🎛️ Interactivity
- **Slicers** for year, age group, region and country
- **Page navigation** buttons and bookmarks
- **Forecast visuals** built with Power BI's native forecasting

## 👤 My Contribution
I generated the data in Python, set up the PostgreSQL data source, and built the Power BI data model, measures and report design.

## 🛠️ Tools
Python (NumPy, pandas) · Jupyter Notebook · PostgreSQL · Power BI Desktop · Power Query · DAX

# 🛒 Blinkit Business Analytics (Power BI)

**How is a quick-commerce business performing on sales, customers, products and delivery?** This project uses Power Query, DAX and Power BI to turn 5,000 orders and 2,500 customer records into a four-page interactive report on a Blinkit-style grocery business.

> ⚠️ This is sample data used for portfolio practice. It does not describe the real performance of Blinkit.

📊 [**Power BI File**](https://drive.google.com/file/d/14gQsJq0bPE2EGXah_6DlFcCLj3S7L9sv/view?usp=drive_link) | 🖼️ [**Dashboard**](https://drive.google.com/file/d/1ZgpcF4qSDXYi1d1MUyQShJLPAGdSwhl-/view?usp=drive_link) | 📁 [**Raw Data**](https://drive.google.com/drive/folders/1wFRFLJCScITBCNiGnCd74Ffkxrs4aNFQ?usp=drive_link)

`CSV / Excel` → `Power Query` → `Data model` → `DAX` → `Power BI report`

## ❓ Questions Solved
| Real-world question | Why it matters | How Power BI answers it | Finding¹ |
|---|---|---|---|
| How large is the business? | Sets the scale | KPI cards | **₹11.01M** order value, **5,000** orders |
| What is a typical order worth? | Guides pricing and offers | Order measures | **₹2,202** average order value |
| How do customers pay? | Guides payment strategy | Stacked area chart | Card, cash, wallet and UPI are **close to even** |
| Is marketing paying off? | Guides budget use | Funnel and scatter chart | **1.97x** return on ₹16.32M spend |
| How satisfied are customers? | Flags service gaps | Rating and sentiment visuals | **3.34 / 5** average rating |
| Are deliveries on time? | Measures service reliability | KPI cards and line chart | **69.4%** on time |
| Which categories lead sales? | Guides assortment | Category charts | **Dairy & Breakfast**, then **Pharmacy** |
| Is stock at healthy levels? | Guides replenishment | Matrix by category | **113 of 268** products are overstocked |

¹ Order, category and marketing figures are calculated from the raw files, covering March 2023 to November 2024.

## 🗄️ Data Sources
| File | Contents |
|---|---|
| `blinkit_orders`, `blinkit_order_items` | Orders, order value, payment method, items and prices |
| `blinkit_customers`, `blinkit_customer_feedback` | Customer segments, ratings, sentiment, feedback category |
| `blinkit_products` | Category, brand, price, margin, stock limits |
| `blinkit_inventory`, `blinkit_inventoryNew` | Stock received and damaged |
| `blinkit_delivery_performance` | Delivery time, distance, status, delay reason |
| `blinkit_marketing_performance` | Campaigns, channels, spend, revenue generated |
| `Category_Icons`, `Rating_Icon` | Images used in the report |

The Power BI model is organised into **fact and dimension tables**, such as `Fact_Order_Sales`, `Fact_Customer_Sales`, `Dim_Products` and `Dim_Delivery`.

## ✨ Report Pages
| Page | Focus | What it shows |
|---|---|---|
| Executive Summary | Business overview | Sales, cost and margin KPIs, payment trend, quarterly results, top states and cities, campaign funnel |
| Customer Behaviour | Retention and feedback | Segments, ratings, sentiment, feedback categories, customer map |
| Product Insights | Brands, products and stock | Top and bottom brands, products and categories, stock health |
| Supply Chain Performance | Delivery and quality | On-time and delay rates, delay reasons, defect and return rates |

## 🔍 Key Findings
| Area | What I found |
|---|---|
| Delivery | 69.4% on time, 20.7% slightly delayed, 9.9% significantly delayed |
| Customers | 2,172 of 2,500 customers placed an order; 1,492 of them ordered more than once |
| Segments | Regular (639), Premium (633), New (628) and Inactive (600) are evenly spread |
| Feedback | Neutral (1,738), Negative (1,642) and Positive (1,620) are close |
| Marketing | 298K conversions from 2.97M clicks (10.0%) |
| Stock health | 113 products overstocked, 105 optimal, 50 low |

## 🎛️ Interactivity
- **Slicers** for year, state, city, registration date, delivery date and payment method
- **Map visual** of customers by city

## 👤 My Contribution
I prepared the data in Power Query and built the Power BI data model, DAX measures and report design.

## 🛠️ Tools
Power BI Desktop · Power Query · DAX · Excel / CSV
