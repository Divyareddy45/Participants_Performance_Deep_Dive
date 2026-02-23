# Participants Performance – Data Cleaning & Power BI Dashboard

This repository contains my solution for the data quality and Power BI dashboard task.

---

## Project Overview

The objective of this task was to:

1. Identify data quality issues in a CSV dataset extracted from GitHub.
2. Clean and prepare the dataset using Python so it can be used end-to-end by an analytics script.
3. Build a single-page Power BI dashboard using the cleaned data.

---

## Repository Structure

- raw_data.csv  
  Original dataset provided for the task.

- data_cleaning.ipynb  
  Jupyter Notebook containing all data profiling, cleaning, validation and export steps.

- cleaned_data.csv  
  Final cleaned dataset used as the data source for Power BI.

- participants_dashboard.pbix  
  Power BI dashboard file.

- dashboard_preview.png  
  Screenshot of the final dashboard.

---

## Task 1 – Data Quality Assessment and Cleaning

### Issues identified

- Inconsistent and poorly formatted column names.
- Duplicate records.
- Missing and invalid values in key fields.
- Data type inconsistencies across columns.

### How the issues were fixed

- Standardised and renamed all column headers.
- Removed duplicate rows.
- Cleaned and validated missing and incorrect values.
- Corrected data types for numerical and categorical fields.
- Performed validation checks after cleaning.

The final cleaned dataset was exported as `cleaned_data.csv`.

### How these issues can be avoided in the future

- Apply schema validation and column checks at the data ingestion stage.
- Enforce naming conventions and data types within the extraction pipeline.
- Add automated duplicate and null-value checks.
- Include data quality validation steps in the Python pipeline before downstream processing.

---

## Task 2 – Power BI Dashboard

A single-page dashboard was created in Power BI using the cleaned dataset.

The dashboard includes:

- A card showing the total number of young people.
- A visual showing the split by gender.
- A visual showing the number of young people who completed the programme.
- A matrix showing the number of young people by programme name.
- Multiple slicers (for example: programme, country, partner and year).

The Power BI report file is provided as `participants_dashboard.pbix`.

---

## Tools Used

- Python (Jupyter Notebook, pandas, numpy)
- Power BI
