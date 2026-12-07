# Household Power Forecasting: Current Intensity Analysis

## Research Focus
This study examines whether historical current intensity and other electrical measurements improve 24-hour household electricity demand forecasts.

## Data and Preparation
The [UCI Individual Household Electric Power Consumption dataset](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption) is converted from minute-level readings to hourly observations. `Global_active_power` (kW) is the prediction target.

Exploratory analysis includes electrical correlations, daily and weekly patterns, STL decomposition, and stationarity tests.

## Forecasting Methods
Ten models are investigated:
- Five benchmarks: historical mean, naive, drift, daily seasonal naive and weekly seasonal naive
- ARIMA, SARIMA and SARIMAX with AIC-based selection
- Random Forest with historical electrical and calendar features
- TimesFM foundation model with context-length experiments

## Performance Assessment
The final 14 days are evaluated through 24-hour forecasts. MAE, RMSE and bias are used to compare models, alongside residual diagnostics, prediction intervals, peak-demand errors and forecast-horizon accuracy.

Special attention is given to whether historical current intensity provides useful predictive information without using future measurements.

## Reproducing the Analysis
1. Open `24146674.ipynb` in Google Colab.
2. Execute the cells in sequence and install dependencies when requested.
3. Inspect the generated visualisations, model comparisons and forecast results.

The notebook uses Python, Pandas, NumPy, Statsmodels, Scikit-learn, Matplotlib, PyTorch and Transformers.

## Study Objective
To identify whether additional electrical measurements improve forecasting accuracy sufficiently to justify more complex models.
