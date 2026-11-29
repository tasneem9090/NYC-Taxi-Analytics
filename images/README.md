# NYC Yellow Taxi: How Bad Was 2020?

Power BI report on NYC TLC yellow taxi trips, 2019–2020 (1 trip in 500 sample).

## Business questions
- How much did 2020 change trips and revenue?
- Where do trips start and end, and which places lost the most?
- What should the owner remember and do?

## Key finding
Trips fell 71.1% in 2020 (48,791 vs 168,547). ___ (your sentence for the story)

## What I did
### 1. Data cleaning (Power Query)
| Rule | What it removes | Rows left |
|---|---|---|


Also: filled empty payment_type with 5 and RatecodeID with 99, added pickup_date, removed 5 unused columns (14 left).
I kept 0-mile trips because ___ .

![Power Query steps](YOUR_POWER_QUERY_IMAGE.png)

### 2. Data model
Star model: trips linked to dates, zones, payment_types and rate_codes.
The dropoff relationship is inactive and used only through USERELATIONSHIP.

![Model](YOUR_MODEL_IMAGE.png)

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
