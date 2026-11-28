# 🚕 NYC Taxi Analytics Dashboard (SQL & Power BI)

## 📌 Project Overview
An end-to-end data analysis project designed to explore New York City taxi trip data, analyze revenue patterns, track peak demand hours, and extract actionable insights using **SQL** and **Microsoft Power BI**.

## 🛠️ Tools & Technologies
* **Data Querying & Preparation:** SQL / Google BigQuery
* **Data Visualization & BI:** Microsoft Power BI
* **Data Modeling:** Star Schema & DAX Measures

## 🔍 SQL Data Preparation & Analysis
Used SQL to clean raw trip records and aggregate key performance metrics for Power BI:

```sql
-- 1. Total Trips & Revenue by Payment Type
SELECT 
    payment_type, 
    COUNT(*) AS total_trips,
    ROUND(SUM(total_amount), 2) AS total_revenue
FROM nyc_taxi.trips
GROUP BY payment_type
ORDER BY total_trips DESC;

-- 2. Peak Pickup Hours Analysis
SELECT 
    EXTRACT(HOUR FROM pickup_datetime) AS pickup_hour, 
    COUNT(*) AS trip_count
FROM nyc_taxi.trips
GROUP BY pickup_hour
ORDER BY trip_count DESC;
```

## 📈 Dashboard Preview

![Dashboard 1](T1.png)
![Dashboard 2](T2.png)
![Dashboard 3](T3.png)
## 💡 Key Insights
* **Peak Demand Hours:** Identified the busiest pickup hours and high-traffic zones across NYC to optimize fleet availability.
* **Revenue & Tipping Patterns:** Compared payment methods (Credit Card vs. Cash) and analyzed average tip percentages relative to trip distance.
* **Trip Duration & Distance:** Monitored seasonal and daily variations in trip lengths and fare amounts.

## 📂 Dataset Files
The processed dataset and Power BI report file (`NYC-Taxi-Analytics.pbix`) used for this analytics dashboard are included in this repository.
