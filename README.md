
# World Happiness Report Analysis

An Exploratory Data Analysis (EDA) and Machine Learning project that explores global happiness trends, compares countries, investigates the factors associated with happiness, and applies Multiple Linear Regression to understand happiness scores.

## Project Overview

The World Happiness Report Analysis project uses historical happiness data to understand how different factors contribute to life evaluations across countries and years.

The project focuses on exploring international happiness patterns, examining India's position compared with neighbouring countries, identifying relationships between happiness and its contributing factors, and applying regression analysis.

## Objectives

- Explore global happiness trends across different years.
- Understand the structure and characteristics of the dataset.
- Compare happiness scores across countries.
- Analyse India's happiness position against selected neighbouring countries.
- Investigate relationships between happiness and its explanatory factors.
- Perform correlation and regression analysis.
- Identify important findings through statistical analysis and visualizations.

## Dataset Information

**Dataset:** `WHR26_Data_Figure_2.1.xlsx`

The dataset contains:

- 2,116 rows
- 13 columns
- Historical records covering 2011–2025 (2013 is absent).
- Country-wise happiness rankings and life evaluations.

### Important Features

| Feature | Description |
|---|---|
| Year | Year of observation |
| Rank | Country's happiness rank |
| Country name | Name of the country |
| Life evaluation | Happiness/life evaluation score |
| Log GDP per capita | Economic factor |
| Social support | Social support factor |
| Healthy life expectancy | Health-related factor |
| Freedom to make life choices | Freedom factor |
| Generosity | Generosity factor |
| Perceptions of corruption | Corruption perception factor |
| Dystopia + residual | Additional explanatory component |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Kaggle Notebooks

## Notebook Workflow

The project is organized into the following stages:

### 1. Introduction and Dataset Overview (Cells 1–5)
- Project introduction.
- Problem statement and objectives.
- Dataset overview.

### 2. Data Loading and Understanding (Cells 6–10)
- Importing required libraries.
- Loading the Excel dataset.
- Inspecting dataset dimensions.
- Examining column names and data types.
- Understanding the dataset structure.

### 3. Data Cleaning and Preparation (Cells 11–15)
- Checking missing values.
- Identifying duplicate records.
- Preparing cleaned data.
- Handling relevant data inconsistencies.
- Preparing data for further analysis.

### 4. Exploratory Data Analysis (Cells 16–19)
- Exploring country-wise happiness information.
- Examining the latest available year.
- Comparing India with selected neighbouring countries.
- Analysing happiness rankings and scores.

### 5. Relationship and Correlation Analysis (Cells 20–25)
- Examining happiness and its contributing factors.
- Creating correlation tables.
- Visualizing correlation relationships.
- Scatter plot analysis.
- Analysing GDP, social support and healthy life expectancy.
- Correlation heatmap and relationship interpretation.

### 6. Regression and Predictive Analysis (Cells 26–29)
- Comparing individual R-squared values.
- Building a Multiple Linear Regression model.
- Comparing actual and predicted values.
- Evaluating model performance.
- Generating key analytical findings.

### 7. Exporting Analysis Results (Cell 30)
Exporting the final analytical results into CSV files for further use.

## Exported Results

The project generates four CSV files:

1. `correlation_matrix.csv`
2. `individual_r_squared.csv`
3. `multiple_regression_results.csv`
4. `key_findings.csv`

These files contain the correlation results, individual R-squared comparisons, multiple regression evaluation results, and key findings.

## How to Run the Project

1. Open the project notebook in Kaggle.
2. Upload or attach `WHR26_Data_Figure_2.1.xlsx` as the notebook dataset.
3. Execute the notebook cells sequentially.
4. Review the visualizations and analytical results.
5. Execute Cell 30 to export the CSV files.

## Key Areas of Analysis

- Global happiness trends.
- Country-wise comparisons.
- India's regional comparison.
- Happiness and economic factors.
- Social support and life evaluation.
- Health and freedom-related relationships.
- Correlation analysis.
- Multiple Linear Regression.

## Conclusion

This project demonstrates how Python-based data analysis can be used to explore global happiness patterns and investigate the factors associated with life evaluations.

Through data cleaning, exploratory analysis, visualization, correlation analysis, and regression modelling, the project provides a structured approach to understanding the relationship between happiness and its explanatory factors.

## Project Type

**Python Capstone Project | Exploratory Data Analysis (EDA) | Statistical Analysis | Machine Learning**

---

**Developed as an academic Python Capstone Project.**
