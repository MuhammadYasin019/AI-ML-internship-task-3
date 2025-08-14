# AI-ML-internship-task-3
# 📈 Tesla Stock Price Prediction
The goal is to predict Tesla's next-day closing stock price using historical data and regression models.

## 🎯 Task Objective

To build and evaluate predictive models that estimate the next day's closing price of Tesla (TSLA) stock based on daily trading features such as Open, High, Low, and Volume.

## 📊 Dataset Used

- Source: [Yahoo Finance](https://finance.yahoo.com/)
- Ticker: TSLA (Tesla Inc.)
- Period: Last 6 months of daily stock data
- Features used:
  - Open
  - High
  - Low
  - Volume
- Target:
  - Next day's closing price (`Next_Close`)

## 🧠 Models Applied

1. **Linear Regression**
   - Simple baseline model
   - Evaluated using Mean Squared Error (MSE) and Mean Absolute Percentage Error (MAPE)

2. **Random Forest Regressor**
   - Ensemble model for improved accuracy
   - Evaluated using MSE and MAPE

## 📌 Key Results and Findings

| Model                  | MSE       | Accuracy (%) |
|------------------------|-----------|---------------|
| Linear Regression      | *e.g., 15.23* | *e.g., 94.12%* |
| Random Forest Regressor| *e.g., 10.87* | *e.g., 96.45%* |

- Random Forest outperformed Linear Regression in both error metrics and prediction accuracy.
- Visual plots show closer alignment between predicted and actual prices using Random Forest.
