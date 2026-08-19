# data/

Données brutes, conservées en local, non publiées sur GitHub (ignorées par .gitignore).

[English](README.md) · [中文](README.zh.md) · [Français](README.fr.md)

## Fichiers

- `武汉空气质量日报.csv` — quotidien, 2015-01 → 2022-10, 23 stations, 100 000 lignes, 8,3 Mo
- `武汉空气质量小时报.csv` — horaire, 2023-12 → 2024-04, 23 stations, 65 000 lignes, 6,5 Mo

## Index

- Problèmes de données et journal de nettoyage → README principal « Journal de corrections »
- Téléchargement → plateforme de données ouvertes du Hubei data.hubei.gov.cn (inscription avec identité réelle, recherche « 武汉市空气质量日报数据 »)
- Paramètres de lecture → `encoding="utf-8"`, `na_values=["NA", "--"]`
