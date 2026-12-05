# Macro Regime Update v2

## 1. Timestamp

- Fetch time UTC: 2026-12-05T04:33:37.326182+00:00
- Latest market date: 2026-12-04
- Overall data freshness: Fresh
- Missing fields: none
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R1 — Bear steepening + dollar pressure / 熊市陡峭化 + 美元压力**
- Ensemble probability: **54.6%**
- Previous regime: R2
- Model type: deterministic feature scoring + Markov prior + robust Student-t filter + change-point risk score

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | 5.080% | 23.0 bp | 13.0 bp | 30.0 bp | Long-end rate pressure |
| US 30Y yield | 5.420% | 18.0 bp | 10.0 bp | 18.0 bp | Term premium / fiscal supply pressure |
| DXY | 104.90 | 0.85% | 3.30% | 5.86% | Dollar pressure |
| SPY | 728.08 | -0.03% | -0.67% | -3.69% | Broad risk asset |
| QQQ | 654.41 | 0.53% | 1.14% | -7.56% | High-duration growth |
| IWM | 275.80 | 0.73% | 1.78% | -3.89% | Small-cap financing sensitivity |
| TLT | 80.51 | -0.94% | -1.73% | 0.49% | Long-duration bond stress |
| EEM | 59.13 | 1.77% | 1.86% | -11.75% | EM dollar/rate transmission |
| HYG | 76.35 | -0.34% | -1.20% | -1.95% | Credit market proxy |
| LQD | 103.24 | -0.73% | -1.36% | -0.26% | Investment-grade bond ETF |
| HY OAS | 3.48% | -29.0 bp | 0.0 bp | 78.0 bp | Credit spread stress |
| IG OAS | 0.93% | -6.0 bp | 0.0 bp | 13.0 bp | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | 2.45 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | 2.53 pp | n/a | EM relative stress |

## 4. Ensemble Regime Probability

| Regime | Ensemble Probability | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 15.6% | High-rate absorption | 高利率吸收 |
| R1 | 54.6% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 16.6% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 13.3% | Rate decline / policy repair | 利率下行 / 政策修复 |

## 5. Rule Engine Probability

| Regime | Rule Posterior | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 19.3% | High-rate absorption | 高利率吸收 |
| R1 | 41.4% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 20.4% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 19.0% | Rate decline / policy repair | 利率下行 / 政策修复 |

## 6. Robust Statistical Layer

### Student-t Observation Filter

- Used: **True**
- Method: Student-t observation filter + Markov transition smoothing
- Usable rows: 1270
- Available feature count: 13
- Top statistical regime: R1
- Warnings: State R2 has only 5 pseudo-labeled rows; using global robust scale.

| Regime | Student-t Filter Probability | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 1.4% | High-rate absorption | 高利率吸收 |
| R1 | 88.1% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 10.4% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 0.0% | Rate decline / policy repair | 利率下行 / 政策修复 |

### Robust Change-Point / Transition Risk

- Used: **True**
- Risk level: **low**
- Risk score: **12.0%**
- Robust distance: 0.94
- Stress votes: 1/8
- Warnings: none

## 7. Signal Evidence

- **R0**: 10Y yield is high but not accelerating
- **R1**: DXY strengthened over 20D; credit spread pressure is not yet disorderly
- **R2**: no strong evidence
- **R3**: no strong evidence

## 8. Markov Prior

| Regime | Prior | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 10.0% | High-rate absorption | 高利率吸收 |
| R1 | 18.0% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 38.0% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 34.0% | Rate decline / policy repair | 利率下行 / 政策修复 |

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

