# US Social & Police Fatalities Data Analysis

This repository contains a comprehensive data analysis of police killings in the United States, along with related social and demographic data. 
The analysis explores trends in police killings, and also investigates correlations with poverty, education, income, and racial demographics across US cities and states.

## Datasets Used

1. **Deaths_by_Police_US.csv** – Fatal shootings by police officers in the US since Jan 1, 2015.  
2. **Median_Household_Income_2015.csv** – Median household income by US state.  
3. **Pct_People_Below_Poverty_Level.csv** – Poverty rate by US state.  
4. **Pct_Over_25_Completed_High_School.csv** – High school graduation rate for people over 25 by US state.  
5. **Share_of_Race_By_City.csv** – Racial demographics by US city.

## Analysis Overview

### 1. Preliminary Data Exploration
- Checked the shape, column names, and missing values of all datasets.  
- Investigated duplicates and data types.

### 2. Data Cleaning
- Converted numeric columns from strings to numbers.  
- Filled missing values (NaN) with `0` where appropriate.

### 3. Social Data Analysis
- Bar charts of poverty rate and high school graduation rate by state.  
- Line charts showing correlation between poverty and high school graduation.  
- KDE and regression plots to visualize relationships.  
- Stacked bar charts showing racial makeup by state.

### 4. Police Fatalities Analysis
- Gender distribution of people killed by police.  
- Age distribution of victims (histogram and KDE plots).  
- Armed vs unarmed victims.  
- Mental illness presence among victims.  
- Racial distribution of victims.  
- City-level analysis: Top 10 cities with most police killings and racial breakdown.  
- State-level trends and choropleth map suggestions.  
- Time series analysis of police killings over the years.

### 5. Visualizations
- Line charts, bar charts, stacked bar charts, pie/donut charts.  
- KDE plots for age distribution and race breakdowns.  
- Regression plots to show correlation between social indicators.  
- Optional: Choropleth maps using Plotly for state-level data.

## How to Run
1. Clone the repository:
```bash
git clone [https://github.com/ozlemturk/us_social_and_police_analysis.git]
