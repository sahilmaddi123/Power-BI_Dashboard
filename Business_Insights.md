# 5 Business Insights

Figures are for full-year 2024 (39.4M trips, $1.12B revenue) and were computed from the model's underlying data.

## 1. Manhattan drives volume, Queens drives value
Manhattan accounts for **88.9% of trips** and 74.5% of revenue, but averages only about **$24 per trip**. Queens pickups are just 9.1% of trips yet generate **23.3% of revenue at about $73 per trip**, roughly three times Manhattan. The business depends on short, high-frequency Manhattan hops, while Queens trips (airport and long-distance) punch far above their weight.

## 2. Demand peaks at 18:00, and the evening is the busiest window
Trips peak at **18:00 (7.1% of daily volume, 2.8M trips)**, on both weekdays and weekends. Overnight (12-5 AM) is quietest at **7.9% of trips**. Weekday volume per day is about 108K trips vs 106K on weekends, so weekends are almost as busy as weekdays.

## 3. Time is worth most overnight and least mid-afternoon
Revenue per trip-minute is **$2.03 overnight vs $1.55 midday (about 31% higher)**. The weakest period is 14:00-16:00, with Thursday 15:00 the lowest-yield slot (Yield Index about 0.84 against a $1.69 average). Pickup borough matters too: **Queens earns $1.96 per minute, Manhattan $1.65, Brooklyn $1.05 and Bronx $0.96**. Average speed is only about 12 mph.
*Recommendation:* test shifting driver hours toward evening and overnight and toward Queens, starting gradually because overnight demand is small.

## 4. Tipping depends on time and place, not on group size
Card tips average **22.1% of fare**. They peak at **23.6% at 18:00** and dip to 18.4% at 5 AM. Passenger count makes almost no difference (21.0% to 22.8% across groups). Tipping is strong in Manhattan (23.2%) and Queens (20.2%) but very low in **Brooklyn (5.5%) and Bronx (1.1%)**. That gap is large enough to need checking against how those trips are recorded before drawing conclusions. Cash tips are stored as zero, so these rates cover the 76% of trips paid by card only.

## 5. A few long routes produce a disproportionate share of revenue
**Queens to Manhattan is 5.4% of trips but 15.5% of revenue**, at about 14 miles and 43 minutes per trip. Manhattan to Manhattan is 83.7% of trips and 63.9% of revenue. Beyond routes, the revenue mix is: base fare 68.5%, tips 11.4%, congestion surcharge 7.4%, extras 5.1%. Revenue includes pass-through taxes and surcharges (MTA tax, improvement and congestion surcharges and airport fee: about 13% of revenue), so it overstates what drivers actually earn.

## Seasonality (bonus)
Volume is lowest in January-February (about 2.85M trips) and peaks in October (3.65M). Average revenue per trip rises through the year from $27.36 in January to about $29.20 in the autumn months.

## Data caveats
- Source: NYC Yellow Taxi Trips 2024 (aggregated), Kaggle, CC0.
- Revenue per minute counts trip time only; idle time and costs are not in the data, so it measures earning potential, not driver income.
- EWR, Staten Island and "Unknown" boroughs have small samples and are excluded from borough comparisons in the report.
