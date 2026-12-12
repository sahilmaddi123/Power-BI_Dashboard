# DAX Measures Documentation

All 36 measures live in the `_Measures` table. Grouped by purpose.


## Core KPIs

### Total Trips
Total number of trips (the fact table is pre-aggregated, so trips are summed, not counted).

```dax
Total Trips =
SUM(FactTrips[Trip Count])
```

### Revenue
Total amount charged to passengers, including taxes, tips and surcharges.

```dax
Revenue =
SUM(FactTrips[Total Revenue])
```

### Total Distance (mi)
Sum of trip distance in miles.

```dax
Total Distance (mi) =
SUM(FactTrips[Distance Sum])
```

### Total Duration (min)
Sum of trip duration in minutes.

```dax
Total Duration (min) =
SUM(FactTrips[Duration Sum])
```

### Avg Daily Trips
Average trips per calendar day in the current filter context.

```dax
Avg Daily Trips =
DIVIDE([Total Trips], DISTINCTCOUNT(FactTrips[Date]))
```

### Avg Revenue per Trip
Revenue divided by trips.

```dax
Avg Revenue per Trip =
DIVIDE([Revenue], [Total Trips])
```

### Avg Trip Distance (mi)
Average miles per trip.

```dax
Avg Trip Distance (mi) =
DIVIDE([Total Distance (mi)], [Total Trips])
```

### Avg Trip Duration (min)
Average minutes per trip.

```dax
Avg Trip Duration (min) =
DIVIDE([Total Duration (min)], [Total Trips])
```

### Avg Speed (mph)
Distance divided by duration in hours; a proxy for congestion.

```dax
Avg Speed (mph) =
DIVIDE([Total Distance (mi)], [Total Duration (min)] / 60)
```

### Revenue per Minute
Revenue earned per minute of trip time. The core efficiency metric of the Efficiency page.

```dax
Revenue per Minute =
DIVIDE([Revenue], [Total Duration (min)])
```


## Geography

### Dropoff Revenue
Revenue attributed to the drop-off borough, using the inactive relationship via USERELATIONSHIP.

```dax
Dropoff Revenue =
CALCULATE(
    [Revenue],
    USERELATIONSHIP(FactTrips[Dropoff Borough], DimBorough[Borough])
)
```

### Dropoff Trips
Trips attributed to the drop-off borough, using the inactive relationship.

```dax
Dropoff Trips =
CALCULATE(
    [Total Trips],
    USERELATIONSHIP(FactTrips[Dropoff Borough], DimBorough[Borough])
)
```

### Trip Share %
Share of trips within the current selection (ALLSELECTED denominator).

```dax
Trip Share % =
DIVIDE([Total Trips], CALCULATE([Total Trips], ALLSELECTED()))
```

### Revenue Share %
Share of revenue within the current selection.

```dax
Revenue Share % =
DIVIDE([Revenue], CALCULATE([Revenue], ALLSELECTED()))
```

### Top Revenue Zone (Pickup)
Borough with the highest pickup revenue; "Unknown" excluded. Uses TOPN + MAXX.

```dax
Top Revenue Zone (Pickup) =
VAR Boroughs = FILTER(VALUES(DimBorough[Borough]), DimBorough[Borough] <> "Unknown")
VAR Summary = ADDCOLUMNS(Boroughs, "BoroughRevenue", [Revenue])
RETURN
    MAXX(TOPN(1, Summary, [BoroughRevenue], DESC), DimBorough[Borough])
```

### Top Revenue Zone (Dropoff)
Borough with the highest drop-off revenue; "Unknown" excluded.

```dax
Top Revenue Zone (Dropoff) =
VAR Boroughs = FILTER(VALUES(DimBorough[Borough]), DimBorough[Borough] <> "Unknown")
VAR Summary = ADDCOLUMNS(Boroughs, "BoroughRevenue", [Dropoff Revenue])
RETURN
    MAXX(TOPN(1, Summary, [BoroughRevenue], DESC), DimBorough[Borough])
```

### Top Demand Zone
Borough with the most trips; "Unknown" excluded.

```dax
Top Demand Zone =
VAR Boroughs = FILTER(VALUES(DimBorough[Borough]), DimBorough[Borough] <> "Unknown")
VAR Summary = ADDCOLUMNS(Boroughs, "BoroughTrips", [Total Trips])
RETURN
    MAXX(TOPN(1, Summary, [BoroughTrips], DESC), DimBorough[Borough])
```


## Demand and Efficiency by Hour

### Peak Hour
Hour of day with the most trips.

```dax
Peak Hour =
VAR HourSummary = ADDCOLUMNS(VALUES(DimHour[Hour Label]), "HourTrips", [Total Trips])
RETURN
    MAXX(TOPN(1, HourSummary, [HourTrips], DESC), DimHour[Hour Label])
```

### Peak Hour Trips
Trip volume in the busiest hour.

```dax
Peak Hour Trips =
MAXX(VALUES(DimHour[HourNum]), [Total Trips])
```

### Quietest Hour
Hour of day with the fewest trips.

```dax
Quietest Hour =
VAR HourSummary = ADDCOLUMNS(VALUES(DimHour[Hour Label]), "HourTrips", [Total Trips])
RETURN
    MAXX(TOPN(1, HourSummary, [HourTrips], ASC), DimHour[Hour Label])
```

