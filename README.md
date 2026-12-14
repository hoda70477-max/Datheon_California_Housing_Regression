# California Housing Price Prediction

## Project Overview

This project predicts median house values using the California Housing dataset.

It was developed as part of the Datheon Machine Learning & Data Science Internship.

## Objectives

- Explore and analyze the California Housing dataset.
- Handle missing values using imputation.
- Analyze correlations and multicollinearity.
- Engineer meaningful features and interaction terms.
- Apply numerical scaling and categorical encoding.
- Train and compare OLS, Ridge, and Lasso regression models.
- Evaluate models using RMSE, MAE, and R-squared.

## Dataset

- Dataset: California Housing
- Source: https://raw.githubusercontent.com/ageron/handson-ml2/master/datasets/housing/housing.csv
- Rows: 20,640
- Original columns: 10
- Target variable: median_house_value

The target values have an upper cap of 500,001 in the supplied dataset.

## Methodology

1. Exploratory Data Analysis (EDA).
2. Missing value and duplicate inspection.
3. Feature engineering:
   - rooms_per_household
   - bedrooms_per_room
   - population_per_household
4. Train-test split (80% training, 20% testing).
5. Numerical preprocessing using median imputation and standardization.
6. Categorical preprocessing using most-frequent imputation and One-Hot Encoding.
7. Pairwise interaction feature generation.
8. Multicollinearity analysis using Variance Inflation Factor (VIF).
9. Model training and hyperparameter tuning using GridSearchCV.
10. Model evaluation and residual analysis.

## Models

- Ordinary Least Squares (OLS)
- Ridge Regression (L2)
- Lasso Regression (L1)

## Test Results

| Model | RMSE | MAE | R-squared |
|---|---:|---:|---:|
| OLS | 65,509.79 | 45,604.19 | 0.6725 |
| Ridge | 65,999.17 | 46,409.32 | 0.6676 |
| Lasso | 67,878.59 | 48,383.91 | 0.6484 |

Ridge achieved the lowest cross-validation RMSE (64,518.73), while OLS achieved the best metrics on the current test split.

These results should be interpreted with the development history in mind: the test set was examined during model development and was not kept as a completely untouched final evaluation set.

## Visualizations

The results directory contains:
- Actual vs. Predicted plots.
- Residual distribution plots.
- Model comparison results.

## Project Structure

`	ext
Datheon_California_Housing/
├── data/
│   └── housing.csv
├── notebooks/
│   └── California_Housing_Regression.ipynb
├── results/
│   ├── model_comparison.csv
│   ├── model_residual_analysis.png
│   └── updated_model_residual_analysis.png
├── requirements.txt
├── README.md
└── .gitignore
