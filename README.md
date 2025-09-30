# Titanic Dataset Exploratory Data Analysis (EDA)

## Project Overview
This project performs an **Exploratory Data Analysis (EDA)** on the Titanic dataset to uncover insights about the passengers and factors affecting survival rates. The analysis aims to understand data patterns, detect anomalies, and visualize relationships among variables.

## Dataset
- **Source:** [Kaggle Titanic Dataset](https://www.kaggle.com/c/titanic/data)
- **Description:** The dataset contains information about passengers on the Titanic, including:
  - `PassengerId`: Unique ID for each passenger
  - `Survived`: Survival status (0 = No, 1 = Yes)
  - `Pclass`: Ticket class (1 = 1st, 2 = 2nd, 3 = 3rd)
  - `Name`, `Sex`, `Age`
  - `SibSp`, `Parch`: Family relations onboard
  - `Ticket`, `Fare`, `Cabin`, `Embarked`: Other passenger details

## Objectives
1. Understand the dataset structure and feature types.
2. Handle missing values and anomalies.
3. Explore relationships between features and survival.
4. Visualize key trends and distributions.
5. Analyze correlations between numeric features.
6. Generate insights for potential feature engineering and predictive modeling.

## Methodology
- **Data Cleaning:** Checked for missing values and inconsistencies.
- **Univariate Analysis:**  
  - Distribution plots (histograms, bar charts) for numeric and categorical features.
  - Central tendency and dispersion metrics (mean, median, mode, standard deviation).
- **Bivariate Analysis:**  
  - Relationships between features and target variable (`Survived`) using cross-tabulation and visualizations.
- **Multivariate Analysis & Correlation:**  
  - Correlation matrix to identify linear relationships between numeric features.
  - Heatmaps to visualize correlation strengths.
  - Insights used to understand which features might impact survival.
- **Visualization Tools:**  
  - `Matplotlib` for plotting
  - `Seaborn` for statistical visualizations
  - `Pandas` for data manipulation

## Key Findings (Sample)
- Higher survival rates for females compared to males.
- First-class passengers had better chances of survival than third-class.
- Younger passengers had slightly higher survival probabilities.
- Moderate-sized families survived more often.
- **Correlation Insights:**  
  - `Pclass` negatively correlated with `Fare` (higher class → higher fare).  
  - `Fare` positively correlated with survival (higher-paying passengers more likely to survive).  
  - `SibSp` and `Parch` show weak correlations with survival individually.

## Tools & Libraries
- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Seaborn