### Highest-Yield Hour
Hour with the highest revenue per minute.

```dax
Highest-Yield Hour =
VAR HourSummary = ADDCOLUMNS(VALUES(DimHour[Hour Label]), "HourYield", [Revenue per Minute])
RETURN
    MAXX(TOPN(1, HourSummary, [HourYield], DESC), DimHour[Hour Label])
```

### Lowest-Yield Hour
Hour with the lowest revenue per minute.

```dax
Lowest-Yield Hour =
VAR HourSummary = ADDCOLUMNS(VALUES(DimHour[Hour Label]), "HourYield", [Revenue per Minute])
RETURN
    MAXX(TOPN(1, HourSummary, [HourYield], ASC), DimHour[Hour Label])
```

### Yield Index
Revenue per minute relative to the average of the current selection (1.00 = average). Drives the heatmap.

```dax
Yield Index =
DIVIDE([Revenue per Minute], CALCULATE([Revenue per Minute], ALLSELECTED()))
```


## Payments and Tips

### Card Trips
Trips paid by credit card (Payment Type = 1), the only type where tips are recorded.

```dax
Card Trips =
CALCULATE([Total Trips], FactTrips[Payment Type] = 1)
```

### Card Tip %
Card tips as a percentage of card base fares.

```dax
Card Tip % =
DIVIDE(
    CALCULATE(SUM(FactTrips[Tip Sum]), FactTrips[Payment Type] = 1),
    CALCULATE(SUM(FactTrips[Fare Sum]), FactTrips[Payment Type] = 1)
)
```

### Card Tip per Trip
Average tip in dollars per card trip.

```dax
Card Tip per Trip =
DIVIDE(
    CALCULATE(SUM(FactTrips[Tip Sum]), FactTrips[Payment Type] = 1),
    [Card Trips]
)
```

### Card Payment Share %
Card trips as a share of all trips.

```dax
Card Payment Share % =
DIVIDE([Card Trips], [Total Trips])
```

### Dispute / No-Charge %
Share of trips with payment type No Charge or Dispute.

```dax
Dispute / No-Charge % =
DIVIDE(CALCULATE([Total Trips], FactTrips[Payment Type] IN {3, 4}), [Total Trips])
```


## Earnings and Revenue Mix

### Driver Earnings Proxy
Fare + extras + tips. Excludes taxes and pass-through surcharges, so it approximates what drivers earn.

```dax
Driver Earnings Proxy =
SUM(FactTrips[Fare Sum]) + SUM(FactTrips[Extra Sum]) + SUM(FactTrips[Tip Sum])
```

### Earnings Proxy per Trip
Driver earnings proxy per trip.

```dax
Earnings Proxy per Trip =
DIVIDE([Driver Earnings Proxy], [Total Trips])
```

### Earnings Proxy per Minute
Driver earnings proxy per trip minute.

```dax
Earnings Proxy per Minute =
DIVIDE([Driver Earnings Proxy], [Total Duration (min)])
```

### Surcharge Share %
Congestion surcharge plus airport fee as a share of revenue.

```dax
Surcharge Share % =
DIVIDE(SUM(FactTrips[Congestion Surcharge Sum]) + SUM(FactTrips[Airport Fee Sum]), [Revenue])
```

### Component Amount
Disconnected-table pattern: returns the dollar amount for the revenue component selected on the waterfall chart.

```dax
Component Amount =
SWITCH(
    SELECTEDVALUE(DimRevenueComponent[Component]),
    "Base Fare", SUM(FactTrips[Fare Sum]),
    "Extras", SUM(FactTrips[Extra Sum]),
    "Tips", SUM(FactTrips[Tip Sum]),
    "Tolls", SUM(FactTrips[Tolls Sum]),
    "Congestion Surcharge", SUM(FactTrips[Congestion Surcharge Sum]),
    "Airport Fee", SUM(FactTrips[Airport Fee Sum]),
    "MTA Tax and Improvement Surcharge",
        SUM(FactTrips[MTA Tax Sum]) + SUM(FactTrips[Improvement Surcharge Sum]),
    [Revenue]
)
```


## Time Intelligence

### Revenue Prev Month
Revenue for the previous month via DATEADD.

```dax
Revenue Prev Month =
CALCULATE([Revenue], DATEADD(DimDate[Date], -1, MONTH))
```

### Revenue MoM %
Month-over-month revenue growth.

```dax
Revenue MoM % =
DIVIDE([Revenue] - [Revenue Prev Month], [Revenue Prev Month])
```

### Revenue YTD
Year-to-date revenue via TOTALYTD.

```dax
Revenue YTD =
TOTALYTD([Revenue], DimDate[Date])
```


## Techniques demonstrated
- Pre-aggregated fact table design (sums of sums, ratios computed in measures)
- `USERELATIONSHIP` for a role-playing dimension (pickup vs drop-off borough)
- `TOPN` + `MAXX` + `ADDCOLUMNS` for dynamic "top item" cards
- `ALLSELECTED` for share-of-selection and index measures
- `SWITCH` + `SELECTEDVALUE` on a disconnected table (waterfall)
- Time intelligence: `DATEADD`, `TOTALYTD`
- Safe division with `DIVIDE` throughout
