# 03 — Gold Volatility Analysis

**Status:** Planned

## Research question

How does realized volatility vary through time?

## Objectives

- Compare rolling windows of 20, 60 and 252 trading sessions
- Plot volatility clusters
- Compare close-to-close estimates with alternative measures if OHLC data are available

## Mathematical foundation

$$
\hat\sigma_{t,w}=\sqrt{252}\,\operatorname{sd}(r_{t-w+1},\ldots,r_t)
$$

**Notation:** r_t: log return; w: rolling window length; 252: assumed trading sessions per year; sd: sample standard deviation.

The equation is a starting point, not evidence of profitability.


## Data and reproducibility

- Choose and document the instrument (spot XAU/USD, gold futures, or a gold ETF); these are not interchangeable.
- Record provider, license, currency, time zone, sampling frequency, date range, missing-data policy and retrieval date.
- Use point-in-time availability for predictive inputs; avoid revised or future information. Do not commit proprietary raw data or credentials.
- The notebook expects a local CSV named `data/input.csv` in this project folder. Use the data README for the required columns.
- For forecast experiments, split chronologically before fitting transforms or models; preserve a final untouched test set.


## Implementation checklist

- [ ] Compare rolling windows of 20, 60 and 252 trading sessions
- [ ] Plot volatility clusters
- [ ] Compare close-to-close estimates with alternative measures if OHLC data are available

## Evaluation

Check sensitivity to windows and annualization assumptions; distinguish realized from implied volatility.

## Deliverables

- [ ] Executed, reproducible [notebook](analysis.ipynb)
- [ ] Completed [research report](report.md)
- [ ] Saved charts with units and source information
- [ ] Documented assumptions, baselines, limitations and negative results

[Return to roadmap](../../README.md)
