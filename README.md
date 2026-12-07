<!-- readme-refresh 2026-11 -->
<div align="center">

# 📊 NIFTY 50 Dashboard

**Fundamentals and price history for all 50 NIFTY constituents in Power BI**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" /> <img src="https://img.shields.io/badge/yfinance-720E9E?style=for-the-badge&logo=yahoo&logoColor=white" alt="yfinance" /> <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />

</div>

## ✨ Highlights

- Python pipeline downloads fundamentals and price history
- Power BI dashboard

<!-- body -->

## Problem statement

Comparing the 50 NIFTY companies on valuation and price history means opening 50 pages on finance websites.
Investors and students need one place to compare sectors, P/E, market cap and five-year price trends.

## Solution

`build_dataset.py` downloads fundamentals and five years of daily prices for all 50 NIFTY tickers from Yahoo
Finance and saves two CSV files. The Power BI report `nifty-50-dashboard.pbix` reads them.

## Features

- Fundamentals per company: name, sector, market cap, P/E ratios, EPS, dividend yield, 52-week stats and
  current price (`fundamentals.csv`).
- Five years of daily price and volume for every constituent (`historical.csv`).
- Progress bar while downloading; one command refreshes everything.

## Architecture

```
NIFTY50_TICKERS (.NS) -> yfinance info + history -> pandas -> fundamentals.csv + historical.csv
  -> Power BI model -> nifty-50-dashboard.pbix
```

## Tech stack

Python, pandas, yfinance, tqdm, Power BI.

## Setup

```bash
pip install pandas yfinance tqdm
python build_dataset.py
```

Then open `nifty-50-dashboard.pbix` in Power BI Desktop and refresh.

## Results

A dashboard comparing all 50 NIFTY stocks by sector, valuation and price trend from one refreshable dataset.

## Limitations and future work

- The ticker list is fixed in the script and must be updated when the index changes.
- Yahoo Finance data can be delayed or incomplete for some fields.

---

<div align="center"><sub>Built by <a href="https://github.com/Mokshitsharma">Mokshit Sharma</a> · <a href="https://mokshitsharma27.vercel.app/">Portfolio</a> · <a href="https://www.linkedin.com/in/mokshit-sharma-75b5ab305">LinkedIn</a></sub></div>

<!-- 8-layer --><!-- 8-layer-body -->
