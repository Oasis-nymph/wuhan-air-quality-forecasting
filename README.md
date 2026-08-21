# Wuhan Air Quality: Analysis & Forecasting

First analyze the official air-quality records, then predict next-day PM2.5, and test the predictions against the same periods of previous years, other stations, and recent data.

[English](README.md) · [中文](README.zh.md) · [Français](README.fr.md)

## Techniques

- Environment: Anaconda (Python) + VSCode (Jupyter Notebook)
- Libraries: pandas, NumPy, scikit-learn, XGBoost, matplotlib, seaborn
- Time-series features: lags (1/2/7/365 days), rolling means (7/30 days), calendar features
- Validation: TimeSeriesSplit cross-validation (no random shuffling, to avoid temporal leakage)
- Models: persistence / seasonal-naive baselines, linear regression, random forest, XGBoost
- Version control: Git + GitHub
- How it was built: self-study through online courses, with AI assistance for debugging — every line understood before use

## What it's for

- Predict next-day PM2.5 from historical pollutants, and check how predictable short-term air quality really is
- Model-drift monitoring: train on early years, test on later years, watch how accuracy changes year by year
- Cross-station generalization: train on some stations, test on the others
- Data-science portfolio project

## Folder layout

```
wuhan-air-quality-forecasting/
├── README.md          ← this file (step log + fix log)
├── requirements.txt   ← dependencies
├── .gitignore
├── data/              ← raw data (not uploaded) + data notes
├── notebooks/         ← main working notebook eda.ipynb
├── src/               ← reusable scripts (to be extracted from the notebook)
└── output/            ← figures
```

## Data

Downloaded from the Hubei Open Data Platform (real-name registration):

| File | Coverage | Size | Published on platform |
| --- | --- | --- | --- |
| 武汉空气质量日报.csv | 2015-01 → 2022-10 | 23 stations, 100,000 rows | 2023-10-31 |
| 武汉空气质量小时报.csv | 2023-12 → 2024-04 | 23 stations, 65,000 rows | 2024-04-07 |

Pollutant columns are IAQI sub-indices (not concentrations). See the fix log for data issues.

## Step log

### 1. Data inspection ✅

**Process:** downloaded the two CSVs after real-name registration → checked row counts, stations, date ranges, missing rates, placeholders.
**Techniques:** pandas (read_csv / isnull / groupby), matplotlib, seaborn.
**Results:**
- Daily: 100,000 rows × 23 stations (2015-01 → 2022-10); hourly: 65,000 rows × 23 stations (2023-12 → 2024-04)
- AQI is high in winter, low in summer (January median 108 vs July 57); PM2.5 and O3 are negatively correlated (r ≈ -0.26)
- Primary pollutants: O3_8h 31.1% / PM2.5 29.5% — PM2.5 dominates in winter, O3 in summer

### 2. Cleaning ✅

**Process:** handled four kinds of data problems.
**Techniques:** pandas (na_values / dropna / groupby mean merge).
**Results:**
- 1,499 rows with aqi=0 (all pollutants 0 and aqtype=NA) → judged as instrument no-data placeholders → dropped
- "NA" string missing values → converted to NaN, then dropped
- Hourly "--" placeholders (pm25: 709 rows / pm10: 9,558 rows) → converted to NaN
- From 2018 on, ~2 duplicate revisions per day → merged by averaging per (station, day)
- Total: 100,000 → 92,173 rows

### 3. Main series + feature engineering ✅

**Process:** picked the most complete station (城区) → built the daily series → filled calendar gaps → built features.
**Techniques:** pandas (shift / rolling / reindex / interpolate).
**Results:**
- Main series: 2,794 days (62 missing, 2.2%, filled by linear interpolation)
- Features: lags 1/2/7/365 days, rolling means 7/30 days, day-of-week/month/season, same-day other pollutants — 19 columns
- Modeling dataset: 2,428 rows × 19 columns

### 4. Modeling and baseline comparison ✅

