# S&P 500 Quantitative Momentum Strategy (Baseline vs HQM 80/20) — Yahoo Finance

This repo contains a working implementation of the strategy logic from the deck **"A Quantitative Momentum Strategy for the S&P 500"** using **Yahoo Finance** data via [`yfinance`](https://pypi.org/project/yfinance/).

## What it does

1. Pulls the **current S&P 500 constituents** from Wikipedia.
2. Downloads **~1 year** of daily price data for all tickers from Yahoo Finance.
3. Computes simple momentum returns using trading-day lookbacks:
   - 1M ≈ 21 trading days
   - 3M ≈ 63 trading days
   - 6M ≈ 126 trading days
   - 1Y ≈ 252 trading days
4. Builds two portfolios:
   - **Baseline**: Top 50 stocks by **1Y return**, **equal-weight**
   - **HQM 80/20**:
     - Computes percentile ranks for returns over **1M / 3M / 6M / 1Y**
     - **HQM score** = average of those percentile ranks
     - Selects top 50 by HQM score
     - Allocates **80%** of capital equally across top 10 names and **20%** equally across the remaining 40
5. Produces a **trades table** (shares to buy) for a chosen portfolio value.
6. Exports outputs to **Excel** and **CSV**.

## Files

- `sp500_momentum_strategy_yahoo.ipynb` — main notebook
- `requirements_yahoo.txt` — Python dependencies
- Outputs generated after running the notebook:
  - `momentum_outputs.xlsx`
  - `baseline_trades.csv`
  - `hqm8020_trades.csv`
- Cache folder (auto-created):
  - `cache_yahoo/` — stores downloaded price data as Parquet for faster reruns

## Quickstart

### 1) Create a virtual environment (recommended)

```bash
python -m venv .venv
source .venv/bin/activate   # macOS/Linux
# .venv\Scripts\activate  # Windows PowerShell
```

### 2) Install dependencies

```bash
pip install -r requirements_yahoo.txt
```

### 3) Run the notebook

Open and run:

- `sp500_momentum_strategy_yahoo.ipynb`

You can run it in Jupyter Lab / Notebook or VS Code.

## Configuration

Inside the notebook (top section), adjust:

- `PORTFOLIO_VALUE_USD` — how much money you want to allocate
- `TOP_N` — number of stocks selected (default 50)
- `TOP_TIER` — top tier size for HQM portfolio (default 10)
- `TOP_TIER_WEIGHT` / `BOTTOM_TIER_WEIGHT` — 80/20 weights by default

## Notes / Caveats

- **Yahoo Finance availability:** Sometimes Yahoo throttles requests. This notebook downloads tickers in **one bulk call**, and caches results to reduce repeated requests.
- **Missing data:** Some tickers may have missing prices or corporate action issues; those tickers are dropped if a 1Y return can’t be computed.
- This is a **selection + allocation** implementation. A full backtest would simulate periodic rebalancing dates and include transaction costs/slippage.

## License

Add a license if you plan to open-source this (e.g., MIT).
