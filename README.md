# Tata-Retail-PowerBI-Dashboard_
End-to-end Power BI executive dashboard analyzing 541,900+ online retail transactions. Includes Power Query data cleaning, seasonal revenue trends, top customer concentration, and international market expansion insights (Tata Group Forage Simulation).# Retail Executive Revenue & Expansion Analysis (Power BI)

## 📌 Project Overview
This project was completed as part of the **Tata Group Data Visualisation: Empowering Business with Effective Insights** job simulation. Acting as a Business Data Analyst, I analyzed over 541,900 online retail transactions (Dec 2010 – Dec 2011) to answer four strategic questions posed by the CEO and CMO regarding revenue seasonality, international market expansion, and customer retention.

---

## 🧹 Data Cleaning & Preparation (Power Query)
Before building visuals, the raw dataset (`Online Retail.xlsx`, 541,909 rows) was audited and cleaned in Power Query:
* **Removed Cancelled Orders & Returns:** Filtered out rows where `Quantity < 1` (including credit transactions with `InvoiceNo` starting with `C`).
* **Removed Invalid Pricing:** Excluded administrative/zero-price rows where `UnitPrice <= $0`.
* **Calculated Revenue:** Created a `Revenue` column (`Quantity * UnitPrice`).
* **Final Verified Dataset:** **530,104 valid transactions** totaling **£10.67M** in revenue across **5.59M units sold**.

---

## 📊 Key Executive Insights

1. **2011 Monthly Revenue Trend (CEO)**
   * Sales remain steady from January to August (£524K–£771K/month) before surging in Q4: **£1.06M in September**, **£1.15M in October**, and peaking at **£1.51M in November** (~38% of annual revenue).
   * *Context Note:* December 2011 (£639K) reflects partial data ending on December 9th.

2. **Top 10 International Markets Excluding UK (CEO & CMO)**
   * The UK accounts for **84.6% (£9.03M)** of total revenue, leaving **15.4% (£1.64M)** across 37 international markets.
   * Top international revenue drivers: **Netherlands (£285K)**, **Ireland (£283K)**, **Germany (£229K)**, **France (£210K)**, and **Australia (£139K)**.
   * Buyers in the Netherlands show an average order value over **£3,000** (vs. ~£500 in the UK/Germany), indicating high-volume B2B wholesale purchasing.

3. **Top 10 Revenue-Generating Customers (CMO)**
   * The top 10 identified customers generate **£1.54M** (**17.3%** of all tracked customer revenue).
   * **Customer ID 14646** (Netherlands) alone contributes **£280K** across 73 orders—representing nearly all Dutch revenue.

4. **Global Unit Demand Map (CEO)**
   * Beyond core Western Europe, strong organic unit demand appears in **Australia (~84K units)**, **Sweden (~36K units)**, and **Switzerland (~30K units)** without localized marketing.

---

## 💡 Strategic Recommendations
* **Supply Chain Readiness:** Scale inventory procurement and warehouse capacity by August to prevent stockouts ahead of the Q4 peak, and run targeted Q1 promotions to lift February/April baselines.
* **VIP B2B Retention:** Launch a dedicated loyalty tier with volume incentives and priority fulfillment for the top 10 accounts to protect the 17.3% revenue concentration.
* **European Diversification:** Establish regional logistics partnerships in Benelux and Germany to scale proven B2B wholesale demand and reduce the 84.6% reliance on the UK market.

---

## 🛠 Tools Used
* **Microsoft Power BI Desktop** (Power Query, Data Modeling, Interactive Visualizations)
* **Microsoft Excel** (Initial Data Exploration)
* ## Dashboard Visuals
![Chart 1](retailBI1.JPG)
![Chart 2](retailBI2.JPG)
![Chart 3](retailBI3.JPG)
![Chart 4](retailBI4.JPG)
