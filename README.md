# CityPedal: Rebalancing a Bike-Share Network | Power BI

CityPedal runs 60 stations and about 900 bikes in Bhopal. This case study looks at which stations run dry or overflow, when it happens, how weather and rider type matter, and how many rebalancing vans are needed.

![Network overview](/Network%20Ovrview.png)

## Business problem
> Our vans fix the wrong stations at the wrong time. Which stations run dry or overflow, at what hour, and how many vans do we really need?

## Key results
| Measure | Value |
|---|---|
| Valid trips (June 2025 to November 2026) | 394,000 |
| Average trip | 29.5 minutes |
| Member share | 61.1% |
| Peak hour share (8–10 AM, 5–8 PM) | 45.8% |
| Trips per used bike per day | 0.80 |

## Business questions and solutions
| Question | Finding | Recommended action |
|---|---|---|
| Which stations need attention? | Arera Colony Stands 6, 10, 8, 7 and Shahpura-Kolar Stand 2 run dry in the morning and fill in the evening. | Restock them before 8 AM and clear them around 5–6 PM. |
| When is imbalance worst? | Weekdays around 6 PM and 8–9 AM. Weekends are far calmer. | Concentrate van shifts on weekday peaks. |
| Does rain matter? | Trips fall 37.5% in rainy hours: Casual 56.7%, Members 24.9%. | Scale back van rounds on rainy days and test offers for Casual riders. |
| How many vans? | About 348 bikes a day need moving; **2 vans** cover more than 80%. | Start with 2 vans and check real dock levels at peak hours. |

Van estimate assumes 30 bikes per trip and 8 trips a day, without travel time. Full answers: [insight note](docs/insight_note.pdf).

**Known issue:** the figures above were recalculated from the data. The current report shows different values for some of them (for example peak share and van count) because of the items in [report fixes](docs/report_fixes.md).

## Report pages
| Page | Contents |
|---|---|
| [Network overview](/Network%20Ovrview.png) | KPI cards, rolling 7-day trend, day by hour heatmap |
| [Station map](/Station%20Map%20.png) | Station map, hour slicer, top and bottom 10 by net flow |
| [Riders and weather](/Ride%20And%20Weather.png) | Member vs Casual, Electric vs Classic, rain and temperature bands |
| [Rebalancing planner](/Rebalcing%20Planner.png) | Bikes needing moves, van capacity and coverage |

## Data model
Star schema around `Trips`. `Stations` is a role-playing dimension: the start-station relationship is active, and `USERELATIONSHIP` activates the end-station one for arrivals.

```mermaid
erDiagram
    Stations ||--o{ Trips : "start (active), end (inactive)"
    Bikes ||--o{ Trips : BikeID
    Riders ||--o{ Trips : RiderID
    Weather ||--o{ Trips : WeatherHour
    Calendar_Table ||--o{ Trips : TripDate
    Hour_Table ||--o{ Trips : Starthour
    Bikes ||--o{ Maintenance : BikeID
```

## Skills used
Power Query (deduplication, UTC to IST conversion), star schema, DAX (`USERELATIONSHIP`, time intelligence), field parameter, bookmarks and page navigation. See the [measures](powerbi/dax_measures.dax), Power Query  and [cleaning log](docs/data_cleaning_log.md).
