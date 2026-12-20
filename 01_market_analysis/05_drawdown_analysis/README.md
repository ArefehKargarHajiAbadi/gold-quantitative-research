# 05 — Gold Drawdown and Recovery

**Status:** Planned

## Research question

How deep and persistent have gold price drawdowns been?

## Objectives

- Calculate the running peak and drawdown
- Identify peak-to-trough episodes
- Measure recovery durations
- Contrast nominal and inflation-adjusted series when available

## Mathematical foundation

$$
H_t=\max_{s\le t}P_s,\quad D_t=P_t/H_t-1,\quad MDD=\min_t D_t
$$

**Notation:** P_t: closing price; H_t: running high; D_t: fractional drawdown; MDD: most negative drawdown.

The equation is a starting point, not evidence of profitability.


## Data and reproducibility

- Choose and document the instrument (spot XAU/USD, gold futures, or a gold ETF); these are not interchangeable.
- Record provider, license, currency, time zone, sampling frequency, date range, missing-data policy and retrieval date.
- Use point-in-time availability for predictive inputs; avoid revised or future information. Do not commit proprietary raw data or credentials.
- The notebook expects a local CSV named `data/input.csv` in this project folder. Use the data README for the required columns.
- For forecast experiments, split chronologically before fitting transforms or models; preserve a final untouched test set.


## Implementation checklist

- [ ] Calculate the running peak and drawdown
- [ ] Identify peak-to-trough episodes
- [ ] Measure recovery durations
- [ ] Contrast nominal and inflation-adjusted series when available

## Evaluation

Document unrecovered episodes and sampling frequency; report both magnitude and duration.

## Deliverables

- [ ] Executed, reproducible [notebook](analysis.ipynb)
- [ ] Completed [research report](report.md)
- [ ] Saved charts with units and source information
- [ ] Documented assumptions, baselines, limitations and negative results

[Return to roadmap](../../README.md)
