# Pairs trading Coca-Cola / Pepsi

Projet personnel d'arbitrage statistique en Python (pandas, statsmodels), réalisé dans Google Colab.

👉 Notebook : [pairs_trading_ko_pep.ipynb](pairs_trading_ko_pep.ipynb)

## Méthode
- Hedge ratio estimé par régression OLS sur les log-prix
- Test de cointégration d'Engle-Granger
- Z-score glissant (60 jours), entrée à ±2, sortie à 0
- Backtest avec frais de transaction, Sharpe ratio, max drawdown
- Paramètres estimés sur 2018-2022, testés hors échantillon sur 2023-2026 (pas de look-ahead)
- Test de robustesse sur 9 combinaisons de seuils et de fenêtres

## Résultats
- In-sample (2018-2022) : légèrement rentable, Sharpe net de 0,09
- Hors échantillon (2023-2026) : Sharpe de -0,87, max drawdown de -56 %
- 8 combinaisons de paramètres sur 9 perdent hors échantillon

## Ce que j'en retiens
Ce projet m'a appris qu'une relation passée n'est pas garantie dans le futur : KO et PEP ont évolué ensemble pendant six ans, puis la relation a cassé en 2024, alors que le pairs trading repose entièrement sur cette stabilité. J'ai aussi compris le piège de la sur-optimisation : en comparant les paramètres, j'ai d'abord choisi celui qui marchait le mieux sur la période de test, avant de réaliser que c'était tricher. La meilleure combinaison in-sample donnait en fait le pire résultat hors échantillon.
