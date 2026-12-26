# sector-momentum-backtest
Backtest of a 12-1 cross-sectional Sector Momentum strategy across 9 US Select Sector ETFs vs. SPY (Feb 2006–Dec 2026), including transaction cost and lookback sensitivity analysis.
# 12-1 Sector Momentum vs. Buy & Hold (SPY)

Quantitative backtest of a 12-1 cross-sectional Sector Momentum strategy across 9 core US Select Sector SPDR ETFs benchmarked against `SPY`.

## Backtest Overview
* **Price Data:** Feb 2005 – Dec 2026 (263 monthly observations via `yfinance`, adjusted close)
* **Backtest Period:** Feb 2006 – Dec 2026 (following the 12-month lookback window)
* **Portfolio Construction:** Monthly rebalancing, equal-weighted Top 3 sectors (33.3% each)
* **Execution:** 1-month signal lag (no look-ahead bias)
* **Transaction Costs:** 10 bps one-way applied to portfolio turnover

## Key Results (Feb 2006 – Dec 2026)

| Strategy | CAGR | Volatility | Sharpe | Max Drawdown | Final Value ($1) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **12-1 Momentum (Gross)** | 10.06% | 14.98% | 0.67 | -41.21% | $7.42 |
| **12-1 Momentum (Net, 10 bps)** | 9.78% | 14.98% | 0.65 | -41.31% | $7.04 |
| **SPY (Buy & Hold)** | 10.77% | 15.01% | 0.72 | -50.78% | $8.49 |

* **Average Monthly One-Way Turnover:** 21.0% (~1 sector rotated every 1.6 months)
* **Lookback Sensitivity (Net, 10 bps):**
  * 3-1 Momentum: 7.57% CAGR | 0.52 Sharpe | 46.6% turnover
  * 6-1 Momentum: 7.55% CAGR | 0.52 Sharpe | 29.9% turnover
  * 9-1 Momentum: 9.66% CAGR | 0.66 Sharpe | 25.5% turnover
  * 12-1 Momentum: 9.78% CAGR | 0.65 Sharpe | 21.0% turnover

## References
* Jegadeesh, N., & Titman, S. (1993). *Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency*.
* Moskowitz, T. J., Ooi, Y. H., & Pedersen, L. H. (2012). *Time Series Momentum*.

## Disclaimer
For educational and research purposes only. This repository does not constitute financial or investment advice, nor a recommendation to buy or sell any securities. Historical backtest results do not guarantee future performance.
