# ⚡ VoltCast: Electricity Production Forecasting with SARIMA vs LSTM

Time series project that forecasts monthly electricity production with a classical statistical
model (**SARIMA**) and a deep learning model (**LSTM**), then compares the two.

## What's inside

- **Exploration:** visualisation, trend and seasonality
- **Stationarity:** ADF test, differencing, ACF/PACF analysis
- **SARIMA:** order selection by AIC, residual diagnostics, evaluation on a held-out test set
- **LSTM:** sequence windowing, training and forecasting
- **Comparison:** SARIMA vs LSTM error metrics and forecast plots

| File | What it is |
|---|---|
| `finalproject.ipynb` | The full notebook with saved outputs |
| `Report - Electricity Production Forecasting.docx` | Written project report |

## Run it

```bash
pip install pandas numpy matplotlib statsmodels scikit-learn tensorflow kagglehub jupyter
jupyter notebook finalproject.ipynb
```

The notebook downloads the dataset automatically with `kagglehub`
([shenba/time-series-datasets](https://www.kaggle.com/datasets/shenba/time-series-datasets), file `Electric_Production.csv`).

## License

[MIT](LICENSE)