**Process:** three baselines (yesterday's value / same day last year / linear regression) + random forest + XGBoost; 5-fold TimeSeriesSplit.
**Techniques:** scikit-learn (TimeSeriesSplit, LinearRegression, RandomForestRegressor), xgboost.
**Results:** average MAE — RF 15.6 < Linear 15.8 < XGB 16.4 < persistence 21.9 < seasonal naive 27.7; RF beats the best baseline by 29%. Linear ≈ RF: the lag features already capture most of the signal, with little nonlinearity left to exploit; seasonal naive is worse than persistence: day-to-day variation exceeds year-to-year variation.

### 5. Model drift experiment ✅

**Process:** trained one RF on 2016–2017 only → tested year by year on 2018–2022 → plotted error vs year.
**Techniques:** year-based train/test split.
**Results:** no accuracy decay appeared — MAE actually improved year by year (2018: 17.4 → 2021: 13.9 → 2022: 14.1), and the persistence baseline improved in parallel (23.6 → 19.0), meaning the data got easier rather than the model getting better. The cause is in the data: the 城区 station's yearly PM2.5 mean fell from 89.3 (2015) to ~52–55 (2020–2022) and its standard deviation from 53.4 to ~31 — cleaner, calmer air is easier to predict, matching the timing of the 2018–2020 Blue-Sky campaign; 2020 (lockdown year) was the lowest at 52.2. Conclusion: no temporal degradation found for this model; the real risk is extreme events (step 9).

### 6. Cross-station generalization ⬜

**Process:** train on some stations → test on the others, to see how well the model transfers.
**Techniques:** split by station.
**Results:** (to be done)

### 7. Recent-period test ⬜

**Process:** aggregate the hourly file to daily → use it as a "deployment-period" test set after 2023-12.
**Techniques:** pandas (resample / groupby).
**Results:** (to be done)

### 8. Primary-pollutant trend analysis ⬜

**Process:** parse the primaryep field → quantify the winter-PM2.5 / summer-O3 switch and its year-to-year trend.
**Techniques:** pandas (str.split, groupby, pivot_table).
**Results:** (to be done)

### 9. Extreme-pollution days + policy-period error analysis ⬜

**Process:** flag extreme PM2.5 days with z-scores → compare model errors on those days; annotate heavy-pollution emergency-response / holiday periods and analyze errors.
**Techniques:** scipy / pandas + manual event annotation.
**Results:** (to be done)

### 10. Results wrap-up + README finalization ⬜

**Process:** compile the results tables, check the trilingual READMEs, tidy the notebook.
**Results:** (to be done)

## Fix log

- 08-19 Encoding: GBK failed (byte 0x99) → actually UTF-8, switched to encoding="utf-8"
- 08-19 Daily: 1,499 rows with aqi=0 (all pollutants 0, aqtype=NA) → instrument no-data placeholders, dropped
- 08-19 Daily: "NA" string missing values → na_values=["NA"]
- 08-19 Hourly: "--" placeholders (pm25: 709 rows / pm10: 9,558 rows) → added "--" to na_values
- 08-19 From 2018 on, ~2 duplicate revisions per day (id 27xxx/161xxx) → averaged per (station, day)
- 08-19 git: user.name/email not configured → git config --global
- 08-19 push rejected (remote auto-generated README) → git push -f origin main

## Results

### Model comparison

| Model | MAE (5-fold time-series CV) |
| --- | --- |
| Persistence (yesterday's value) | 21.9 |
| Seasonal naive (same day last year) | 27.7 |
| Linear | 15.8 |
| Random Forest | 15.6 |
| XGBoost | 16.4 |

(step 4 done; MAE is the 5-fold time-series CV average)

### Trends vs events

**Process:** overlay the 2015–2022 AQI/PM2.5 trends with three verifiable event windows; the comparison is the event window vs the same calendar periods of the two neighboring years (removing seasonality), with the events marked as vertical lines on the full-year AQI plot.
**Techniques:** pandas (window slicing, grouped means), matplotlib (event-annotation plot).
**Note on scope:** descriptive comparison only, no causal attribution — air quality is driven by weather, emissions and policy at the same time, and public daily records alone cannot isolate a single cause.

| # | Window | Event | Signal to look for in the data |
| --- | --- | --- | --- |
| 1 | 2020-01-23 → 04-08 | COVID-19 lockdown of Wuhan | Traffic/industry halted → PM2.5 and NO2 clearly lower than the same periods of previous years (a "natural experiment") |
| 2 | 2019-10-18 → 10-27 | 7th Military World Games | Temporary controls → October 2019 PM2.5 lower than October of neighboring years |
| 3 | 2022-07-08 → 08-31 | Extreme heat and drought in the Yangtze basin | Strong heat and radiation → summer O3 clearly elevated (O3 correlates positively with temperature) |

**Figures to produce:**

- [ ] Full-year AQI plot with the 3 event lines (one plot telling the whole story)
- [ ] Lockdown comparison: Feb–Mar 2020 vs the same periods of 2018/2019
- [ ] Military Games comparison: Oct 2019 vs Oct 2018/2021
- [ ] Summer O3 comparison: Jul–Aug 2022 vs the same periods of 2020/2021
- [ ] One-sentence summary
