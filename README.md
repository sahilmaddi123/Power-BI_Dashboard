CityRide Taxi Services: Power BI Dashboard

An interactive 5-page Power BI report analysing 39.4M NYC yellow-taxi trips and $1.12B of revenue (2024) to show where demand, revenue and driver earning potential are concentrated, and where operations could improve.

Business questions
How is CityRide performing overall, and where does revenue come from?
When is demand highest and lowest?
Which boroughs and routes are worth the most?
What drives revenue and tipping?
When and where is driver time most and least productive?

Report pages
Page	Focus
1. Overview	Trips, revenue, revenue per trip, tip rate, peak hour, monthly trend, payment mix, recommendations
2. Demand	Trips by hour, weekday, daily trend, hour x weekday matrix
3. Geography	Pickup vs drop-off revenue by borough, top routes, route table
4. Revenue & Tips	Revenue waterfall (fare to surcharges), card tip rate by hour, borough and group size
5. Efficiency	Revenue per minute by hour and borough, average speed, yield heatmap

All pages share slicers for Month, Day Type, Pickup Borough and Payment Type.

Key insights (full detail in docs/Business_Insights.md)
Manhattan = volume, Queens = value: Manhattan has 88.9% of trips at about $24 each; Queens has 9.1% of trips but 23.3% of revenue at about $73 per trip.
Demand peaks at 18:00 (7.1% of trips) on weekdays and weekends; overnight is only 7.9% of volume.
Time earns most overnight: $2.03 revenue per minute overnight vs $1.55 midday; Queens pickups earn $1.96 per minute vs $0.96 in the Bronx.
Tipping depends on hour and borough, not group size: card tips average 22.1%, peak at 18:00, but Brooklyn (5.5%) and Bronx (1.1%) are anomalously low.
Long routes punch above their weight: Queens to Manhattan is 5.4% of trips but 15.5% of revenue.

Data model
Star schema with a pre-aggregated fact table (FactTrips, 921K rows), calendar, hour, borough and payment dimensions, and a disconnected table for the revenue waterfall. Borough is a role-playing dimension (active pickup, inactive drop-off). See docs/Data_Model.md.

DAX highlights (36 measures, see docs/DAX_Measures.md)
USERELATIONSHIP for drop-off analysis
TOPN / MAXX dynamic "top zone" and "peak hour" cards
ALLSELECTED share and yield-index measures
SWITCH + SELECTEDVALUE on a disconnected table
DATEADD / TOTALYTD time intelligence

Tools and skills
Power BI Desktop, Power Query (M), DAX, star-schema modelling, dashboard design and storytelling.

Data
NYC Yellow Taxi Trips 2024 (aggregated), Kaggle, CC0. The source CSV is not included in this repo; the PBIX contains the loaded data. The query points to a local CSV path, so to refresh, update the source path in Power Query.

How to open
Download CityRide_Taxi_Services.pbix
Open in Power BI Desktop (free)

Limitations
Revenue includes taxes and pass-through surcharges, so it is not driver income.
Revenue per minute ignores idle time and costs.
Cash tips are recorded as zero, so tip rates reflect card payments only.

Author
Sahil Maddi | www.linkedin.com/in/sahilmaddi7 | sahilmaddi69@gmail.com
