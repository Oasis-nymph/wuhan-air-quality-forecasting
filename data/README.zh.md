# data/

原始数据，本地存放，不传 GitHub（.gitignore 已忽略）。

[English](README.md) · [中文](README.zh.md) · [Français](README.fr.md)

## 文件

- `武汉空气质量日报.csv` — 日级，2015-01 → 2022-10，23 站点，10 万行，8.3 MB
- `武汉空气质量小时报.csv` — 小时级，2023-12 → 2024-04，23 站点，6.5 万行，6.5 MB

## 索引

- 数据坑位与清洗记录 → 主页 README「改错日志」
- 下载 → 湖北省数据开放平台 data.hubei.gov.cn（实名认证，搜"武汉市空气质量日报数据"）
- 读取参数 → `encoding="utf-8"`，`na_values=["NA", "--"]`
