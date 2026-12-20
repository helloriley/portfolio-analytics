# Error Investigation, root cause analysis and fix:
--------------------------------------------------

### ERROR:
While checking the data I noticed some discrepencies in the KPI scorecards for: Encounters, Patients and Deaths.
Looker Studio was also showing a warning with the error message: "Data aggregation issue - The data response has a bad reaggregation" for those scorecards.

For the date range: '2021-01-01' to '2021-01-10'
- KPI Patients scorecard showed: 63,
- Expected SQL query for the same range showed: 49

### INVESTIGATION:
Running data checks on a reduced date range to check the values between: 2021-01-01 to 2021-01-10.
Running SQL queries and comparing data returned from Looker Studio dashboard for each of the charts and scorecards that make up the dashboard.
When running a SQL query to show the number of encounters per patient id over the date range - I started suspecting the issue but it wasn't fully clear.

### THE PROBLEM:
This was being caused by Looker Studio having issues with aggregating using a calculated encounter_date field via: PARSE_DATE() as date range dimension, then COUNT DISTINCT() within the range.

The CSV produced from this Python includes an 'encounter_date' with the format = YYYY-MM-DD, and a data type of "datetime64".

However, when importing the CSV into Looker Studio, it did not recognise the field as a Date type, even though the format was correct. Looker Studio set the type as Text.

Attempting to set the type as Date (in Looker) threw an error with the suggestion to create a calculated field using PARSE_DATE('%Y-%m-%d', encounter_date).
This worked for 65% of the charts on the dashboard, however when needing to eg: COUNT DISTINCT(patient_id) where calc_encounter_date was within the date range of the page - it was failing.


### THE CAUSE:
In this instance Looker Studio is counting distinct patients per day and adding (SUM) the daily counts together - so NOT COUNT DISTINCT() OVER the date range.

The cause was the date range dimension. A patient can have more than 1 encounter in a day and more than 1 encounter over a span of days.

### THE SQL STATEMENTS:

- What I was expecting:
```
   SELECT COUNT(DISTINCT patient_id)
     FROM maven_hospital
     WHERE encounter_date >= '2021-01-01' AND encounter_date < '2021-01-11';
```

- This SQL shows the wrong and correct results side by side:
```
   WITH in_range AS (
     SELECT patient_id, encounter_date
       FROM maven_hospital
       WHERE encounter_date >= '2021-01-01'
         AND encounter_date <  '2021-01-11'
   ),
   daily_distinct AS (
     SELECT encounter_date,
           COUNT(DISTINCT patient_id) AS distinct_patients_that_day
       FROM in_range
       GROUP BY encounter_date
   )
   SELECT (SELECT SUM(distinct_patients_that_day) FROM daily_distinct) AS looker_studio_value,  -- 63
          (SELECT COUNT(DISTINCT patient_id)      FROM in_range)       AS correct_value;        -- 49
```

### THE FIX:
This was tricky to diagnose and root out the cause, then fix/workaround it. Blends did not work.
I roped in Claude AI and curated the problem, error message, SQL, comparisons, file and my suspicions based on the data I was seeing.
Through analysis, testing and deduction, "we" (ClaudeAI and I) decided to test:
- first, import the CSV into Google Sheets
- check, convert (if necessary) and confirm that encounter_date is set to a data type of date - ran a check for ISDATE() to confirm - yes, it imported as a date type.
- connect the Google Sheet to Looker Studio
- check the data type that Looker Studio recognised (raw without extra parsing) - it was correct, a Date (Yay!)
- update the data source for the KPI Patients and check the results for both test ranges: a) 2021-01-01 to 2021-01-10, and b) 2021-01-01 to 2021-01-31
- both were correct and matched the SQL - FIXED!
- updated all charts in the dashboard to use the new Google Sheets datasource
