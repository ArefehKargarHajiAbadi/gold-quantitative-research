# 02 — Gold Return Distribution

**Status:** Planned

## Research question

Are daily gold returns symmetric and normally distributed?

## Objectives

- Compute simple and log returns
- Estimate skewness and excess kurtosis
- Plot histogram and normal QQ plot
- Investigate extreme observations

## Mathematical foundation

$$
r_t=\log(P_t/P_{t-1}),\quad s^2=\frac{1}{n-1}\sum_t(r_t-\bar r)^2
$$

**Notation:** r_t: log return; s²: sample variance; n: number of returns; mean return is the sample mean.

The equation is a starting point, not evidence of profitability.


## Data and reproducibility

- Choose and document the instrument (spot XAU/USD, gold futures, or a gold ETF); these are not interchangeable.
- Record provider, license, currency, time zone, sampling frequency, date range, missing-data policy and retrieval date.
- Use point-in-time availability for predictive inputs; avoid revised or future information. Do not commit proprietary raw data or credentials.
- The notebook expects a local CSV named `data/input.csv` in this project folder. Use the data README for the required columns.
- For forecast experiments, split chronologically before fitting transforms or models; preserve a final untouched test set.


## Implementation checklist

- [ ] Compute simple and log returns
- [ ] Estimate skewness and excess kurtosis
- [ ] Plot histogram and normal QQ plot
- [ ] Investigate extreme observations

## Evaluation

Report sample size and robust statistics; distinguish non-normality from predictability.

## Deliverables

- [ ] Executed, reproducible [notebook](analysis.ipynb)
- [ ] Completed [research report](report.md)
- [ ] Saved charts with units and source information
- [ ] Documented assumptions, baselines, limitations and negative results

[Return to roadmap](../../README.md)
