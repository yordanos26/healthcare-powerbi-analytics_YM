# Tableau calculated fields

Connect to `data/Encounters.csv`. Set Date to Date, IDs and Department to dimensions, money to Number (decimal). Create each named calculated field separately. Format rates as percentages and money as USD.

| Field | Formula |
|---|---|
| Encounters | `COUNT([EncounterID])` |
| Unique Patients | `COUNTD([PatientID])` |
| Completed Visits | `SUM(IIF([Status] = "Completed", 1, 0))` |
| No Shows | `SUM(IIF([Status] = "No-show", 1, 0))` |
| Cancelled Visits | `SUM(IIF([Status] = "Cancelled", 1, 0))` |
| Completion Rate | `IF [Encounters] > 0 THEN [Completed Visits]/[Encounters] END` |
| No Show Rate | `IF [Encounters] > 0 THEN [No Shows]/[Encounters] END` |
| Total Charges | `SUM([Charges])` |
| Total Payments | `SUM([Payments])` |
| Denied Claims | `SUM([Denied])` |
| Denial Rate | `IF [Completed Visits] > 0 THEN [Denied Claims]/[Completed Visits] END` |
| Payment to Charge Ratio | `IF [Total Charges] > 0 THEN [Total Payments]/[Total Charges] END` |
| Charge Payment Gap | `[Total Charges]-[Total Payments]` |
| Payments per Completed Visit | `IF [Completed Visits] > 0 THEN [Total Payments]/[Completed Visits] END` |
| Average Wait | `AVG([WaitMinutes])` |
| Median Wait | `MEDIAN([WaitMinutes])` |
| Long Wait Visits | `SUM(IIF([Status] = "Completed" AND [WaitMinutes] > 30, 1, 0))` |
| Long Wait Rate | `IF [Completed Visits] > 0 THEN [Long Wait Visits]/[Completed Visits] END` |
| Month | `DATETRUNC('month',[Date])` |

Use Department and Month as shared filters applied to all worksheets using this data source. Follow the five-page visual specification in the README. Use a 1280 × 800 dashboard canvas with tiled containers. Save as HealthcareAnalytics.twbx after building and validating the worksheets and dashboards.
