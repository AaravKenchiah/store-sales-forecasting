# Retail Demand Forecasting — Time Series Analysis

End-to-end time series forecasting pipeline built to model retail demand 
across stores and product families, using 3M+ rows of transactional data.

## Overview
Retail demand forecasting is a core challenge in supply chain and inventory 
management. This project benchmarks multiple forecasting approaches — from 
naive baselines to gradient boosting — to understand what drives forecast 
accuracy in a multi-store, multi-SKU setting.

## What's in this repo
- Full feature engineering pipeline (lag features, rolling statistics, 
  calendar effects, external signals)
- Model implementations: Naive baseline, ARIMA, Prophet, XGBoost
- Evaluation framework using RMSE and MAE across model types
- ~50% error reduction vs naive baseline achieved with XGBoost

## Technical Stack
- Python, Pandas, NumPy, Scikit-learn
- Statsmodels (ARIMA), Prophet, XGBoost
- Jupyter Notebooks

## Key Findings
- Lag features and rolling means were the strongest predictors of future demand
- XGBoost significantly outperformed statistical models on stores with 
  irregular sales patterns
- Prophet handled seasonality well but struggled with high-variance SKUs

## Skills Demonstrated
Time series forecasting · Feature engineering · Model evaluation · 
Demand planning · Python · Scikit-learn
