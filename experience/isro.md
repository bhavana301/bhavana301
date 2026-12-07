# Spatiotemporal Weather Forecasting

**Machine Learning Intern · Indian Space Research Organisation · May 2024**

Time-series modeling · Satellite imagery · Probabilistic forecasting · GPU inference

## Engineering problem

Weather prediction requires modeling temporal dynamics alongside spatial observations. Forecasts also need meaningful uncertainty estimates and evaluation that respects the chronological order of observations.

## Contributions

- Developed a spatiotemporal forecasting pipeline integrating satellite imagery and meteorological time series with CNN-LSTM and PatchTST architectures.
- Designed a probabilistic forecasting framework using quantile regression and conformal prediction.
- Engineered GPU-accelerated inference, distributed preprocessing and automated rolling-window backtesting.

## System overview

```mermaid
flowchart TD
    A[Satellite imagery] --> C[Spatiotemporal forecasting]
    B[Meteorological time series] --> C
    C --> D[Temperature forecasts]
    C --> E[Quantile regression and conformal prediction]
    E --> F[Prediction intervals]
    D --> G[Rolling-window backtesting]
    F --> G
```

## Engineering outcomes

| Metric | Result |
| --- | ---: |
| Temperature MAE vs standalone CNN-LSTM | 21% reduction |
| Empirical coverage of nominal 90% prediction intervals | 90.4% |
| Forecast throughput | 4.2× |

## Technical focus

CNN-LSTM · PatchTST · Quantile regression · Conformal prediction · GPU inference · Distributed preprocessing · Rolling-window backtesting

[Back to portfolio](../README.md)
