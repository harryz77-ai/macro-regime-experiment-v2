# Macro Regime Update v2

## 1. Timestamp

- Fetch time UTC: 2026-12-25T03:15:21.253936+00:00
- Latest market date: 2026-12-24
- Overall data freshness: Fresh
- Missing fields: none
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R0 — High-rate absorption / 高利率吸收**
- Ensemble probability: **51.0%**
- Previous regime: R0
- Model type: deterministic feature scoring + Markov prior + robust Student-t filter + change-point risk score

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | 5.020% | 18.0 bp | 10.0 bp | -16.0 bp | Long-end rate pressure |
| US 30Y yield | 5.410% | 17.0 bp | 12.0 bp | -6.0 bp | Term premium / fiscal supply pressure |
| DXY | 106.06 | 0.01% | 2.31% | 4.55% | Dollar pressure |
| SPY | 740.23 | 3.27% | 3.62% | -2.62% | Broad risk asset |
| QQQ | 680.84 | 2.19% | 7.59% | -7.81% | High-duration growth |
| IWM | 268.07 | 1.19% | 0.11% | -3.14% | Small-cap financing sensitivity |
| TLT | 79.67 | -0.73% | -2.34% | 4.11% | Long-duration bond stress |
| EEM | 57.11 | -0.73% | 2.68% | -13.29% | EM dollar/rate transmission |
| HYG | 76.37 | 0.70% | 0.88% | 0.94% | Credit market proxy |
| LQD | 103.04 | 0.05% | -0.34% | 2.55% | Investment-grade bond ETF |
| HY OAS | 3.55% | -34.0 bp | -22.0 bp | 43.0 bp | Credit spread stress |
| IG OAS | 0.96% | -7.0 bp | -3.0 bp | 12.0 bp | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | -3.51 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | -0.94 pp | n/a | EM relative stress |

## 4. Ensemble Regime Probability

| Regime | Ensemble Probability | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 51.0% | High-rate absorption | 高利率吸收 |
| R1 | 31.1% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 8.5% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 9.3% | Rate decline / policy repair | 利率下行 / 政策修复 |

## 5. Rule Engine Probability

| Regime | Rule Posterior | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 36.0% | High-rate absorption | 高利率吸收 |
| R1 | 46.1% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 5.5% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 12.4% | Rate decline / policy repair | 利率下行 / 政策修复 |

## 6. Robust Statistical Layer

### Student-t Observation Filter

- Used: **True**
- Method: Student-t observation filter + Markov transition smoothing
- Usable rows: 1270
- Available feature count: 13
- Top statistical regime: R0
- Warnings: State R2 has only 5 pseudo-labeled rows; using global robust scale.

| Regime | Student-t Filter Probability | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 86.2% | High-rate absorption | 高利率吸收 |
| R1 | 0.7% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 13.1% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 0.0% | Rate decline / policy repair | 利率下行 / 政策修复 |

### Robust Change-Point / Transition Risk

- Used: **True**
- Risk level: **low**
- Risk score: **14.1%**
- Robust distance: 1.12
- Stress votes: 1/8
- Warnings: none

## 7. Signal Evidence

- **R0**: 10Y yield is high but not accelerating; equity resilience with stable credit
- **R1**: DXY strengthened over 20D; IWM underperformed SPY over 20D; credit spread pressure is not yet disorderly
- **R2**: no strong evidence
- **R3**: SPY and QQQ rallied over 20D

## 8. Markov Prior

| Regime | Prior | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 55.0% | High-rate absorption | 高利率吸收 |
| R1 | 25.0% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 6.0% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 14.0% | Rate decline / policy repair | 利率下行 / 政策修复 |

## 9. Risk Alerts

- R1 continuation: **ON**
- R2 upgrade warning: **ON**
- R2 transition risk: **low**
- R3 policy-repair signal: **not confirmed**

## 10. Interpretation

### Verified market data

The report uses FRED for US Treasury yields and credit OAS series, and Yahoo Finance for ETF/index market proxies where available.

### Computed indicators

The system computes 5D, 20D, and 60D changes. ETF/index moves are percentage returns. Yield and spread moves are basis-point changes.

### Model inference

The final state is the highest ensemble probability regime. The ensemble combines:

1. deterministic rule posterior;
2. robust Student-t observation filter with Markov transition smoothing;
3. robust change-point / transition-risk score.

### Judgment discipline

Do not upgrade to R2 from rates and equity weakness alone. R2 requires credit-spread stress, sovereign-spread stress, or synchronized deleveraging across equities, EM, credit, and high-duration assets.

## 11. Next Data to Watch

1. HY OAS 20D change
2. HYG 20D return
3. DXY level and 20D return
4. IWM/SPY and EEM/SPY relative performance
5. US 10Y and 30Y yield levels
6. Change-point risk score and Student-t filter disagreement with the rule engine

