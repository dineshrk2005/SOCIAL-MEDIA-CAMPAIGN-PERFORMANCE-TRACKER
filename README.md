# 📊 Social Media Campaign Analytics Dashboard  

## 📌 Project Overview  
This project is part of my **Data Analytics Internship**, where I designed and built a **3-page interactive Power BI dashboard** to analyze **social media campaign performance**.  
The dashboard provides insights into ad spend, impressions, clicks, conversions, CTR, CPC, ROI, and ROAS.  

---

## 🗂️ Dataset  
- File: `task2_social_media.csv`  
- Columns Used:  
  - `Campaign`  
  - `Platform`  
  - `Spend`  
  - `Impressions`  
  - `Clicks`  
  - `Conversions`  
  - `Revenue`  
  - `Date`  

### 🧹 Data Cleaning  
1. Removed duplicates.  
2. Standardized column names.  
3. Handled missing values.  
4. Created calculated measures in **DAX**:  
   - **CTR** = `DIVIDE([Total Clicks], [Total Impressions], 0)`  
   - **CPC** = `DIVIDE([Total Spend], [Total Clicks], 0)`  
   - **Conversion Rate** = `DIVIDE([Total Conversions], [Total Clicks], 0)`  
   - **ROAS** = `DIVIDE([Total Revenue], [Total Spend], 0)`  

---

## 📄 Dashboard Pages  

### 🔹 **Page 1 – Campaign Overview**  
- KPI Cards: Total Spend, Total Impressions, Total Clicks, Total Conversions.  
- Donut Chart: Total Spend by Platform.  
- Bar Chart: Spend vs Revenue by Campaign.  
- Line Chart: CTR Trend by Date.  
- Table: Campaign-wise breakdown with Spend, Impressions, Clicks, CTR, CPC, ROAS.  

---

### 🔹 **Page 2 – Deep Dive & Insights**  
- KPI Cards: ROI, CPC, Approved Conversions.  
- Bar Chart: ROI, CPC, Spend by Campaign ID.  
- Line Chart: Clicks vs Conversions by Day.  
- Column Chart: Approved Conversions by Interest.  
- Table: Campaign-level deep dive.  

---

### 🔹 **Page 3 – Advanced Analysis**  
- KPI Cards: CTR %, ROAS, Engagement Rate.  
- Bar Chart: Spend & CPC by Campaign.  
- Line/Combo Chart: Clicks & Conversions by Year.  
- Scatter Plot: Spend vs Conversions (size = ROI, color = Campaign).  
- Matrix: ROI by Campaign and Platform.  

---

## 🎨 Design & Alignment  
- Color Theme:  
  - Blue (#007ACC) → Clicks  
  - Green (#28A745) → Conversions  
  - Orange (#FF9900) → Spend  
- Layout:  
  - KPIs aligned at the top.  
  - Charts side by side in middle.  
  - Tables at the bottom.  

---

## 🚀 How to Run  
1. Open **Power BI Desktop**.  
2. Load dataset: `task2_social_media.csv`.  
3. Copy and paste DAX measures (given above).  
4. Build visuals as described in each page.  

---

## 📌 Key Insights  
- CTR peaks during festive campaigns.  
- Instagram ads had higher conversions compared to Facebook.  
- ROI is strongly correlated with CPC optimization.  


