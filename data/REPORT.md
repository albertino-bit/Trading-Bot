# Trading-Bot — rapport

_Mis à jour le 12/12/2026 à 12:46 (Europe/Paris)._

## Vue d'ensemble

- Trades clôturés : **0**
- Taux de réussite cumulé (TP / (TP+SL)) : **n/a** — hasard attendu n/a, avantage **n/a**
- P&L théorique cumulé, net des coûts estimés (somme des % par trade, sans levier) : **+0.00 %** (brut +0.00 %)
- Signaux ouverts : **0**
- Signaux fantômes (suivis en silence pour l'apprentissage) : **6** clôturés, 0 ouverts, taux de réussite 50% (hasard attendu 41%)

## Signaux fantômes (apprentissage)

Setups rejetés pour confiance insuffisante, suivis sans notification. Ils servent uniquement aux statistiques par critère et à l'apprentissage.

### Fantômes par critère

| Segment | Trades | TP | SL | Expirés | Taux de réussite | P&L moyen |
|---|---:|---:|---:|---:|---:|---:|
| adx | 6 | 3 | 3 | 0 | 50% | +1.615 % |
| corr | 3 | 0 | 3 | 0 | 0% | -1.344 % |
| level | 1 | 1 | 0 | 0 | 100% | +0.336 % |
| macd | 1 | 0 | 1 | 0 | 0% | -0.500 % |
| rsi | 6 | 3 | 3 | 0 | 50% | +1.615 % |
| trend_15m | 6 | 3 | 3 | 0 | 50% | +1.615 % |
| trend_1h | 6 | 3 | 3 | 0 | 50% | +1.615 % |
| trend_5m | 6 | 3 | 3 | 0 | 50% | +1.615 % |
| vwap | 6 | 3 | 3 | 0 | 50% | +1.615 % |

### Fantômes par actif

| Segment | Trades | TP | SL | Expirés | Taux de réussite | P&L moyen |
|---|---:|---:|---:|---:|---:|---:|
| bitcoin | 2 | 2 | 0 | 0 | 100% | +6.695 % |
| ethereum | 1 | 0 | 1 | 0 | 0% | -3.264 % |
| gold | 2 | 0 | 2 | 0 | 0% | -0.384 % |
| oil | 1 | 1 | 0 | 0 | 100% | +0.336 % |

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
| macd | 0.875 |
| level | 1.0 |
| volume | 0.75 |
| orb | 1.0 |
| pdhl | 1.0 |
| corr | 0.5 |

Tranches horaires évitées (UTC) : [10, 14]

| Variante testée en fantôme | Trades | Gain net moyen | Statut |
|---|---:|---:|---|
| indices le matin européen | 0 | n/a | en test |
| horizon ~3 h | 0 | n/a | en test |
| confiance moyenne | 0 | n/a | en test |
| entrées dans l'heure avant l'ouverture américaine | 0 | n/a | en test |
| reprise juste après un stop | 0 | n/a | en test |
| nouvel actif : S&P 500 (ES) | 0 | n/a | en test |
| nouvel actif : Bitcoin (BTC/USD) | 2 | +8.87 R | en test |
| nouvel actif : Ethereum (ETH/USD) | 1 | -5.69 R | en test |
| horizon ~3 h sur Or (XAU/USD) | 1 | -1.04 R | en test |
| nouvel actif : Pétrole WTI (CL) | 1 | +1.38 R | en test |
| nouvel actif : Euro / dollar (6E) | 0 | n/a | en test |

Notes :

- macd : -0,17 R ± 0,12 R sur 335 trades éq. → poids ×0,88
- tranche 10h UTC : -0,37 R sur 55 trades éq. → évitée
- tranche 14h UTC : -0,31 R sur 84 trades éq. → évitée
- variante « nouvel actif : Bitcoin (BTC/USD) » en test : 2 trades, +8,87 R net, encore 98 trades avant décision
- variante « nouvel actif : Ethereum (ETH/USD) » en test : 1 trades, -5,69 R net, encore 99 trades avant décision
- variante « horizon ~3 h sur Or (XAU/USD) » en test : 1 trades, -1,04 R net, encore 99 trades avant décision
- variante « nouvel actif : Pétrole WTI (CL) » en test : 1 trades, +1,38 R net, encore 99 trades avant décision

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
