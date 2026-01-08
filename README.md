# 📊 E-commerce Performance Analysis: Olist Case Study (Brazil)

## 📋 Project Overview
This project provides a comprehensive analysis of the Olist dataset, the largest e-commerce marketplace platform in Brazil. The primary objective is to extract strategic insights regarding consumer behavior and operational performance to support data-driven decision-making.

**Core Problem:** How can we optimize customer retention and marketing efficiency using transactional data?

---

## 🚀 Technical Skills Applied
- **Language:** Python (3.x)
- **Data Manipulation:** Pandas (Complex joins, aggregations, data cleaning)
- **Data Analysis:** Full profiling, missing value handling, and outlier detection.
- **Customer Segmentation:** Implementation of the **RFM Model** (Recency, Frequency, Monetary).
- **Visualization:** Matplotlib & Seaborn (Seasonality analysis, geographic distribution).

---

## 🛠️ Project Workflow

### 1. Data Cleaning & Preparation (ETL)
- Merged multiple data sources (Orders, Payments, Customers).
- Handled missing values (3% missing in delivery dates).
- Filtered anomalous transactions (Payments > €5,000 and zero-value payments).
- Performed time-series conversion and feature extraction (Hour, Day, Month).

### 2. Exploratory Data Analysis & KPIs
- **Average Order Value (AOV):** Calculated at **€105** post-cleaning.
- **Geographic Insights:** Identified **Sao Paulo** as the primary revenue hub.
- **Seasonality:** Identified a massive sales peak in **November** (Black Friday).
- **Hourly Behavior:** Detected a daily activity peak at **4:00 PM (16:00)**.

### 3. RFM Segmentation
Analysis revealed that the vast majority of customers have a **Purchase Frequency of 1**, highlighting a significant challenge in customer retention for the platform.

---

## 📈 Visual Results
*Note: The charts included in the notebook display:*
1. Top 10 cities by Total Revenue.
2. Distribution of orders by hour of the day.
3. Monthly Revenue trends (Seasonality).

---

## 💡 Strategic Recommendations
1. **Retention Strategy:** Launch post-purchase retargeting campaigns to increase purchase frequency (currently stagnant at 1).
2. **Marketing Optimization:** Concentrate advertising budget between 2:00 PM and 5:00 PM to maximize conversion rates.
3. **Logistics Efficiency:** Optimize delivery lead times to the Sao Paulo region to improve overall customer satisfaction and encourage repeat purchases.

---

## 📁 Repository Structure
- `Analyst.ipynb`: Full Jupyter Notebook containing code and visualizations.
- `README.md`: Project presentation and summary.
- `datasets/`: Folder containing CSV files (optional based on file size).