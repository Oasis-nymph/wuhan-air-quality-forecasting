# Forecasting & Monitoring Wuhan Air Quality

Predicting next-day PM2.5 from official daily air quality data, with model-monitoring experiments.

**Status:** in progress

## Data (already downloaded, kept local only)

- `data/武汉空气质量日报.csv` — daily, 2015-01 to 2022-10, 23 stations, ~100k rows, GBK encoding
- `data/武汉空气质量小时报.csv` — hourly, 2023-12 to 2024-04, 23 stations, ~65k rows, GBK encoding
- Source: Hubei Open Data Platform (Wuhan Ecology & Environment Bureau)

## Plan

- [ ] EDA: "NA" string handling, date parsing, station coverage, distributions
- [ ] Feature engineering: lag features, rolling means, calendar features
- [ ] Baselines (persistence / seasonal naive) + Random Forest + XGBoost, TimeSeriesSplit CV
- [ ] Model drift experiment: train on early years, test on later years
- [ ] Cross-station generalization: train on some stations, test on others
- [ ] Recent-period test: aggregate 2023-2024 hourly data to daily, test on it
- [ ] Primary-pollutant analysis (primaryep): seasonal and long-term shifts
- [ ] Extreme pollution event detection (z-score)
- [ ] Policy/event error analysis
- [ ] Realtime AQI pull via aqicn API (token in local config.py, never committed)
- [ ] Final README with results tables

## Structure

- `notebooks/` — EDA and experiments
- `src/` — reusable scripts (features.py, model.py)
- `data/` — local only, see `data/README.md`
- `output/` — figures and result tables
