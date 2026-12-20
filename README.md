# Gold Quantitative Research

A structured portfolio of 30 planned quantitative finance projects on global gold markets. The goal is to develop reproducible research skills, from exploratory data analysis to statistical learning, backtesting, and risk management.

**Progress: 0/30 completed** · All projects are Planned. No results, returns or trading performance are claimed.

## Getting started

1. Install Python 3.11 or 3.12 and create a virtual environment.
2. Install the dependencies with the commands below.
3. Open JupyterLab from the repository root and start with project 01.
4. Obtain appropriately licensed data and read the individual project README before running cells.

```bash
python -m venv .venv
```

Activate the environment:

- Windows PowerShell: `.venv\Scripts\Activate.ps1`
- macOS/Linux: `source .venv/bin/activate`

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m jupyterlab
```

## Research roadmap

Each project includes its own objectives, equations, data notes, starter notebook, evaluation plan, and report template. The checkboxes may be updated once the research is complete.

### 01 · Market Analysis

- [ ] **01** — [Historical Gold Price Analysis](01_market_analysis/01_historical_price_analysis/README.md) — Planned
- [ ] **02** — [Gold Return Distribution](01_market_analysis/02_return_distribution/README.md) — Planned
- [ ] **03** — [Gold Volatility Analysis](01_market_analysis/03_volatility_analysis/README.md) — Planned
- [ ] **04** — [Gold Return Seasonality](01_market_analysis/04_seasonality_analysis/README.md) — Planned
- [ ] **05** — [Gold Drawdown and Recovery](01_market_analysis/05_drawdown_analysis/README.md) — Planned

### 02 · Macroeconomic Research

- [ ] **06** — [Gold and the US Dollar](02_macroeconomic_research/06_gold_vs_dollar/README.md) — Planned
- [ ] **07** — [Interest Rates and Gold](02_macroeconomic_research/07_interest_rates/README.md) — Planned
- [ ] **08** — [Inflation and Gold](02_macroeconomic_research/08_inflation_analysis/README.md) — Planned
- [ ] **09** — [Gold During Economic Crises](02_macroeconomic_research/09_crisis_analysis/README.md) — Planned
- [ ] **10** — [Multifactor Gold Return Model](02_macroeconomic_research/10_multifactor_model/README.md) — Planned

### 03 · Statistical Modeling

- [ ] **11** — [Market Efficiency Diagnostics](03_statistical_modeling/11_market_efficiency/README.md) — Planned
- [ ] **12** — [ARIMA Gold Return Forecast](03_statistical_modeling/12_arima_model/README.md) — Planned
- [ ] **13** — [GARCH Volatility Forecast](03_statistical_modeling/13_garch_model/README.md) — Planned
- [ ] **14** — [Monte Carlo Gold Price Simulation](03_statistical_modeling/14_monte_carlo/README.md) — Planned
- [ ] **15** — [Hidden Markov Gold Market Regimes](03_statistical_modeling/15_market_regimes/README.md) — Planned

### 04 · Machine Learning

- [ ] **16** — [Logistic Gold Direction Classifier](04_machine_learning/16_logistic_regression/README.md) — Planned
- [ ] **17** — [Random Forest Gold Return Forecast](04_machine_learning/17_random_forest/README.md) — Planned
- [ ] **18** — [Gradient Boosting Gold Return Forecast](04_machine_learning/18_xgboost/README.md) — Planned
- [ ] **19** — [Gold Financial News Sentiment](04_machine_learning/19_sentiment_analysis/README.md) — Planned
- [ ] **20** — [LSTM Gold Return Forecast](04_machine_learning/20_lstm_forecasting/README.md) — Planned

### 05 · Algorithmic Trading and Risk

- [ ] **21** — [Gold Trend-Following Strategy](05_algorithmic_trading/21_trend_following/README.md) — Planned
- [ ] **22** — [Gold Mean-Reversion Strategy](05_algorithmic_trading/22_mean_reversion/README.md) — Planned
- [ ] **23** — [Gold Momentum Strategy](05_algorithmic_trading/23_momentum_strategy/README.md) — Planned
- [ ] **24** — [Gold–Silver Pairs Research](05_algorithmic_trading/24_gold_silver_pairs/README.md) — Planned
- [ ] **25** — [Gold Market Risk Management](05_algorithmic_trading/25_risk_management/README.md) — Planned

### 06 · Advanced Quant Research

- [ ] **26** — [Gold Backtesting Engine](06_advanced_quant_research/26_backtesting_engine/README.md) — Planned
- [ ] **27** — [Systematic Gold Alpha Research](06_advanced_quant_research/27_alpha_research/README.md) — Planned
- [ ] **28** — [Gold in a Multi-Asset Portfolio](06_advanced_quant_research/28_portfolio_optimization/README.md) — Planned
- [ ] **29** — [Gold Research Dashboard](06_advanced_quant_research/29_gold_dashboard/README.md) — Planned
- [ ] **30** — [Gold Quant Intelligence System](06_advanced_quant_research/30_quant_intelligence_system/README.md) — Planned

## Research protocol

- Define the question and assumptions before inspecting results.
- Use a documented gold instrument and licensed, timestamped market and macroeconomic data.
- Preserve chronological train, validation and test sets for forecasting and strategy research.
- Evaluate against simple baselines; account for leakage, multiple testing, spread, fees, slippage and financing where relevant.
- Publish unsuccessful findings and limitations; do not claim investment performance without verified evidence.

## Suggested data sources

- [FRED](https://fred.stlouisfed.org/) — macroeconomic time series
- [World Gold Council](https://www.gold.org/) — gold market research
- [LBMA](https://www.lbma.org.uk/) — reference market information
- [CFTC](https://www.cftc.gov/) — commitments of traders
- [Yahoo Finance](https://finance.yahoo.com/) — instrument reference and historical quotations where available

Check access, instrument definitions, release times and redistribution rights independently. No data are bundled.

## Repository conventions

- Six phases, each containing five numbered project directories.
- Each project has a notebook, README, report template, and local data, source and figure directories.
- [Shared report template](templates/research-report.md) · [Data guidance](data/README.md).
- Update each project status and the progress count only after execution and verification.

## Disclaimer

Educational and research purposes only. This repository does not provide investment advice or verified trading strategies. No profitability is assumed.
