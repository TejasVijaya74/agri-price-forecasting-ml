# Monthly Price Forecasting using SARIMAX

## Overview
This project forecasts average monthly prices using time series forecasting techniques.  
The model is built using SARIMAX with proper preprocessing, transformation, and evaluation.

## Dataset
- `date`: Monthly timestamp  
- `avg_monthly_price`: Average price  

## Approach
- Data cleaning and preprocessing  
- Structural break handling (recent data focus)  
- Log transformation for stability  
- AutoARIMA for parameter tuning  
- SARIMAX for forecasting  

## Evaluation
- MAE  
- RMSE  
- MAPE  

## Forecast
- Predicts next 12 months of prices  
- Ensures realistic trend alignment  

## Tech Stack
- Python  
- Pandas, NumPy  
- Statsmodels, pmdarima  
- Matplotlib, Seaborn  
