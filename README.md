# Wuhan Air Quality: Analysis & Forecasting

![Python](https://img.shields.io/badge/Python-3.11-blue) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange) ![status](https://img.shields.io/badge/status-complete-brightgreen)

[English](README.md) · [中文](README.zh.md) · [Français](README.fr.md)

**TL;DR** — Using 8 years of official daily air-quality records (23 stations, Wuhan), a random-forest model predicts next-day PM2.5 with MAE 15.6, 29% better than the persistence baseline. A drift experiment shows no degradation over time — the air itself became cleaner and calmer; errors on extreme-pollution days are 2.7× higher than on ordinary days. The real risk is events, not time.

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

## What makes this different

| Typical tutorial project | This project |
| --- | --- |
| Clean Kaggle dataset | Raw official data (government open-data platform) |
| Model first, data never questioned | Inspection → cleaning → a fix log for every issue found |
| Random train/test split (temporal leakage) | TimeSeriesSplit, no shuffling |
| No baselines | Persistence & seasonal-naive baselines |
| One score and done | Drift / cross-station / deployment / event experiments |
| "The model is accurate" | "When does it stop being accurate" — extreme days are 2.7× worse |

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

**Table 1.** Data overview.

| File | Coverage | Size | Published on platform |
| --- | --- | --- | --- |
| 武汉空气质量日报.csv | 2015-01 → 2022-10 | 23 stations, 100,000 rows | 2023-10-31 |
| 武汉空气质量小时报.csv | 2023-12 → 2024-04 | 23 stations, 65,000 rows | 2024-04-07 |

Pollutant columns are IAQI sub-indices (not concentrations). See the fix log for data issues.

## Step log

### 1. Data inspection

**Process:** downloaded the two CSVs after real-name registration → checked row counts, stations, date ranges, missing rates, placeholders.
**Techniques:** pandas (read_csv / isnull / groupby), matplotlib, seaborn.
**Results:**
- Daily: 100,000 rows × 23 stations (2015-01 → 2022-10); hourly: 65,000 rows × 23 stations (2023-12 → 2024-04)
- AQI is high in winter, low in summer (January median 108 vs July 57); PM2.5 and O3 are negatively correlated (r ≈ -0.26)
- Primary pollutants: O3_8h 31.1% / PM2.5 29.5% — PM2.5 dominates in winter, O3 in summer

**Fig. 1.** AQI time series (城区 station).

![AQI time series (Chengqu station)](output/fig1_aqi_timeseries.png)

**Fig. 2.** PM2.5 by month (boxplot).

![PM2.5 by month (boxplot)](output/fig2_pm25_monthly.png)

### 2. Cleaning

**Process:** handled four kinds of data problems.
**Techniques:** pandas (na_values / dropna / groupby mean merge).
**Results:**
- 1,499 rows with aqi=0 (all pollutants 0 and aqtype=NA) → judged as instrument no-data placeholders → dropped
- "NA" string missing values → converted to NaN, then dropped
- Hourly "--" placeholders (pm25: 709 rows / pm10: 9,558 rows) → converted to NaN
- From 2018 on, ~2 duplicate revisions per day → merged by averaging per (station, day)
- Total: 100,000 → 92,173 rows

### 3. Main series + feature engineering

**Process:** picked the most complete station (城区) → built the daily series → filled calendar gaps → built features.
**Techniques:** pandas (shift / rolling / reindex / interpolate).
**Results:**
- Main series: 2,794 days (62 missing, 2.2%, filled by linear interpolation)
- Features: lags 1/2/7/365 days, rolling means 7/30 days, day-of-week/month/season, same-day other pollutants — 19 columns
- Modeling dataset: 2,428 rows × 19 columns

### 4. Modeling and baseline comparison

**Process:** three baselines (yesterday's value / same day last year / linear regression) + random forest + XGBoost; 5-fold TimeSeriesSplit.
**Techniques:** scikit-learn (TimeSeriesSplit, LinearRegression, RandomForestRegressor), xgboost.
**Metric:** MAE = (1/n) Σ |yᵢ − ŷᵢ|, in IAQI points; lower is better.
**Results:** average MAE — RF 15.6 < Linear 15.8 < XGB 16.4 < persistence 21.9 < seasonal naive 27.7; RF beats the best baseline by 29%. Linear ≈ RF: the lag features already capture most of the signal, with little nonlinearity left to exploit; seasonal naive is worse than persistence: day-to-day variation exceeds year-to-year variation.

### 5. Model drift experiment

**Process:** trained one RF on 2016–2017 only → tested year by year on 2018–2022 → plotted error vs year.
**Techniques:** year-based train/test split.
**Results:** no accuracy decay appeared — MAE actually improved year by year (2018: 17.4 → 2021: 13.9 → 2022: 14.1), and the persistence baseline improved in parallel (23.6 → 19.0), meaning the data got easier rather than the model getting better. The cause is in the data: the 城区 station's yearly PM2.5 mean fell from 89.3 (2015) to ~52–55 (2020–2022) and its standard deviation from 53.4 to ~31 — cleaner, calmer air is easier to predict, matching the timing of the 2018–2020 Blue-Sky campaign; 2020 (lockdown year) was the lowest at 52.2. Conclusion: no temporal degradation found for this model; the real risk is extreme events (step 9).

**Fig. 3.** Model drift curve — a fixed 2016–2017 model tested year by year.

![Model drift curve: fixed 2016-2017 training, tested year by year](output/fig3_drift.png)

### 6. Cross-station generalization

**Process:** trained on 3 stations (城区/沌口新区/武昌紫阳, 7,266 rows combined) → tested on 2 stations the model never saw.
**Techniques:** station-based train/test split; features built per station.
**Results:** 汉口花桥 RF MAE 14.5 (persistence 23.5); 民族大道182号 15.3 (persistence 23.8) — 36–38% better than the baseline and on par with the within-station CV (15.6). The model captures city-wide weather/diffusion/emission patterns that transfer to unseen stations with almost no loss.

### 7. Recent-period test

**Process:** aggregated the 2023-12 → 2024-04 hourly file (城区 station) to daily means → retrained on 2015–2022 with deployment-only features (dropping lag365) → tested on 81 days from 2024-01-12 to 2024-04-05.
**Techniques:** pandas (rename / groupby daily means / rolling warm-up).
**Results:** recent RF MAE 21.2 vs persistence 29.2 — both worse than the 2015–2022 period (15.6 / 21.9), because early 2024 was an anomalous window: daily PM2.5 mean back up to 77.2, standard deviation 45.5, single-day extreme of 257 (event-driven volatility: cold waves, freezing rain, Spring Festival); yet RF still beats the baseline by 27% and remains useful in a harder deployment window. Consistent with step 5: ordinary years are getting easier, the risk concentrates in event-driven periods (handled in step 9).

**Fig. 4.** Recent-period forecast vs actual (2024-01 → 2024-04).

![Recent period: actual vs RF prediction](output/fig4_recent.png)

### 8. Primary-pollutant trend analysis

**Process:** parsed the primaryep field → computed dominant-pollutant shares by month and by year.
**Techniques:** pandas (str.split, pivot_table, share normalization).
**Results:** by month — a clean winter/summer switch: PM2.5 dominates 74–79% of Jan–Feb, O3_8h 85–94% of Jun–Aug, with spring/autumn as transition seasons (NO2/PM10 shares rise). By year — a "policy relay": PM2.5 fell from 53% (2015) to 22–32% (2021–2022) while O3_8h rose from 24% to 39–49%; since 2018, O3 has overtaken PM2.5 as the top primary pollutant. Note: 2022 data ends in October (winter months missing), so its yearly share is not fully comparable.

**Fig. 5.** Dominant pollutant share by month and by year.

![Dominant pollutant share by month and year](output/fig5_pollutant_shift.png)

### 9. Extreme-pollution days + event-period error analysis

**Process:** defined extreme days (PM2.5 > mean + 2σ = 139) → time-split 80/20 training → compared errors on extreme vs ordinary days → inspected two event windows.
**Techniques:** scikit-learn (time-based split), pandas (window slicing).
**Metric:** extreme day ⇔ z > 2, with z = (x − μ) / σ (μ, σ from the training period; threshold = 139 IAQI).
**Results:** 15 extreme days in the test period — extreme-day MAE 34.1 vs ordinary-day 12.6, 2.7× worse, directly confirming that risk concentrates in extreme events. Spring Festival 2022 week MAE 21.0 (elevated): PM2.5 spiked to 135 on New Year's Day and dropped to 60 the next day — the model cannot track sudden jumps (7-day window, small sample, observational only). The 2022 summer-heat window MAE was just 9.5 (low): PM2.5 averaged 22.4 (max 36) — the heat drove O3 up (see step 8), not PM2.5. Takeaway: an event's impact on forecast difficulty depends on which variable it affects; extreme pollution days are the real monitoring target.

### 10. Results wrap-up + README finalization

**Process:** three event-comparison figures + summary table + trilingual README finalized.
**Techniques:** matplotlib (event annotation, grouped bars).
**Results:** the lockdown is the strongest signal — Feb–Mar 2020 mean PM2.5 was 50.7, about 26–28 lower than 78.8/76.5 in 2018/2019. The Military Games signal is weak — October 2019 (45.4) was below 2018 (60.8) but on par with 2017 (45.1) and 2021 (46.5); October 2018 was itself elevated. The 2022 summer O3 signal points the right way but is modest — Jul–Aug O3 averaged 69.7 vs 64.6/64.3 in 2020/2021, about 8% higher. Conclusion: daily records alone cannot separate event effects from long-term policy trends, which is why this report stays descriptive and avoids causal attribution.

## Fix log

- 08-19 Encoding: GBK failed (byte 0x99) → actually UTF-8, switched to encoding="utf-8"
- 08-19 Daily: 1,499 rows with aqi=0 (all pollutants 0, aqtype=NA) → instrument no-data placeholders, dropped
- 08-19 Daily: "NA" string missing values → na_values=["NA"]
- 08-19 Hourly: "--" placeholders (pm25: 709 rows / pm10: 9,558 rows) → added "--" to na_values
- 08-19 From 2018 on, ~2 duplicate revisions per day (id 27xxx/161xxx) → averaged per (station, day)
- 08-19 git: user.name/email not configured → git config --global
- 08-19 push rejected (remote auto-generated README) → git push -f origin main
- 08-20 Step 7 KeyError: hourly column names differ from the daily file (pm25onehouriaqi etc., no aqi column) → renamed first, then aggregated by day without aqi

## Results

### Model comparison

**Table 2.** Model comparison (MAE, 5-fold time-series CV; lower is better).

| Model | MAE (5-fold time-series CV) |
| --- | --- |
| Persistence (yesterday's value) | 21.9 |
| Seasonal naive (same day last year) | 27.7 |
| Linear | 15.8 |
| Random Forest | 15.6 |
| XGBoost | 16.4 |

### Trends vs events

**Process:** overlay the 2015–2022 AQI/PM2.5 trends with three verifiable event windows; the comparison is the event window vs the same calendar periods of the two neighboring years (removing seasonality), with the events marked as vertical lines on the full-year AQI plot.
**Techniques:** pandas (window slicing, grouped means), matplotlib (event-annotation plot).
**Note on scope:** descriptive comparison only, no causal attribution — air quality is driven by weather, emissions and policy at the same time, and public daily records alone cannot isolate a single cause.

**Table 3.** Event windows and the signals found.

| # | Window | Event | Signal to look for in the data |
| --- | --- | --- | --- |
| 1 | 2020-01-23 → 04-08 | COVID-19 lockdown of Wuhan | Traffic/industry halted → PM2.5 and NO2 clearly lower than the same periods of previous years (a "natural experiment") |
| 2 | 2019-10-18 → 10-27 | 7th Military World Games | Temporary controls → October 2019 PM2.5 lower than October of neighboring years |
| 3 | 2022-07-08 → 08-31 | Extreme heat and drought in the Yangtze basin | Strong heat and radiation → summer O3 clearly elevated (O3 correlates positively with temperature) |

**Fig. 6.** Full-year AQI with the three event windows.

![Full-year AQI with 3 event windows](output/fig6_events_overview.png)

**Fig. 7.** Lockdown comparison — Feb–Mar PM2.5 (2020: 50.7 vs 2018/2019: 78.8/76.5).

![Lockdown comparison: Feb–Mar PM2.5 (2020: 50.7 vs 2018/2019: 78.8/76.5)](output/fig7_lockdown.png)

**Fig. 8.** Military Games comparison — Oct PM2.5 (2019: 45.4 vs 2018: 60.8).

![Military Games comparison: Oct PM2.5 (2019: 45.4 vs 2018: 60.8)](output/fig8_military.png)

**Fig. 9.** Summer O3 comparison — Jul–Aug O3 (2022: 69.7 vs 2020/2021: 64.6/64.3).

![Summer O3 comparison: Jul–Aug O3 (2022: 69.7 vs 2020/2021: 64.6/64.3)](output/fig9_summer_o3.png)

One-sentence summary: the lockdown signal is strong, the Military Games weak and the summer O3 modest — events are entangled with long-term policy trends, so daily records support description, not attribution.

## How to reproduce

1. Download the two CSVs from the Hubei Open Data Platform (see `data/README.md`; real-name registration required)
2. `pip install -r requirements.txt` (Python 3.11, Anaconda)
3. Open `notebooks/eda.ipynb` and Run All — every figure and table in this README is regenerated
