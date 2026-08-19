# data/

Raw data, kept local, not uploaded to GitHub (gitignored).

[English](README.md) · [中文](README.zh.md) · [Français](README.fr.md)

## Files

- `武汉空气质量日报.csv` — daily, 2015-01 → 2022-10, 23 stations, 100,000 rows, 8.3 MB
- `武汉空气质量小时报.csv` — hourly, 2023-12 → 2024-04, 23 stations, 65,000 rows, 6.5 MB

## Index

- Data issues and cleaning log → main README « Fix log »
- Download → Hubei Open Data Platform data.hubei.gov.cn (real-name registration, search "武汉市空气质量日报数据")
- Reading parameters → `encoding="utf-8"`, `na_values=["NA", "--"]`
