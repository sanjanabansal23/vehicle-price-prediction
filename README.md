# Vehicle Price Prediction

A machine learning project that predicts vehicle selling prices using three different regression models, comparing their performance on a real-world automotive dataset from Kaggle.

## Overview

Vehicle pricing is influenced by a wide range of factors — fuel type, transmission, mileage, ownership history, and more. This project builds and evaluates multiple ML models to accurately predict a vehicle's selling price based on these variables.

## Dataset

**Source:** [CardDekho Dataset on Kaggle](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho)

| Column | Description |
|--------|-------------|
| Car_Name | Name of the car |
| Year | Year the car was bought |
| Selling_Price | Price the owner wants to sell at |
| Present_Price | Current ex-showroom price |
| Kms_Driven | Distance driven (km) |
| Fuel_Type | Petrol / Diesel / Other |
| Seller_Type | Dealer or Individual |
| Transmission | Automatic or Manual |
| Owner | Number of previous owners |

## Experiments

### Experiment 1 — Linear Regression
- Baseline model
- R² Score: **82%**

### Experiment 2 — Gradient Boosting
- Sequential ensemble method
- R² Score: **99%**

### Experiment 3 — Decision Tree
- Hierarchical splitting model
- R² Score: **97%**

## Results

| Model | R² Score |
|-------|----------|
| Linear Regression | 82% |
| Decision Tree | 97% |
| Gradient Boosting | **99%** |

Gradient Boosting performed best, showing that ensemble methods significantly outperform simple regression for pricing problems.

## Key Findings

- Present price and fuel type are the strongest predictors of selling price
- Encoding categorical variables (fuel type, transmission) is essential for tree-based models
- Boosting methods handle non-linear relationships in pricing data far better than linear regression

## Tech Stack

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## How to Run

```bash
git clone https://github.com/yourusername/vehicle-price-prediction
cd vehicle-price-prediction
pip install pandas scikit-learn matplotlib jupyter
jupyter notebook
```
