# Deloitte Forage Virtual Internship – Data Analysis

This repository contains my work from the Deloitte Australia Data Analysis Virtual Internship on Forage.  
I completed two main tasks that focused on data cleaning, classification, and visualization.

## Task 1: Tableau – Telemetry Data
- Imported a JSON dataset with machine telemetry.
- Created a calculated field called "Unhealthy" to represent downtime.
- Built bar charts to show:
  - Down Time per Factory (using Device ID as the factory stand-in)
  - Down Time per Device Type
- Combined both charts into a dashboard and added interactivity (selecting a factory filters the device type view).
- Took a screenshot of the final dashboard for submission.

## Task 2: Excel – Equality Scores
- Worked with a dataset of job roles, factories, and equality scores.
- Added a new column called "Equality class" with the following rules:
  - Fair (–10 to +10)
  - Unfair (|score| > 10 and ≤ 20)
  - Highly Discriminative (|score| > 20)
- Used Excel formulas and conditional formatting to classify and highlight results.

## Files
- `Equality_Table_Completed.xlsx` – Final Excel file with the classification column.
- `Downtime_Dashboard.png` – Screenshot of the Tableau dashboard.
- `README.md` – Project description.

## Skills Learned
- Using Excel formulas and conditional formatting
- Basic Tableau charts and dashboards
- Thinking about data classification and presenting results clearly
