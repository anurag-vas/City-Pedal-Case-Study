# Report fixes (not yet applied to the .pbix)

1. **Dates.** In the Trips query, give both IST columns a date/time type, as a new step after `Removed Columns1`:
   `= Table.TransformColumnTypes(#"Removed Columns1", {{"StartTIME_IST", type datetime}, {"EndTime_IST", type datetime}})`
2. **Peak hours** should include 18:
   `Peak Hour Trips = CALCULATE([Total Trips], Trips[Starthour] IN {8, 9, 17, 18, 19})`
3. **Imbalance flag** is reversed and has no threshold. Negative net flow is Dry Risk, positive is Full Risk. Choose a threshold that suits daily averages, for example:
   `Imbalance Flag = SWITCH(TRUE(), [Avg Daily Net Flow] <= -1, "Dry Risk", [Avg Daily Net Flow] >= 1, "Full Risk", "Balanced")`
4. **Arrivals by hour** are counted in the hour the trip started. Add an end-hour column and switch to it for `TripsEnded`.
5. **Vans** must be a what-if parameter (Modeling → New parameter → Numeric range, 1 to 10), used in `Van Capacity`.
6. **Stations with bad coordinates:** filter the map to `Coordinate Status = "Valid"`.
7. **Still missing from the brief:** station drill-through page, hourly net flow tooltip, row-level security by zone, Performance Analyzer before and after, field parameter on the overview page.
