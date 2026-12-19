# Bike Sharing Dataset — Usage Trends and Growth Analysis

## Project Overview

This project explores bike rental trends and growth using the Bike Sharing Dataset. The analysis focuses on three areas: monthly rental trends, annual rental growth between 2011 and 2012, and average daily rentals across seasons.

Through this analysis, I aim to understand how bike rental demand changes over time, measure the growth in rental activity, and identify seasonal differences in average daily rentals.

## Business Objectives

This project covers three business cases to explore different aspects of bike rental usage and growth.

### Business Case 1: Monthly Rental Trends Analysis

Objective: Understand how monthly bike rentals change throughout 2011–2012 by comparing monthly rental activity between the two years and identifying periods with significant growth.

### Business Case 2: Annual Rental Growth Analysis

Objective: Measure the percentage growth in total bike rentals from 2011 to 2012 to understand the overall increase in rental demand.

### Business Case 3: Seasonal Rental Patterns Analysis

Objective: Compare average daily bike rentals across seasons throughout the 2011–2012 period to identify the seasons with the highest and lowest rental activity.

## Dataset

This project uses the Bike Sharing Dataset, which contains daily bike rental records and related information about weather conditions, seasons, and user activity.

**Main Table Used:**

- `day.csv`

**Data Scope:**

- The analysis covers daily bike rental records from January 2011 to December 2012.
- The dataset contains 731 daily observations.
- Monthly rental trends are compared between 2011 and 2012.
- Annual rental growth is calculated using total rentals (`cnt`).
- Seasonal analysis uses average daily rentals across the entire 2011–2012 period.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Analysis Workflow

1. **Import Libraries** — Import the Python libraries needed for data analysis and visualization.
2. **Data Gathering** — Load the `day.csv` dataset for analysis.
3. **Data Understanding** — Explore the dataset structure, dimensions, column names, data types, and descriptive statistics.
4. **Data Quality Assessment & Cleaning** — Check for missing values, duplicate records, and data type inconsistencies. Convert the date column into the appropriate datetime format.
5. **Data Preparation** — Rename columns and transform categorical codes into readable labels for analysis.
6. **Exploratory Data Analysis (EDA)** — Analyze monthly rental trends, calculate annual rental growth, and compare average daily rentals across seasons.
7. **Key Insights** — Highlight the main findings from each business case.
8. **Business Implications** — Discuss how the findings could support bike availability planning, demand monitoring, and seasonal resource allocation.

## Key Findings

### Business Case 1: Monthly Rental Trends Analysis

- Monthly bike rentals in 2012 were higher than in 2011 across all months.
- September 2012 recorded the highest monthly rentals, reaching 218,573 rentals, an increase of approximately 71.5% compared to September 2011, which recorded 127,418 rentals.

### Business Case 2: Annual Rental Growth Analysis

- Total bike rentals increased from 1,243,103 in 2011 to 2,049,576 in 2012.
- Total rentals grew by 64.88%, representing an increase of 806,473 rentals compared to the previous year.

### Business Case 3: Seasonal Rental Patterns Analysis

- Fall recorded the highest average daily rentals at 5,644.30, while Spring had the lowest at 2,604.13.
- Summer recorded an average of 4,992.33 daily rentals, followed by Winter at 4,728.16.

## Dashboard Preview

The dashboard presents the main findings from this analysis, covering monthly rental trends, annual rental growth, and average daily rentals across seasons.

### Interactive Dashboard

**[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/adin4572/viz/UsageTrendsandGrwothAnalysisBikeshareDatset/UsageTrendsandGrowthAnalysis)**

### Dashboard Screenshot

![Dashboard Screenshot](Dashboard/Usage_Trends_and_Growth_Analysis_Bikeshare_Dataset.png)

## Business Implications

The findings offer several areas worth considering:

- **Rental Demand Growth:** The 64.88% increase in annual rentals highlights the importance of monitoring demand growth and preparing sufficient bike availability to accommodate increasing rental activity.
- **Monthly Demand Planning:** Comparing monthly rental trends between 2011 and 2012 can help identify periods of higher demand and support operational capacity planning.
- **Seasonal Resource Allocation:** Fall recorded the highest average daily rentals, while Spring had the lowest. These differences can help inform seasonal bike distribution and availability planning.

## Repository Structure

```text
Usage-Trends-and-Growth-Analysis/
├── README.md
├── Usage Trends and Growth Analysis.ipynb
└── Dashboard/
    └── Usage_Trends_and_Growth_Analysis_Bikshare_Dataset.png
```

## Conclusion

This project provides an overview of bike rental trends and growth through monthly comparisons, annual growth measurement, and seasonal analysis.

The findings show that bike rentals increased substantially from 2011 to 2012, with September 2012 recording the highest monthly rental activity. The seasonal analysis also highlights differences in average daily rentals, with Fall showing the highest average and Spring the lowest.

These results provide a basis for understanding changes in rental demand and supporting operational planning.

## Project Category

Data Analysis | Transportation | Bike Sharing Analysis

**Dataset:** Bike Sharing Dataset
