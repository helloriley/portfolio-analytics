# Massachusetts General Hospital Monthly Dashboard

## Introduction
As a data analyst working with the Massachusetts General Hospital Executive team (simulated) to build a monthly dashboard to track encounters, costs and coverage to support their planning and improve care and operations.

### Business Objectives:
- High-level KPIs for: costs, coverage, encounters, procedures, patients and deaths
- Claim Cost & Coverage Overview: costs, coverage, encounters
- Insurance Coverage Insights: insurers, costs, coverage and uninsured
- Patient Age Insights: patient age bands, encounters

#### Note
The project is run using synthetic data from 2011 to 2021 and includes information on medical encounters, procedures, insurance cover and patient age. The data is free to use and was obtained from Maven Analytics, supplied by Synthea.

## Tools and Skills:
- SQL, Duck DB (PostgreSQL),
- Python, Pandas, Matplotlib, Seaborn, 
- Google Looker Studio

## Error Investigation, Analysis and Fix:
Initially ran into some discrepencies with the Dashboard KPI's, specifically when using COUNT DISTINCT. I investigated and found the issue, showed the proof and fix, and documented the process. 

Have a look at the investigation, Root Cause Analysis and fix, in: [error_investigation_analysis_fix.md](https://github.com/helloriley/portfolio-analytics/blob/ef668ebb9259228cf23adcfc69a95ae597a801c3/error_investigation_analysis_fix.md)

## Looker Studio Dashboard
- The Python code to explore and clean the input files to create a flattened data file for use in Looker Studio is in: [maven_hospital_analysis_dashboard.ipynb](https://github.com/helloriley/portfolio-analytics/blob/5627be2cb7a499849c0cdec37a4eea0a3a267eb1/maven_hospital_analysis_dashboard.ipynb)

- Includes the validation and checks of the data results via SQL queries and charts (matplotlib, seaborn) over a 3 month period.

- Find the link to the live shared Google Looker Studio Dashboard, here: [Massachusetts General Hospital Monthly Dashboard](https://datastudio.google.com/reporting/1605884d-7085-45e9-bef9-9131daab69b4)

### Screenshots:
<img width="1278" height="694" alt="Looker Studio Dashboard 1a" src="https://github.com/user-attachments/assets/e291ed88-b70f-4388-b10d-6893f532c32b" />
<img width="1277" height="600" alt="Looker Studio Dashboard 1b" src="https://github.com/user-attachments/assets/261bb028-b9af-4c24-9466-0fe823c51833" />

## Input Data Schemas
<img width="1069" height="616" alt="Hospital Input Data Schemas" src="https://github.com/user-attachments/assets/059fc6dd-c381-49b5-9ea9-7b7e4f08a3fb" />

## The Process
### Audience:
Understand what Executives of a hospital would want to know and track, at a glance, from the data at hand. Build a dashboard to help guide and inform their decisions, support planning and assist in improving care and operations.

My background in UI/UX and frontend engineering is a solid advantage. I am used to dealing with stakeholders across teams to derive and clarify goals and objectives. In this instance, I'm exploring different perspectives/hats.

### Data:
- Clarify the definitions and relationships of the data with the Executive, Data and Engineering teams.
- Explore the data available to determine key metrics and dimensions that offer insights to support the objectives for the primary audience.
- Design a low-fidelity wireframe of the various charts and sections and discuss with the Executive team, or from an Executive perspective.
- Clean the data, check for duplicates, nulls, min, max and adjust relevant date and numeric types, and clean column/field names where necessary.
- Identify and create additional fields to assist pivots and groupings for the various dashboard sections.
- Create flat data structure to support the objectives and wireframe charts and tables. The enhanced data structures must be suitable for the target platform to read in, in this case it's Looker Studio.

### Dashboard:
Build-out the client dashboard, illuminating the data in relevant formats that support the key goals and objective for the primary audience.

### Cross validate data:
Create and run relevant SQL queries for each of the charts on the dashboard to confirm and cross-check data for a given period.
