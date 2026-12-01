
# US Social and Police Data Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)

## Overview

An Exploratory Data Analysis (EDA) project investigating socioeconomic indicators, demographic characteristics, and recorded fatal police shootings in the United States.

The project focuses on data preprocessing, statistical analysis, data visualization, and responsible interpretation of historical datasets using Python.

It explores poverty, education, household income data, demographic composition, and geographical and temporal patterns in recorded police fatalities.

---

## Project Objectives

- Explore and preprocess real-world datasets.
- Identify missing values and inconsistent data types.
- Analyze poverty and high school completion rates.
- Explore relationships between socioeconomic indicators.
- Visualize demographic distributions.
- Analyze recorded fatalities by age, gender, and race.
- Examine recorded armed and unarmed classifications.
- Investigate geographical and chronological patterns.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computing |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Plotly | Data visualization tools |
| SciPy | Statistical computing and density estimation |
| Jupyter Notebook | Interactive data analysis |
| Git & GitHub | Version control |

---

## Datasets

The project uses five historical datasets.

| Dataset | Description |
|---|---|
| Deaths_by_Police_US.csv | Recorded fatal police shootings |
| Median_Household_Income_2015.csv | Median household income |
| Pct_Over_25_Completed_High_School.csv | High school completion percentages |
| Pct_People_Below_Poverty_Level.csv | Poverty percentages |
| Share_of_Race_By_City.csv | City-level demographic composition |

### Data Sources

- [The Washington Post](https://www.washingtonpost.com/)
- [U.S. Census Bureau](https://www.census.gov/)

The analysis is based on the historical dataset snapshots included in this repository, rather than live or continuously updated data.

---

## Data Analysis Workflow

```text
Data Collection
       |
       v
Data Exploration
       |
       v
Data Cleaning
       |
       v
Data Type Conversion
       |
       v
Data Aggregation
       |
       v
Statistical Analysis
       |
       v
Data Visualization
       |
       v
Interpretation
```

---

## Analysis Sections

### 1. Data Cleaning and Preprocessing

- Missing value detection
- Data type inspection
- Numerical data conversion
- Preservation of missing numerical values
- Categorical data normalization
- Date parsing and year extraction

### 2. Socioeconomic Analysis

- Average city-level poverty rates by state
- Average high school completion rates by state
- Relationship between poverty and education
- Linear regression visualization
- Kernel Density Estimation (KDE)

### 3. Demographic Analysis

- Average city-level demographic composition by state
- Distribution of recorded fatalities by race
- Gender-based distribution
- Age distribution
- Percentage of individuals under 25 among records with known ages

### 4. Police Fatality Analysis

- Recorded armed and unarmed classifications
- Distribution of recorded weapon categories
- Age and manner of death
- Recorded signs of mental illness
- Cities with the highest recorded fatality counts
- Demographic distribution of recorded fatalities by city

### 5. Temporal Analysis

- Date conversion
- Year extraction
- Annual fatality counts
- Chronological sorting
- Time-series visualization

---

## Visualization Techniques

The notebook includes the following visualization methods:

- Bar charts
- Stacked bar charts
- Pie charts
- Line charts
- Histograms
- Box plots
- KDE plots
- Joint plots
- Regression plots

These visualizations are used to explore distributions, compare categories, identify patterns, and examine statistical relationships.

---

## Data Quality and Methodology

The following preprocessing and analytical approaches are implemented:

- Missing numerical values are preserved instead of being replaced with zero.
- Invalid numerical values are converted to NaN using pandas.
- Poverty and education indicators are calculated using mean values instead of row counts.
- Unknown armed classifications are excluded from binary armed/unarmed comparisons.
- Age-based percentages are calculated using records with known ages.
- Annual observations are sorted chronologically.
- Demographic distributions are distinguished from population-adjusted fatality rates.
- Mixed date formats are handled during date conversion.

---

## Project Structure

```text
us_social_and_police_analysis/
|
|-- Fatal_Force_(start).ipynb
|
|-- Deaths_by_Police_US.csv
|-- Median_Household_Income_2015.csv
|-- Pct_Over_25_Completed_High_School.csv
|-- Pct_People_Below_Poverty_Level.csv
|-- Share_of_Race_By_City.csv
|
|-- requirements.txt
|-- README.md
```

---

## Installation

### Prerequisites

- Python 3.11 recommended
- Git
- Jupyter Notebook

### 1. Clone the Repository

```bash
git clone https://github.com/ozlemturk/us_social_and_police_analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd us_social_and_police_analysis
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

For macOS or Linux:

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the following notebook:

```text
Fatal_Force_(start).ipynb
```

Restart the kernel and run all cells sequentially to reproduce the analysis.

The required CSV files are included in the repository.

---

## Limitations

- The datasets represent historical snapshots and may not reflect current conditions.
- State-level socioeconomic and demographic summaries are calculated using unweighted averages of city-level observations.
- These averages do not represent population-weighted state statistics.
- Fatality counts do not represent population-adjusted risk or crime rates.
- Demographic percentages among recorded fatalities are not per-capita fatality rates.
- Missing values and incomplete records may affect the results.
- Cities with identical names in different states may be grouped together.
- Annual comparisons may be affected by incomplete reporting periods.
- Demographic categories may overlap.
- Statistical relationships do not establish causation.

---

## What I Learned

Through this project, I gained practical experience in:

- Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing
- Missing data management
- Pandas DataFrame operations
- Numerical data conversion
- Data aggregation and grouping
- Statistical analysis
- Data visualization
- Linear regression visualization
- Kernel Density Estimation
- Time-series analysis
- Responsible interpretation of statistical results
- Jupyter Notebook development
- Python dependency management

---

## Future Improvements

- Population-weighted socioeconomic analysis
- Population-adjusted fatality rates
- State-aware city grouping
- Statistical hypothesis testing
- Interactive Plotly dashboards
- Automated data validation
- Reproducible dependency versions
- Updated datasets

---

## Credits

This project was developed as part of my Python and data science learning process, using educational materials and publicly available historical datasets.

The notebook was further improved through corrections to data preprocessing, statistical calculations, chronological sorting, and interpretation of demographic results.

---

## Disclaimer

This project was developed for educational and exploratory data analysis purposes.

The results are descriptive and should not be interpreted as causal conclusions, political judgments, or comprehensive assessments of public safety.

---

## Author

**Özlem Türk**

Software Engineering Student

University of Turkish Aeronautical Association

- GitHub: [ozlemturk](https://github.com/ozlemturk)
- LinkedIn: [Özlem Türk](https://www.linkedin.com/in/ozlem-turk/)
