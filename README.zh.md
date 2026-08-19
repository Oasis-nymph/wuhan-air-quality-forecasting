# 武汉空气质量：预测与监测

用官方空气质量记录预测武汉次日 PM2.5。

[English](README.md) · [中文](README.zh.md) · [Français](README.fr.md)

## 技术手段

- Python（pandas、NumPy、scikit-learn、XGBoost、matplotlib、seaborn），Jupyter Notebook + VSCode
- 时间序列特征：滞后（1/2/7/365 天）、滚动均值（7/30 天）、日历特征
- 验证：TimeSeriesSplit 时间序列交叉验证（不随机打乱）
- 模型：persistence / seasonal-naive 基线、线性回归、随机森林、XGBoost
- 版本管理：Git + GitHub
- 实现方式：网课自学 + AI 辅助调试，逐行理解后使用

## 用途

- 预测次日 PM2.5，观察短期空气质量变化
- 模型漂移监测：早年训练、晚年测试，看精度衰减
- 跨站点泛化测试
- 数据科学作品集项目

## Plan

- [x] 数据体检（行数/站点/缺失/占位符）
- [x] 清洗（0 占位、NA 字符串、重复修订记录）
- [x] 主序列（城区站 2794 天）+ 特征工程
- [ ] 建模与基线对比
- [ ] 模型漂移实验
- [ ] 跨站点泛化
- [ ] 近期时段测试（小时报聚合）
- [ ] 首要污染物变迁分析
- [ ] 极端污染日 + 政策时段误差分析
- [ ] 结果整理 + README 完成

## 文件夹

```
wuhan-air-quality-forecasting/
├── README.md          ← 本文件（进度 + 改错日志）
├── requirements.txt   ← 依赖
├── .gitignore
├── data/              ← 原始数据（不上传）+ 数据说明
├── notebooks/         ← 主工作笔记本 eda.ipynb
├── src/               ← 可复用脚本（后续从笔记本提炼）
└── output/            ← 图表
```

## 数据简介

湖北省数据开放平台实名认证下载，两个文件：

| 文件 | 覆盖时间 | 规模 | 平台发布日期 |
| --- | --- | --- | --- |
| 武汉空气质量日报.csv | 2015-01 → 2022-10 | 23 站点，10 万行 | 2023-10-31 |
| 武汉空气质量小时报.csv | 2023-12 → 2024-04 | 23 站点，6.5 万行 | 2024-04-07 |

污染物字段为 IAQI 分指数（非浓度）。详细坑位见「改错日志」。

## 改错日志

- 08-19 编码：GBK 解码报错（byte 0x99）→ 实为 UTF-8，改 encoding="utf-8"
- 08-19 日报 1499 行 aqi=0（全污染物 0 且 aqtype=NA）→ 仪器无数据占位，删除
- 08-19 日报 "NA" 字符串缺失 → 读取时 na_values=["NA"]
- 08-19 小时报 "--" 占位（pm25 709 行 / pm10 9558 行）→ 读取时 na_values 加入 "--"
- 08-19 2018 年起每日约 2 条重复修订（id 27xxx/161xxx）→ 按（站点, 日期）数值取平均
- 08-19 git user.name/email 未配置 → git config --global 配置
- 08-19 push 被拒（远程有自动生成的 README）→ git push -f origin main

## 结果

| 模型 | MAE（5 折时间序列 CV） |
| --- | --- |
| Persistence | — |
| Seasonal naive | — |
| Linear | — |
| Random Forest | — |
| XGBoost | — |

（项目完成后填写）
