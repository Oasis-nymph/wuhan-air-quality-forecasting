# Wuhan Air Quality: Forecasting & Monitoring

Predicting next-day PM2.5 in Wuhan from official air-quality records.

[English](README.md) · [中文](README.zh.md) · [Français](README.fr.md)

## Techniques

- Python (pandas, NumPy, scikit-learn, XGBoost, matplotlib, seaborn), Jupyter Notebook + VSCode
- Time-series features: lags (1/2/7/365 days), rolling means (7/30 days), calendar features
- Validation: TimeSeriesSplit cross-validation (no random shuffling)
- Models: persistence / seasonal-naive baselines, linear regression, random forest, XGBoost
- Version control: Git + GitHub
- How it was built: self-study through online courses, with AI assistance for debugging — every line understood before use

## What it's for

- Predicting next-day PM2.5 and watching short-term air-quality changes
- Model-drift monitoring: train on early years, test on later years, measure accuracy decay
- Cross-station generalization tests
- Data-science portfolio project

## Plan

- [x] Data check (rows / stations / missing values / placeholders)
- [x] Cleaning (0 placeholders, "NA" strings, duplicate revisions)
- [x] Main series (城区 station, 2,794 days) + feature engineering
- [ ] Modeling and baseline comparison
- [ ] Model drift experiment
- [ ] Cross-station generalization
- [ ] Recent-period test (hourly file aggregated to daily)
- [ ] Primary-pollutant trend analysis
- [ ] Extreme-pollution days + policy-period error analysis
- [ ] Results and README finalization

## Folder layout

```
wuhan-air-quality-forecasting/
├── README.md          ← this file (progress + fix log)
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

## Fix log

- 08-19 Encoding: GBK failed (byte 0x99) → actually UTF-8, switched to encoding="utf-8"
- 08-19 Daily: 1,499 rows with aqi=0 (all pollutants 0, aqtype=NA) → instrument no-data placeholders, dropped
- 08-19 Daily: "NA" string missing values → na_values=["NA"]
- 08-19 Hourly: "--" placeholders (pm25: 709 rows / pm10: 9,558 rows) → added "--" to na_values
- 08-19 From 2018 on, ~2 duplicate revisions per day (id 27xxx/161xxx) → averaged per (station, day)
- 08-19 git: user.name/email not configured → git config --global
- 08-19 push rejected (remote auto-generated README) → git push -f origin main

## Results

| Model | MAE (5-fold time-series CV) |
| --- | --- |
| Persistence | — |
| Seasonal naive | — |
| Linear | — |
| Random Forest | — |
| XGBoost | — |

(to be filled once the project is done)
