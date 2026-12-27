# Data cleaning log

1. Duplicates: removed repeated TripIDs in Power Query (396,000 trips remain).
2. Durations: flagged, not deleted: 1,000 invalid (negative) and 1,000 extreme (over 12 hours), leaving 394,000 valid.
3. Time zone: added 5 h 30 min to convert trip times from UTC to IST before matching hourly weather.
4. Coordinates: 4 stations (S008, S024, S041, S053) have missing or zero values; flagged in the model, not yet fixed or excluded from the map.
5. Known issue: the IST columns are stored as text, so the report’s calendar covers only part of the data.
