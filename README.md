# 📦 DTDC Logistics Analysis Report

Analysis of DTDC Logistics focusing on customer behavior, price optimization, delivery performance, and operational efficiency. The project identifies demand patterns, evaluates pricing strategies, analyzes on-time delivery metrics, and uncovers operational bottlenecks to improve service quality, cost efficiency, and overall profitability.

---

## 📌 Introduction

This report analyzes DTDC delivery data to:

- Identify key **cost drivers**
- Assess the impact of **risk surcharges**
- Compare **delivery modes** by cost and speed
- Improve operational and revenue decision-making

---

## 🎯 Objectives

- 📊 Determine what makes deliveries cost more or less  
- 💰 Measure how much risk surcharge impacts total billing  
- 🚚 Compare delivery options (Air, Surface, Express)  
- ⏱️ Identify patterns that improve delivery speed  
- 📈 Understand revenue-driving factors  

---

## 🔎 Scope

This study analyzes DTDC shipment records including:

- Delivery Modes  
- Distance  
- Weight Metrics  
- Tariffs  
- Risk Surcharges  
- Total Cost  

⚠️ Note: External factors such as seasonality and unexpected delays are not included.

---

# 📂 Dataset Overview

| Metric | Value |
|--------|-------|
| 📄 Total Rows | 49,639 |
| 🧾 Columns | 42 (43 after cleaning) |
| 📌 Data Source | DTDC Dataset Generator |

---

## 🧱 Key Columns

- 👤 Customer Name  
- 🌍 Origin  
- 📍 Destination  
- ⚖️ Consignment Weight (kg)  
- 🚚 Delivery Mode (Air / Surface / Express)  
- ⚠️ Risk Type  
- 💵 Risk Surcharge  
- 📦 Base Freight  
- 🏷️ Tariff Type  
- ➕ Other Charges  
- 💳 Total Cost  
- 📅 Shipment Date  
- ⚖️ Actual / Volumetric / Chargeable Weight  
- 📞 Recipient Phone  
- 🛠️ Value Added Services (VAS)

---

# 🧹 Data Cleaning Process

### ✔ Missing Values
Used:
df.isna().sum() 
### ✔ Duplicate Check
Used:
df.duplicated().sum()
✅ No duplicates found.
✔ Data Type Validation

Reviewed column formats

Converted necessary fields to correct types

🧾 Final Cleaned Dataset

49,639 rows × 43 columns

## 📊 Exploratory Data Analysis (EDA)
###💰 Revenue Analysis
💵 Total Revenue	₹25.2 Million
📊 Average Tariff	₹440.85
📦 Avg Revenue per Shipment	₹508

### 🚚 Revenue by Delivery Mode
<img width="883" height="308" alt="image" src="https://github.com/user-attachments/assets/46a41a80-903f-4fb9-a0b6-4e4819a4f8b5" />

## 🚀 Operational Efficiency

⏱️ Average Delivery Time: ~3 Days

✅ 51% of shipments met average delivery time

### 📍 Busiest Routes:

Srinagar → Kochi

Jamshedpur → Hyderabad

Ahmedabad → Aurangabad

### 🚚 Most Preferred Mode: Surface

## 📈 Top Performance Metrics

### 🛣️ Highest Revenue Route:
Srinagar → Kochi (₹35,758)

### 🏢 Top Customers:

Keer PLC – ₹7,019

Kala Group – ₹6,307

Chana Inc – ₹5,950

### 💳 Most Frequent Payment Mode:

60% prefer Cash

🛠️ Value Added Services:

60% prefer COD

20% choose No VAS

## 💡 Cost Efficiency Analysis
### Delivery Mode	Avg Cost
✈️ Air Cargo	₹570
⚡ Express	₹728
🚚 Surface	₹413

⚖️ Average Cost per Kg: ₹65.8

## 🔍 Key Insights
1️⃣ Financial Performance

Total revenue reached ₹25.2M

Surface contributes nearly half of revenue

Average shipment generates ₹508

2️⃣ Delivery Performance

3-day average delivery benchmark

Nearly half of shipments exceed optimal time

3️⃣ Cost Optimization

Surface is the most cost-efficient mode

Express is the most expensive option

4️⃣ Customer Behavior

COD dominates payment preference

Strong concentration of revenue among top customers

## 🧠 Strategic Recommendations
### 💰 Reduce Costs:

Shift non-urgent deliveries to Surface (₹413)

Negotiate bulk pricing for Express & Air Cargo

### 📈 Increase Revenue:

Expand capacity on high-performing routes (Srinagar–Kochi)

Optimize pricing strategy on high-demand corridors

### ⏱ Improve Delivery Speed:

Investigate causes of delay (49%)

Improve pickup scheduling & last-mile coordination

### 💳 Align With Customer Preferences:

Strengthen COD infrastructure

Introduce incentives for VAS adoption

### ⚠ Manage Risk Surcharges:

Monitor high-risk shipments

Use insured & secure routing strategies

## 📌 Conclusion

This analysis highlights:

Surface as the most efficient cost-to-revenue mode

Strong revenue concentration in specific routes

Operational gaps in delivery timing

Clear customer preference patterns

Strategic optimization across routing, pricing, and delivery modes can significantly enhance profitability and operational efficiency.
