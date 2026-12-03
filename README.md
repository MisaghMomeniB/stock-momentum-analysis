# Stock Momentum Analysis

An educational time-series analysis of historical stock prices, technical indicators, simulation and backtesting.

## Requirements

Python 3, pandas, numpy, matplotlib, seaborn, statsmodels and plotly.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/stock-momentum-analysis.git
cd stock-momentum-analysis
pip install pandas numpy matplotlib seaborn statsmodels plotly
python analysis.py
```

## Features and usage

Provide Data.csv with Date, Close and Volume columns. The script cleans and sorts dates, forward-fills missing data, computes returns, MACD, Bollinger Bands, RSI, 50/200-period EMA, annualized return/volatility ratio, ARIMA(5,1,0) ten-step forecast, 1,000 simulated 252-day paths and a lagged 7/30-period crossover backtest. It exports analyzed_stock_data.csv.

## Project structure

analysis.py — entire analysis pipeline; Data.csv — input; analyzed_stock_data.csv — generated output.

## Limitations and development notes

Educational analysis only. The reported Sharpe-like ratio assumes zero risk-free return; simulations assume normal returns and backtests omit trading costs. No out-of-sample validation is implemented. Chained assignment and older fillna syntax may need adjustments for newer pandas.

## Contributing

Report issues with reproducible steps and submit focused pull requests describing the change and validation performed. Respect existing project licenses and attribution.
