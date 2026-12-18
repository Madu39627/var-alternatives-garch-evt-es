# Developing Alternatives to Value-at-Risk

**A Two-Stage GARCH-EVT Expected Shortfall Framework for Medium-Term Equity Portfolios**

[![Tests](https://github.com/Madu39627/var-alternatives-garch-evt-es/actions/workflows/tests.yml/badge.svg)](https://github.com/Madu39627/var-alternatives-garch-evt-es/actions/workflows/tests.yml)
![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12-blue)

MScFE 690 Capstone Project (Module 7, Final Submission), WorldQuant University, Master of Science in Financial Engineering.
Track 2: Volatility and Risk, Topic 3: Developing Alternatives to VaR. Student Group 17845.

| Author | GitHub |
|:---|:---|
| Amin Ali | [@amynalypk](https://github.com/amynalypk) |
| Mercy Madu Onyinyechi | [@Madu39627](https://github.com/Madu39627) |

Submission date: November 2026. Original group repository: [amynalypk/var-alternatives-capstone-mscfe690](https://github.com/amynalypk/var-alternatives-capstone-mscfe690).

---

## Abstract

This repository contains the Python implementation behind our capstone report on tail-risk measurement for an equal-weighted book of 20 US large-cap equities (2005-2024). We combine a GARCH(1,1) volatility filter with Peaks-Over-Threshold Extreme Value Theory (a generalised Pareto tail), following McNeil and Frey, to produce one-day 99% VaR and Expected Shortfall (ES) forecasts, and we test them out of sample against Gaussian and historical-simulation VaR.

**Headline result (corrected variance recursion, 99% VaR, 4,531 out-of-sample days):**

- **44 exceptions, 0.971%** exception rate (95% Clopper-Pearson interval [0.706%, 1.301%]).
- Kupiec unconditional coverage **p = 0.8442**; Christoffersen conditional coverage **p = 0.7376**. The model is not rejected on VaR coverage.
- The Gaussian and historical-simulation baselines are both rejected on coverage and independence.

**What this does and does not show.** Non-rejection by a Kupiec test is not certification, and 44 exceptions give limited statistical power. ES validation (a joint VaR-ES score, or a filtered-historical comparator) is **not completed**. The model is not crisis-proof: the 2008 date overlay is rejected (Kupiec p = 0.0072). Results use the 2024 S&P 500 constituents and therefore carry survivorship bias. See the report for the full list of limitations.

---

## Research Question

*Can a composite risk measure built on GARCH volatility filtering and Extreme Value Theory provide more reliable tail-risk estimates than traditional VaR, particularly during market stress?*

## Data and Universe

- **Assets:** 20 S&P 500 constituents across the 10 GICS sectors, plus SPY (benchmark) and ^VIX (market-state proxy).
- **Period:** 4 January 2005 to 30 December 2024 (5,031 daily observations).
- **Source:** Yahoo Finance daily closing prices, cached in `data/` so results reproduce offline.
- **Stress windows:** 2008 GFC (209 scored days) and March 2020 COVID crash (52 scored days), reported as date overlays.
- **Out of scope (descoped):** factor-model attribution, volume or liquidity-adjusted stress, and multi-day horizons. Only closing prices, SPY and the VIX are cached.
- **Limitation:** survivorship bias. The universe uses current constituents, not point-in-time membership.

## Models Evaluated

1. **Parametric (Gaussian) VaR**
2. **Historical Simulation VaR**
3. **GARCH(1,1)-EVT VaR** (500-day rolling window, refit every 20 days, 227 refits, POT threshold at the 90th percentile of standardised losses)
4. **GARCH(1,1)-EVT Expected Shortfall** (reported descriptively; no universal ES exception target exists)

Extensions: Student-t innovations, a POT threshold sensitivity grid, residual diagnostics, portfolio-specific regime definitions, dollar-cost analysis of exceptions, and a dynamic minimum-ES portfolio optimiser (Rockafellar-Uryasev linear programme).

---

## Key Results

### Walk-forward backtest, 99% confidence, 4,531 days

| Model | Exceptions | Rate | Kupiec p | Independence p |
|:---|---:|---:|---:|---:|
| Gaussian VaR | 132 | 2.91% | 7.3e-26 | 1.1e-06 |
| Historical simulation VaR | 78 | 1.72% | 9.6e-06 | 3.7e-04 |
| **GARCH-EVT VaR (corrected recursion, primary)** | **44** | **0.971%** | **0.8442** | **0.7376** (joint CC) |
| GARCH-EVT VaR (legacy recursion, Module 4) | 46 | 1.015% | 0.9181 | 0.4934 |
| GARCH-EVT ES (legacy, descriptive only) | 20 | 0.44% | n/a | n/a |

Baseline rows are reproduced from the Module 4 artefact. The legacy recursion double-counted the latest shock between refits; it is kept as a reconciliation row so every Module 4 number stays traceable. Correcting it moved the count from 46 to 44 and did not change the conclusion.

### Exception rates by regime (corrected recursion, GARCH-EVT VaR)

| Partition | Days | Exceptions | Rate | Kupiec p |
|:---|---:|---:|---:|---:|
| VIX calm (< 20) | 2,863 | 27 | 0.943% | 0.7572 |
| VIX normal (20-30) | 1,233 | 9 | 0.730% | 0.3167 |
| VIX crisis (>= 30) | 435 | 8 | 1.839% | 0.1154 |
| *2008 GFC overlay* | 209 | 7 | 3.349% | **0.0072** |
| *2020 COVID overlay* | 52 | 2 | 3.846% | 0.1159 |

The three VIX bands partition the sample. The two overlays are date subsets that overlap the partition and must not be added to it. For comparison, in the VIX crisis band the Gaussian and historical-simulation VaR breached 12.18% and 8.51% of days (Module 4 figures).

### Robustness and sensitivity

- **Threshold:** exception counts rise monotonically with the POT threshold (37, 40, 44, 49, 60, 61 for q = 0.80 to 0.98, Gaussian innovations). The two highest thresholds are rejected by Kupiec, driven by only 10-13 exceedances per window. The production q = 0.90 passes.
- **Student-t innovations:** estimated degrees of freedom 6.28; fit is materially better (log-likelihood +116.5), but exceptions fall to 35 (0.772%, Kupiec p = 0.1088). The risk forecast moves little; the volatility persistence does.
- **Random allocations:** over 100 Dirichlet-weighted portfolios, the GARCH-EVT exception rate averages 0.919% (std 0.098%). This is a full-sample test, not a second out-of-sample test, and the historical-simulation row is a mechanical identity.
- **Refit cadence:** 1, 5, 20 and 60 days. Accuracy is flat while cost is steep. The 60-day cadence passes Kupiec (p = 0.6908) but fails conditional coverage (p = 0.0476).

### Economic magnitude (book of $100 m)

- The 44 exceptions represent **$32.78 m** of unfunded loss; the five largest days account for 42.97% of it. Worst day: 2008-10-15, missed the VaR boundary by 360.6 bp.
- Holding ES instead of VaR costs about **$0.83 m** more in average capital and removes about **$18.57 m** of unfunded loss. It is not a cure-all: 19 of 44 exceptions (43.18%) still exceed the ES forecast.

### Minimum-ES portfolio extension

Against the rebalanced equal-weight book, the minimum-ES book cuts annualised volatility (18.98% to 15.42%) but gives up return (13.30% to 9.03%) and Sharpe (0.701 to 0.586), with 3.5x annual turnover. Its exception count (68 under one scoring convention, 44 under another) is **not comparable** to the equal-weight book's, because the two price different loss series. We present this as a framework extension, not a recommendation.

---

## Repository Structure

```text
.
├── code/
│   ├── config.py                  # Universe, dates, window, refit interval, thresholds, seeds
│   ├── data_acquisition.py        # Yahoo Finance ingestion and caching, returns, summary stats
│   ├── risk_models.py             # Gaussian/HS VaR, GARCH(1,1), POT/GPD fit, shape admissibility band
│   ├── backtester.py              # Walk-forward loop, Kupiec/Christoffersen, recursion switch
│   ├── walkforward_engine.py      # One-pass threshold x coverage x innovation sweep
│   ├── tail_metrics.py            # Clopper-Pearson intervals, tail statistics
│   ├── forecast_eval.py           # Exception-counting helpers, forecast evaluation
│   ├── threshold_sensitivity.py   # Mean excess curve, parameter profiles, admissibility rules
│   ├── residual_analysis.py       # Ljung-Box, ARCH-LM, Jarque-Bera, Student-t comparison
│   ├── regime_segmentation.py     # VIX bands and book-specific volatility regimes
│   ├── economic_impact.py         # Breach register, reserve ledger
│   ├── asset_walk_forward.py      # Per-asset conditional volatility and innovation paths
│   ├── portfolio_optimizer.py     # Minimum-ES linear programme and variants
│   ├── dynamic_portfolio.py       # Rebalance loop, transaction costs, scoring conventions
│   ├── runtime_benchmark.py       # Timing and refit-cadence profiling
│   ├── visualizations.py          # Module 4 figures
│   ├── visualizations_m6.py       # Module 6 figures
│   ├── m4_core_assets.py          # Module 4 baseline pipeline (reproduction check)
│   └── m6_develop_pipeline.py     # Module 6 pipeline; writes the metrics manifest
├── data/                          # Cached market data, walk-forward results, manifests
├── figures/                       # Report figures
├── tests/                         # pytest regression and validation tests
├── docs/                          # Capstone report and solution design document (PDF)
├── requirements.txt
├── pyproject.toml                 # pytest configuration
├── CITATION.cff
├── CONTRIBUTORS.md
└── README.md
```

---

## Installation

Requires Python 3.11 or later.

```bash
git clone https://github.com/Madu39627/var-alternatives-garch-evt-es.git
cd var-alternatives-garch-evt-es

python -m venv .venv
# Windows (PowerShell): .venv\Scripts\Activate.ps1
# macOS/Linux:          source .venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Usage

```bash
cd code

# Module 4 baseline pipeline (cached data)
python m4_core_assets.py

# Module 6 extended pipeline and metrics manifest
python m6_develop_pipeline.py
python m6_develop_pipeline.py --force            # ignore cache
python m6_develop_pipeline.py --only threshold   # run selected sections
python m6_develop_pipeline.py --no-write         # compute without writing the manifest

# Extended figure suite
python visualizations_m6.py
```

To refresh data from Yahoo Finance (may differ slightly from the cached snapshot because of price revisions):

```bash
cd code
python -c "from data_acquisition import fetch_and_cache_data; fetch_and_cache_data(force_download=True)"
```

## Testing

```bash
python -m pytest tests -q -m "not slow"    # fast suite (also run in CI)
python -m pytest tests -v                  # full suite, including slow tests
```

## Reproducibility

- All headline figures are computed from the cached snapshot in `data/`; no network access is needed.
- Design constants (universe, window of 500 days, refit every 20 days, threshold grid, weight cap, transaction cost) live in `code/config.py`.
- The reported results were produced on Python 3.14.3 with numpy 2.4.4, pandas 3.0.2, scipy 1.18.0, statsmodels 0.14.6, arch 8.0.0 and scikit-learn 1.9.0 (see Appendix F of the report). Maximum-likelihood refits can differ in the last decimals across numeric stacks without changing exception counts; the regression tests check the published counts exactly and refit values within tolerance.

## Documentation

- [`docs/Capstone_project.pdf`](docs/Capstone_project.pdf): full report.
- [`docs/Capstone_project_solution_design.pdf`](docs/Capstone_project_solution_design.pdf): solution design document.

## Data Sources

| Source | Use |
|:---|:---|
| Yahoo Finance (`yfinance`) | Daily closing prices for 20 equities, SPY and ^VIX |

## Acknowledgements

Completed as part of MScFE 690, Capstone Project, at WorldQuant University. Methodology follows McNeil and Frey (2000), Rockafellar and Uryasev (2000, 2002), Artzner et al. (1999) and Christoffersen (1998); the full reference list is in the report.

## License

Submitted for academic evaluation. Redistribution or commercial use requires the authors' written consent. *(Replace this section and add a `LICENSE` file if you prefer an open-source licence such as MIT.)*

## Citation

See [`CITATION.cff`](CITATION.cff) or use GitHub's "Cite this repository" button.
