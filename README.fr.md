# Wuhan Air Quality: Analysis & Forecasting

Analyser d'abord les relevés officiels de qualité de l'air, puis prédire le PM2.5 du lendemain, et tester les prédictions contre les mêmes périodes des années précédentes, d'autres stations et les données récentes.

[English](README.md) · [中文](README.zh.md) · [Français](README.fr.md)

## Techniques

- Environnement : Anaconda (Python) + VSCode (Jupyter Notebook)
- Bibliothèques : pandas, NumPy, scikit-learn, XGBoost, matplotlib, seaborn
- Caractéristiques de séries temporelles : retards (1/2/7/365 jours), moyennes glissantes (7/30 jours), calendrier
- Validation : validation croisée TimeSeriesSplit (sans mélange aléatoire, pour éviter les fuites temporelles)
- Modèles : lignes de base persistence / naïve saisonnière, régression linéaire, forêt aléatoire, XGBoost
- Versioning : Git + GitHub
- Réalisation : auto-apprentissage via cours en ligne, assistance IA pour le débogage — chaque ligne comprise avant utilisation

## Utilité

- Prédire le PM2.5 du lendemain à partir des polluants historiques, et vérifier la prévisibilité à court terme de la qualité de l'air
- Suivi de la dérive des modèles : entraîner sur les années anciennes, tester sur les années récentes, observer l'évolution de la précision année après année
- Généralisation inter-stations : entraîner sur certaines stations, tester sur les autres
- Projet de portfolio en science des données

## Arborescence

