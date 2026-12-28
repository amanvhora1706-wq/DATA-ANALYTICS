# 🏏 IPL Match Analysis: Excel Dashboard

**Does winning the toss really win the match?** A season-by-season dashboard built from 1,169 IPL matches (2008–2025).

📊 [**View Dashboard**](https://drive.google.com/file/d/1JTe_oYd5yejmQEfGw7qWATN9G5s8_EGt/view?usp=drive_link) | 📁 [**Excel File**](https://docs.google.com/spreadsheets/d/15bLq5Up0MgOv3EyCwZGNqf0Wp8Qi58rq/edit?usp=drive_link&rtpof=true&sd=true)

## ❓ Questions Solved (2023 season, 74 matches)
| Question | Why it matters | Excel solution | Finding |
|---|---|---|---|
| Bat or field after the toss? | Match strategy | Pivot table, pie chart | **53 chose to field**, 21 to bat |
| Does the toss winner win? | Tests a popular belief | Compare toss and match winners | **34 of 74 (46%)** |
| Defend or chase? | Guides the toss decision | Result-type pivot, pie chart | 40 won by runs, 33 by wickets, 1 no result |
| Which teams win most? | Performance review | Top 5 pivot chart | **Gujarat Titans 11**, Chennai 10, Mumbai 9 |
| Who decides matches? | Player scouting | Player of the Match ranking | **Gill and Jaiswal, 4 each** |
| Which venues host most? | Venue planning | Venue pivot chart | Chennai and Ahmedabad, 9 each |
| What is a typical target? | Batting goals | Average of target runs | **183 runs** |

## 🧹 Data Cleaning
- Removed unused columns: player lists, match number, target overs and super over.
- Relabelled season numbers, such as "Season 16".
- Added a flag for targets above 200.

## 👤 My Contribution
I cleaned the data and built the pivot tables and dashboard in Excel.

## 🛠️ Tools
Excel Tables, Pivot Tables, Pivot Charts, Slicers, formulas

## ⚠️ Limitations
Some venues appear under more than one name, and one season's findings are not a long-term trend.

# 🏥 Hospital Emergency Room Analysis

**How long are patients waiting, and how many wait too long?** An Excel analysis of 9,216 visits (April 2023 to October 2024).

📊 [**View Dashboard**](https://drive.google.com/file/d/1_oe3Z6QDLycDr3Raxr2jivjqmg3O5nQF/view?usp=drive_link) | 📁 [**Excel File**](https://docs.google.com/spreadsheets/d/1evuQsovxevwZYTXPMq5Yl87RyKNovb2r/edit?usp=drive_link&rtpof=true&sd=true)

## ❓ Questions Solved (December 2023, 489 patients)
| Question | Why it matters | Excel solution | Finding |
|---|---|---|---|
| How long is the wait? | Service quality | Pivot average | **34.8 minutes** |
| How many are delayed? | Shows pressure points | `IF` flag for waits over 30 minutes | **286 (58%)** |
| How many are admitted? | Bed and staff planning | Distinct patient count | **250 (51%)** |
| Where are patients referred? | Department workload | Referral pivot | 278 no referral, 110 General Practice, 44 Orthopedics |
| Who is visiting? | Patient planning | Gender and age-group pivots | 249 male, 240 female |
| How satisfied are patients? | Patient experience | Average of recorded scores | **4.7 out of 10** (129 responses) |

## 🧹 Data Cleaning
- Split admission date and time, and combined name fields.
- Standardized gender values and admission status.
- Labelled 5,400 blank referrals "No Referral".
- Kept 6,699 blank satisfaction scores blank to avoid a misleading average.
- Removed a duplicate admission column and the race column.
- Added AgeGroup and Delay / OnTime columns.

## 👤 My Contribution
I cleaned the data, wrote the formulas and built the pivot tables in Excel.

## 🛠️ Tools
Excel Tables, Pivot Tables, nested `IF` formulas

## ⚠️ Limitations
The 30-minute delay threshold is a chosen benchmark, not an official standard.
