# Trading-Bot — rapport

_Mis à jour le 07/12/2026 à 09:51 (Europe/Paris)._

## Vue d'ensemble

- Trades clôturés : **0**
- Taux de réussite cumulé (TP / (TP+SL)) : **n/a** — hasard attendu n/a, avantage **n/a**
- P&L théorique cumulé, net des coûts estimés (somme des % par trade, sans levier) : **+0.00 %** (brut +0.00 %)
- Signaux ouverts : **0**
- Signaux fantômes (suivis en silence pour l'apprentissage) : **2** clôturés, 3 ouverts, taux de réussite 100% (hasard attendu 43%)

## Signaux fantômes (apprentissage)

Setups rejetés pour confiance insuffisante, suivis sans notification. Ils servent uniquement aux statistiques par critère et à l'apprentissage.

### Fantômes par critère

| Segment | Trades | TP | SL | Expirés | Taux de réussite | P&L moyen |
|---|---:|---:|---:|---:|---:|---:|
| adx | 2 | 2 | 0 | 0 | 100% | +6.695 % |
| rsi | 2 | 2 | 0 | 0 | 100% | +6.695 % |
| trend_15m | 2 | 2 | 0 | 0 | 100% | +6.695 % |
| trend_1h | 2 | 2 | 0 | 0 | 100% | +6.695 % |
| trend_5m | 2 | 2 | 0 | 0 | 100% | +6.695 % |
| vwap | 2 | 2 | 0 | 0 | 100% | +6.695 % |

### Fantômes par actif

| Segment | Trades | TP | SL | Expirés | Taux de réussite | P&L moyen |
|---|---:|---:|---:|---:|---:|---:|
| bitcoin | 2 | 2 | 0 | 0 | 100% | +6.695 % |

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
| macd | 0.89 |
| level | 1.0 |
| volume | 0.75 |
| orb | 1.0 |
| pdhl | 1.0 |
| corr | 0.5 |

Tranches horaires évitées (UTC) : [10, 14]

Corrections par actif :

- euro : {'rsi': 0.958}

| Variante testée en fantôme | Trades | Gain net moyen | Statut |
|---|---:|---:|---|
| indices le matin européen | 0 | n/a | en test |
| horizon ~3 h | 0 | n/a | en test |
| confiance moyenne | 0 | n/a | en test |
| entrées dans l'heure avant l'ouverture américaine | 0 | n/a | en test |
| reprise juste après un stop | 0 | n/a | en test |
| nouvel actif : S&P 500 (ES) | 0 | n/a | en test |
| nouvel actif : Bitcoin (BTC/USD) | 2 | +8.87 R | en test |
| nouvel actif : Ethereum (ETH/USD) | 0 | n/a | en test |
| horizon ~3 h sur Or (XAU/USD) | 0 | n/a | en test |
| nouvel actif : Pétrole WTI (CL) | 0 | n/a | en test |
| nouvel actif : Euro / dollar (6E) | 0 | n/a | en test |

Notes :

- macd : -0,16 R ± 0,12 R sur 336 trades éq. → poids ×0,89
- tranche 10h UTC : -0,37 R sur 55 trades éq. → évitée
- tranche 14h UTC : -0,31 R sur 84 trades éq. → évitée
- euro, rsi : -0,30 R contre +0,00 R en global sur 50 trades éq. → poids ×0,96 sur cet actif
- variante « nouvel actif : Bitcoin (BTC/USD) » en test : 2 trades, +8,87 R net, encore 98 trades avant décision

## Backtests (données historiques 5 min)

| Actif | Période | Signaux | TP | SL | Expirés | Taux de réussite | Hasard attendu | Avantage | P&L net | Espérance nette / trade |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Nasdaq 100 (NQ) | 09/07/2026 → 07/12/2026 | 89 | 19 | 65 | 5 | 23% | 25% | -2% | -2.82 % | -0.032 % |
| S&P 500 (ES) | 09/07/2026 → 07/12/2026 | 163 | 58 | 86 | 19 | 40% | 42% | -1% | +0.36 % | +0.002 % |
| Bitcoin (BTC/USD) | 20/07/2026 → 07/12/2026 | 129 | 38 | 67 | 24 | 36% | 41% | -5% | -7.32 % | -0.057 % |
| Ethereum (ETH/USD) | 20/07/2026 → 07/12/2026 | 128 | 39 | 67 | 22 | 37% | 41% | -4% | -10.60 % | -0.083 % |
| Or (XAU/USD) | 09/07/2026 → 07/12/2026 | 182 | 56 | 80 | 46 | 41% | 42% | -1% | -2.73 % | -0.015 % |
| Pétrole WTI (CL) | 14/07/2026 → 07/12/2026 | 259 | 70 | 139 | 50 | 33% | 41% | -8% | -15.94 % | -0.061 % |
| Euro / dollar (6E) | 14/07/2026 → 07/12/2026 | 64 | 16 | 38 | 10 | 30% | 40% | -10% | -1.46 % | -0.023 % |

---

⚠️ Signaux générés automatiquement à partir de données publiques gratuites et d'une analyse algorithmique. Ceci n'est PAS un conseil financier. Aucune stratégie ne garantit un gain. Validez d'abord en paper trading (compte simulé) avant tout passage en argent réel. Vous seul décidez et exécutez vos trades.
