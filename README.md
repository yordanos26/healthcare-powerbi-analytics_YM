# Healthcare Analytics | Power BI + Tableau

Five-page cross-platform healthcare business intelligence portfolio case study. The shared dataset includes 1,200 fictional 2025 encounters. No patient or employer data is included.

## Preview
Open `dashboard.html` in a browser. It is a self-contained interactive reference implementation, not a Power BI or Tableau runtime. Department and month filters apply to all five pages.

## Native BI implementation
Power BI: import `data/Encounters.csv`, name it Encounters, type Date as Date, IDs as text, money as fixed decimal, and preserve blank wait values. Create the Calendar table and Month column in `powerbi/measures.dax`; mark the Calendar as a date table and connect Calendar[Date] (1) to Encounters[Date] (*). Add measures separately and import the supplied theme. Use synced Department and Calendar[Month] slicers. Tableau: follow `tableau/calculated-fields.md`. Build each page from the shared visual specification below. Use line charts for monthly trends and horizontal bars for department/status comparisons, with KPI cards at the top. For Tableau, create one worksheet per KPI and chart, then combine into five dashboards. For Power BI, create five report pages. Native .pbix and .twbx files are not included or tested.

## Five-page visual specification

### 1. Executive Overview
KPI cards: Encounters, Unique Patients, Completed Visits, Total Payments, Denial Rate, Completion Rate

| Visual | Dimension | Measure |
|---|---|---|
| Monthly encounters | Month | Encounters |
| Payments by department | Department | Total Payments |
| Encounter status | Status | Encounters |
| Denial rate by department | Department | Denial Rate |

### 2. Patient & Appointment Analytics
KPI cards: Unique Patients, Encounters, Completed Visits, No Shows, Cancelled Visits, No Show Rate

| Visual | Dimension | Measure |
|---|---|---|
| Monthly unique patients | Month | Unique Patients |
| Monthly no-shows | Month | No Shows |
| No-show rate by department | Department | No Show Rate |
| Completion rate by department | Department | Completion Rate |

### 3. Clinical Operations
KPI cards: Completed Visits, Average Wait, Median Wait, Long Wait Visits, Long Wait Rate

| Visual | Dimension | Measure |
|---|---|---|
| Average wait by department | Department | Average Wait |
| Monthly average wait | Month | Average Wait |
| Long waits by department | Department | Long Wait Visits |
| Long wait rate by department | Department | Long Wait Rate |

### 4. Revenue Cycle
KPI cards: Total Charges, Total Payments, Charge Payment Gap, Payment to Charge Ratio, Payments per Completed Visit

| Visual | Dimension | Measure |
|---|---|---|
| Monthly charges | Month | Total Charges |
| Monthly payments | Month | Total Payments |
| Payment-to-charge ratio by department | Department | Payment to Charge Ratio |
| Charge-payment gap by department | Department | Charge Payment Gap |

### 5. Claims & Denials
KPI cards: Completed Visits, Denied Claims, Denial Rate, Total Payments, Payment to Charge Ratio

| Visual | Dimension | Measure |
|---|---|---|
| Monthly denied claims | Month | Denied Claims |
| Monthly denial rate | Month | Denial Rate |
| Denied claims by department | Department | Denied Claims |
| Denial rate by department | Department | Denial Rate |

## Metric assumptions
One row is a scheduled encounter; one completed encounter represents one modeled claim. Denial rate uses completed encounters as its denominator. Payments are simulated receipts, not recognized revenue. The charge-payment gap is not accounts receivable; payment-to-charge ratio is not net collection rate. Wait times are for completed encounters only; long wait means more than 30 minutes. Distinct patient counts are non-additive. No diagnoses, clinical outcomes, payer categories or denial reasons are available. Blank/zero-denominator rates should show as unavailable.