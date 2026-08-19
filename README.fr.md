# Wuhan Air Quality: Forecasting & Monitoring

Prédiction du PM2.5 du lendemain à Wuhan à partir des données officielles de qualité de l'air.

[English](README.md) · [中文](README.zh.md) · [Français](README.fr.md)

## Techniques

- Python (pandas, NumPy, scikit-learn, XGBoost, matplotlib, seaborn), Jupyter Notebook + VSCode
- Caractéristiques de séries temporelles : retards (1/2/7/365 jours), moyennes glissantes (7/30 jours), calendrier
- Validation : validation croisée TimeSeriesSplit (sans mélange aléatoire)
- Modèles : lignes de base persistence / naïve saisonnière, régression linéaire, forêt aléatoire, XGBoost
- Versioning : Git + GitHub
- Réalisation : auto-apprentissage via cours en ligne, assistance IA pour le débogage — chaque ligne comprise avant utilisation

## Utilité

- Prédire le PM2.5 du lendemain et suivre les variations à court terme de la qualité de l'air
- Suivi de la dérive des modèles : entraînement sur années anciennes, test sur années récentes, mesure de la dégradation
- Tests de généralisation inter-stations
- Projet de portfolio en science des données

## Plan

- [x] Inspection des données (lignes / stations / manquants / espaces réservés)
- [x] Nettoyage (0 espaces réservés, chaînes « NA », révisions dupliquées)
- [x] Série principale (station 城区, 2 794 jours) + ingénierie de caractéristiques
- [ ] Modélisation et comparaison avec les lignes de base
- [ ] Expérience de dérive du modèle
- [ ] Généralisation inter-stations
- [ ] Test sur période récente (fichier horaire agrégé au jour)
- [ ] Analyse de l'évolution du polluant principal
- [ ] Jours de pollution extrême + analyse d'erreur sur périodes de politique
- [ ] Résultats et finalisation du README

## Arborescence

```
wuhan-air-quality-forecasting/
├── README.md          ← ce fichier (progression + journal de corrections)
├── requirements.txt   ← dépendances
├── .gitignore
├── data/              ← données brutes (non publiées) + notes
├── notebooks/         ← notebook principal eda.ipynb
├── src/               ← scripts réutilisables (à extraire du notebook)
└── output/            ← figures
```

## Données

Téléchargées depuis la plateforme de données ouvertes du Hubei (inscription avec identité réelle) :

| Fichier | Période | Taille | Publié sur la plateforme |
| --- | --- | --- | --- |
| 武汉空气质量日报.csv | 2015-01 → 2022-10 | 23 stations, 100 000 lignes | 2023-10-31 |
| 武汉空气质量小时报.csv | 2023-12 → 2024-04 | 23 stations, 65 000 lignes | 2024-04-07 |

Les colonnes de polluants sont des sous-indices IAQI (pas des concentrations). Voir le journal de corrections pour les problèmes de données.

## Journal de corrections

- 08-19 Encodage : GBK échoue (octet 0x99) → en réalité UTF-8, passage à encoding="utf-8"
- 08-19 Quotidien : 1 499 lignes avec aqi=0 (tous polluants à 0, aqtype=NA) → données absentes de l'instrument, supprimées
- 08-19 Quotidien : valeurs manquantes sous forme de chaîne « NA » → na_values=["NA"]
- 08-19 Horaire : espaces réservés « -- » (pm25 : 709 lignes / pm10 : 9 558 lignes) → « -- » ajouté à na_values
- 08-19 Depuis 2018, ~2 révisions dupliquées par jour (id 27xxx/161xxx) → moyenne par (station, jour)
- 08-19 git : user.name/email non configurés → git config --global
- 08-19 push rejeté (README généré automatiquement à distance) → git push -f origin main

## Résultats

| Modèle | MAE (validation croisée temporelle à 5 plis) |
| --- | --- |
| Persistence | — |
| Naïve saisonnière | — |
| Linéaire | — |
| Forêt aléatoire | — |
| XGBoost | — |

(à remplir une fois le projet terminé)
