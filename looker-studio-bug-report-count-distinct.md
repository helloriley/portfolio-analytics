## Summary:
Scorecard using COUNT_DISTINCT with a PARSE_DATE() Date Range Dimension on a CSV data source sums daily distinct counts instead of calculating
distinct count across the full selected date range, triggering a "bad reaggregation" error.

## Steps to Reproduce:
1. Upload a CSV containing a valid YYYY-MM-DD column (e.g., encounter_date) and an ID column with repeat entities across days (e.g., patient_id) and within days.
3. Note that the CSV connector imports encounter_date as Text instead of Date.
4. Create a calculated field: PARSE_DATE('%Y-%m-%d', encounter_date).
5. Add a Scorecard with metric COUNT_DISTINCT(patient_id) and set the calculated date field as the Date Range Dimension.
6. Filter the report to a multi-day date range where the same patient_id appears on multiple days and within days.

## Expected Result:
The Scorecard deduplicates patient_id across the entire selected date range (equivalent to SELECT COUNT(DISTINCT patient_id) WHERE date BETWEEN 
start AND end).

## Actual Result:
Looker Studio displays "Data aggregation issue - The data response has a bad reaggregation" and returns the sum of daily COUNT_DISTINCT 
values (SUM(daily_distinct_patients)), inflating the total.

## Workaround:
1. Import the same CSV into Google Sheets first, and confirm the date field is formatted as date with ISDATE() check.
2. Import the Google Sheets file into Looker Studio.
3. Looker Studio now natively recognizes the column as a Date type without PARSE_DATE(), which resolves the reaggregation error and returns the accurate distinct count.