```
wuhan-air-quality-forecasting/
├── README.md          ← ce fichier (journal des étapes + journal de corrections)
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

## Journal des étapes

### 1. Inspection des données ✅

**Processus :** téléchargement des deux CSV après inscription réelle → contrôle des lignes, stations, périodes, taux de manquants, espaces réservés.
**Techniques :** pandas (read_csv / isnull / groupby), matplotlib, seaborn.
**Résultats :**
- Quotidien : 100 000 lignes × 23 stations (2015-01 → 2022-10) ; horaire : 65 000 lignes × 23 stations (2023-12 → 2024-04)
- AQI élevé en hiver, bas en été (médiane de janvier 108 contre 57 en juillet) ; PM2.5 et O3 négativement corrélés (r ≈ -0,26)
- Polluants principaux : O3_8h 31,1 % / PM2.5 29,5 % — le PM2.5 domine en hiver, l'O3 en été

### 2. Nettoyage ✅

**Processus :** traitement de quatre types de problèmes.
**Techniques :** pandas (na_values / dropna / fusion par moyenne groupby).
**Résultats :**
- 1 499 lignes avec aqi=0 (tous polluants à 0 et aqtype=NA) → jugées comme données absentes de l'instrument → supprimées
- Valeurs manquantes sous forme de chaîne « NA » → converties en NaN puis supprimées
- Espaces réservés « -- » du fichier horaire (pm25 : 709 lignes / pm10 : 9 558 lignes) → convertis en NaN
- Depuis 2018, ~2 révisions dupliquées par jour → fusionnées par moyenne par (station, jour)
- Total : 100 000 → 92 173 lignes

### 3. Série principale + ingénierie de caractéristiques ✅

**Processus :** choix de la station la plus complète (城区) → construction de la série quotidienne → comblement des trous du calendrier → construction des caractéristiques.
**Techniques :** pandas (shift / rolling / reindex / interpolate).
**Résultats :**
- Série principale : 2 794 jours (62 manquants, 2,2 %, comblés par interpolation linéaire)
- Caractéristiques : retards 1/2/7/365 jours, moyennes glissantes 7/30 jours, jour de semaine/mois/saison, autres polluants du jour — 19 colonnes
- Jeu de modélisation : 2 428 lignes × 19 colonnes

### 4. Modélisation et comparaison avec les lignes de base ✅

**Processus :** trois lignes de base (valeur d'hier / même jour l'an dernier / régression linéaire) + forêt aléatoire + XGBoost ; TimeSeriesSplit à 5 plis.
**Techniques :** scikit-learn (TimeSeriesSplit, LinearRegression, RandomForestRegressor), xgboost.
**Résultats :** MAE moyenne — RF 15,6 < linéaire 15,8 < XGB 16,4 < persistence 21,9 < naïve saisonnière 27,7 ; la forêt bat la meilleure ligne de base de 29 %. Linéaire ≈ RF : les retards capturent déjà l'essentiel du signal, peu de non-linéarité à exploiter ; la naïve saisonnière fait pire que persistence : la variation d'un jour à l'autre dépasse la variation d'une année à l'autre.

### 5. Expérience de dérive du modèle ✅

**Processus :** une forêt entraînée uniquement sur 2016–2017 → testée année par année sur 2018–2022 → erreur tracée en fonction de l'année.
**Techniques :** découpage par année.
**Résultats :** aucune dégradation observée — la MAE s'améliore au contraire d'année en année (2018 : 17,4 → 2021 : 13,9 → 2022 : 14,1), et la ligne de base persistence s'améliore en parallèle (23,6 → 19,0) : ce sont les données qui deviennent plus faciles, pas le modèle. La cause est dans les données : la moyenne annuelle de PM2.5 de la station 城区 est passée de 89,3 (2015) à ~52–55 (2020–2022) et son écart-type de 53,4 à ~31 — un air plus propre et plus stable est plus facile à prédire, en phase avec la campagne Ciel bleu 2018–2020 ; 2020 (année du confinement) atteint le minimum à 52,2. Conclusion : pas de dérive temporelle pour ce modèle ; le vrai risque vient des événements extrêmes (étape 9).

### 6. Généralisation inter-stations ⬜

**Processus :** entraîner sur certaines stations → tester sur les autres, pour voir la capacité de transfert du modèle.
**Techniques :** découpage par station.
**Résultats :** (à faire)

### 7. Test sur période récente ⬜

**Processus :** agréger le fichier horaire au jour → l'utiliser comme jeu de test « période de déploiement » après 2023-12.
**Techniques :** pandas (resample / groupby).
**Résultats :** (à faire)

### 8. Analyse de l'évolution du polluant principal ⬜

**Processus :** analyser le champ primaryep → quantifier l'alternance hiver-PM2.5 / été-O3 et sa tendance annuelle.
**Techniques :** pandas (str.split, groupby, pivot_table).
**Résultats :** (à faire)

### 9. Jours de pollution extrême + analyse d'erreur sur périodes de politique ⬜

**Processus :** marquer les jours extrêmes de PM2.5 par z-score → comparer les erreurs du modèle ces jours-là ; annoter les périodes d'alerte pollution / jours fériés et analyser les erreurs.
**Techniques :** scipy / pandas + annotation manuelle d'événements.
**Résultats :** (à faire)

### 10. Compilation des résultats + finalisation du README ⬜

**Processus :** compiler les tableaux de résultats, vérifier les README trilingues, nettoyer le notebook.
**Résultats :** (à faire)

## Journal de corrections

- 08-19 Encodage : GBK échoue (octet 0x99) → en réalité UTF-8, passage à encoding="utf-8"
- 08-19 Quotidien : 1 499 lignes avec aqi=0 (tous polluants à 0, aqtype=NA) → données absentes de l'instrument, supprimées
- 08-19 Quotidien : valeurs manquantes sous forme de chaîne « NA » → na_values=["NA"]
- 08-19 Horaire : espaces réservés « -- » (pm25 : 709 lignes / pm10 : 9 558 lignes) → « -- » ajouté à na_values
- 08-19 Depuis 2018, ~2 révisions dupliquées par jour (id 27xxx/161xxx) → moyenne par (station, jour)
- 08-19 git : user.name/email non configurés → git config --global
- 08-19 push rejeté (README généré automatiquement à distance) → git push -f origin main

## Résultats

### Comparaison des modèles

| Modèle | MAE (validation croisée temporelle à 5 plis) |
| --- | --- |
| Persistence (valeur d'hier) | 21,9 |
| Naïve saisonnière (même jour l'an dernier) | 27,7 |
| Linéaire | 15,8 |
| Forêt aléatoire | 15,6 |
| XGBoost | 16,4 |

(étape 4 terminée ; MAE = moyenne de la validation croisée temporelle à 5 plis)

### Tendances vs événements

**Processus :** superposer les tendances AQI/PM2.5 2015–2022 avec trois fenêtres d'événements vérifiables ; la comparaison est la fenêtre d'événement contre les mêmes périodes calendaires des deux années voisines (pour enlever la saisonnalité), avec les événements marqués par des lignes verticales sur le tracé annuel de l'AQI.
**Techniques :** pandas (découpage de fenêtres, moyennes groupées), matplotlib (tracé annoté d'événements).
**Portée :** comparaison descriptive uniquement, sans attribution causale — la qualité de l'air dépend à la fois de la météo, des émissions et des politiques ; les relevés quotidiens publics ne suffisent pas à isoler une cause.

| # | Fenêtre | Événement | Signal à chercher dans les données |
| --- | --- | --- | --- |
| 1 | 2020-01-23 → 04-08 | Confinement de Wuhan (COVID-19) | Trafic et industrie à l'arrêt → PM2.5 et NO2 nettement plus bas que sur les mêmes périodes des années précédentes (une « expérience naturelle ») |
| 2 | 2019-10-18 → 10-27 | 7es Jeux mondiaux militaires | Contrôles temporaires → PM2.5 d'octobre 2019 inférieur aux octobres des années voisines |
| 3 | 2022-07-08 → 08-31 | Chaleur extrême et sécheresse dans le bassin du Yangtsé | Forte chaleur et rayonnement → O3 estival nettement plus élevé (O3 corrélé positivement à la température) |

**Figures à produire :**

- [ ] Tracé annuel de l'AQI avec les 3 lignes d'événements (une figure pour tout raconter)
- [ ] Comparaison du confinement : févr.–mars 2020 vs mêmes périodes de 2018/2019
- [ ] Comparaison des Jeux militaires : octobre 2019 vs octobre 2018/2021
- [ ] Comparaison de l'O3 estival : juil.–août 2022 vs mêmes périodes de 2020/2021
- [ ] Résumé en une phrase
