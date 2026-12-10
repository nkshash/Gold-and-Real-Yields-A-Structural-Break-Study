# Gold and Real Yields: A Structural Break Study

Research project asking whether gold's response to U.S. real yields changed after 2022, and whether other demand and macroeconomic factors help explain that change.

## Research question

Did the response of monthly gold returns to changes in U.S. 10-year real yields weaken after 2022? If so, how much of the shift is associated with central-bank demand, gold ETF holdings, the U.S. dollar, inflation expectations, and uncertainty?

The project tests this rather than assuming that a permanent break occurred. Results from observational regressions will be described as associations, not causal effects.

## What are beta and the Chow test?

**Beta (β)** is the regression coefficient that measures how the outcome tends to move when a predictor changes. In the baseline monthly model,

```text
$$ GoldReturn_t = α + β × ChangeInRealYield_t + ε_t $$
```

`GoldReturn` is the monthly percentage/log return on gold; `ChangeInRealYield` is the monthly change in the 10-year TIPS yield, usually expressed in percentage points. A negative β means gold returns have tended to be lower in months when real yields rose. For example, β = -0.04 means a 1 percentage-point increase in the real yield is associated with about a 4% lower monthly gold return in this linear specification. This is an average association, not a guaranteed price response or a causal effect. Scaling must be stated clearly because yields may be stored as decimals or percentage points.

**The Chow test** asks whether regression coefficients are the same on either side of a specified date. Fit the same model to the full sample, then separately to the pre-break and post-break observations. The null hypothesis is that the intercept and slope are equal across both periods. A small p-value is evidence against that null. In this project, a Chow test around 2022 is a pre-specified comparison; it does not discover the break date. Searching over possible dates requires a multiple-break method (such as Bai–Perron) or appropriate unknown-break inference. A break in a short monthly sample can also be sensitive to the chosen date and window.

## Current data

The `data/` folder contains the project's existing local input files, including XAUUSD, DFII10, T10YIE, dollar, oil, uncertainty, volatility, and CFTC positioning series. See the data dictionary for a preliminary inventory and provenance notes. Before analysis, confirm each file's source, units, date frequency, coverage, and update date. The existing data are not yet guaranteed to be cleaned or aligned.

## Project layout

```text
.
├── data/
│   ├── raw/                 # Original source files; never overwrite
│   ├── processed/           # Cleaned, aligned analysis tables
│   └── DATA_DICTIONARY.md   # Inventory, units, provenance, limitations
├── notebooks/               # Exploration and research walkthroughs
├── src/gold_yield/          # Reusable data and econometric code
├── reports/
│   └── figures/              # Exported charts for the report
├── tests/                    # Unit checks for reusable code
├── gold.py                   # Existing scripts/notebook retained during transition
├── gold_factor_event_study.py
└── README.md
```

## Planned analysis

1. **Build the monthly analysis table.** Choose one primary gold price series, standardize dates and units, document missing values, and create returns and yield changes. Keep a second gold series for robustness where possible.
2. **Estimate the baseline relationship.** Regress monthly gold returns on changes in DFII10 and report the coefficient, confidence interval, sample, and units.
3. **Test for a change.** Compare pre- and post-2022 coefficients with a Chow test, then use an unknown-break procedure to estimate candidate break dates and uncertainty.
4. **Track sensitivity over time.** Plot a 36-month rolling beta with confidence intervals; treat a state-space/Kalman model as an extension.
5. **Study other drivers.** Add available demand and macro variables in a small, motivated multivariate model. Pay special attention to timing and frequency: central-bank purchase estimates are often quarterly or reported with delays, and ETF holdings may not capture all investment demand.
6. **Check robustness.** Vary the break date, sample window, gold series, frequency, and reasonable transformations. Preserve a final untouched period for walk-forward evaluation if forecasting is included.

## Starter environment

Suggested Python packages: `pandas`, `numpy`, `matplotlib`, `statsmodels`, `scipy`, `ruptures`, and `jupyter`. Add pinned dependencies and a reproducible environment file once the data pipeline and supported Python version are settled.

## Reproducibility and data handling

- Keep source files unchanged in `data/raw/`; save transformations to `data/processed/`.
- Record source URLs or provider names, retrieval dates, units, and any revisions in `data/DATA_DICTIONARY.md`.
- Avoid forward-filling macroeconomic releases across periods without documenting the choice; align values to when they were publicly available if doing out-of-sample work.
- Do not interpret predictive feature importance as causal attribution.

## Status

Initial scaffold and research plan. Existing scripts, notebook, results, and local data are retained; the pipeline described above has not yet been implemented end to end.

## License

Code and project documentation are released under the [MIT License](LICENSE). Third-party datasets retain their original terms and attribution requirements.
