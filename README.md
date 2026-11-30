# HIV Trends Analysis and Predictive Modelling Using Data Science

## 1. Project Overview

This project focuses on analysing HIV trends using data science and machine learning techniques. It examines historical HIV incidence data to understand changes over time, identify patterns, and explore predictive modelling.

The project uses data obtained from UNAIDS and applies Python-based data analysis, data visualisation, and machine learning algorithms to study global and India-specific HIV trends.

## 2. Team Details

**Team Name:** Data Sparks

**Team Members:**
- Gade Vaishnavi
- G. Varshini
- Kacham Rohan
- Pabba Aashrai

**Domain:** Healthcare and Public Health

**Academic Year:** 2026–2027

## 3. Objectives

- Analyse historical HIV incidence trends.
- Study global and India-specific HIV patterns.
- Perform data cleaning and preprocessing.
- Visualise HIV trends using graphs and charts.
- Apply machine learning regression algorithms.
- Evaluate model performance using suitable metrics.
- Understand the limitations of predictive modelling with available data.

## 4. Dataset Description

**Dataset Source:** UNAIDS Global HIV Estimates Dataset (2026)

The dataset contains HIV-related estimates and information such as:

- Indicator
- Unit
- Subgroup
- Area
- Area Level
- Time Period
- Source
- Data Value
- Data Denominator
- Footnote

The dataset is used to study HIV incidence patterns across different geographical areas and time periods.

## 5. Technologies Used

- **Programming Language:** Python
- **Platform:** Google Colab
- **Libraries:**
  - Pandas
  - NumPy
  - Matplotlib
  - Seaborn
  - Scikit-learn

## 6. Methodology

The project follows these steps:

1. Data Collection – Obtaining HIV-related data from UNAIDS.
2. Data Understanding – Examining dataset structure, columns, and data types.
3. Data Preprocessing – Handling missing values and preparing the data.
4. Exploratory Data Analysis – Analysing trends and patterns.
5. Data Visualisation – Creating graphs and charts.
6. Feature Selection – Identifying relevant variables.
7. Model Building – Applying regression algorithms.
8. Model Evaluation – Measuring model performance.
9. Interpretation – Understanding the results and limitations.

## 7. Machine Learning Algorithms

Three regression algorithms were explored:

### Linear Regression
Used to model the relationship between the selected input variables and HIV incidence.

### Decision Tree Regression
Used to model relationships through decision-based splits.

### Random Forest Regression
Uses multiple decision trees to produce a combined prediction.

## 8. Model Evaluation

The models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R-squared (R²).

| Algorithm | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 0.0283 | 0.0321 | -1.7861 |
| Decision Tree Regression | 0.0614 | 0.0643 | -10.1953 |
| Random Forest Regression | 0.0613 | 0.0643 | -10.1695 |

Linear Regression performed comparatively better among the three models. However, all three models produced negative R² values, indicating that their predictive performance was poor.

## 9. Key Findings

- Global HIV incidence showed a decreasing trend between 1990 and 2025.
- Global incidence decreased from approximately 0.473667 in 1990 to 0.154181 in 2025.
- This represents an approximate reduction of 67.5%.
- India-specific analysis also showed a decrease between the available observations for 2010 and 2025.
- The available India observations were insufficient to establish a continuous annual trend or build a reliable India-specific time-series model.

## 10. Limitations

- Missing values were present in the dataset.
- The number of available India-specific annual observations was limited.
- All evaluated regression models had negative R² values.
- The available data limited the reliability of predictive modelling.

## 11. Conclusion

This project demonstrates how data science techniques can be applied to analyse HIV incidence trends and explore predictive modelling.

The analysis identified a declining global HIV incidence trend over the period studied. Three regression algorithms were evaluated, with Linear Regression performing comparatively better than the other two models.

However, the negative R² values and limited India-specific observations highlight the need for more complete data and further model improvement.

## 12. Google Colab Notebook

Project implementation:

[Open HIV Trends Analysis in Google Colab](https://colab.research.google.com/drive/1rHIHWxndiOTiNrokCDUJVeQcOckVp9Mr?usp=sharing)

## 13. Repository Structure

```text
HIV-Trends-Analysis-and-Predictive-Modelling/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   └── README.md
│
├── docs/
│   └── Final_Project_Report.pdf
│
├── notebooks/
│   └── project_notebook.ipynb
│
├── results/
│   └── README.md
│
└── video/
    └── PROJECT_DEMO_VIDEO_LINK.txt
```

## 14. References

- UNAIDS Global HIV Estimates Dataset (2026)
- UNAIDS Official Website
- Pandas Documentation
- Matplotlib Documentation
- Scikit-learn Documentation

---

**Project Title:** HIV Trends Analysis and Predictive Modelling Using Data Science

**Team:** Data Sparks

**Domain:** Healthcare and Public Health
