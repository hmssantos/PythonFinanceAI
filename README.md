# PythonFinanceAI

Reproducible experiments in machine learning and quantitative finance: factor models, portfolio optimization, time-series econometrics and systematic trading strategies, built in Python on real market data.

Each notebook runs end to end on public data, shows its method step by step in the code, and is committed already executed, so the results and charts can be read here without running anything.

## Start here

- **[Alpha research and factor modeling](04_AlphaResearch_FactorModeling.ipynb)**: the full research pipeline, from a PCA risk model fit on the return panel to alpha factors and a portfolio optimized under risk-model constraints with `cvxpy`, validated walk-forward.
- **[Cointegration across asset pairs](10_Cointegration_Multiple_Asset_Pairs.ipynb)**: a screen for cointegrated pairs with Engle-Granger tests, with the surviving spreads traded out of sample as a small portfolio, after transaction costs and taxes.
- **[Portfolio optimization, theory vs. reality](05_PortfolioOptimization_Theory_Reality.ipynb)**: mean-variance weights re-estimated on a rolling basis and compared with what they promised in sample, to make estimation error visible.
- **[Long BTC, short IBOV](13_LongBTC_ShortIBOV_StrategyAnalysis.ipynb)**: a relative-value position held for 12 to 60 months, measured as excess return over the Brazilian cash rate, with inference that accounts for overlapping windows, cost scenarios, taxes and drawdowns during the holding period.

## All notebooks

### Portfolio construction and factor models
- [Smart beta and portfolio optimization](03_SmartBeta_PortfolioOptimization.ipynb): alternative weighting schemes against standard benchmarks, and a convex program that trades portfolio variance against distance to the benchmark, rebalanced over time
- [Alpha research and factor modeling](04_AlphaResearch_FactorModeling.ipynb): PCA risk model, alpha factors and constrained portfolio optimization
- [Portfolio optimization, theory vs. reality](05_PortfolioOptimization_Theory_Reality.ipynb): mean-variance optimization confronted with estimation error

### Statistical arbitrage and relative value
- [Pair trading](09_Profiting_Pair_Trading.ipynb): cointegration test, hedge ratio and spread thresholds, traded out of sample
- [Cointegration across asset pairs](10_Cointegration_Multiple_Asset_Pairs.ipynb): a systematic pair screen traded as a small portfolio with frictions
- [Long BTC, short IBOV](13_LongBTC_ShortIBOV_StrategyAnalysis.ipynb): excess return over cash across holding horizons, with overlap-robust inference, costs, taxes and path risk

### Rule-based strategies
- [Momentum](01_MomentumStrategy_StockAnalysis.ipynb): a momentum signal on single stocks and its risk-adjusted performance
- [Breakout](02_BreakoutStrategy_StockAnalysis.ipynb): rolling high/low breakouts, with formal tests on the distribution of signal returns
- [Support and resistance detection](11_AutomatedDetection_Support_Resistance.ipynb): levels found algorithmically from local price extrema
- [Support and resistance trading on B3](12_Supercharge_AssetRebalancing.ipynb): trades on ten Brazilian stocks triggered by those levels, with a stop-loss and capital-gains tax

### Time-series econometrics
- [Autocorrelation](06_AutocorrelationExplained.ipynb): serial correlation of AAPL and SPY returns with heteroskedasticity-robust bands, and an out-of-sample test of whether it forecasts returns
- [Cross-correlation](07_CrossCorrelation_TechStocks.ipynb): lead-lag relationships between four large tech stocks, with false discovery rate control, Granger tests on discovery and holdout periods, and out-of-sample forecasts
- [Ljung-Box test](08_Ljung_Box_Q_Test.ipynb): standard and robust portmanteau tests, with a Monte Carlo study of their size and power under volatility clustering

## How the notebooks are built

- The question and the approach come first, before any code.
- Estimators, objective functions and test statistics are written out, including annualization conventions and the meaning of each metric.
- Signals, weights and fitted models use only information available at decision time, and train and test periods are explicit.
- Statistical pitfalls are handled where they come up: multiple testing when scanning lags or pairs, overlapping windows in horizon studies, estimation error in optimized portfolios.
- Each notebook ends by separating what the evidence supports from what it does not, such as costs, sample size and survivorship.

## Running the notebooks

```bash
git clone https://github.com/hmssantos/PythonFinanceAI.git
cd PythonFinanceAI
pip install -r requirements.txt
jupyter notebook
```

Market data is downloaded when a notebook runs. Each notebook fixes its data windows with explicit start and end dates, and simulations use fixed random seeds, so a rerun reproduces the committed results up to small revisions in the adjusted prices published by Yahoo Finance. The cointegration screen also fetches its list of B3 tickers from the public [brapi](https://brapi.dev) API when the local file is missing. The requirements pin `pandas` 2.x and `yfinance` 1.0 or later.

## Stack

Python · pandas · NumPy · SciPy · statsmodels · scikit-learn · cvxpy · yfinance · Matplotlib · Plotly · Seaborn

## Articles

Longer walkthroughs of several notebooks are on [Medium](https://medium.com/@hugomichaelisss).

## Author

Hugo Santos, Lead Analytics Engineer at WPP Media, working on causal inference and machine learning for marketing measurement.

[LinkedIn](https://www.linkedin.com/in/hugo-santos-b3449016a) · [GitHub](https://github.com/hmssantos)

## Disclaimer

For research and education only. Nothing in this repository is investment advice.
