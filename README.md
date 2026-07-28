# NIKE (NKE) Quarterly Revenue Forecast

A time series regression model that forecasts NIKE, Inc.'s quarterly revenue using a linear
time trend, seasonal and event dummy variables, and an interaction term — built and evaluated
in Google Colab.

## Data

`nike_revenue.csv` — 59 quarters of NIKE, Inc. reported revenue, from fiscal Q1 2012
(quarter ended Aug 31, 2011) through fiscal Q3 2026 (quarter ended Feb 28, 2026). Each row
has the quarter's end date, reported revenue ($ millions), and fiscal quarter label
(Q1–Q4, based on NIKE's June–May fiscal year).

## Models

Two models are built and compared, both using the same 75% train / 25% test chronological
split (the most recent quarters held out for testing):

**1. Baseline (time only)**
```
revenue = 5,506.02 + 137.04 × time
```
MAPE on test quarters: **8.9%**

**2. With dummy variables**

Two dummy variables plus an interaction term are added on top of the trend:
- `quarter_dv` — 1 if the quarter is NIKE's fiscal Q4 (Mar–May), 0 otherwise
- `dummy_interaction` — `time × quarter_dv`, letting Q4's trend slope differ from the rest
  of the year
- `covid_dummy` — 1 for the single quarter ended May 31, 2020, the pandemic-driven revenue
  collapse, 0 otherwise

```
revenue = 5,465.84 + 140.26 × time − 192.26 × quarter_dv + 20.64 × dummy_interaction − 4,752.98 × covid_dummy
```
MAPE on test quarters: **10.1%**

## Result

The baseline time-only model outperformed the dummy-variable model on this test split
(8.9% MAPE vs. 10.1% MAPE). Adding the Q4 seasonal dummy and COVID outlier dummy did not
improve forecast accuracy here — the simpler trend line generalized better to the most
recent quarters.

## Forecast — next 4 quarters

Both models were refit on the full 59-quarter dataset for the forward-looking forecast.
Using the dummy-variable specification:

| Quarter | Forecast revenue ($M) |
|---|---|
| FY2026 Q4 (ended May 2026) | 13,652.95 |
| FY2027 Q1 (ending Aug 2026) | 13,492.72 |
| FY2027 Q2 (ending Nov 2026) | 13,619.73 |
| FY2027 Q3 (ending Feb 2027) | 13,746.75 |

## Caveats

- This is a linear-trend model — it assumes NIKE's revenue keeps growing at roughly the
  same average pace it has since 2012. NIKE's actual growth has slowed and reversed in
  recent years (FY2025 revenue was below FY2024), so these forecasts likely run high.
- The dummy-variable model scored a *higher* MAPE than the plain trend model on the held-out
  test quarters, so its forecast above should be read alongside the simpler baseline rather
  than treated as strictly more accurate.
- Only a single 12–15 quarter test window was used; the model ranking could shift with a
  different holdout period or more data.

## Files

| File | Description |
|---|---|
| `Nike_Quarterly_Revenue_Forecast.ipynb` | Full analysis: data load, EDA, both models, train/test evaluation, forecast |
| `nike_revenue.csv` | Source data |

## Requirements

```
pandas
numpy
matplotlib
statsmodels
```
