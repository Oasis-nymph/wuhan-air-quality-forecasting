# Wuhan Air Quality: Analysis & Forecasting

![Python](https://img.shields.io/badge/Python-3.11-blue) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange) ![status](https://img.shields.io/badge/status-complete-brightgreen)

[English](README.md) · [中文](README.zh.md) · [Français](README.fr.md)

**TL;DR** — À partir de 8 ans de relevés quotidiens officiels (23 stations, Wuhan), une forêt aléatoire prédit le PM2.5 du lendemain avec une MAE de 15,6, soit 29 % de mieux que la ligne de base persistence. Une expérience de dérive ne montre aucune dégradation dans le temps — c'est l'air lui-même qui est devenu plus propre et plus stable ; les erreurs des jours de pollution extrême sont 2,7× plus élevées que celles des jours ordinaires. Le vrai risque vient des événements, pas du temps.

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

## Ce qui rend ce projet différent

| Projet de tutoriel typique | Ce projet |
| --- | --- |
| Jeu de données Kaggle déjà propre | Données officielles brutes (plateforme ouverte gouvernementale) |
| Le modèle d'abord, les données jamais remises en question | Inspection → nettoyage → un journal de corrections pour chaque problème trouvé |
| Découpage aléatoire train/test (fuite temporelle) | TimeSeriesSplit, sans mélange |
| Aucune ligne de base | Lignes de base persistence et naïve saisonnière |
| Un score et c'est fini | Expériences de dérive / inter-stations / déploiement / événements |
| « Le modèle est précis » | « Quand cesse-t-il d'être précis » — jours extrêmes 2,7× pires |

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

**Tableau 1.** Vue d'ensemble des données.

| Fichier | Période | Taille | Publié sur la plateforme |
| --- | --- | --- | --- |
| 武汉空气质量日报.csv | 2015-01 → 2022-10 | 23 stations, 100 000 lignes | 2023-10-31 |
| 武汉空气质量小时报.csv | 2023-12 → 2024-04 | 23 stations, 65 000 lignes | 2024-04-07 |

Les colonnes de polluants sont des sous-indices IAQI (pas des concentrations). Voir le journal de corrections pour les problèmes de données.

## Journal des étapes

### 1. Inspection des données

**Processus :** téléchargement des deux CSV après inscription réelle → contrôle des lignes, stations, périodes, taux de manquants, espaces réservés.
**Techniques :** pandas (read_csv / isnull / groupby), matplotlib, seaborn.
**Résultats :**
- Quotidien : 100 000 lignes × 23 stations (2015-01 → 2022-10) ; horaire : 65 000 lignes × 23 stations (2023-12 → 2024-04)
- AQI élevé en hiver, bas en été (médiane de janvier 108 contre 57 en juillet) ; PM2.5 et O3 négativement corrélés (r ≈ -0,26)
- Polluants principaux : O3_8h 31,1 % / PM2.5 29,5 % — le PM2.5 domine en hiver, l'O3 en été

**Fig. 1.** Série temporelle de l'AQI (station 城区).

![Série temporelle de l'AQI (station Chengqu)](output/fig1_aqi_timeseries.png)

**Fig. 2.** PM2.5 par mois (boîtes à moustaches).

![PM2.5 par mois (boîtes à moustaches)](output/fig2_pm25_monthly.png)

### 2. Nettoyage

**Processus :** traitement de quatre types de problèmes.
**Techniques :** pandas (na_values / dropna / fusion par moyenne groupby).
**Résultats :**
- 1 499 lignes avec aqi=0 (tous polluants à 0 et aqtype=NA) → jugées comme données absentes de l'instrument → supprimées
- Valeurs manquantes sous forme de chaîne « NA » → converties en NaN puis supprimées
- Espaces réservés « -- » du fichier horaire (pm25 : 709 lignes / pm10 : 9 558 lignes) → convertis en NaN
- Depuis 2018, ~2 révisions dupliquées par jour → fusionnées par moyenne par (station, jour)
- Total : 100 000 → 92 173 lignes

### 3. Série principale + ingénierie de caractéristiques

**Processus :** choix de la station la plus complète (城区) → construction de la série quotidienne → comblement des trous du calendrier → construction des caractéristiques.
**Techniques :** pandas (shift / rolling / reindex / interpolate).
**Résultats :**
- Série principale : 2 794 jours (62 manquants, 2,2 %, comblés par interpolation linéaire)
- Caractéristiques : retards 1/2/7/365 jours, moyennes glissantes 7/30 jours, jour de semaine/mois/saison, autres polluants du jour — 19 colonnes
- Jeu de modélisation : 2 428 lignes × 19 colonnes

### 4. Modélisation et comparaison avec les lignes de base

**Processus :** trois lignes de base (valeur d'hier / même jour l'an dernier / régression linéaire) + forêt aléatoire + XGBoost ; TimeSeriesSplit à 5 plis.
**Techniques :** scikit-learn (TimeSeriesSplit, LinearRegression, RandomForestRegressor), xgboost.
**Métrique :** MAE = (1/n) Σ |yᵢ − ŷᵢ|, en points IAQI ; plus bas est mieux.
**Résultats :** MAE moyenne — RF 15,6 < linéaire 15,8 < XGB 16,4 < persistence 21,9 < naïve saisonnière 27,7 ; la forêt bat la meilleure ligne de base de 29 %. Linéaire ≈ RF : les retards capturent déjà l'essentiel du signal, peu de non-linéarité à exploiter ; la naïve saisonnière fait pire que persistence : la variation d'un jour à l'autre dépasse la variation d'une année à l'autre.

### 5. Expérience de dérive du modèle

**Processus :** une forêt entraînée uniquement sur 2016–2017 → testée année par année sur 2018–2022 → erreur tracée en fonction de l'année.
**Techniques :** découpage par année.
**Résultats :** aucune dégradation observée — la MAE s'améliore au contraire d'année en année (2018 : 17,4 → 2021 : 13,9 → 2022 : 14,1), et la ligne de base persistence s'améliore en parallèle (23,6 → 19,0) : ce sont les données qui deviennent plus faciles, pas le modèle. La cause est dans les données : la moyenne annuelle de PM2.5 de la station 城区 est passée de 89,3 (2015) à ~52–55 (2020–2022) et son écart-type de 53,4 à ~31 — un air plus propre et plus stable est plus facile à prédire, en phase avec la campagne Ciel bleu 2018–2020 ; 2020 (année du confinement) atteint le minimum à 52,2. Conclusion : pas de dérive temporelle pour ce modèle ; le vrai risque vient des événements extrêmes (étape 9).

**Fig. 3.** Courbe de dérive — entraînement fixe 2016–2017, test année par année.

![Courbe de dérive : entraînement fixe 2016-2017, test année par année](output/fig3_drift.png)

### 6. Généralisation inter-stations

**Processus :** entraînement sur 3 stations (城区/沌口新区/武昌紫阳, 7 266 lignes au total) → test sur 2 stations jamais vues par le modèle.
**Techniques :** découpage par station ; caractéristiques construites station par station.
**Résultats :** 汉口花桥 MAE RF 14,5 (persistence 23,5) ; 民族大道182号 15,3 (persistence 23,8) — 36–38 % meilleures que la ligne de base et équivalentes à la validation croisée intra-station (15,6). Le modèle capture des motifs de météo/diffusion/émissions communs à la ville, transférables à des stations inconnues presque sans perte.

### 7. Test sur période récente

**Processus :** agrégation du fichier horaire 2023-12 → 2024-04 (station 城区) en moyennes quotidiennes → ré-entraînement sur 2015–2022 avec les caractéristiques de déploiement uniquement (sans lag365) → test sur 81 jours du 2024-01-12 au 2024-04-05.
**Techniques :** pandas (rename / moyennes groupby par jour / rodage rolling).
**Résultats :** MAE récente RF 21,2 contre persistence 29,2 — toutes deux moins bonnes que sur 2015–2022 (15,6 / 21,9), car début 2024 fut une fenêtre anormale : moyenne quotidienne de PM2.5 remontée à 77,2, écart-type 45,5, extrême sur un jour de 257 (volatilité liée aux événements : vagues de froid, pluie verglaçante, Nouvel An chinois) ; la forêt reste 27 % meilleure que la ligne de base et demeure utile dans une fenêtre de déploiement plus difficile. Cohérent avec l'étape 5 : les années ordinaires deviennent plus faciles, le risque se concentre sur les périodes événementielles (traité à l'étape 9).

**Fig. 4.** Période récente : réel vs prédiction RF (2024-01 → 2024-04).

![Période récente : réel vs prédiction RF](output/fig4_recent.png)

### 8. Analyse de l'évolution du polluant principal

**Processus :** analyse du champ primaryep → parts des polluants dominants par mois et par année.
**Techniques :** pandas (str.split, pivot_table, normalisation des parts).
**Résultats :** par mois — alternance hiver/été nette : le PM2.5 domine 74–79 % de janvier–février, l'O3_8h 85–94 % de juin–août, le printemps et l'automne étant des transitions (parts NO2/PM10 en hausse). Par année — un « relais des politiques » : le PM2.5 passe de 53 % (2015) à 22–32 % (2021–2022) tandis que l'O3_8h monte de 24 % à 39–49 % ; depuis 2018, l'O3 dépasse le PM2.5 comme premier polluant principal. Note : les données 2022 s'arrêtent en octobre (mois d'hiver manquants), la part annuelle n'est donc pas entièrement comparable.

