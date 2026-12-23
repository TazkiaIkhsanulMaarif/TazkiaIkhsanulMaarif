<h1 align="center">Moh. Tazkia Ikhsanul Ma'arif (Arip)</h1>

<p align="center">
  <b>Data & BI Analyst</b> · Reporting · Business & Systems Analysis · Risk Analytics · IT Support<br/>
  Informatics Engineering background — I turn raw data into dashboards, reports, and decisions.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mohtazkiaikshanulmaarif/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:tazkiaikhsanul@gmail.com"><img src="https://img.shields.io/badge/Email-tazkiaikhsanul%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://tazkiaportfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-View_Projects-111827?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
  <a href="https://www.kaggle.com/tazkiaikshanul"><img src="https://img.shields.io/badge/Kaggle-Notebooks-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" /></a>
</p>

<p align="center">📍 Indonesia · Open to full-time roles (on-site, hybrid, remote)</p>

---

## 🎯 Roles I'm targeting

| Role track | What I bring | Proof (click) |
|---|---|---|
| **Data Analyst** | SQL (BigQuery), Python (Pandas), cleaning millions of rows, forecasting, statistical & behavioral analysis | [Paketku — courier peak season](https://github.com/TazkiaIkhsanulMaarif/Paketku) · [Cyclistic — 5.6M trips](https://github.com/TazkiaIkhsanulMaarif/cyclistic-membership-conversion-analysis) · [Bellabeat](https://github.com/TazkiaIkhsanulMaarif/bellabeat-leaf-wellness-analysis) |
| **BI & Reporting Analyst** | KPI design, star schema, Power BI (DAX, Power Query), Tableau, Excel dashboards, executive summaries | [Paketku — Power BI](https://paketku-delta.vercel.app/powerbi) · [Retail DWH & Forecasting](https://github.com/TazkiaIkhsanulMaarif/Retail-Sales-Forecasting-Rossman-Store) · [FMCG 1.1M transactions](https://tazkiaportfolio.vercel.app/) |
| **Risk & Credit Analyst** | Credit-risk & fraud scoring (ROC-AUC, KS), banking KPIs (DPK, credit, MSME lending), macro/inflation analysis | [NusaOps — banking simulation](https://nusaops.vercel.app/) · [Macro & Inflation](https://tazkiaportfolio.vercel.app/) |
| **Business & Systems Analyst** | Requirements → data model → working system; ERD, CRUD apps, decision-support (MCDM) logic | [Warehouse Management System](https://github.com/TazkiaIkhsanulMaarif/Website-Warehouse-Management-System) · [Employee Selection DSS](https://github.com/TazkiaIkhsanulMaarif/Website-Penentuan-Pegawai-Terbaik-DSS-) |
| **IT Support & Helpdesk** | Google IT Support certified, troubleshooting & debugging mindset, Laboratory Assistant at UIN Maulana Malik Ibrahim Malang | [Certifications](#-certifications) |

---

## ⭐ Featured projects

### 📦 [Paketku di Mana? — Courier Peak-Season Analytics](https://paketku-delta.vercel.app/) · *Forecasting · Operations · CX*
> When does the next parcel peak hit, how much capacity is enough, and which service stage should five Indonesian couriers fix first?

<a href="https://paketku-delta.vercel.app/"><img src="https://raw.githubusercontent.com/TazkiaIkhsanulMaarif/Paketku/main/web/src/app/opengraph-image.png" alt="3D dashboard of a courier network: sorting warehouse, pickup counter, truck hub and recipients' homes" width="640" /></a>

- **Demand forecast** 5–8 weeks ahead: WAPE **7.5%** on 2026 test data vs **27.0%** for seasonal naive
- **Capacity buffer** of +5% cuts simulated cost by **40%** vs naive (assuming a shortage costs 5× idle capacity)
- **Customer complaints:** last mile has the largest share (**35%**), but the gap to app/CS (27%) is not statistically significant
- Self-built dataset: 32,909 Google Play reviews, weekly Google Trends, BPS air cargo, company filings; 2 of 4 pre-registered hypotheses held, all 4 are reported
- `Python` `statsmodels` `scikit-learn` `Power BI` `DAX` `Next.js` · [Live dashboard](https://paketku-delta.vercel.app/) · [Power BI version](https://paketku-delta.vercel.app/powerbi) · [One-page report (PDF, Indonesian)](https://paketku-delta.vercel.app/laporan_1_halaman.pdf) · [Code](https://github.com/TazkiaIkhsanulMaarif/Paketku)

### 🏦 [NusaOps — Banking Operations Simulation](https://nusaops.vercel.app/) · *Risk · Credit · BI*
> 54 national banking KPIs + 4 ML models turned into an interactive operations simulation.
- **Credit risk model** ROC-AUC **0.894** (KS **0.62**) · **Fraud detection** ROC-AUC **0.888** · Churn ROC-AUC 0.854
- KPI framework across 8 domains: financial performance, profitability, credit & risk, digital banking, customers, network, market, fraud
- Choropleth of 38 provinces → drill-down to sub-district operations (queues, agents, Mantri credit process)
- `React` `TypeScript` `Python` `scikit-learn` · [Live demo](https://nusaops.vercel.app/) · [Case study](https://nusaops.vercel.app/studi-kasus)

### 🛒 [Retail Data Warehouse & Sales Forecasting](https://github.com/TazkiaIkhsanulMaarif/Retail-Sales-Forecasting-Rossman-Store) · *BI · Data Engineering*
> End-to-end pipeline for 1,115 stores: raw data → Snowflake star schema → Airflow ETL → forecast → Tableau.
- 14-day sales forecast with **R² 0.954**, MAE 535 per store
- Found Store Type A = **~54% of sales (€3.17B)**; promotions do not consistently lift sales → timing matters more than frequency
- `SQL` `Snowflake` `Apache Airflow` `Python` `Tableau`

### 🚲 [Cyclistic Membership Conversion Analysis](https://github.com/TazkiaIkhsanulMaarif/cyclistic-membership-conversion-analysis) · *Data Analyst*
> 5.6M bike trips analysed to find how to convert casual riders into annual members.
- 7 modular SQL scripts in BigQuery: union → validation → cleaning → feature engineering → EDA → insights
- Casual riders ride **2× longer** (26.4 vs 12.9 min) and peak in summer → seasonal, leisure-focused conversion campaign
- `BigQuery SQL` `Python` `Power BI` `DAX` · [Power BI report](https://app.powerbi.com/reportEmbed?reportId=e4c18ac0-042c-463c-ac3a-6336a0e5ca00&autoAuth=true&ctid=75a8f28a-d996-48b0-8ec0-1b201a5c163e) · [Kaggle notebook](https://www.kaggle.com/code/tazkiaikshanul/cyclistic-bike-share-analysis-2021)

### 🌿 [Bellabeat Leaf Wellness Analysis](https://github.com/TazkiaIkhsanulMaarif/bellabeat-leaf-wellness-analysis) · *Reporting · Excel*
> Smart-device usage data turned into 3 marketing recommendations.
- Users average **7,638 steps/day** (below 8k target); activity peaks Saturday, drops Sunday
- Interactive Excel dashboard + recommendation deck for stakeholders
- `Excel` `Pivot` `Descriptive statistics`

<details>
<summary><b>More projects (systems & applications)</b></summary>

| Project | Type | Stack |
|---|---|---|
| [Warehouse Management System (web)](https://github.com/TazkiaIkhsanulMaarif/Website-Warehouse-Management-System) | Inventory in/out, stock reporting, user login | PHP · MySQL · Bootstrap |
| [Warehouse Management App (mobile)](https://github.com/TazkiaIkhsanulMaarif/Warehouse-Management-Application) | Mobile stock & product tracking | Flutter · Firebase |
| [Employee Selection DSS](https://github.com/TazkiaIkhsanulMaarif/Website-Penentuan-Pegawai-Terbaik-DSS-) | Ranks employees with SAW, WP, TOPSIS & MULTIMOORA | PHP · MySQL |
| [Interactive Portfolio](https://github.com/TazkiaIkhsanulMaarif/WebPortfolio) | Project showcase site | HTML · CSS · JS |

</details>

---

## 🧰 Toolkit

| Area | Tools |
|---|---|
| **Query & data** | SQL (BigQuery, MySQL, Snowflake) · Python (Pandas, NumPy, scikit-learn) · Excel (Power Query, Power Pivot, XLOOKUP, PivotTable) |
| **BI & reporting** | Power BI (DAX) · Tableau · Looker Studio · Google Sheets |
| **Data engineering** | Star schema / dimensional modelling · Apache Airflow · ETL |
| **Risk analytics** | Classification models (ROC-AUC, KS) · fraud & churn scoring · time-series (Holt-Winters) |
| **Systems & IT** | PHP · Flutter · Firebase · Git · Windows/Linux troubleshooting · networking basics |

<p>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white" />
  <img src="https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white" />
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white" />
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Looker_Studio-4285F4?style=flat-square&logo=looker&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
</p>

---

## 📜 Certifications

| Certificate | Issuer | Relevant for |
|---|---|---|
| [Google Data Analytics](https://www.coursera.org/account/accomplishments/specialization/JYSF2Z4FFYPE) | Google · Coursera | Data Analyst |
| [Google Business Intelligence](https://www.coursera.org/account/accomplishments/specialization/4I299LIIY4NK) | Google · Coursera | BI & Reporting |
| [IBM Data Analyst](https://www.coursera.org/account/accomplishments/professional-cert/certificate/U0GIWTV6FA0D) | IBM · Coursera | Data Analyst |
| [Meta Data Analyst](https://www.coursera.org/account/accomplishments/specialization/PBAF1FVJ5EYD) | Meta · Coursera | Data Analyst |
| Google IT Support | Google | IT Support & Helpdesk |
| SQL (Advanced) · Problem Solving (Intermediate) | HackerRank | All analyst roles |

---

## 🤝 How I work

- **Business question first** — every project starts with a stakeholder question and ends with a recommendation, not just a chart.
- **Clean, documented, reproducible** — SQL split into numbered steps, README per project, assumptions stated.
- **Honest about limits** — I call out what the data *cannot* prove (e.g. no customer-level conversion data in Cyclistic; search interest is not parcel volume in Paketku).

<p align="center"><i>"Turning data into insights, and insights into decisions."</i></p>
