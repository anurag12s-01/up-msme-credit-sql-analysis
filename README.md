# 🏦 UP MSME Credit Gap & NPA Risk Analysis — SQL Business Intelligence Case Study

> **Author:** Anurag Singh | [LinkedIn](https://linkedin.com/in/anuragsingh04)  
> **Tools:** Python, SQLite, SQL (15 business queries), Pandas, Matplotlib, Seaborn  
> **Domain:** BFSI Analytics | Credit Risk | Business Intelligence | MSME Finance

---

## 🎯 Problem Statement

Uttar Pradesh has **~90 lakh MSMEs** — the highest in India — yet formal credit penetration remains critically low. The leather belt (Kanpur/Agra), textile clusters (Varanasi/Meerut), and food processing hubs (Lucknow/Bareilly) employ ~2.5 Cr people but face an estimated **cumulative credit gap of ₹1.8 lakh Crore** (RBI MSME Credit Survey 2024).

This project simulates a **bank's MSME portfolio analytics** — building a 25,000-loan SQLite database and answering 15 business-grade SQL questions for the credit risk and strategy teams.

---

## 📊 SQL Queries Covered

| # | Query | Business Question |
|---|-------|-------------------|
| Q1 | District NPA Rate | Which districts are highest-risk? |
| Q2 | Credit Gap by District | Where is demand unmet? |
| Q3 | Sector NPA + Disbursement | Which sectors are riskiest/highest volume? |
| Q4 | Loan Size Band NPA | Do micro-loans default more? |
| Q5 | Business Vintage NPA | Do newer businesses default more? |
| Q6 | Monthly Seasonality | Are there festival disbursement spikes? |
| Q7 | Collateral vs NPA | What collateral types perform best? |
| Q8 | Expansion Opportunity Score | Where should new branches open? |
| Q9 | YoY Credit Growth | Which sectors are growing fastest? |
| Q10 | Gender Analysis | Do women-led MSMEs outperform? |
| Q11 | Interest Rate Band NPA | Higher rates = higher default? |
| Q12 | Underserved Segments | Low NPA + low penetration = opportunity |

---

## 📊 Outputs

| File | Description |
|------|-------------|
| `chart1_district_npa_gap.png` | District NPA ranking + Credit gap dual-axis |
| `chart2_sector_collateral.png` | Sector risk profiling + Collateral type comparison |
| `chart3_yoy_growth_heatmap.png` | YoY disbursement heatmap by sector |
| `up_msme_credit.db` | SQLite database (25,000 loans) |
| `q*.csv` | Individual query results |

---

## 🔑 Key Findings

1. **Gorakhpur (16.8%)** and **Allahabad (15.5%)** are highest-NPA districts — need enhanced credit scoring, not blanket rejection
2. **Lucknow** has the largest credit gap (₹9,800Cr demand vs 38% penetration) — #1 priority for new products
3. **IT & Digital Services** segment: lowest NPA + fastest growing — most attractive for unsecured lending
4. **Handicrafts & Brass** (highest NPA at 17%+) combined with **Clean/Unsecured collateral** is the riskiest portfolio combination
5. **Women-promoted MSMEs show ~2-3% lower NPA** than male-led, yet receive <30% of total credit — strong business case for women MSME products
6. **Startup (<2yr) businesses default 38% more** than mature businesses — suggest extended scrutiny for new MUDRA applicants

---

## 🚀 How to Run

```bash
pip install pandas numpy matplotlib seaborn
python up_msme_credit_analysis.py
```

No external database needed — SQLite is built-in to Python.

---

## 📁 Data Sources (Calibrated Synthetic)

- RBI MSME Credit Data & District-wise Deployment 2024
- SIDBI MSME Pulse Report Q3 FY2024–25
- UP MSME & Export Promotion Policy 2022
- CRISIL MSME NPA Tracker 2024
- Census 2011 UP District Population Data

---

## 💡 Business Applications

| Use Case | Analyst Role |
|----------|-------------|
| Credit risk scoring model input | Credit Risk Analyst |
| Branch expansion prioritisation | Strategy Analyst / BA |
| Portfolio stress testing | Risk Analyst |
| Women MSME product design | Product BA |
| Regulatory reporting (RBI MSME returns) | Compliance Analyst |
