# SignalDesk — Institutional-Style Implemented Momentum ETF Report

**Live-history systematic strategy:** SPMO buy-and-hold / monthly accumulation.
Latest complete US market session: 2026-12-23
**RESEARCH ONLY; NOT A GUARANTEED OR APPROVED LIVE TRADE.**

## Actual-ETF price backtest on matched market days, 2016–2026

| Method | Annual return | Worst drawdown | Beta to VOO | Simulated orders | Fees USD |
|---|---:|---:|---:|---:|---:|
| VOO DCA | 14.54% | -34.00% | 1.00 | 123 | 14.19 |
| SPMO DCA | 17.71% | -30.96% | 1.04 | 123 | 14.19 |
| QQQ DCA | 19.35% | -35.13% | 1.18 | 123 | 14.19 |
| MTUM DCA | 14.25% | -34.08% | 1.08 | 123 | 14.19 |
| SPMO/VOO 50-50 | 16.24% | -32.48% | 1.02 | 246 | 29.12 |
| SPMO-VOO 6M Rotation | 16.11% | -34.00% | 1.03 | 141 | 495.18 |
| SPMO Trend + SHY | 13.84% | -20.97% | 0.46 | 138 | 517.43 |

## Distinct retrospective windows

| Model | 2016–2020 annual % | 2021–2023 annual % | 2024–latest annual % |
|---|---:|---:|---:|
| VOO DCA | 16.0 | 9.75 | 17.42 |
| SPMO DCA | 18.38 | 8.65 | 26.61 |
| QQQ DCA | 26.68 | 9.7 | 19.37 |
| MTUM DCA | 20.39 | 0.03 | 21.22 |
| SPMO/VOO 50-50 | 17.25 | 9.3 | 22.18 |
| SPMO-VOO 6M Rotation | 15.77 | 8.15 | 25.38 |
| SPMO Trend + SHY | 15.34 | 5.52 | 20.66 |

## Monthly factor-aware risk diagnostics

- SPMO DCA, vs VOO: estimated beta 1.0086, alpha 3.1178%/year, HAC statistic 1.0469, bootstrap 90% annual active-return interval [-1.8051, 8.5292]%.
- SPMO-VOO 6M Rotation, vs VOO: estimated beta 1.0269, alpha 1.3938%/year, HAC statistic 0.5903, bootstrap 90% annual active-return interval [-2.4063, 6.0226]%.
- SPMO Trend + SHY, vs VOO: estimated beta 0.5423, alpha 6.0156%/year, HAC statistic 1.9094, bootstrap 90% annual active-return interval [-6.2548, 4.7577]%.

## Model target exposures for estimated next session (PAPER ONLY)

- VOO DCA: VOO 100%
- SPMO DCA: SPMO 100%
- QQQ DCA: QQQ 100%
- MTUM DCA: MTUM 100%
- SPMO/VOO 50-50: SPMO 50%, VOO 50%
- SPMO-VOO 6M Rotation: VOO 100%
- SPMO Trend + SHY: SHY 100%

## Published sources / caveats

- Invesco SPMO sponsor product page: https://www.invesco.com/us/en/financial-products/etfs/invesco-sp-500-momentum-etf.html
- Jegadeesh and Titman (1993) momentum: https://doi.org/10.1111/j.1540-6261.1993.tb04702.x
- Daniel & Moskowitz (2016) momentum crashes: https://doi.org/10.1016/j.jfineco.2015.12.002
- Bailey et al. (2017) backtest overfitting: https://scholarworks.wmich.edu/math_pubs/42/

**Method and bias:** This uses actual historical ETF prices (not an invented 2016 portfolio of today's winners), with contemporaneously implemented fund history. That limits historical constituent survivorship bias but does not eliminate data-snooping, concentration, changing risk exposures or future uncertainty.

- Even live ETF history is retrospective to a decision made in 2026. SPMO has not proven future outperformance.
- SPMO holds momentum stocks and may become concentrated in industries or firms, and can suffer sudden reversals.
- The index methodology, management and holdings can evolve over time; live historical fund returns are used, not a reconstructed 2026 constituent list.
- Higher returns versus VOO may reflect equity factor and risk exposures; regression is descriptive, not causal.
- Trend and relative rotation overlays are experiments and must beat uncomplicated SPMO DCA after costs.
- Dividends are approximated by price adjustment and fractional unit assumptions; broker FX, taxes, spreads and order minimums omitted.
- No intraday prices; exit thresholds and month-start trade targets are speculative until the completed market signal is recorded before execution.
