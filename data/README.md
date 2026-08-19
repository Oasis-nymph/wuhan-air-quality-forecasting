# Data

Files are kept local only (gitignored). Source: Hubei Open Data Platform (real-name auth required).

## 武汉空气质量日报.csv

- Daily, 2015-01-01 → 2022-10-27, 23 stations, 100,000 rows, 8.3 MB
- Encoding: **UTF-8** (not GBK)
- Columns: `aqi, aqtype, aqcolor, pm25iaqi, pm10iaqi, no2iaqi, so2iaqi, coiaqi, o3eighthouriaqi, primaryep, SDateFrom, sstation, ...`
- Notes:
  - Pollutant columns are **IAQI sub-indices**, not raw concentrations
  - `aqi` contains the string "NA" in ~6,328 rows → read with `na_values=["NA"]`; dropped together with the 0-placeholder rows (100,000 → 92,173 before modeling)
  - **1,499 rows (1.5%) have aqi=0 with all pollutants 0 and aqtype=NA** → instrument no-data placeholders, not real measurements → dropped before modeling
  - **From 2018 onward, most (station, day) pairs have 2 duplicate rows** (two data revisions with slightly different values, id batches 27xxx vs 161xxx) → merged by averaging numeric columns per (station, day)
  - `primaryep` contains combos like `PM2.5:O3_8h:PM10` (first token = main pollutant)

## 武汉空气质量小时报.csv

- Hourly, 2023-12-14 → 2024-04-06, 23 stations, 65,000 rows, 6.5 MB
- Encoding: **UTF-8**
- Pollutant columns contain the placeholder string **"--"** (not NaN):
  - pm25onehouriaqi: 709 rows (0.65%)
  - pm10onehouriaqi: 9,558 rows (14.7%)
  - Read with `na_values=["NA", "--"]`
- No all-zero placeholder rows (unlike the daily file)
- Use as a high-resolution recent-period section, or aggregate to daily for a "recent deployment" test set


