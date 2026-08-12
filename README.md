

# Market Risk Modeling and VaR Backtesting using GARCH 📈

## Overview

This project applies GARCH-based volatility modeling to NSE equity portfolio data for market-risk estimation. The framework analyzes daily equity returns, models volatility clustering using GARCH(1,1), estimates Value-at-Risk (VaR) and Expected Shortfall (ES), and evaluates VaR performance through rolling-window backtesting.

The project demonstrates the application of time-series modeling and volatility forecasting to quantitative market-risk measurement.

---

## Features

- **Return Analysis** — Analysis of daily log returns of NSE equities for market-risk modeling
- **Stationarity Testing** — Evaluation of return series characteristics before volatility modeling
- **ACF & PACF Analysis** — Identification of time-series dependence and model characteristics
- **GARCH(1,1) Modeling** — Estimation of conditional volatility and volatility clustering
- **Volatility Forecasting** — Generation of 1-day-ahead conditional volatility estimates
- **Value-at-Risk (VaR)** — VaR estimation at 95% and 99% confidence levels
- **Expected Shortfall (ES)** — Tail-risk estimation beyond the VaR threshold
- **Rolling-Window Backtesting** — Out-of-sample evaluation of VaR performance
- **Kupiec Test** — Statistical evaluation of VaR exception frequency
- **Basel Traffic Light Framework** — Classification of VaR backtesting performance based on exceptions
- **Portfolio Risk Analysis** — Assessment of market risk using NSE equity portfolio data
