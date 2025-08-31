Task 3: Energy Consumption Forecasting

Objective:
Forecast household energy consumption using classical statistical models and machine learning approaches, and compare their performance.

Dataset:
Source: Household Power Consumption Dataset
Granularity: Minute-level readings aggregated to daily averages
Target Variable: Global_active_power

Approach:
Data Preparation
Combined Date and Time columns into a single datetime index
Resampled data into daily frequency
Split into training and testing sets

Models Used:
ARIMA: Autoregressive Integrated Moving Average for classical time series forecasting
Prophet: Additive model for trend and seasonality
XGBoost: Gradient boosting with engineered features (day of week, month)

Evaluation Metrics:
Mean Absolute Error (MAE)
Root Mean Squared Error (RMSE)

Results:
Model	MAE	RMSE
ARIMA	0.2762	0.3497
Prophet	0.2258	0.2890
XGBoost	0.2310	0.3188

Prophet achieved the best performance with the lowest MAE and RMSE.
XGBoost was competitive but slightly less accurate on volatility.
ARIMA provided a weaker baseline.



Insights:

Household energy consumption exhibits clear seasonal and trend patterns.
Prophet is well-suited for such structured time series.
XGBoost could surpass Prophet with additional features such as lag values, rolling averages, or external covariates like weather.
ARIMA, while simple, is less effective for capturing complex consumption dynamics.