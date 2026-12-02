# Member 5: forecast files and Power BI

## data/forecast_intermediate.csv
Built from the walk-forward predictions in Notebook 3 (classical models) and
Notebook 4 (Ridge and gradient boosting). In each notebook the predicted return
was converted to a price forecast (close x exp(predicted return)), each row was
labelled with the day being forecast, and the two tables were joined on date.
Columns: actual_close, Naive, Drift, Moving average (20 days), Simple exponential
smoothing, ARIMA(2,1,0), ARMA(1,0), ARMAX(1,0), Ridge, Gradient boosting.
Rows: 1,781 (one-day-ahead back-test forecasts).

## data/forecast_basic.csv
63-day forecast from Notebook 7 (gradient boosting, quantile 10% to 90% range),
columns renamed to date, forecast, lower, upper.

## data/model_metrics.csv
RMSE, MAE, out-of-sample R2 and Diebold-Mariano p-values copied from the outputs
of Notebooks 3 and 4, for the Power BI metrics table.
