# Real Estate Sales Dashboard (Power BI)

> **TL;DR:** A 3-page Power BI dashboard built on a **star schema** with DAX measures (market share with `CALCULATE`/`REMOVEFILTERS`, YTD, YoY with `SAMEPERIODLASTYEAR`) and a customer cohort matrix. It analyzes **$6.01B in revenue across 8,500 property sales** and shows that 2024 growth came from repeat customers while new-customer acquisition fell sharply.

*Educational project (TripleTen Data Analyst Bootcamp) with practice datasets.*

## 🎯 Business problem
A real estate company needed an executive dashboard to understand growth, profitability and customer behavior: which property types, channels and customer segments drive revenue, and whether customers buy again.

## 🧱 Data model
Star schema with one-to-many relationships and single-direction filtering:
- **Fact:** `hecho_ventas_propiedades` (sales transactions)
- **Dimensions:** `dim_clientes`, `dim_propiedades`, `dim_fecha`
- `dim_fecha` was built in DAX with `CALENDAR` + `ADDCOLUMNS` (year, month, month number, YYYY-MM).

![Data model](images/data_model.png)

## 📐 Key DAX measures
- **Base:** Total Revenue, Sales Count, Average Ticket, Total Commission
- **Share of revenue (%)** by property type, channel and customer segment, using `CALCULATE` + `REMOVEFILTERS`
- **Time intelligence:** YTD, prior year (`SAMEPERIODLASTYEAR`), YoY growth
- **Cohort columns:** first purchase date, cohort month and sale month

## 📊 Dashboard pages
**1. Executive overview:** KPIs, monthly revenue trend, revenue by city and YoY growth.

![Overview](images/overview.png)

**2. Commercial analysis:** revenue by property type, channel and buyer segment, plus a conditional-format table (type × channel).

![Commercial analysis](images/commercial_analysis.png)

**3. Cohort analysis:** sales by first-purchase month (rows) and sale month (columns).

![Cohort matrix](images/cohort_matrix.png)

## 💡 Key findings
- **Total revenue:** $6.01B from **8,500 sales** (2023–2024), with an average ticket of **$707K** and $200.6M in commissions (3.3% of revenue).
- **Growth:** sales rose **+10.1% YoY** (4,045 → 4,455) and revenue **+11.1%** (2024 vs. 2023).
- **Seasonality:** revenue peaks in **March–April** and **September–November** (~$300–358M/month) and dips in **January, June–August and December** (~$163–213M). The pattern repeats in both years.
- **Growth came from existing customers:**
  - Sales made in a customer's first-purchase month fell **68%** (2,495 in 2023 → 803 in 2024).
  - Repeat sales more than doubled (1,550 → 3,652).
  - Overall, **61% of all sales happen after the cohort month**.
- **Brokers drive 73% of revenue** ($4.38B vs. $1.63B direct). Average tickets are similar across channels within each property type.
- **Commercial properties** have the highest ticket (~$1.8M) and **apartments** the lowest (~$360K). **Houses** lead revenue ($2.24B).
- Revenue is concentrated in two cities: **Mexico City ($3.24B)** and **Bogotá ($2.77B)**.

## ✅ Recommendations
- **Rebuild new-customer acquisition:** this is the main risk to sustaining growth once repeat demand slows.
- **Formalize a retention/referral program** around the existing customer base, which is driving current growth.
- **Protect the broker channel**, given its share of revenue and the related commission cost.

## ⚠️ Notes & limitations
- Practice dataset. The cohort matrix counts **sales**, not unique customers, so it measures repeat activity rather than customer retention rate.
- The 2024 cohorts have a shorter observation window (right-censoring).

## 🛠️ Tools
Power BI · Power Query · DAX · data modeling (star schema)

📎 `.pbix` file: [add link or upload to this repo]

---
**Author:** Marcos Sánchez · [LinkedIn](https://www.linkedin.com/in/marc-sanchez-moreno/)
