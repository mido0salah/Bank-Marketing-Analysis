# 🏦 Bank Marketing Campaign Dashboard

An Excel dashboard analyzing a bank's telemarketing campaign to answer:
**which customers are most likely to subscribe to a term deposit?** The workbook cleans
~45K call records, builds pivot tables, and presents 12 charts plus KPI cards on a single dashboard tab.

## 📊 Dashboard Preview

The dashboard is split across three images:

**1 — Overview & Demographics**
![Dashboard part 1](dashboard_1.png)

**2 — Financial Profile & Contact Method**
![Dashboard part 2](dashboard_2.png)

**3 — Campaign Timing & Effectiveness**
![Dashboard part 3](dashboard_3.png)

## 📈 Key Metrics

| Metric | Value |
|---|---|
| Total customers | 45,212 |
| Subscribed customers | 5,289 |
| Subscription rate | 11.7% |
| Average balance | $1,362 |
| Average call duration | 258 seconds |

## 💡 Key Insights

- **Previous success is the strongest signal** — customers who subscribed in a past campaign convert at **64.7%**.
- **Longer calls convert far better** — calls over 600s reach ~48%, while calls under 60s barely convert.
- **Best months are March, December, September and October**, all above 43%.
- **Students and retirees** subscribe most among job types (~29% and ~23%).
- **Customers without a housing or personal loan** convert roughly twice as often.
- **Cellular contact** outperforms telephone and "unknown" contact methods.

## 📁 Files

| File | Description |
|---|---|
| `Bank_Marketing_Campaign.xlsx` | The full Excel workbook (raw data + pivot tables + dashboard) |
| `dashboard_1.png` | Overview & demographics preview |
| `dashboard_2.png` | Financial profile & contact method preview |
| `dashboard_3.png` | Campaign timing & effectiveness preview |
| `README.md` | This file |

## 🗂️ Workbook structure

- **Raw Data** — 45,212 call records, 18 columns
- **Pivot Tables** — aggregated subscription rates by each attribute
- **Dashboard** — KPI cards and 12 charts

## 🛠️ Built with

Microsoft Excel — PivotTables, slicers, and charts.
