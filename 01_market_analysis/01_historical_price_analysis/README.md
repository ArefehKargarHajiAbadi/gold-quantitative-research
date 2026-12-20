# 01 — Historical Gold Price Analysis

**Status:** Planned

## Research question

How has the level and real purchasing power of gold evolved across market cycles?

## Objectives

- Inspect missing observations and trading calendars
- Plot price on linear and log scales
- Normalize to a base of 100
- Mark selected market events with documented dates

## Mathematical foundation

$$
r_t=\log(P_t/P_{t-1}),\quad I_t=100P_t/P_0
$$

**Notation:** P_t: gold closing price; r_t: one-session log return; I_t: rebased index; P_0: first price.

The equation is a starting point, not evidence of profitability.


## Data and reproducibility

- Choose and document the instrument (spot XAU/USD, gold futures, or a gold ETF); these are not interchangeable.
- Record provider, license, currency, time zone, sampling frequency, date range, missing-data policy and retrieval date.
- Use point-in-time availability for predictive inputs; avoid revised or future information. Do not commit proprietary raw data or credentials.
- The notebook expects a local CSV named `data/input.csv` in this project folder. Use the data README for the required columns.
- For forecast experiments, split chronologically before fitting transforms or models; preserve a final untouched test set.


## Implementation checklist

- [ ] Inspect missing observations and trading calendars
- [ ] Plot price on linear and log scales
- [ ] Normalize to a base of 100
- [ ] Mark selected market events with documented dates

## Evaluation

Compare subperiods and check sensitivity to start date and instrument; do not infer causation from event annotations.

## Deliverables

- [ ] Executed, reproducible [notebook](analysis.ipynb)
- [ ] Completed [research report](report.md)
- [ ] Saved charts with units and source information
- [ ] Documented assumptions, baselines, limitations and negative results

[Return to roadmap](../../README.md)
