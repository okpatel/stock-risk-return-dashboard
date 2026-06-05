# Stock Risk–Return Dashboard (ETFs & Tech Stocks)

## Project Overview
Brief description:
- Scrapes historical price data for selected ETFs (VEQT.TO, VDY.TO, ENB.TO) and US tech stocks (AAPL, MSFT, NVDA, GOOG, AMZN, META) from Yahoo Finance using Python.
- Engineers financial features (daily returns, cumulative returns, rolling volatility).
- Builds an interactive Power BI dashboard to compare risk and return for a retail investor.

## Data Pipeline
1. **Data extraction**: Google Colab notebook `01_scrape_yfinance_colab.ipynb` uses `yfinance` to download daily OHLCV data from Yahoo Finance and exports a combined CSV.
2. **Feature engineering**: Local notebook `02_feature_engineering_local.ipynb` calculates daily returns, cumulative returns, and 30‑day rolling volatility per ticker.
3. **Visualization**: Power BI report `reports/Stock_Risk_Return.pbix` uses the engineered dataset to create interactive charts and KPIs.

## Business Questions
- Which ETF or stock has delivered the best total return over the last 5 years?
- How does each ticker’s volatility and drawdown compare over time?
- For a moderate‑risk investor, which tickers are most attractive on a return vs volatility basis?

## Tech Stack
- Python (pandas, yfinance, matplotlib)
- Jupyter / Google Colab
- Power BI

## Repository Structure
stock-risk-return-dashboard/
│
├─ notebooks/
│   ├─ 01_scrape_yfinance_colab.ipynb      # Colab notebook (web scraping)
│   └─ 02_feature_engineering_local.ipynb  # Local Jupyter notebook (returns, volatility)
│
├─ data_raw/
│   └─ stocks_raw_long                     # Small sample (not full-history)
│
├─ data_clean/
│   └─ stocks_features_sample.csv          # Small sample (not full-history) 
│
├─ reports/
│   ├─ Stock_Risk_Return.pbix              # Power BI file
│   └─ dashboard_screenshot_1.png          # Images of dashboard
│
├─ src/
│   └─ extract_and_clean.py                # Script version of notebooks
│
├─ .gitignore
├─ README.md
└─ LICENSE (optional, e.g. MIT)

## How to Run
1. Open `notebooks/01_scrape_yfinance_colab.ipynb` (Colab) to regenerate raw data (optional).
2. Run `notebooks/02_feature_engineering_local.ipynb` to reproduce `data_clean/stocks_features.csv`.
3. Open `reports/Stock_Risk_Return.pbix` in Power BI Desktop and refresh.

## Screenshots
