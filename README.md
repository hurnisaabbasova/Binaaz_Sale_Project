# Binaaz Sale Price Prediction Project

This project focuses on predicting apartment prices based on features such as location, area, number of rooms, floor information, and other real estate attributes. The dataset is cleaned, transformed, and used to train machine learning models to estimate property prices.

---

## Project Overview

The goal of this project is to:

- Clean and preprocess raw real estate data
- Perform feature engineering (price per m², floor ratios)
- Train multiple machine learning models
- Evaluate model performance using standard metrics
- Select the best-performing model for predictions

---

## Dataset

The dataset includes features such as:

- `qiymət` (price)
- `sahə` (area in m²)
- `otaq_sayı` (number of rooms)
- `mərtəbə` (floor)
- `ümumi_mərtəbə` (total floors)
- `ünvan` (location)
- `təmir_statusu` (repair condition)
- `kateqoriya` (category)

---

## Data Processing

Key preprocessing steps:

- Handling missing values
- Removing or fixing outliers
- Log transformation of target variable (price)
- Feature engineering:
  - Price per square meter
  - Floor ratio
  - Binary features (ground floor / top floor)

---

## Models Used

The following models were tested:

- Linear Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost (Best performing)

Example best model:

python
XGBRegressor(
    n_estimators=800,
    learning_rate=0.03,
    max_depth=6,
    subsample=0.8,
    colsample_bytree=0.8,
    random_state=42
) 


## Link to Dataset
https://www.kaggle.com/datasets/sehriyarmemmedli/binaaz-sale-project