**Fig. 5.** Part du polluant dominant par mois et par année.

![Part du polluant dominant par mois et par année](output/fig5_pollutant_shift.png)

### 9. Jours de pollution extrême + analyse d'erreur sur périodes d'événements

**Processus :** définition des jours extrêmes (PM2.5 > moyenne + 2σ = 139) → entraînement/test 80/20 temporel → comparaison des erreurs jours extrêmes / jours ordinaires → inspection de deux fenêtres d'événements.
**Techniques :** scikit-learn (découpage temporel), pandas (découpage de fenêtres).
**Métrique :** jour extrême ⇔ z > 2, avec z = (x − μ) / σ (μ, σ de la période d'entraînement ; seuil = 139 IAQI).
**Résultats :** 15 jours extrêmes dans la période de test — MAE jours extrêmes 34,1 contre jours ordinaires 12,6, 2,7× pire, confirmant directement que le risque se concentre sur les événements extrêmes. Semaine du Nouvel An chinois 2022 : MAE 21,0 (élevée) — le PM2.5 a bondi à 135 le jour de l'an puis chuté à 60 le lendemain, le modèle ne suit pas les sauts brusques (fenêtre de 7 jours, petit échantillon, observation seulement). Fenêtre de canicule de l'été 2022 : MAE 9,5 (basse) — PM2.5 moyen de 22,4 (max 36) ; la chaleur a fait monter l'O3 (voir étape 8), pas le PM2.5. À retenir : l'impact d'un événement sur la difficulté de prévision dépend de la variable qu'il affecte ; les jours de pollution extrême sont la vraie cible du suivi.

### 10. Compilation des résultats + finalisation du README

**Processus :** trois figures de comparaison d'événements + tableau récapitulatif + README trilingue finalisé.
**Techniques :** matplotlib (annotation d'événements, barres groupées).
**Résultats :** le confinement est le signal le plus fort — moyenne PM2.5 de février–mars 2020 : 50,7, soit ~26–28 de moins que les 78,8/76,5 de 2018/2019. Le signal des Jeux militaires est faible — octobre 2019 (45,4) est sous 2018 (60,8) mais comparable à 2017 (45,1) et 2021 (46,5) ; octobre 2018 était lui-même élevé. Le signal O3 de l'été 2022 va dans le bon sens mais reste modeste — moyenne O3 de juillet–août 69,7 contre 64,6/64,3 en 2020/2021, soit ~8 % de plus. Conclusion : les relevés quotidiens seuls ne peuvent pas séparer l'effet des événements des tendances politiques de long terme ; ce rapport reste donc descriptif, sans attribution causale.

## Journal de corrections

- 08-19 Encodage : GBK échoue (octet 0x99) → en réalité UTF-8, passage à encoding="utf-8"
- 08-19 Quotidien : 1 499 lignes avec aqi=0 (tous polluants à 0, aqtype=NA) → données absentes de l'instrument, supprimées
- 08-19 Quotidien : valeurs manquantes sous forme de chaîne « NA » → na_values=["NA"]
- 08-19 Horaire : espaces réservés « -- » (pm25 : 709 lignes / pm10 : 9 558 lignes) → « -- » ajouté à na_values
- 08-19 Depuis 2018, ~2 révisions dupliquées par jour (id 27xxx/161xxx) → moyenne par (station, jour)
- 08-19 git : user.name/email non configurés → git config --global
- 08-19 push rejeté (README généré automatiquement à distance) → git push -f origin main
- 08-20 Étape 7 KeyError : noms de colonnes horaires différents du quotidien (pm25onehouriaqi, etc., pas de colonne aqi) → renommage d'abord, puis agrégation par jour sans aqi

## Résultats

### Comparaison des modèles

**Tableau 2.** Comparaison des modèles (MAE, validation croisée temporelle à 5 plis ; plus bas est mieux).

| Modèle | MAE (validation croisée temporelle à 5 plis) |
| --- | --- |
| Persistence (valeur d'hier) | 21,9 |
| Naïve saisonnière (même jour l'an dernier) | 27,7 |
| Linéaire | 15,8 |
| Forêt aléatoire | 15,6 |
| XGBoost | 16,4 |

### Tendances vs événements

**Processus :** superposer les tendances AQI/PM2.5 2015–2022 avec trois fenêtres d'événements vérifiables ; la comparaison est la fenêtre d'événement contre les mêmes périodes calendaires des deux années voisines (pour enlever la saisonnalité), avec les événements marqués par des lignes verticales sur le tracé annuel de l'AQI.
**Techniques :** pandas (découpage de fenêtres, moyennes groupées), matplotlib (tracé annoté d'événements).
**Portée :** comparaison descriptive uniquement, sans attribution causale — la qualité de l'air dépend à la fois de la météo, des émissions et des politiques ; les relevés quotidiens publics ne suffisent pas à isoler une cause.

**Tableau 3.** Fenêtres d'événements et signaux trouvés.

| # | Fenêtre | Événement | Signal à chercher dans les données |
| --- | --- | --- | --- |
| 1 | 2020-01-23 → 04-08 | Confinement de Wuhan (COVID-19) | Trafic et industrie à l'arrêt → PM2.5 et NO2 nettement plus bas que sur les mêmes périodes des années précédentes (une « expérience naturelle ») |
| 2 | 2019-10-18 → 10-27 | 7es Jeux mondiaux militaires | Contrôles temporaires → PM2.5 d'octobre 2019 inférieur aux octobres des années voisines |
| 3 | 2022-07-08 → 08-31 | Chaleur extrême et sécheresse dans le bassin du Yangtsé | Forte chaleur et rayonnement → O3 estival nettement plus élevé (O3 corrélé positivement à la température) |

**Fig. 6.** AQI annuel avec les trois fenêtres d'événements.

![AQI annuel avec 3 fenêtres d'événements](output/fig6_events_overview.png)

**Fig. 7.** Comparaison du confinement — PM2.5 févr.–mars (2020 : 50,7 vs 2018/2019 : 78,8/76,5).

![Comparaison du confinement : PM2.5 févr.–mars (2020 : 50,7 vs 2018/2019 : 78,8/76,5)](output/fig7_lockdown.png)

**Fig. 8.** Comparaison des Jeux militaires — PM2.5 d'octobre (2019 : 45,4 vs 2018 : 60,8).

![Comparaison des Jeux militaires : PM2.5 d'octobre (2019 : 45,4 vs 2018 : 60,8)](output/fig8_military.png)

**Fig. 9.** Comparaison de l'O3 estival — juil.–août (2022 : 69,7 vs 2020/2021 : 64,6/64,3).

![Comparaison de l'O3 estival : juil.–août (2022 : 69,7 vs 2020/2021 : 64,6/64,3)](output/fig9_summer_o3.png)

Résumé en une phrase : signal du confinement fort, Jeux militaires faible, O3 estival modeste — les événements se mêlent aux tendances politiques de long terme ; les relevés quotidiens permettent la description, pas l'attribution.

## Comment reproduire

1. Télécharger les deux CSV depuis la plateforme de données ouvertes du Hubei (voir `data/README.md` ; inscription avec identité réelle)
2. `pip install -r requirements.txt` (Python 3.11, Anaconda)
3. Ouvrir `notebooks/eda.ipynb` et tout exécuter (Run All) — chaque figure et tableau de ce README est régénéré
