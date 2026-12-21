# Airline On-Time Performance Analysis (2022)

**Question:** Which month, airport location or passenger group has more on-time flights?  
**Audience:** An airline operations manager deciding where to focus improvement efforts.  
**Tools:** Excel (PivotTables, data cleaning, charts), storyboarding · Power BI dashboard in progress

![Storyboard](images/04_storyboard.png)

## Key findings

- **Only 33.3% of flights were on time.** Delayed (33.3%) and cancelled (33.4%) flights were just as common: two out of every three flights did not run on time.
- **No month stands out.** On-time rates stay between 32.6% (September) and 34.0% (July), a gap of only 1.4 points.
- **No continent stands out.** On-time rates range from 32.9% (Europe) to 33.7% (Africa).
- **Passenger groups make no difference.** Female 33.2% vs male 33.4%; every age group falls between 33.0% and 33.6%.
- **Conclusion:** the problem is system-wide, so fixing one month or one region will not solve it.

| Flight status by month (Excel PivotTable) | Flight status by continent (Excel PivotTable) |
|---|---|
| ![By month](images/02_on_time_by_month.png) | ![By continent](images/03_on_time_by_continent.png) |

## Recommendations

1. Fix the whole operating process rather than a single month or location.
2. Track the on-time percentage every month as a core KPI.
3. Record a reason code for every delay and cancellation.
4. Collect richer data: airline, aircraft, route and scheduled vs actual times.
5. Clean pilot IDs and airport names at the source.
6. Share findings with partners and repeat the analysis on real operational data.

## Data

- **Source:** Airline Dataset provided for CSDA 5310 (Data Visualization), Webster University. The data is **synthetic**, generated with [Mockaroo](https://www.mockaroo.com/), so results describe this file, not a real airline. See [`docs/Dataset_Description.docx`](docs/Dataset_Description.docx) for the full data dictionary.
- **Size:** 98,619 passenger-flight records, 15 columns, departures in 2022.
- **Fields:** Passenger ID, gender, age, nationality, airport name, country, continent, departure date, arrival airport, pilot name, flight status (On Time / Delayed / Cancelled).

### Data quality checks

| Check | Result |
|---|---|
| Missing cells | 0 |
| Duplicate Passenger IDs | 0 |
| Unique pilot names | 98,605 for 98,619 flights, so pilots cannot be compared |
| Broken characters in airport names (e.g. `Grenoble-IsÃ¨re`) | Found during review; flagged for cleaning at the source |

## Method

1. **Excel** ([`excel/Airline_Excel_Analysis.xlsx`](excel/Airline_Excel_Analysis.xlsx)): explored columns, checked blanks (Go To Special), removed duplicates, sorted ages, built PivotTables of flight status by month, continent and gender as % of row totals, and charted them.
2. **Storyboard:** planned the story (question, data, findings, recommendations) before building any chart. See [`docs/Storyboard.pptx`](docs/Storyboard.pptx).

![Flight status 2022](images/01_flight_status.png)

## Repository structure

```
airline-on-time-analysis/
├── data/raw/AirlineDataset_original.xlsx   # original dataset as received
├── excel/Airline_Excel_Analysis.xlsx       # my Excel analysis: PivotTables and charts
├── images/                                 # Excel charts and storyboard used in this README
└── docs/                                   # written report, storyboard, data dictionary
```

## Next steps

- Interactive Power BI dashboard with month, continent and gender filters.
- Join with real on-time data (e.g. U.S. Bureau of Transportation Statistics) to test whether real carriers show seasonal patterns.

---
**Author:** Salasaba Simpson, M.S. Business Analytics candidate, Webster University · [LinkedIn](https://www.linkedin.com/in/salasaba-simpson-jerry/)
