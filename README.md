# Overview

This project analyzes Tata Consultancy Services (TCS) stock data to understand price behavior, explore trading signals, and build prediction models.

Using real historical data provided in the CSV files, I walk through:

-cleaning the data

-exploring key trends

-calculating moving averages

-analyzing volume, dividends & splits

-creating trading signals

-forecasting with ML (Linear Regression)

-forecasting with LSTM (Deep Learning)


# What’s Included

*Jupyter Notebook (TCS_stock_history.ipynb)

*Datasets:

TCS_stock_history.csv

TCS_stock_action.csv

TCS_stock_info.csv

Clean visualizations for price trends, volume, moving averages, and signals


# What This Project Does
1. Data Cleaning

-Convert Date to datetime

-sort by date

-ensure numeric types for Open/High/Low/Close

-handle missing values via forward-fill

2. Exploratory Data Analysis

-TCS Close Price over time

-Volume, Dividends, Splits trends

-Close vs Volume

-Dividends vs Close

-Stock Splits vs Close

-30-day moving average

-Daily % price change distribution

These charts reveal long-term growth, volume spikes, volatility, and corporate actions.

 3. Moving Average Signals

-5-day vs 30-day moving averages

-Buy/Sell signal generation

-Signal visualization on price chart


 4. Feature Engineering

-Year, Month, Day, Day of Week

-Previous day Close (lag)

-Moving averages

 5. Machine Learning Model

-Train/Test split

-Predict the Close price using technical + date features

-Evaluate using RMSE & R²

 6. LSTM Deep Learning Model

-Normalization

-Reshaping data

-Training LSTM

-Predicting final prices

-Actual vs Predicted visualization

-MAE evaluation

