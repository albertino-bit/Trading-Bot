# Trading-Bot — rapport

_Mis à jour le 07/12/2026 à 01:27 (Europe/Paris)._

## Vue d'ensemble

- Trades clôturés : **0**
- Taux de réussite cumulé (TP / (TP+SL)) : **n/a** — hasard attendu n/a, avantage **n/a**
- P&L théorique cumulé, net des coûts estimés (somme des % par trade, sans levier) : **+0.00 %** (brut +0.00 %)
- Signaux ouverts : **0**
- Signaux fantômes (suivis en silence pour l'apprentissage) : **1** clôturés, 1 ouverts, taux de réussite 100% (hasard attendu 40%)

## Signaux fantômes (apprentissage)

Setups rejetés pour confiance insuffisante, suivis sans notification. Ils servent uniquement aux statistiques par critère et à l'apprentissage.

### Fantômes par critère

| Segment | Trades | TP | SL | Expirés | Taux de réussite | P&L moyen |
|---|---:|---:|---:|---:|---:|---:|
| adx | 1 | 1 | 0 | 0 | 100% | +9.402 % |
| rsi | 1 | 1 | 0 | 0 | 100% | +9.402 % |
| trend_15m | 1 | 1 | 0 | 0 | 100% | +9.402 % |
| trend_1h | 1 | 1 | 0 | 0 | 100% | +9.402 % |
| trend_5m | 1 | 1 | 0 | 0 | 100% | +9.402 % |
| vwap | 1 | 1 | 0 | 0 | 100% | +9.402 % |

### Fantômes par actif

| Segment | Trades | TP | SL | Expirés | Taux de réussite | P&L moyen |
|---|---:|---:|---:|---:|---:|---:|
| bitcoin | 1 | 1 | 0 | 0 | 100% | +9.402 % |

## Derniers trades

| Émis | Actif | Sens | Entrée | Clôture | Résultat | P&L | Durée |
|---|---|---|---:|---:|---|---:|---:|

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

Tranches horaires évitées (UTC) : [10]

Corrections par actif :

- bitcoin : {'macd': 0.844}
- euro : {'rsi': 0.934}

| Variante testée en fantôme | Trades | Gain net moyen | Statut |
|---|---:|---:|---|
| indices le matin européen | 0 | n/a | en test |
| horizon ~3 h | 0 | n/a | en test |
| confiance moyenne | 0 | n/a | en test |
| entrées dans l'heure avant l'ouverture américaine | 0 | n/a | en test |
| reprise juste après un stop | 0 | n/a | en test |
| nouvel actif : S&P 500 (ES) | 0 | n/a | en test |
| nouvel actif : Bitcoin (BTC/USD) | 1 | +10.69 R | en test |
| nouvel actif : Ethereum (ETH/USD) | 0 | n/a | en test |
| horizon ~3 h sur Or (XAU/USD) | 0 | n/a | en test |
| nouvel actif : Pétrole WTI (CL) | 0 | n/a | en test |
| nouvel actif : Euro / dollar (6E) | 0 | n/a | en test |

Notes :

- tranche 10h UTC : -0,41 R sur 49 trades éq. → évitée
- bitcoin, macd : -0,43 R contre -0,04 R en global sur 34 trades éq. → poids ×0,84 sur cet actif
- euro, rsi : -0,34 R contre -0,03 R en global sur 53 trades éq. → poids ×0,93 sur cet actif
- variante « nouvel actif : Bitcoin (BTC/USD) » en test : 1 trades, +10,69 R net, encore 99 trades avant décision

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
