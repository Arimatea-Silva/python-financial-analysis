# European Banks — Stock Performance Analysis
### Python · pandas · matplotlib · seaborn · Yahoo Finance API · 2019–2024

![Summary Dashboard](outputs/charts/05_summary_dashboard.png)

---

## Overview

A complete financial data analysis project examining the stock performance
of the **5 largest European banks** over a 6-year period (2019–2024) using
real market data sourced from **Yahoo Finance** via the `yfinance` library.

The analysis covers stock price trends, daily returns, volatility, cumulative
returns, and correlation — with a specific focus on the **COVID-19 crash**
(March 2020) and the **vaccine announcement rally** (November 2020) as key
market events that shaped the decade.

This project demonstrates end-to-end Python data analysis skills: data
collection, cleaning, exploratory analysis, statistical analysis, and
publication-quality data visualisation.

---

## Banks Analysed

| Bank | Ticker | Country | Exchange |
|---|---|---|---|
| BNP Paribas | `BNP.PA` | France | Euronext Paris |
| Santander | `SAN.MC` | Spain | Madrid Stock Exchange |
| Deutsche Bank | `DBK.DE` | Germany | Frankfurt Stock Exchange |
| BBVA | `BBVA.MC` | Spain | Madrid Stock Exchange |
| UniCredit | `UCG.MI` | Italy | Borsa Italiana |

---

## Dataset

