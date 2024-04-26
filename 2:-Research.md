# Literature Review AND Alternative Methods
1. Autoregressive Integrated Moving average (ARIMA)
Literature Review: Forecasting in Short-Term Planning and Management for a Casino Buffet Restaurant.
The double moving average (DMA) demonstrated the lowest absolute error scores in forecasting customer counts at a buffet restaurant in a casino as compared to multiple regression, exponential smoothing, and Holt-Winter’s additive seasonal model. ARIMA is more complex and captures correlation in the data at 2 consecutive time points. It combines autoregressive, differencing, and moving average components, making it capable of capturing both short-term and long-term dependencies in the data.

2. Prophet 
Literature Review: Time series analysis and forecasting of coronavirus disease in Indonesia using ARIMA model and PROPHET.
Prophet outperformed ARIMA in predicting COVID-19 cases in Indonesia. It can handle irregularities and multiple seasonalities. and is particularly effective for forecasting rapidly changing trends.

3. Long Short-Term Memory (LSTM)
Literature Review: Machine Learning based Restaurant Sales Forecasting.
LSTM performed better for one-week forecasting in restaurant sales. The model handles sequential data and captures temporal dependencies. 

4. Multiple regression
Literature Review: Forecasting Restaurant Sales Using Multiple Regression And Box-Jenkins Analysis.
Multiple regression performed better than ARIMA for predicting weekly restaurant sales. It is simple and effective for linear and predictable datasets. It is effective for capturing relationships between predictors and sales in datasets with straightforward patterns.

# Justification: Prophet
The prophet model is well-equipped to handle time series data that exhibit clear seasonality. This is achieved through its use of an additive model, where non-linear trends are fitted with seasonal compounds that operate on different timescales - daily, weekly, and yearly. 

Prophet incorporates a holiday effect component in its model, designed to capture the impact of holidays, which can often cause anomalies and spikes in the data. While seasonal ARIMA models can account for seasonal patterns, they struggle with irregular seasonal patterns such as public holidays. SARIMA models require a fixed, predictable seasonal pattern to work optimally, which may not be suitable.

Although LSTM models are capable of incorporating additional attributes like public holidays, they require long sequences and larger datasets to perform optimally. With our dataset having only four cycles of public holidays, LSTM might not accurately predict the effect of holidays on customer inflow.

Multiple regression models assume a linear and constant relationship between predictors and the response variable over time. Additionally, multiple regression models do not explicitly account for seasonality and trends. 

Given the seasonal nature of our dataset with irregularities such as public holidays, and the need to capture non-linear and varying patterns over time, Prophet emerges as the best choice for forecasting customer inflow. 
