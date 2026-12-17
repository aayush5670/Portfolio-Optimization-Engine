# Portfolio Optimization with the Efficient Frontier & Capital Allocation Line

A Python Jupyter Notebook that implements **Modern Portfolio Theory (Markowitz mean-variance optimization)** using historical stock data from Yahoo Finance. Given any list of tickers, date range, and risk-free rate, the notebook computes the **Maximum Sharpe Ratio** portfolio, the **Minimum Volatility** portfolio, the **Efficient Frontier**, and the **Capital Allocation Line (CAL)**, then plots them in an interactive Plotly chart.

## Features

* **Automated Market Data Ingestion** — Fetches daily closing prices for any basket of tickers via `yfinance` and computes daily mean returns and the covariance matrix.
* **Annualized Risk & Return Metrics** — Scales daily portfolio returns and volatility to annual figures assuming 252 trading days per year.
* **Constrained SLSQP Optimization** — Uses `scipy.optimize.minimize` with the `SLSQP` solver under a full-investment constraint ($\sum w_i = 1$) and customizable per-asset weight bounds (defaults to long-only `(0, 1)`).
* **Efficient Frontier Construction** — Solves minimum-variance portfolios across 20 linearly spaced target returns between the Minimum Volatility and Maximum Sharpe Ratio portfolios.
* **Interactive Visualization** — Generates a Plotly figure displaying the Maximum Sharpe Ratio portfolio, Minimum Volatility portfolio, Efficient Frontier curve, and Capital Allocation Line (CAL).

## Methodology

For a portfolio with asset weight vector $w$, daily mean return vector $\mu$, daily covariance matrix $\Sigma$, and annualized risk-free rate $r_f$:

* **Annualized Return:** $R_p = 252 \cdot (w^\top \mu)$
* **Annualized Volatility:** $\sigma_p = \sqrt{252 \cdot (w^\top \Sigma w)}$
* **Sharpe Ratio (maximized via minimizing negative SR):** $\text{SR} = \dfrac{R_p - r_f}{\sigma_p}$
* **Capital Allocation Line:** $y = r_f + \dfrac{R_{\text{maxSR}} - r_f}{\sigma_{\text{maxSR}}} \cdot x$

Optimization constraints enforced in `maxSR`, `minimizeStdDev`, and `efficientOpt`:

* Fully invested portfolio: $\sum_{i=1}^{n} w_i = 1$
* Weight bounds: `constraintSet` (default `(0, 1)`, disallowing short selling)

## Repository Structure

```text
.
├── PF Optimization, EF & CAL.ipynb   # Main Jupyter Notebook with optimization logic and sample run
└── Readme.md                 # Project documentation
```

## Requirements & Installation

The notebook was created with **Python 3.13.2**. Install the required packages with `pip`:

```bash
pip install numpy scipy pandas yfinance plotly jupyter
```

## Function Reference

| Function | Purpose |
| :--- | :--- |
| `getData(stocks, start, end)` | Downloads closing prices from `yfinance` and returns daily mean returns and the covariance matrix. |
| `portfolioPerformance(weights, meanReturns, covMatrix)` | Returns annualized portfolio return and standard deviation (252 trading days). |
| `portfolioStdDev(weights, meanReturns, covMatrix)` | Returns annualized portfolio standard deviation. |
| `portfolioReturn(weights, meanReturns, covMatrix)` | Returns annualized portfolio return. |
| `negativeSR(weights, meanReturns, covMatrix, riskFreeRate)` | Objective function returning the negative Sharpe Ratio for minimization. |
| `maxSR(meanReturns, covMatrix, riskFreeRate, constraintSet)` | Solves for the portfolio weights that maximize the Sharpe Ratio via `SLSQP`. |
| `minimizeStdDev(meanReturns, covMatrix, constraintSet)` | Solves for the global Minimum Volatility portfolio weights via `SLSQP`. |
| `efficientOpt(meanReturns, covMatrix, returnTarget, constraintSet)` | Solves the minimum-volatility portfolio for a specific target annual return (%). |
| `calculatedResults(meanReturns, covMatrix, riskFreeRate, constraintSet=(0, 1))` | Computes optimal portfolio stats, rounded percentage allocations, and 20 Efficient Frontier points. |
| `presentResults(meanReturns, covMatrix, riskFreeRate, constraintSet=(0, 1))` | Prints the summary table, optimal allocations, and Efficient Frontier data. |
| `EFGraph(meanReturns, covMatrix, riskFreeRate, constraintSet=(0, 1))` | Displays the interactive Plotly chart with both optimal portfolios, the Efficient Frontier, and the CAL. |

## Usage

Modify the ticker list, lookback window, risk-free rate, and optional weight bounds in the final cell of PF Optimization, EF & CAL PF Optimization, EF & CAL`.ipynb`:

```python
stocks = ["NESTLEIND.NS", "SBIN.NS", "DRREDDY.NS", "TECHM.NS", "ONGC.NS"]
enddate = dt.datetime.now()
startdate = enddate - dt.timedelta(days=365)

meanReturns, covMatrix = getData(stocks, startdate, enddate)
presentResults(meanReturns, covMatrix, riskFreeRate=0.065, constraintSet=(0, 1))
EFGraph(meanReturns, covMatrix, riskFreeRate=0.065, constraintSet=(0, 1))
```

*(In the notebook's sample cell, `0.065` is passed positionally; `constraintSet` defaults to `(0, 1)`.)*

## Sample Output

The saved run in PF Optimization, EF & CAL`.ipynb` evaluates five NSE-listed Indian equities over a trailing 365-day window with a **6.5%** risk-free rate:

| Portfolio | Annual Return (%) | Annual Volatility (%) |
| :--- | ---: | ---: |
| Max Sharpe Ratio Portfolio | 19.36 | 17.92 |
| Min Variance Portfolio | 11.64 | 12.70 |

| Ticker | Max Sharpe Ratio Allocation (%) | Min Variance Allocation (%) |
| :--- | ---: | ---: |
| `DRREDDY.NS` | 21.0 | 20.0 |
| `NESTLEIND.NS` | 4.0 | 23.0 |
| `ONGC.NS` | 0.0 | 26.0 |
| `SBIN.NS` | 27.0 | 14.0 |
| `TECHM.NS` | 47.0 | 17.0 |

*(Note: Individual allocations are rounded to the nearest whole percent for display, so the Max Sharpe Ratio column sums to 99%.)*

Because the notebook fetches data relative to `dt.datetime.now()`, re-running it on a later date will produce updated values reflecting the latest 365-day market window.

## Limitations & Notes

* **Historical Sensitivity:** Mean-variance optimization relies on past daily returns and covariances, which are not reliable predictors of future returns.
* **No Transaction Costs or Taxes:** Slippage, brokerage fees, and taxes are not modeled.
* **Rounding Display:** Percentage weights are rounded to zero decimal places via `round(i * 100, 0)` for readability, which can cause displayed totals to differ slightly from 100%.
* **Live Data Dependency:** Running `getData` requires an active internet connection and availability of the requested ticker symbols on Yahoo Finance.

## Disclaimer

This project is intended strictly for educational and research purposes. It does not constitute financial or investment advice.