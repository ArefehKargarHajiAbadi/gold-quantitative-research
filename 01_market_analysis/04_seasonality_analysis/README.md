# 04 — Gold Return Seasonality

**Status:** Planned

## Research question

Do gold returns exhibit stable calendar effects?

## Objectives

- Group returns by weekday and month
- Report counts and confidence intervals
- Test selected effects
- Repeat across non-overlapping periods

## Mathematical foundation

$$
\bar r_m=\frac{1}{n_m}\sum_{t:\,month(t)=m}r_t
$$

**Notation:** m: calendar month; n_m: number of observed daily returns in that month; r_t: daily return.

The equation is a starting point, not evidence of profitability.


## Data and reproducibility

- Choose and document the instrument (spot XAU/USD, gold futures, or a gold ETF); these are not interchangeable.
- Record provider, license, currency, time zone, sampling frequency, date range, missing-data policy and retrieval date.
- Use point-in-time availability for predictive inputs; avoid revised or future information. Do not commit proprietary raw data or credentials.
- The notebook expects a local CSV named `data/input.csv` in this project folder. Use the data README for the required columns.
- For forecast experiments, split chronologically before fitting transforms or models; preserve a final untouched test set.


## Implementation checklist

- [ ] Group returns by weekday and month
- [ ] Report counts and confidence intervals
- [ ] Test selected effects
- [ ] Repeat across non-overlapping periods

## Evaluation

Adjust for multiple comparisons and consider transaction costs; validate findings on a held-out period.

## Deliverables

- [ ] Executed, reproducible [notebook](analysis.ipynb)
- [ ] Completed [research report](report.md)
- [ ] Saved charts with units and source information
- [ ] Documented assumptions, baselines, limitations and negative results

[Return to roadmap](../../README.md)
