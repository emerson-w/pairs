# Pairs Trading: A Traditional + ML Approach
**TML193 Project — Emerson Wang**

A pairs trading strategy built on cointegration analysis, backtested on U.S. equities, with a machine learning upgrade that replaces fixed z-score thresholds with a regression-based signal.

---

## Overview

Pairs trading is a market-neutral strategy that exploits the historical price relationship between two correlated stocks. When the spread between them diverges beyond a threshold, we go long the undervalued stock and short the overvalued one, betting the spread reverts to its mean.

This project covers:
1. Scanning for cointegrated pairs across "boring industry" sectors using the Engle-Granger test
2. Backtesting a traditional mean-reversion strategy on the best pair (XEL/WEC)
3. Upgrading the entry signal using OLS regression to predict next-day spread changes

---

## Notebooks

| Notebook | Description |
|---|---|
| `pairs_cointegration_analysis.ipynb` | Downloads price data for ~43 tickers across 9 sectors, runs Engle-Granger cointegration tests on all pairwise combinations, and ranks results by p-value |
| `xel_wec_backtest.ipynb` | Full backtest of the traditional ±1.5σ entry / ±0.5σ exit strategy on XEL/WEC, including equity curve, Sharpe ratio, drawdown, and trade log |
| `ML_Upgrade.ipynb` | ML-enhanced strategy using OLS regression with features: z-score, 10-yr yield change, XLU sector return, and spread momentum |

---

## Strategy

**Pair:** XEL (Xcel Energy) / WEC (WEC Energy Group) — both regulated utilities  
**Engle-Granger p-value:** 0.009 (training set)  
**Hedge ratio:** 0.726

**Traditional rules:**
- Enter long/short when spread z-score crosses ±1.5σ
- Exit when z-score reverts to ±0.5σ

**ML upgrade:**
- OLS regression predicts next-day spread change using z-score, macro features, and momentum
- Trade only when predicted change exceeds 0.5 × training standard deviation

---

## Sectors Scanned

Industrial REITs, Residential REITs, Net Lease REITs, Utilities, Consumer Staples, Waste Management, Railroads, Insurance, Cell Towers

---

## Setup

```bash
pip install yfinance statsmodels pandas numpy matplotlib seaborn scikit-learn
```

Then run the notebooks in order:
1. `pairs_cointegration_analysis.ipynb`
2. `xel_wec_backtest.ipynb`
3. `ML_Upgrade.ipynb`

Data is pulled automatically from Yahoo Finance via `yfinance`.

---

## Results

| Metric | Traditional | ML-Enhanced |
|---|---|---|
| Total Return | 22.74% | 14.81% |
| Annualized Return | 7.34% | 4.79% |
| Annualized Volatility | 6.97% | 5.19% |
| Sharpe Ratio | 0.48 | 0.15 |
| Max Drawdown | -6.41% | -3.76% |

The traditional strategy outperforms on returns and Sharpe ratio. The ML strategy trades more frequently but with lower conviction, dragging down risk-adjusted performance. Both strategies are market-neutral with modest drawdowns compared to buy-and-hold. Further feature engineering (spread momentum, rolling correlation) is ongoing.
