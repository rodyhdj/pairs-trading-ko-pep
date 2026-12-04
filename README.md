# Pairs trading Coca-Cola / Pepsi

Projet personnel d'arbitrage statistique en Python (pandas, statsmodels), réalisé dans Google Colab.

👉 Notebook : [pairs_trading_ko_pep.ipynb](pairs_trading_ko_pep.ipynb)

## Méthode
- Hedge ratio estimé par régression OLS sur les log-prix
- Test de cointégration d'Engle-Granger
- Z-score glissant (60 jours), entrée à ±2, sortie à 0
- Backtest avec frais de transaction (0,1 % par changement de position), Sharpe ratio, max drawdown
- Paramètres estimés sur 2018-2022, testés hors échantillon sur 2023-2026 (pas de look-ahead)
- Test de robustesse sur 9 combinaisons de seuils et de fenêtres

## Résultats

| Période | Sharpe net | Max drawdown |
|---|---|---|
| In-sample (2018-2022) | 0,09 | -24 % |
| Hors échantillon (2023-2026) | -0,88 | -56 % |

- 8 combinaisons de paramètres sur 9 perdent hors échantillon
- La meilleure combinaison in-sample (seuil 2,5, fenêtre 60) donne le pire résultat hors échantillon (Sharpe -1,22)

*Les gains sont mesurés en variation du spread en log, une approximation du rendement d'une position « 1 € de KO contre β € de PEP ».*

## Ce que j'en retiens
Ce projet m'a appris qu'une relation passée n'est pas garantie dans le futur : KO et PEP ont évolué ensemble pendant six ans, puis la relation a cassé en 2024, alors que le pairs trading repose entièrement sur cette stabilité. J'ai aussi compris le piège de la sur-optimisation : en comparant les paramètres, j'ai d'abord choisi celui qui marchait le mieux sur la période de test, avant de réaliser que c'était tricher. La meilleure combinaison in-sample donnait en fait le pire résultat hors échantillon.

## Pistes d'amélioration
- Réestimer le hedge ratio régulièrement (fenêtre glissante, filtre de Kalman)
- Refaire le test de cointégration régulièrement et couper la stratégie si p > 0,05
- Ajouter un stop-loss (sortir si |z| > 4)
- Tester un panier de paires plutôt qu'une seule
