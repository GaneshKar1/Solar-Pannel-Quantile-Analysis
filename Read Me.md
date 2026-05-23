# Heterogeneous Cost-per-Watt of Residential Solar with Battery Storage in PG&E Territory

**Course:** Ec143, Final Project, Spring 2026

## Data Source

Data is sourced from the **California Distributed Generation (CDG) Statistics** database, a public record maintained by the California Public Utilities Commission (CPUC):

[https://www.californiadgstats.ca.gov/downloads/](https://www.californiadgstats.ca.gov/downloads/)

> **Note:** The raw data files (`projects_pge_5_year.csv`, `projects_all_1_year.csv`, `projects_all_1_month.csv`) are **not included in this repository** — they were too large to push to GitHub. Download them directly from the link above and place them in the project root before running the notebook.

---

## Overview

This project investigates whether battery storage adds a uniform cost premium to residential solar installations, or whether that premium varies across the cost distribution. Using roughly 332,000 residential solar interconnection applications filed with PG&E between 2021 and 2026, it applies two complementary econometric approaches:

1. **OLS regression** — estimates the average effect of storage tier (None, 1–6 kWh, 7–13 kWh, 14–20 kWh, 21+ kWh) on cost-per-Watt, controlling for system size and installation year. OLS finds that larger storage tiers add between $0.72 and $1.41/W on average, but the low R² (~0.052) signals that unobservable factors drive much of the cost variation.

2. **Minimum Distance Estimation (MDE) for quantile regression** — estimates storage and size premiums at multiple quantiles (10th through 90th percentile) simultaneously. MDE imposes a linear-in-parameters structure across the 25-cell grid of size × storage bins, recovering quantile-specific coefficients efficiently. The key finding is that the storage premium is heterogeneous: for the mid-tier (7–13 kWh), the premium nearly doubles from the lower to the upper tail of the cost distribution, indicating that high-cost installers charge disproportionately more for battery add-ons.

The notebook also includes distributional figures, time-series trends, and robustness checks using the full California-wide dataset.

## Files

- `mde_quantile_analysis_FINAL.ipynb` — the main analysis notebook (data cleaning → summary stats → OLS → MDE → figures)
- `Read Me.md` — this file
