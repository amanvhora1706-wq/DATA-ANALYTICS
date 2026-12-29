# 🐍 Banking Data Generation & Preparation (Python)

**How do you build a large banking dataset for analysis without using real customer information?** This project uses Python to generate synthetic customer, calendar and transaction tables for SQL and reporting work.

📄 [**Python Scripts**](https://drive.google.com/drive/folders/1THjUnpNLa0z5ga-F9HZxL6Geljuc2Rwf?usp=drive_link) | 📁 [**Raw Data**](https://drive.google.com/drive/folders/1s_s8EADrlft_mHoCwNP453xSA1oIEE-B?usp=drive_link)

## 📜 Scripts
| Script | What it does | Output |
|---|---|---|
| `Customers_Dataset.ipynb` | Generates customers with birth date, region, country and digital flag | **1,000,000 customers** |
| `Dim_Date.ipynb` | Builds a daily calendar with quarters and a simplified interest-rate series | **2,404 days** (January 2020 to July 2026) |
| `Fact_Banking.ipynb` | Generates transactions with bank, value, asset value, satisfaction score and non-performing loan flag | **3,000,000 transactions** |

## ❓ Problems Solved
| Need | Python solution | Result |
|---|---|---|
| Protect privacy | Generate synthetic records | No real customer data |
| Reproduce random results | Fixed random seed | Repeatable random generation |
| Model customer locations | Weighted sampling | About 60% Canada, 40% United States |
| Compare digital and branch users | Binary flag | 631,332 digital, 368,668 branch |
| Connect the tables | Shared customer and date keys | Every transaction matches a customer and date |
| Reflect missing survey answers | Blank satisfaction scores | About 15% missing |
| Support loan-risk analysis | Non-performing loan flag | About 3% flagged |

## 🗂️ Data Model
`fact_banking` links to `dim_customers` through `customer_id`, and to `dim_macro_indicators` through `date_key`.

## 👤 My Contribution
I wrote the Python notebooks to define, generate and export the datasets.

## 🛠️ Tools
Python, pandas, NumPy, Jupyter Notebook

## ⚠️ Limitations
All data is synthetic, so patterns don't represent real banks or customers. Interest rates are simplified and not official Bank of Canada figures.
