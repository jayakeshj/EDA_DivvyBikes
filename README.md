# Divvy Bikes Data Analysis - 2019 Annual Report

## Project Overview
This project performs a comprehensive exploratory data analysis (EDA) on Divvy Bikes trip data from 2019. Divvy is Chicago's bike-sharing system, and this analysis examines travel patterns, user behavior, and usage trends across all four quarters of the year.

## Dataset
The project includes trip data from all four quarters of 2019:
- **Q1**: January - March 2019
- **Q2**: April - June 2019
- **Q3**: July - September 2019
- **Q4**: October - December 2019

Each dataset contains information about individual bike trips, including:
- Trip ID and duration
- Start and end times
- Station IDs and names
- Bike ID
- User type (subscriber/customer)
- User demographics (gender, birth year)

## Key Features
- **Data Integration**: Combines four quarterly datasets with different column naming conventions into a unified dataset
- **Data Cleaning**: 
  - Standardizes column names across datasets
  - Handles missing values
  - Identifies and removes duplicates
  - Addresses data anomalies (e.g., invalid birth years)
- **Exploratory Analysis**: 
  - Descriptive statistics
  - Data type verification
  - Outlier detection and treatment
  - User behavior patterns

## Tools & Libraries
- **Python 3**
- **pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib & Seaborn**: Data visualization

## File Structure
```
├── README.md
├── Mini_Project_2_Team_2_(2)_Copy1.ipynb
├── Divvy_Trips_2019_Q1.csv
├── Divvy_Trips_2019_Q2.csv
├── Divvy_Trips_2019_Q3.csv
└── Divvy_Trips_2019_Q4.csv
```

## Usage
1. Ensure all CSV files are in the same directory as the notebook
2. Open the Jupyter notebook in your preferred environment
3. Run cells sequentially to perform the analysis

## Project Status
This is a team project (Team 2) focused on data exploration and cleaning of 2019 Divvy bike trip data to prepare it for further analysis.

---
*Analysis Date: May 2026*
