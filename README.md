# S&P 500 Cross-Sectional Momentum Strategy
### Baseline vs HQM 80/20 | Monthly Rebalancing Backtest (2016–2025)

---

## What This Project Does

This project builds and backtests two quantitative momentum strategies on the
S&P 500 universe over 10 years (2016–2025). The idea is simple: stocks that
have performed well recently tend to keep outperforming in the near term —
this is the **momentum effect**, one of the most well-documented anomalies
in academic finance (Jegadeesh & Titman, 1993).

The backtest simulates the full portfolio lifecycle every month:
1. Compute momentum signals using only past data (no look-ahead)
2. Select top 50 stocks
3. Allocate capital based on strategy weights
4. Hold for one month
5. Rebalance — sell exits, adjust positions, buy new entrants
6. Repeat for 107 months

---

## Two Strategies

### Baseline
- **Signal**: 12-month return
- **Selection**: Top 50 stocks by 12M return
- **Weights**: Equal weight — 2% per stock (50 stocks × 2% = 100%)

### HQM 80/20 (High Quality Momentum)
- **Signal**: Average of cross-sectional percentile ranks across 1M, 3M, 6M, 12M returns
- **Selection**: Top 50 stocks by HQM composite score
- **Weights**: Concentrated — top 10 get 8% each (80% of capital), remaining 40 get 0.5% each (20% of capital)

The HQM score rewards stocks that are **consistently strong across all time horizons**, not just one lucky period:

$$\text{HQM}_i = \frac{\text{pr}_i^{1M} + \text{pr}_i^{3M} + \text{pr}_i^{6M} + \text{pr}_i^{12M}}{4}$$

---

## Results (107 months, Jan 2016 – Dec 2025)

| Strategy | Cumulative Return | Annual Return | Annual Vol | Sharpe | Max Drawdown |
|----------|:-----------------:|:-------------:|:----------:|:------:|:------------:|
| Baseline (Top 50 by 12M) | 569.4% | 26.1% | 19.6% | 1.21 | −20.9% |
| **HQM 80/20** | **797.8%** | **30.7%** | **21.2%** | **1.33** | −22.1% |
| SPY Benchmark | 248.8% | 16.4% | 15.6% | 0.91 | −23.9% |

- Both strategies **crushed SPY** in cumulative return (569%/798% vs 249%)
- HQM achieved the **best Sharpe ratio (1.33)** — highest return per unit of risk
- Surprisingly, SPY had the **worst max drawdown** (−23.9%) of all three

---

## How It Works

### Data
- **Universe**: S&P 500 constituents scraped from Wikipedia (~503 tickers)
- **Prices**: Daily adjusted close prices via Yahoo Finance (`yfinance`)
- **Benchmark**: SPY

### Momentum Windows
| Label | Trading Days |
|-------|-------------|
| 1M | 21 |
| 3M | 63 |
| 6M | 126 |
| 12M | 252 |

### Rebalancing Process (every month-end)
1. **Sell** stocks that dropped out of the top 50
2. **Trim** stocks that grew above their target weight
3. **Top up** stocks that are below their target weight
4. **Buy** new entrants to the top 50
5. Leftover cash from rounding is pooled back into the next rebalance

### Performance Metrics

| Metric | Formula |
|--------|---------|
| Annual Return | $(1 + \bar{r}_{monthly})^{12} - 1$ |
| Annual Volatility | $\sigma_{monthly} \times \sqrt{12}$ |
| Sharpe Ratio | $(R_{annual} - r_f)\;/\;\sigma_{annual}$, $r_f = 2\%$ |
| Max Drawdown | Largest peak-to-trough fall in equity curve |

---

## Project Structure

