# Data Model

![Data model](data_model.png)

The model is a **star schema**: one central fact table (`FactTrips`) surrounded by dimension tables, plus a disconnected helper table and a measures table.

## Relationships

| From (one side) | To (many side) | Cardinality | Filter direction | Status |
|---|---|---|---|---|
| DimDate | FactTrips | One to many (1:*) | Single (dimension filters fact) | Active |
| DimHour | FactTrips | One to many (1:*) | Single | Active |
| DimPayment | FactTrips | One to many (1:*) | Single | Active |
| DimBorough | FactTrips | One to many (1:*) | Single | Active (solid line) |
| DimBorough | FactTrips | One to many (1:*) | Single | Inactive (dotted line) |

`DimBorough` connects to `FactTrips` twice, so it acts as a **role-playing dimension** (pickup vs drop-off borough). Only one relationship can be active; the inactive one is activated inside measures when needed.

## Tables

### Fact table
**FactTrips** holds the numeric measures and the keys that link to the dimensions.
- Keys: `Date`, `HourNum`, `Payment Type`, `Pickup Borough`, `Dropoff Borough`
- Additive columns: `Trip Count`, `Distance Sum`, `Duration Sum`, `Fare Sum`, `Extra Sum`, `MTA Tax Sum`, `Tip Sum`, `Tolls Sum`, `Improvement Surcharge Sum`, `Congestion Surcharge Sum`, `Airport Fee Sum`, `Total Revenue`
- Descriptive columns: `Passenger Count`, `Route`, `Hour Text`
- Most columns are hidden from Report view so that users work with measures instead of raw columns.

### Dimension tables
| Table | Columns | Purpose |
|---|---|---|
| DimDate | Date, Day Type, Month, MonthNum, Weekday, WeekdayNum, Year | Calendar slicing; `MonthNum` and `WeekdayNum` are hidden sort columns |
| DimHour | Hour Label, HourNum, Time Band, Time Band Order | Hour-of-day analysis and time bands; `Time Band Order` is a hidden sort column |
| DimPayment | Payment Name, Payment Type, Tip Recorded | Payment method labels |
| DimBorough | Borough | Pickup and drop-off geography |

### Supporting tables
| Table | Purpose |
|---|---|
| DimRevenueComponent (Component, Order) | Disconnected table with no relationship to the fact table; it supplies the revenue components shown in the waterfall chart |
| _Measures | Holds all DAX measures in one place (see [DAX_Measures.md](DAX_Measures.md)); its placeholder `Column1` is hidden |

## Design notes
- Star schema keeps filters flowing one way, from dimensions to the fact table, which keeps measures predictable and performance good.
- Surrogate sort columns (`MonthNum`, `WeekdayNum`, `Time Band Order`) make months, weekdays and time bands sort logically rather than alphabetically.
- Hiding fact columns and keeping measures in a dedicated table gives report users a clean field list.
- A disconnected table plus a measure is used for the waterfall, because the components are columns of the fact table rather than rows.
