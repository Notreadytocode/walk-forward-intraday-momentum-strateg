# Walk-Forward Validated Intraday Momentum Trading Strategy

## Overview

This project develops and evaluates a systematic intraday momentum trading strategy using historical minute-level market data.

The strategy combines:

- Short-term price momentum
- Multi-period moving averages
- Volatility regime detection
- Volume confirmation
- Trend regime classification
- Long-only signal filtering
- Fixed holding-period backtesting
- Walk-forward out-of-sample validation

The objective is not simply to maximize historical returns, but to evaluate whether the strategy remains reasonably stable when parameters are estimated using past data and evaluated on unseen future data.

---

## Strategy Architecture

The research pipeline follows:

Raw Market Data  
↓  
Feature Engineering  
↓  
Momentum Signals  
↓  
Volume Confirmation  
↓  
Trend Filtering  
↓  
Volatility Regime Filtering  
↓  
Long-Only Signal  
↓  
Walk-Forward Validation  
↓  
Transaction Cost Analysis  
↓  
Robustness Testing  
↓  
Final Unseen Holdout

---

## Features

The strategy uses several market-derived features:

### Momentum

- 5-minute momentum
- 20-minute momentum
- 1-minute returns

### Trend

- SMA 5
- SMA 20
- SMA 60
- Trend strength
- Trend regime

### Volatility

- 20-period volatility
- 60-period volatility
- ATR
- True range
- Volatility regime

### Volume

- 20-period volume moving average
- Relative volume
- Volume confirmation

---

# Validation Methodology

A major focus of this project was avoiding overfitting.

Instead of randomly splitting time-series data, the strategy was evaluated using walk-forward validation.

Each fold follows:

Training data
→ Estimate parameters
→ Generate signals on unseen test data
→ Record OOS trades
→ Move forward in time

Three walk-forward folds were evaluated.

---

# Walk-Forward Results

| Metric | Result |
|---|---:|
| Walk-forward trades | 11 |
| Mean return/trade | 0.1648% |
| Median return/trade | 0.2069% |
| Win rate | 72.73% |
| Profit factor | 4.08 |
| Total compounded return | 1.82% |
| Maximum drawdown | -0.59% |

---

# Transaction Cost Robustness

The strategy was tested under increasing slippage assumptions.

| Slippage | Mean Return | Win Rate | Profit Factor | Total Return |
|---:|---:|---:|---:|---:|
| 0.00 | 0.1648% | 72.73% | 4.08 | 1.81% |
| 0.25 | 0.1628% | 72.73% | 4.01 | 1.79% |
| 0.50 | 0.1609% | 72.73% | 3.94 | 1.77% |
| 0.75 | 0.1589% | 72.73% | 3.88 | 1.75% |
| 1.00 | 0.1569% | 72.73% | 3.82 | 1.73% |

The strategy remained profitable under the tested slippage assumptions.

---

# Holding Period Robustness

Different holding periods were evaluated:

| Holding Period | Trades | Mean Return | Win Rate | Profit Factor |
|---:|---:|---:|---:|---:|
| 15 min | 30 | 0.0969% | 63.33% | 5.39 |
| 30 min | 21 | 0.1953% | 71.43% | 10.69 |
| 45 min | 19 | 0.2580% | 84.21% | 12.53 |
| 60 min | 17 | 0.3341% | 76.47% | 11.19 |
| 90 min | 15 | 0.3634% | 80.00% | 6.36 |
| 120 min | 12 | 0.4013% | 75.00% | 7.52 |

The positive performance was not isolated to a single holding period.

---

# Additional Robustness Tests

The research included:

### Monte Carlo simulation

Used to evaluate the range of possible equity outcomes under different trade orderings.

### Permutation benchmark

Compared strategy trade returns against randomly selected market returns.

### Drawdown analysis

Measured maximum drawdown and losing streaks.

### OOS stability

Performance was examined across early, middle, and late sections of the out-of-sample period.

### Slippage analysis

Performance was evaluated under multiple transaction-cost assumptions.

### Parameter freezing

Parameters were estimated using historical data and frozen before evaluation on unseen data.

---

# True Final Holdout

After completing walk-forward development, a completely separate final holdout period was created.

## Holdout

- Rows: 60
- Start: 2026-04-15 22:30 UTC
- End: 2026-04-15 23:29 UTC
- Signals: 0
- Trades: 0

The frozen momentum threshold was:

`0.000479979`

The maximum momentum observed during the final holdout was:

`0.000407483`

Therefore, the momentum condition was never satisfied.

Importantly, the threshold was **not lowered after observing the holdout**.

This means the final holdout was kept untouched and was not used for parameter tuning.

---

# Important Limitations

This research should not be interpreted as evidence of guaranteed future profitability.

The main limitations are:

1. The walk-forward sample contains only 11 trades.
2. The final holdout contains no trades.
3. The dataset covers a relatively short period.
4. Transaction costs may differ from the assumptions used.
5. Market microstructure and execution effects are simplified.
6. Larger datasets and multiple market regimes are required for stronger statistical conclusions.

The results therefore represent a research prototype rather than a production-ready trading system.

---

# Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Jupyter Notebook
- Statistical analysis
- Time-series validation

---

# Project Structure

```text
quant-momentum-strategy/
│
├── README.md
├── data/
│   └── README.md
│
├── notebooks/
│   └── quant_momentum_strategy.ipynb
│
├── src/
│   ├── features.py
│   ├── signals.py
│   ├── backtest.py
│   └── walk_forward.py
│
├── results/
│   ├── final_walk_forward_performance.png
│   ├── trade_returns.csv
│   └── performance_summary.csv
│
├── requirements.txt
└── .gitignore
