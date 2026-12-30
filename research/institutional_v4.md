# SignalDesk Institutional Quant Research Report V4

## Decision
**EXPLORATORY / NOT APPROVED FOR REAL TRADING.**
Strategy: Top-5 cross-sectional momentum, equal 20% weights, monthly ranking of a fixed survivor-stock list.
Data through: 2026-12-29

## Return and risk evidence: 2019 to latest

| Model | Annual TWR % | Worst fall % | Daily volatility % | Beta to VOO | Simulated orders | Fees USD |
|---|---:|---:|---:|---:|---:|---:|
| VOO DCA | 16.41 | -34.01 | 19.40 | 1.00 | 96 | 11.49 |
| QQQ DCA | 21.29 | -35.14 | 24.26 | 1.17 | 96 | 11.49 |
| Top-5 Momentum | 20.38 | -35.58 | 27.58 | 1.12 | 583 | 633.14 |
| Top-5 Trend Filter | 17.83 | -33.83 | 26.79 | 1.07 | 592 | 654.93 |
| Top-5 Defensive | 8.96 | -23.05 | 16.08 | 0.56 | 685 | 400.98 |
| Static Equal Weight | 18.85 | -33.17 | 19.29 | 0.96 | 2877 | 72.44 |

## Statistical evidence: monthly factor-aware diagnostics

| Test | Estimated annual alpha % | Monthly beta | HAC t-stat | Approx p | Bootstrap 90% annual active-return CI |
|---|---:|---:|---:|---:|---|
| vs VOO | 3.7642 | 1.0641 | 0.6285 | 0.5297 | [-5.2802, 15.0011]% |
| vs QQQ | 2.5357 | 0.8791 | 0.4525 | 0.6509 | [-9.726, 9.8766]% |

HAC uses Newey-West 3-lag standard errors. Approximate p-values use a normal approximation,
bootstrap is a three-month circular block bootstrap over the same retrospective data.
Neither method corrects survivorship, data-snooping or regime selection bias.

## Cost sensitivity, 2019 to latest

| Fee per side | Momentum annual % | VOO annual % | QQQ annual % |
|---|---:|---:|---:|
| 0 bps | 21.07 | 16.44 | 21.32 |
| 10 bps | 20.38 | 16.41 | 21.29 |
| 30 bps | 19.03 | 16.34 | 21.22 |

## Next paper targets, not brokerage instructions

- INTC: 20%
- TXN: 20%
- XOM: 20%
- CVX: 20%
- MRK: 20%

## Evidence approval gates

- predeclared ex ante universe: **FAIL**
- includes historical delistings: **FAIL**
- risk adjusted vs qqq robust: **FAIL**
- robust vs voo at 30bps: **PASS**
- independent future paper evidence: **FAIL**
- all gates pass: **FAIL**

## Important limitations

- Severe survivorship/selection bias: thirty companies were picked knowing they survived to 2026.
- No delisted stock return history or point-in-time constituent database is included.
- Historical 2023–2026 is retrospective and has already informed our research; not unseen confirmation.
- Momentum portfolio is concentrated in five individual stocks; market beta can be much larger than one.
- Bootstrap uncertainty and Newey-West regression are descriptive and do NOT correct survivor bias or multiple model testing.
- Trading fee sensitivity excludes FX conversion, commissions minimums, tax, bid-ask spreads and price gaps.
- Market signals use prior completed close, next-session execution estimated at adjusted open, no broker connection.
- A future order must be checked against real quotes, exchange calendar, spread, broker lot size, and personal risk limits.

This is a research artifact, not personalized investment advice or a guarantee of profitable trades.
