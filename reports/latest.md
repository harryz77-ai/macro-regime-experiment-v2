# Macro Regime Update v2

## 1. Timestamp

- Fetch time UTC: 2026-12-02T18:20:14.513926+00:00
- Latest market date: 2026-12-02
- Overall data freshness: Fresh
- Missing fields: none
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R2 — Credit / sovereign stress spillover / 信用 / 主权压力外溢**
- Ensemble probability: **43.1%**
- Previous regime: R2
- Model type: deterministic feature scoring + Markov prior + robust Student-t filter + change-point risk score

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | 4.930% | 1.0 bp | -5.0 bp | 14.0 bp | Long-end rate pressure |
| US 30Y yield | 5.310% | 0.0 bp | -1.0 bp | 4.0 bp | Term premium / fiscal supply pressure |
| DXY | 104.82 | 0.97% | 2.89% | 6.05% | Dollar pressure |
| SPY | 740.81 | 3.06% | -1.79% | -3.04% | Broad risk asset |
| QQQ | 668.86 | 4.82% | -2.40% | -6.79% | High-duration growth |
| IWM | 277.20 | 3.77% | -0.93% | -5.68% | Small-cap financing sensitivity |
| TLT | 79.86 | -2.01% | -1.55% | -2.05% | Long-duration bond stress |
| EEM | 60.10 | 6.01% | -1.64% | -12.69% | EM dollar/rate transmission |
| HYG | 76.32 | -0.14% | -0.85% | -2.60% | Credit market proxy |
| LQD | 102.86 | -0.89% | -0.82% | -1.68% | Investment-grade bond ETF |
| HY OAS | 3.51% | -21.0 bp | 11.0 bp | 84.0 bp | Credit spread stress |
| IG OAS | 0.95% | -3.0 bp | 2.0 bp | 14.0 bp | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | 0.87 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | 0.15 pp | n/a | EM relative stress |

## 4. Ensemble Regime Probability

| Regime | Ensemble Probability | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 15.4% | High-rate absorption | 高利率吸收 |
| R1 | 28.2% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 43.1% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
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
- Top statistical regime: R2
- Warnings: State R2 has only 5 pseudo-labeled rows; using global robust scale.

| Regime | Student-t Filter Probability | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 0.9% | High-rate absorption | 高利率吸收 |
| R1 | 0.2% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 98.8% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 0.0% | Rate decline / policy repair | 利率下行 / 政策修复 |

### Robust Change-Point / Transition Risk

- Used: **True**
- Risk level: **low**
- Risk score: **11.1%**
- Robust distance: 0.84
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

