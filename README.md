# Australian Road Deaths Forecasting
**Capstone — Time Series Forecasting**
Anuradha Nayak · B Sc AI & Sustainability · Tomorrow University of Applied Sciences

---

## Overview

This project analyses and forecasts monthly road fatality counts in Australia using 37 years of daily data from the BITRE Australian Road Deaths Database (Jan 1989 – Jun 2026). The goal is to quantify the long-term trend and seasonal structure, establish defensible forecasting baselines, and deliver a calibrated 12-month forecast with prediction intervals.

**Headline result:** SARIMA(0,1,1)(1,0,1)[12] achieves **8.76% sMAPE** on the Jul 2025–Jun 2026 holdout — a 23.7% relative improvement over the Seasonal-Naïve floor — and forecasts 104–116 fatalities/month for Jul 2026–Jun 2027.

---

## Repository structure

```
timeseries-project-anunayak/
├── notebooks/
│   └── ARRD_forecast_anuradha_nayak.ipynb   # Main analysis notebook
├── data/
│   ├── bitre_fatalities_jun2026.xlsx         # Source data (BITRE, current to Jun 2026)
│   └── ARRD_champion_forecast_Jul2026_Jun2027.csv  # Exported 12-month forecast table
├── practice/                                 # Exploratory scratch work (not assessed)
└── README.md
```

---

## Data

- **Source:** [Australian Road Deaths Database (ARDD)](https://catalogue.data.infrastructure.gov.au/dataset/australian-road-deaths-database), published by BITRE (Bureau of Infrastructure and Transport Research Economics), Australian Government.
- **File:** `bitre_fatalities_jun2026.xlsx`, sheet `BITRE_Count_By_Date`
- **Coverage:** 1989-01-01 to 2026-06-30 — 13,695 daily observations / 450 monthly observations after resampling
- **Target variable:** `Number fatalities` (daily count, summed to monthly totals)
- **Note:** The most recent 3–6 months are provisional and subject to upward revision as coronial investigations are finalised.

---

## Notebook structure

| Section | Content |
|---|---|
| Project Summary | Headline findings, guiding questions answered |
| Dataset Details | Source, unit, caveats |
| 1 | Data loading directly from Excel (no intermediate CSV) |
| 2 | Series preparation — daily → monthly resampling |
| 3 | Exploratory analysis — 5 charts, STL decomposition, COVID dip |
| 4 | Forecasting task definition — train/val split, Naïve & Seasonal-Naïve baselines |
| 5 | Stationarity diagnostics — ADF, KPSS, ACF/PACF → d=1, log transform |
| 6.1 | ARIMA (non-seasonal baseline) |
| 6.2 | SARIMA — champion model |
| 6.3 | SARIMAX — COVID-19 dummy variable |
| 6.4a | All-model comparison + model selection log |
| 6.4b | Combined forecast plot |
| 6.4c | D=1 seasonal differencing experiment (tested and rejected) |
| 6.4d | Rolling-origin robustness check (5 folds, 2020–2024) |
| 6.5 | Champion forecast Jul 2026–Jun 2027 |
| 6.6 | Practical application — stakeholder operational calendar |
| 7 | ML pipeline justification (why not pursued) |
| 8 | Interpretation & decision |
| 9 | Final deliverables checklist |
| 10 | Reproducibility, limitations & final recommendation |

---

## Key results

| Model | AIC | Val sMAPE (Jul 2025–Jun 2026) |
|---|---|---|
| Naïve baseline | — | 13.71% |
| Seasonal-Naïve baseline | — | 11.49% |
| ARIMA(3,1,3) | -642.26 | 9.10% |
| **SARIMA(0,1,1)(1,0,1)[12]** | **-677.12** | **8.76%** ✓ champion |
| SARIMAX (COVID dummy) | -676.82 | 8.73% |

**Champion:** SARIMA(0,1,1)(1,0,1)[12] — wins on both AIC and the single holdout. Seasonal structure preserved; 23.7% relative improvement over Seasonal-Naïve.

---

## How to reproduce

1. Clone the repository and place `bitre_fatalities_jun2026.xlsx` in the `data/` directory.
2. Install dependencies (Python 3.13+):

```bash
pip install pandas numpy statsmodels matplotlib scipy openpyxl
```

3. Open and run `notebooks/ARRD_forecast_anuradha_nayak.ipynb` from top to bottom with a clean kernel. No manual data extraction steps are required — the notebook reads directly from the Excel file.

**Package versions used:**

| Package | Version |
|---|---|
| Python | 3.13.7 |
| pandas | 3.0.3 |
| numpy | 2.5.0 |
| statsmodels | 0.14.6 |
| matplotlib | 3.10.0 |
| scipy | 1.16.2 |
| openpyxl | 3.1.5 |

No random seed is required — all model fitting uses deterministic numerical optimisation.

---

## Limitations

- National aggregate — masks state-level variation in road rules and enforcement.
- Monthly aggregation loses daily holiday and weekday effects.
- Residual autocorrelation remains at lag 12 (Ljung-Box p ≈ 4×10⁻⁷), attributed to the COVID-19 structural break in 2020.
- Prediction intervals widen over the 12-month horizon and do not cover unobserved structural breaks.
- Recent months in the source data are provisional and subject to upward revision.

See Section 10.2 of the notebook for the full limitations list.
