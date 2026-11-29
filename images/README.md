# NYC Yellow Taxi: How Bad Was 2020?

Power BI report on NYC TLC yellow taxi trips, 2019–2020 (1 trip in 500 sample).

## Business questions
- How much did 2020 change trips and revenue?
- Where do trips start and end, and which places lost the most?
- What should the owner remember and do?

## Key finding
Trips fell 71.1% in 2020 (48,791 vs 168,547), reaching a −96.6% drop in April and remaining well below 2019 levels through year-end.

## 1. Data cleaning (Power Query)
| Rule | What it removes | Rows left |
| ----- | ----- | ----- |
| R1 | Pickups outside 2019–2020 (before 1/1/2019 or from 1/1/2021) | 217,908 |
| R2 | Trips where dropoff is earlier than pickup | 217,868 |
| R3 | Negative total_amount rows (refunds/cancellations) | 217,338 |

Also: filled empty payment_type with 5 and RatecodeID with 99, added pickup_date, removed 5 unused columns (14 left).
I kept 0-mile trips because real trips can record 0 miles due to GPS/meter quirks or short/stationary fare events without invalidating the ride.
### Row Count Screenshots (R1, R2, R3)
- **R1 (217,908 rows):** ![S1R1.png](S1R1.png)
- **R2 (217,868 rows):** ![S1R2.png](S1R2.png)
- **R3 (217,338 rows):** ![S1_R3.pngt](S1_R3.png)
- Removed unused columns (`VendorID`, `store_and_fwd_flag`, `extra`, `mta_tax`, `improvement_surcharge`), keeping **14 columns**.
![14 columns remaining in trips](14_columns.png)
### 3. Measures (DAX)
```dax
Trips = COUNTROWS(trips)
Revenue = SUM(trips[total_amount])
Average per Trip = DIVIDE([Revenue], [Trips])
Trips LY = CALCULATE([Trips], SAMEPERIODLASTYEAR('date'[date]))
Trips YoY % = DIVIDE([Trips] - [Trips LY], [Trips LY])
Revenue YTD = TOTALYTD([Revenue], 'date'[date])
% of Trips = DIVIDE([Trips], CALCULATE([Trips], ALLSELECTED(zones[borough])))
Dropoff Trips = CALCULATE([Trips], USERELATIONSHIP(trips[DOLocationID], zones[LocationID]))
Card Tip % =
VAR card = CALCULATETABLE(trips, trips[payment_type] = 1)
RETURN DIVIDE(SUMX(card, trips[tip_amount]), SUMX(card, trips[fare_amount]))
