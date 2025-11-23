# 📊 Google Ads Marketing Campaign Performance Analysis

This project analyzes real-world style Google Ads data to understand how different campaigns, keywords, and devices impact clicks, conversions, cost efficiency, and revenue.  
The dataset was intentionally unclean, making it a realistic example of how marketing data looks before proper analysis.

The goal of this project was to calculate core marketing KPIs, identify performance gaps, and suggest actionable optimizations to improve return on ad spend (ROAS).

---

## 🎯 Objective
To evaluate Google Ads campaign performance using key metrics such as CTR, CPC, CPA, CPM, Conversion Rate, and ROAS, and identify which campaigns and devices are delivering the strongest results.

---

## 🗂 Dataset
**File:** `GoogleAds.csv`  
**Rows:** 2600  
**Columns:** 13  

The data includes:
- Campaign Names  
- Impressions  
- Clicks  
- Cost (currency formatted)  
- Leads  
- Conversions  
- Sale Amount  
- Ad Dates (multiple formats)  
- Device & Location  
- Keywords  

---

## 🛠 Tools Used
- **Python (Pandas, Matplotlib)**  
- **Google Colab**  
- **Data Cleaning + Preprocessing**  
- **KPI Calculations**  
- **Exploratory Data Analysis (EDA)**  

---

## 📌 Key Marketing KPIs Calculated
- **CTR** (Click Through Rate)  
- **CPC** (Cost Per Click)  
- **CPA** (Cost Per Acquisition)  
- **CPM** (Cost Per 1000 Impressions)  
- **ROAS** (Return On Ad Spend)  
- **Conversion Rate**  

---

## 📈 Analysis Performed
### ✔ Campaign-wise Clicks & Impressions  
To evaluate interest and visibility.

### ✔ Cost vs Revenue Comparison  
To identify profitable vs. non-profitable campaigns.

### ✔ ROAS by Device  
To understand device-level profitability.

### ✔ Keyword & Location Cleanup  
Standardizing text for accurate grouping.

---

## 🔍 Key Insights
- **Desktop traffic delivers the highest ROAS**, suggesting budget should shift more toward desktop devices.  
- **Some campaigns generate strong impressions but weak conversions**, likely due to broad/low-intent keywords.  
- **A few keywords consume cost without conversions**, indicating they should be paused or added as negative keywords.  
- **High-performing campaigns exist and should be scaled** to maximize return.  
- **Data inconsistencies highlight the importance of cleaning marketing data** before analysis.

---

## ✅ Conclusion
This project demonstrates the complete workflow of a Digital Marketing Analyst:
- Cleaning messy ad data  
- Calculating marketing performance metrics  
- Visualizing campaign trends  
- Drawing actionable insights  
- Recommending budget and targeting optimizations  

It represents the type of analysis used in real paid advertising teams to improve campaign ROI.

---

## 📁 Project Files
- `GoogleAds.csv` – Raw dataset  
- `Marketing_Analysis.ipynb` – Full Python notebook  
- `README.md` – Project documentation  



