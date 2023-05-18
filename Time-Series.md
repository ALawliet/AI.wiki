ARIMA
- requires stationary data (mean should be constant and volatility should be constant)
  - so not true for price data, should use returns to forecast instead

https://www.youtube.com/watch?v=_ZQ-lQrK9Rg&t=586s&ab_channel=CodeEmporium

trad models
- univariate models (only 1 time series): ARIMA, SARIMAAX, Prophet, Neural Prophet (Prophet models can't add regressors where we don't have future values, we must have the features ahead of time, so we can only use past data) 
- multivariate models (more than 1 time series): Vector Autoregression 
- recursive, extendable to the future
- tough to get right
- can't add time varying features (mostly true for univariate models)

ML models (regression)
- models: NN regressor with 1 output, Catboost regressor (uses gradient boost instead of random forest), any regressor
- direct, only for the given time horizon, tough to extend
- easy to get right
- can add time varying variables as features

https://www.youtube.com/watch?v=bn8rVBuIcFg&ab_channel=InfoQ
- supply and demand marketplace, anomaly detection, capacity planning

classical, statistical (R: forecast)
- biggest problem is entering exogenous variables is not possible
- methods 
  - ARIMA
  - exponential smoothing: Holt-Winters, Theta

ML
- methods 
  - quantile regression forest (QRF)
  - support vector regression (SVR)
  - recurrent neural networks (RNN)
    - best with big data
    - use LSTM 

https://www.youtube.com/watch?v=i7JNt5qN2Sg&t=185s&ab_channel=Databricks
- covid map, electricity grid management, supply and demand
- statistics/econometrics: ARIMA, exponential smoothing, linear regression, GARCH, state space models, signal decomposition, markov switching models
- ML: NN, SVM, DT, k-NN
  - better forecasting accuracy, pipeline simplification, scalability (add exogenous features, GPU speed)