| Property | Details |
|---|---|
| Source | [Yahoo Finance](https://finance.yahoo.com/) via `yfinance` |
| Period | January 2, 2019 — December 30, 2024 |
| Trading days | 1,538 |
| Data type | Adjusted closing prices (EUR) |
| Missing values | Handled via forward fill — national holidays |

---

## Analysis Structure

The full analysis is in
[`notebooks/european_banks_analysis.ipynb`](notebooks/european_banks_analysis.ipynb)
organised into 12 cells:

| Cell | Section | Description |
|---|---|---|
| 1 | Introduction | Project overview and banks analysed |
| 2 | Import Libraries | Setup and chart styling |
| 3 | Data Collection | Download stock data from Yahoo Finance |
| 4 | Data Quality Check | Shape, statistics, missing values |
| 5 | Data Cleaning | Forward fill missing values |
| 6 | Price Trends | Normalised performance chart |
| 7 | Daily Returns | Return distribution and extremes |
| 8 | Volatility | 30-day rolling volatility analysis |
| 9 | Correlation | Return correlation matrix and scatter |
| 10 | Cumulative Returns | €1,000 investment simulation |
| 11 | Key Findings | 5 analytical findings with summary |
| 12 | Summary Dashboard | 4-panel publication-quality chart |

---

## Key Findings

### Finding 1 — Total Return Ranking (2019–2024)

| Rank | Bank | Total Return |
|---|---|---|
| 🥇 1 | UniCredit | +391.5% |
| 🥈 2 | BBVA | +182.1% |
| 🥉 3 | Deutsche Bank | +157.0% |
| 4 | BNP Paribas | +107.3% |
| 5 | Santander | +41.3% |

UniCredit's extraordinary performance was driven by CEO Andrea Orcel's
restructuring strategy from 2021 — cost cuts, capital returns, and
improved profitability transformed investor sentiment.

### Finding 2 — Risk vs Return Profile

| Bank | Total Return | Volatility | Risk/Return Ratio |
|---|---|---|---|
| UniCredit | +391.5% | 36.4% | 10.76x |
| BBVA | +182.1% | 33.1% | 5.50x |
| Deutsche Bank | +157.0% | 36.9% | 4.25x |
| BNP Paribas | +107.3% | 30.2% | 3.55x |
| Santander | +41.3% | 32.7% | 1.26x |

**BNP Paribas** offered the lowest risk (30.2% volatility) — the most
defensive choice. **Santander** was the worst risk-adjusted performer —
similar volatility to peers but a fraction of the return.

### Finding 3 — COVID-19 Crash (March 2020)

All 5 banks lost approximately 50% of their value in just 3 weeks:

| Bank | Peak to Trough Drawdown |
|---|---|
| BNP Paribas | -53.1% |
| UniCredit | -52.4% |
| Deutsche Bank | -52.3% |
| BBVA | -50.5% |
| Santander | -49.0% |

### Finding 4 — Vaccine Announcement Rally (November 9, 2020)

The Pfizer vaccine announcement triggered the largest single-day gains
in the dataset — all banks surged simultaneously:

| Bank | Single Day Return |
|---|---|
| Santander | +19.22% |
| BNP Paribas | +17.98% |
| BBVA | +16.65% |
| UniCredit | +13.72% |
| Deutsche Bank | +4.29% |

### Finding 5 — Correlation Analysis

All pairs show high correlation (0.662–0.848), confirming that European
bank stocks are driven by common macro factors: ECB interest rates,
European regulation, and global risk sentiment.

**Most correlated:** BBVA & Santander (0.848) — both Spanish banks with
shared exposure to Latin American markets.

**Least correlated:** Deutsche Bank & UniCredit (0.662) — different
restructuring cycles and business mix.

---

## Charts

| Chart | File |
|---|---|
| Stock Price Trends | `outputs/charts/01_price_trends.png` |
| Volatility Analysis | `outputs/charts/02_volatility.png` |
| Correlation Matrix | `outputs/charts/03_correlation.png` |
| Cumulative Returns | `outputs/charts/04_cumulative_returns.png` |
| Summary Dashboard | `outputs/charts/05_summary_dashboard.png` |

---

## €1,000 Investment Simulation

If you had invested €1,000 in each bank on January 2, 2019:

| Bank | Final Value | Gain/Loss |
|---|---|---|
| UniCredit | €4,915 | +€3,915 |
| BBVA | €2,821 | +€1,821 |
| Deutsche Bank | €2,570 | +€1,570 |
| BNP Paribas | €2,073 | +€1,073 |
| Santander | €1,413 | +€413 |

---

## How to Run This Project

**Step 1 — Clone the repository**
```bash
git clone git@github.com:Arimatea-Silva/python-financial-analysis.git
cd python-financial-analysis
```

**Step 2 — Create and activate virtual environment**
```bash
python -m venv venv
source venv/Scripts/activate   # Windows
source venv/bin/activate       # Mac/Linux
```

**Step 3 — Install dependencies**
```bash
pip install -r requirements.txt
```

**Step 4 — Launch the notebook**
```bash
jupyter notebook notebooks/european_banks_analysis.ipynb
```

Or open directly in **VS Code** with the Jupyter extension installed.

---

## Project Structure

```
python-financial-analysis/
│
├── notebooks/
│   └── european_banks_analysis.ipynb   # Main analysis notebook
│
├── data/
│   └── raw/
│       ├── bank_prices.csv             # Raw closing prices
│       ├── bank_prices_clean.csv       # Forward-filled clean prices
│       └── bank_daily_returns.csv      # Daily percentage returns
│
├── outputs/
│   └── charts/
│       ├── 01_price_trends.png         # Normalised price trends
│       ├── 02_volatility.png           # Rolling volatility
│       ├── 03_correlation.png          # Correlation heatmap
│       ├── 04_cumulative_returns.png   # Cumulative returns
│       └── 05_summary_dashboard.png   # 4-panel summary
│
├── venv/                               # Virtual environment (not uploaded)
├── requirements.txt                    # Python dependencies
└── README.md
```

---

## Tools & Skills Demonstrated

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![matplotlib](https://img.shields.io/badge/matplotlib-11557C?style=flat&logoColor=white)
![seaborn](https://img.shields.io/badge/seaborn-4C8CBF?style=flat&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

**Python & Libraries**
- `yfinance` — real financial market data via Yahoo Finance API
- `pandas` — data manipulation, cleaning, and time series analysis
- `matplotlib` — custom multi-panel publication-quality charts
- `seaborn` — statistical visualisation (correlation heatmap)
- `jupyter` — interactive notebook environment

**Analytical Techniques**
- Time series analysis — price trends over 6 years
- Return calculation — daily and cumulative percentage returns
- Volatility analysis — 30-day rolling standard deviation annualised
- Correlation analysis — pairwise return correlation matrix
- Risk/Return profiling — return per unit of volatility
- Event study — COVID crash and vaccine rally impact analysis
- Data cleaning — forward fill for missing market data

---

## Author

**Arimatea Silva Jr** · IT Consultant & Data Analyst · Lisbon, Portugal

[![LinkedIn](https://img.shields.io/badge/LinkedIn-arimatea--silva--jr-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/arimatea-silva-jr)
[![GitHub](https://img.shields.io/badge/GitHub-Arimatea--Silva-181717?style=flat&logo=github&logoColor=white)](https://github.com/Arimatea-Silva)
[![PL-300](https://img.shields.io/badge/PL--300-Microsoft%20Certified-0078D4?style=flat&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/users/arimatasilvajr/credentials/a10f54b5b5c40882)
