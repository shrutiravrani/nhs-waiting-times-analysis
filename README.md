# NHS RTT Waiting Times Analysis

## Project Overview

This project analyses NHS Referral-to-Treatment (RTT) incomplete pathway data to investigate waiting list pressure, provider performance, and long-wait trends across NHS treatment specialties.

Using real NHS RTT datasets, the project builds a complete data analysis workflow including:
- data extraction
- data cleaning
- KPI generation
- trend analysis
- provider benchmarking
- specialty-level backlog analysis
- visual reporting

The project was developed using Python and focuses on identifying patterns in NHS waiting times and patients waiting longer than the NHS 18-week RTT target.

---

# Objectives

The main objectives of this project were to:

- Analyse NHS waiting list growth over time
- Measure long-wait pressure across providers
- Identify providers with the highest percentage of patients waiting over 18 weeks
- Investigate which treatment specialties contribute most to backlog pressure
- Build a reusable healthcare analytics workflow using Python

---

# Dataset

The project uses NHS RTT Incomplete Pathway datasets provided in monthly Excel format.

## Dataset Features

The data includes:
- NHS provider information
- Treatment function / specialty information
- Waiting-time bucket counts
- Monthly reporting periods
- Patients waiting from 0 weeks to 100+ weeks

The datasets were combined into a single analytical dataset for longitudinal analysis.

---

# Tools & Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- OpenPyXL

---

# Project Workflow

## 1. Data Loading
- Imported multiple NHS RTT Excel files
- Extracted Provider-level data
- Combined all monthly datasets into a single dataframe

## 2. Data Cleaning
- Removed empty rows
- Standardised column names
- Converted waiting-time columns into numeric format
- Extracted and formatted reporting dates

## 3. KPI Engineering
Created healthcare performance KPIs including:
- Total waiting list backlog
- Patients waiting over 18 weeks
- Percentage waiting over 18 weeks

## 4. Trend Analysis
Analysed:
- National waiting list growth over time
- Changes in long-wait percentages

## 5. Provider-Level Analysis
Identified:
- Providers with the highest percentage of long waits
- Variations in backlog pressure across NHS organisations

## 6. Specialty-Level Analysis
Investigated:
- Treatment functions contributing most to long waits
- Areas of sustained service pressure

---

# Key KPIs

| KPI | Description |
|---|---|
| Total Waiting List | Total number of incomplete RTT pathways |
| Over 18 Weeks | Patients waiting longer than the NHS RTT target |
| % Over 18 Weeks | Percentage of backlog exceeding 18 weeks |

---

# Key Findings

- NHS RTT backlog pressure remained consistently high throughout the reporting period
- A significant proportion of patients waited longer than the NHS 18-week target
- Long waits were concentrated among a relatively small number of providers
- Certain treatment specialties contributed disproportionately to overall backlog growth
- Provider performance varied significantly across the NHS system

---

# Example Visualisations

The project includes:
- Total waiting list trend charts
- Percentage over 18 weeks trend charts
- Top provider comparison charts
- Specialty backlog comparison charts

Charts are saved in:

```plaintext
outputs/charts/