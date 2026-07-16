# Can a Complex Model Beat Last Year?

Not in this experiment. That is the most important result of this version.

## What was tested?

German electricity consumption was studied at hourly, daily and weekly frequencies. The source series contains 50,400 hourly observations between January 2015 and September 2020. After incomplete boundary weeks were removed, 299 complete weeks remained. The first 195 weeks formed the training history and the next 104 weeks became a fixed two-year test.

Mean, naive, drift, seasonal naive, SARIMA, SARIMAX and recursive Gradient Boosting all faced the same weekly origin. The LSTM was evaluated separately as a rolling day-ahead service.

## Which weekly forecast worked best?

Seasonal naive won with an RMSE of 2.99 GW, an MAE of 2.29 GW and a MAPE of 4.36%. It simply repeated the final 52 training weeks across the two-year horizon.

Conditional Gradient Boosting using observed weather was closest at 3.13 GW RMSE, or 4.8% worse. Without future weather, the calendar-based version recorded 3.18 GW and was 6.5% worse.

## Why did SARIMA struggle?

The AIC search selected SARIMA (1,2,6)(1,1,1) with a 52-week period. It fitted the training data but produced a test RMSE of 10.27 GW, an MAE of 8.76 GW and a positive bias of 8.76 GW. Its covariance matrix was nearly singular, and residual dependence remained at lag 12.

This is a useful failure. A low information criterion describes in-sample fit; it does not promise a stable two-year forecast.

## Did temperature and holidays help?

They improved a weak statistical model but did not rescue it. Holidays alone reduced RMSE to 9.49 GW, temperature reduced it to 8.90 GW, and the combined SARIMAX reached 7.76 GW. All remained far behind 2.99 GW.

Holiday dates are known in advance. Test-period temperature is not. The weather results are therefore conditional unless a genuine weather forecast is supplied.

## Was the LSTM better?

Only under one measure. Its hourly day-ahead RMSE was 3.84 GW compared with 4.29 GW for hourly seasonal naive, an improvement of 10.6%. But its MAE increased from 2.49 GW to 2.72 GW, MAPE rose from 4.66% to 5.25%, and bias increased from 0.02 GW to 0.72 GW.

It reduced some large misses while making the typical error worse. That may be useful for peak-sensitive operations, but it is not an overall victory.

## How do I run it?

The Git repository already holds the Word analysis and Python notebook. In a terminal, prepare Python as follows:

```bash
python -m venv .venv
source .venv/bin/activate
pip install jupyterlab pandas numpy scipy matplotlib seaborn statsmodels scikit-learn tensorflow openpyxl
jupyter lab
```

Windows users can activate the same environment with `.venv\Scripts\Activate.ps1`. Open the notebook displayed in JupyterLab and run all cells in their existing order. Read the Word report for the complete academic discussion.

