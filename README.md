# Recruitment Funnel Analytics

**Where do job candidates drop off, which hiring channels are worth the money, and what does one hire really cost?**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![Power BI](https://img.shields.io/badge/Power%20BI%20(design)-F2C811?logo=powerbi&logoColor=black)

> Synthetic data for a fictional company (Helios Technologies, 900 staff). No real candidate information.

---

## The short version

**The problem.** Helios spends about **$4.6M a year** on recruiting, but nobody can say which channels pay off, where good candidates are lost, or why hiring takes so long.

**What I did.** Cleaned 1,822 raw applications down to 1,800, tracked every stage from "Applied" to "Hired", and compared six sourcing channels by **hire rate** and **cost per hire**.

**What I found**

- Only **9.4%** of applicants become hires (169 of 1,800). A hire takes a median of **46 days** and costs **$27,432** on average.
- The biggest leak is the first screening step, which rejects **42%** of applicants.
- **Employee referrals are the best channel:** the highest hire rate (15.5%) at the lowest cost ($6,959 per hire).
- **Agencies cost the most** ($63,136 per hire) and **job boards convert worst** (5.4%).
- The skills assessment predicts who gets hired, so it is worth keeping.

**What I'd recommend**

1. Launch an employee referral bonus programme.
2. Add an automatic pre-screen for job-board applicants.
3. Limit agencies to senior roles that stay open more than 45 days.
4. Set a hiring target of 46 days, with escalation at 60.

*Illustration: moving about $120K from job boards to referral bonuses could fund roughly 17 extra referral hires at today's referral cost.*

---

## Results at a glance

**The funnel:** 1,800 applied → 1,041 screened → 632 assessed → 408 interviewed → 208 offers → **169 hired**

| Channel | Applications | Hire rate | Cost per hire |
|---|---|---|---|
| **Employee Referral** | 335 | **15.5%** | **$6,959** |
| Recruitment Agency | 194 | 10.8% | $63,136 |
| LinkedIn | 434 | 10.1% | $32,189 |
| University / Campus | 145 | 7.6% | $25,361 |
| Company Website | 265 | 6.8% | $8,131 |
| Job Board | 427 | 5.4% | $48,115 |

Offer acceptance rate: **81.2%**. Time to hire: median 46 days, 90th percentile 60 days.

---

## For technical readers

- **Stack:** Python (pandas, NumPy, Matplotlib), SQL (PostgreSQL), Power BI design.
- **Data cleaning:** the raw file is deliberately messy. I removed 22 duplicates, standardised channel and department text, nulled 5 impossible dates, replaced negative experience values with the median for that job level, and labelled missing region and education as "Unknown" instead of dropping rows.
- **Analysis:** stage-by-stage conversion, hire rate and cost per hire by channel, time-to-hire by department and seniority, rejection reasons, offer decline by channel, assessment score vs hire rate, gender representation through the funnel.
- **SQL:** 9 business queries in [sql/02_analysis_queries.sql](sql/02_analysis_queries.sql).
- **Dashboard:** a 3-page Power BI design with DAX measures (executive funnel, channel ROI, recruiter operations). It is a written spec, not a built report.

---

## Explore the project

| What | Where |
|---|---|
| Full analysis notebook | [src/analysis.ipynb](src/analysis.ipynb) |
| One-page executive summary | [docs/executive_summary.md](docs/executive_summary.md) |
| SQL schema and queries | [sql/01_schema.sql](sql/01_schema.sql), [sql/02_analysis_queries.sql](sql/02_analysis_queries.sql) |
| Power BI dashboard design | [docs/dashboard_recommendations.md](docs/dashboard_recommendations.md) |
| Column definitions | [docs/data_dictionary.md](docs/data_dictionary.md) |
| Raw and cleaned data | [data/recruitment_applications.csv](data/recruitment_applications.csv), [data/recruitment_clean.csv](data/recruitment_clean.csv) |

## Run it

**No install:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/heryttage/recruitment_analytics/blob/main/src/analysis.ipynb)

**On your machine:**

~~~bash
pip install pandas numpy matplotlib notebook
python src/generate_dataset.py      # optional: the data is already in data/
jupyter notebook src/analysis.ipynb
~~~

For the SQL, load `data/recruitment_clean.csv` using `sql/01_schema.sql`, then run `sql/02_analysis_queries.sql`.

---

*Built by Charles Kobina Ofosu. More projects: [Sales Performance Analytics](https://github.com/heryttage/sales_performance_analytics) | [Marketing Campaign Prediction](https://github.com/heryttage/marketing_campaign_prediction)*
