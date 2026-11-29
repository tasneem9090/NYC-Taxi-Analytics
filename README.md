# 🚕 NYC Taxi Analytics Dashboard (SQL & Power BI)

## 📌 Project Overview
An end-to-end data analysis project designed to explore New York City taxi trip data, analyze revenue patterns, track peak demand hours, and extract actionable insights using **SQL** and **Microsoft Power BI**.

## 🛠️ Tools & Technologies
* **Data Querying & Preparation:** SQL / Google BigQuery
* **Data Visualization & BI:** Microsoft Power BI
* **Data Modeling:** Star Schema & DAX Measures
## 📊 2019–2020 YoY Impact & Sample Note (1 in 500)
- **Data Sample:** Built on a fixed **1-in-500 sample** of NYC TLC Yellow Taxi trip records (`2019–2020`). Real-world trip and revenue totals are roughly **500x** the sample figures, and cash tips are not recorded in TLC data.
- **Report Pages:**
  - **Overview:** Tracks overall trip volume, revenue, average fare per trip, YoY change (`Trips YoY %`), monthly trend vs. prior year (`Trips LY`), payment methods, cumulative `Revenue YTD`, and `Card Tip %`.
  - **Places:** Compares pickup boroughs (with `% of Trips`), Top 10 pickup and dropoff zones (`Dropoff Trips` via inactive `DOLocationID` relationship + `USERELATIONSHIP`), and airport pickups.
  - **Story:** Highlights the 2020 drop, monthly recovery trajectory, and hardest-hit locations alongside next steps for fleet planning.
- **Key DAX Measures:** `Trips`, `Revenue`, `Average per Trip`, `Trips LY`, `Trips YoY %`, `Revenue YTD`, `% of Trips`, `Dropoff Trips`, and `Card Tip %`.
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
### 🎯 Owner Takeaway & Next Step (2019–2020 Sample)
- **Key Finding:** Yellow taxi trips fell **−71.1%** YoY in 2020 (from **168,547** to **48,791** in the sample), dropping as low as **−96.6%** in April 2020 while remaining heavily concentrated in Manhattan.
- **Recommended Action:** Align fleet availability with higher-recovery demand zones and monitor revenue per trip alongside trip volume, keeping in mind that figures represent a **1-in-500** sample and exclude unrecorded cash tips.
- 
## 📂 Dataset Files
The processed dataset and Power BI report file (`NYC-Taxi-Analytics.pbix`) used for this analytics dashboard are included in this repository.
### 🧩 Data Model & Relationships
![Data Model Relationships](images/model_relationships.png)
- **Active relationships:** `trips[pickup_date]` → `dates[date]`, `trips[PULocationID]` → `zones[LocationID]`, `trips[payment_type]` → `payment_types[payment_type]`, `trips[RatecodeID]` → `rate_codes[RatecodeID]` (Many-to-One, Single direction).
- **Inactive relationship:** `trips[DOLocationID]` → `zones[LocationID]` (activated inside `Dropoff Trips` via `USERELATIONSHIP`).
