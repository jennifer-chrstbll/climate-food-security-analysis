# Climate Impact on National Food Production and Distribution Analysis Using Random Forest Regression and XGBoost

## Overview

This project analyzes the impact of climate change on food production and national food distribution in Indonesia using machine learning approaches.

The study combines climate, agricultural production, population, and food consumption datasets from multiple public sources including:

- Badan Pusat Statistik (BPS)
- Badan Pangan Nasional (BPN)
- NASA POWER Data Access Viewer

Machine learning models were developed to predict food production trends and analyze the relationship between climate variables and agricultural productivity across Indonesian provinces from 2020–2024.

The project focuses on five major food commodities:

- Rice
- Corn
- Potatoes
- Vegetables
- Fruits

The main models used in this research are:

- Random Forest Regression (RFR)
- XGBoost Regression

Additional analyses include:

- SHAP explainability analysis
- Correlation analysis between food commodities
- Feature selection using Mutual Information
- Outlier detection and log transformation
- Food production categorization using Qcut

---

## Features

- Climate-based food production prediction
- Machine learning regression analysis
- SHAP explainability visualization
- Feature importance analysis
- Correlation heatmap analysis
- Multi-commodity agricultural analysis
- Climate impact analysis on food security
- National-scale food distribution insights

---

## Workflow

![Workflow](images/workflow.png)

### Project Pipeline

```text
Dataset Collection
        ↓
Data Preprocessing
        ↓
Feature Selection (Mutual Information)
        ↓
Outlier Detection & Log Transformation
        ↓
Model Training
(Random Forest Regression & XGBoost)
        ↓
Model Evaluation
(R², RMSE, MAE, MSE)
        ↓
SHAP Explainability Analysis
        ↓
Correlation & Food Distribution Analysis
```

---

## Datasets

This project combines datasets from multiple public sources:

### Food & Population Data
- Food consumption per province
- Population statistics
- Rice production
- Corn production
- Vegetable production
- Fruit production

### Climate Data
Obtained from NASA POWER:
- Temperature
- Surface pressure
- Wind speed
- Radiation
- Albedo
- Humidity-related variables

### Time Range
2020–2024

---

## Technologies Used

### Programming & Analysis
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

### Machine Learning
- Scikit-learn
- XGBoost
- Random Forest Regression
- SHAP

### Data Processing
- Mutual Information Feature Selection
- Qcut Categorization
- Log Transformation
- Correlation Analysis

---

## Repository Structure

```text
climate-food-security-analysis/
│
├── README.md
├── LICENSE
│
├── notebooks/
│   ├── SATRIA_DATA_Step_1_(Pola_Konsumsi).ipynb
│   ├── SATRIA_DATA_Step_2_(Iklim_&_Produksi).ipynb
│   └── SATRIA_DATA_Step_3_(Prediksi_Akhir).ipynb
│
├── sample_data/
│   ├── 1741160783.csv
│   ├── SumateraSelatan_SuhuMin.csv
│   └── README.md
│
├── images/
│   ├── workflow.png
│   ├── preprocessing.png
│   ├── boxplot_before_after.png
│   ├── feature_importance.png
│   ├── shap_analysis.png
│   ├── rfr_results.png
│   ├── xgboost_results.png
│   ├── correlation_heatmap.png
│   └── food_distribution_map.png
│
└── paper/
    └── paper.pdf

```

---

## Machine Learning Models

### Random Forest Regression (RFR)

Random Forest Regression demonstrated strong and stable performance across multiple food commodities with better generalization capability on testing data.

### XGBoost Regression

XGBoost achieved high training performance but showed signs of overfitting on several commodities, especially vegetables and fruits.

---

## Evaluation Metrics

The models were evaluated using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R² Score

R² was used as the primary metric for comparing model performance.

---

## SHAP Explainability Analysis

SHAP (SHapley Additive exPlanations) was used to analyze the contribution of climate variables toward food production predictions.

Key influential variables include:

- Atmospheric radiation
- Temperature range
- Wind speed
- Surface pressure
- Albedo

---

## Visualizations

### Preprocessing & Outlier Handling

![Preprocessing](images/preprocessing.png)

### Feature Importance

![Feature Importance](images/feature_importance.png)

### SHAP Analysis

![SHAP Analysis](images/shap_analysis.png)

### Correlation Heatmaps

![Correlation Heatmap](images/correlation_heatmap.png)

---

## Key Findings

- Climate variables significantly affect agricultural productivity.
- Random Forest Regression generally achieved better generalization performance than XGBoost.
- Several Indonesian provinces showed strong food commodity substitution patterns.
- Regions with stable climate conditions tended to produce food surpluses.
- Distribution inequality remains a major challenge for national food security.

---

## Research Paper

[Read Full Paper](paper/paper.pdf)

---

## Google Colab Notebooks

### Preprocessing Notebook
[Open Notebook](YOUR_LINK_HERE)

### Modeling Notebook
[Open Notebook](YOUR_LINK_HERE)

### Correlation Analysis Notebook
[Open Notebook](YOUR_LINK_HERE)

---

## Future Improvements

- Add temporal forecasting models
- Integrate geospatial analysis
- Include monthly climate resolution
- Develop interactive dashboards
- Add deep learning forecasting approaches
- Deploy real-time food security monitoring systems

---

## Authors

Statistics Essay Competition — SATRIA DATA 2025  
Universitas Islam Indonesia