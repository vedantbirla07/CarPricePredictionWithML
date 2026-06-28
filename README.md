# Car Price Prediction

End-to-end machine learning project to predict used car selling prices.

## Overview
- Exploratory Data Analysis (EDA) on used car dataset
- Feature engineering: Car Age, Brand Goodwill, Price Per Year
- Compared 7 regression models: Linear, Lasso, Ridge, Decision Tree, Random Forest, Gradient Boosting, XGBoost
- Best model selected via 5-fold Cross Validation + GridSearchCV tuning

## Models Used
| Model | CV R² |
|-------|--------|
| Linear Regression | ~0.97 |
| Random Forest | ~0.98 |
| XGBoost | ~0.98 |

## Libraries
`pandas` `numpy` `scikit-learn` `matplotlib` `seaborn` `xgboost`

## Dataset
[Car Price Prediction - Kaggle](https://www.kaggle.com/datasets/vijayaadithyanvg/car-price-predictionused-cars)

## How to Run
1. Clone this repo
2. Install requirements: `pip install pandas numpy scikit-learn matplotlib seaborn xgboost`
3. Open `main.ipynb` in Jupyter Notebook
