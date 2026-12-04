# Trading-Bot — rapport

_Mis à jour le 04/12/2026 à 14:35 (Europe/Paris)._

## Vue d'ensemble

- Trades clôturés : **0**
- Taux de réussite cumulé (TP / (TP+SL)) : **n/a** — hasard attendu n/a, avantage **n/a**
- P&L théorique cumulé, net des coûts estimés (somme des % par trade, sans levier) : **+0.00 %** (brut +0.00 %)
- Signaux ouverts : **0**
- Signaux fantômes (suivis en silence pour l'apprentissage) : **0** clôturés, 0 ouverts, taux de réussite n/a (hasard attendu n/a)

## Apprentissage

| Critère | Poids actuel |
|---|---:|
| trend_5m | 1.0 |
| trend_15m | 1.0 |
| trend_1h | 1.0 |
| adx | 1.0 |
| vwap | 0.75 |
| rsi | 1.0 |
| macd | 1.0 |
| level | 1.0 |
| volume | 0.75 |
| orb | 1.0 |
| pdhl | 1.0 |
| corr | 0.5 |

Tranches horaires évitées (UTC) : [9, 10, 12, 19]

Corrections par actif :

- bitcoin : {'macd': 0.529, 'pdhl': 0.714}
- ethereum : {'trend_5m': 0.887, 'trend_15m': 0.887, 'trend_1h': 0.887, 'adx': 0.887, 'vwap': 0.749, 'rsi': 0.767, 'macd': 0.88, 'level': 0.5, 'pdhl': 0.5}
- nasdaq : {'pdhl': 1.378}
- sp500 : {'pdhl': 0.989}

| Variante testée en fantôme | Trades | Gain net moyen | Statut |
|---|---:|---:|---|
| indices le matin européen | 175 | -0.52 R | en test |
| horizon ~3 h | 392 | -0.26 R | en test |
| confiance moyenne | 97 | -0.10 R | en test |
| entrées dans l'heure avant l'ouverture américaine | 34 | +0.25 R | en test |
| reprise juste après un stop | 33 | -0.06 R | en test |
| nouvel actif : S&P 500 (ES) | 81 | -0.00 R | en test |
| nouvel actif : Bitcoin (BTC/USD) | 118 | -0.45 R | en test |
| nouvel actif : Ethereum (ETH/USD) | 108 | -0.41 R | en test |
| horizon ~3 h sur Or (XAU/USD) | 87 | +0.02 R | en test |
| nouvel actif : Pétrole WTI (CL) | 183 | -0.09 R | en test |
| nouvel actif : Euro / dollar (6E) | 86 | -0.19 R | en test |

Notes :

- trades réels : -0,02 R ± 0,17 R par trade avant frais sur 207 trades (0 R = hasard)
- tranche 09h UTC : -0,20 R sur 171 trades éq. → évitée
- tranche 10h UTC : -0,28 R sur 110 trades éq. → évitée
- tranche 12h UTC : -0,41 R sur 73 trades éq. → évitée
- tranche 19h UTC : -0,28 R sur 95 trades éq. → évitée
- bitcoin, macd : -0,47 R contre -0,05 R en global sur 67 trades éq. → poids ×0,53 sur cet actif
- bitcoin, pdhl : -0,27 R contre +0,13 R en global sur 48 trades éq. → poids ×0,71 sur cet actif
- ethereum, tendance (trend_5m, trend_15m, trend_1h, adx) : -0,20 R contre -0,01 R en global sur 202 trades éq. → poids ×0,89 sur cet actif
- ethereum, vwap : -0,20 R contre -0,00 R en global sur 122 trades éq. → poids ×1,00 sur cet actif
- ethereum, rsi : -0,25 R contre +0,01 R en global sur 149 trades éq. → poids ×0,77 sur cet actif
- ethereum, macd : -0,32 R contre -0,05 R en global sur 77 trades éq. → poids ×0,88 sur cet actif
- ethereum, level : -0,54 R contre -0,01 R en global sur 37 trades éq. → poids ×0,50 sur cet actif
- ethereum, pdhl : -0,52 R contre +0,13 R en global sur 40 trades éq. → poids ×0,50 sur cet actif
- nasdaq, pdhl : +0,61 R contre +0,13 R en global sur 98 trades éq. → poids ×1,38 sur cet actif
- sp500, pdhl : -0,24 R contre +0,13 R en global sur 33 trades éq. → poids ×0,99 sur cet actif
- variante « indices le matin européen » en test : 175 trades, -0,52 R net, pas meilleure que les signaux réels
- variante « horizon ~3 h » en test : 392 trades, -0,26 R net, pas meilleure que les signaux réels
- variante « confiance moyenne » en test : 97 trades, -0,10 R net, encore 3 trades avant décision
- variante « entrées dans l'heure avant l'ouverture américaine » en test : 34 trades, +0,25 R net, encore 66 trades avant décision
- variante « reprise juste après un stop » en test : 33 trades, -0,06 R net, encore 67 trades avant décision

## Backtests (données historiques 5 min)

| Actif | Période | Signaux | TP | SL | Expirés | Taux de réussite | Hasard attendu | Avantage | P&L net | Espérance nette / trade |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Nasdaq 100 (NQ) | 09/07/2026 → 30/11/2026 | 84 | 19 | 59 | 6 | 24% | 25% | -1% | +1.54 % | +0.018 % |
| S&P 500 (ES) | 09/07/2026 → 30/11/2026 | 161 | 58 | 81 | 22 | 42% | 41% | +0% | +1.28 % | +0.008 % |
| Bitcoin (BTC/USD) | 20/07/2026 → 30/11/2026 | 121 | 36 | 65 | 20 | 36% | 41% | -5% | -8.22 % | -0.068 % |
| Ethereum (ETH/USD) | 20/07/2026 → 30/11/2026 | 121 | 31 | 65 | 25 | 32% | 41% | -8% | -14.50 % | -0.120 % |
| Or (XAU/USD) | 09/07/2026 → 30/11/2026 | 196 | 61 | 88 | 47 | 41% | 42% | -1% | -2.80 % | -0.014 % |
| Pétrole WTI (CL) | 14/07/2026 → 30/11/2026 | 244 | 63 | 132 | 49 | 32% | 41% | -9% | -15.93 % | -0.065 % |
| Euro / dollar (6E) | 14/07/2026 → 30/11/2026 | 71 | 18 | 44 | 9 | 29% | 40% | -11% | -1.60 % | -0.022 % |

---

⚠️ Signaux générés automatiquement à partir de données publiques gratuites et d'une analyse algorithmique. Ceci n'est PAS un conseil financier. Aucune stratégie ne garantit un gain. Validez d'abord en paper trading (compte simulé) avant tout passage en argent réel. Vous seul décidez et exécutez vos trades.
