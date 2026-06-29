# Used Car Price Predictor

## Project Overview
An end-to-end machine learning pipeline designed to forecast used car market prices based on historical vehicle data.

## Features
- **Data Engineering**: Processed 8,000+ entries, including feature derivation ("Car age") and one-hot encoding for categorical variables.
- **Model Performance**: Utilized a `RandomForestRegressor` (500 estimators) to achieve an $R^2$ score of 0.835 and an MAE of 66,818.
- **Insights**: Identified "Type_SUV" and "Car age" as primary drivers of vehicle price depreciation.
- **Implementation**: Includes a custom CLI for real-time price estimation.

## Tech Stack
- **Languages**: Python
- **Libraries**: Pandas, NumPy, Scikit-Learn, Seaborn, Matplotlib
