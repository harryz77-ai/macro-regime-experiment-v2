# Macro Regime Update v2

## 1. Timestamp

- Fetch time UTC: 2026-12-17T03:23:02.657881+00:00
- Latest market date: 2026-12-16
- Overall data freshness: Fresh
- Missing fields: none
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R2 — Credit / sovereign stress spillover / 信用 / 主权压力外溢**
- Ensemble probability: **44.5%**
- Previous regime: R2
- Model type: deterministic feature scoring + Markov prior + robust Student-t filter + change-point risk score

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | 4.840% | -17.0 bp | -28.0 bp | -10.0 bp | Long-end rate pressure |
| US 30Y yield | 5.240% | -14.0 bp | -22.0 bp | -5.0 bp | Term premium / fiscal supply pressure |
| DXY | 106.48 | 1.75% | 2.89% | 5.84% | Dollar pressure |
| SPY | 696.15 | -3.95% | -4.95% | -9.99% | Broad risk asset |
| QQQ | 638.94 | -2.26% | -2.74% | -14.52% | High-duration growth |
| IWM | 258.54 | -4.72% | -3.52% | -9.62% | Small-cap financing sensitivity |
| TLT | 81.64 | 0.70% | 3.04% | 1.09% | Long-duration bond stress |
| EEM | 55.85 | -4.01% | -2.81% | -18.04% | EM dollar/rate transmission |
| HYG | 76.08 | -0.34% | -0.20% | -1.85% | Credit market proxy |
| LQD | 103.65 | -0.01% | 1.31% | -0.14% | Investment-grade bond ETF |
| HY OAS | 3.91% | 31.0 bp | 48.0 bp | 123.0 bp | Credit spread stress |
| IG OAS | 1.03% | 8.0 bp | 11.0 bp | 26.0 bp | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | 1.44 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | 2.15 pp | n/a | EM relative stress |

## 4. Ensemble Regime Probability

| Regime | Ensemble Probability | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 10.4% | High-rate absorption | 高利率吸收 |
| R1 | 31.3% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 44.5% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 13.8% | Rate decline / policy repair | 利率下行 / 政策修复 |

## 5. Rule Engine Probability

| Regime | Rule Posterior | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 11.7% | High-rate absorption | 高利率吸收 |
| R1 | 46.8% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 21.5% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 20.1% | Rate decline / policy repair | 利率下行 / 政策修复 |

## 6. Robust Statistical Layer

### Student-t Observation Filter

- Used: **True**
- Method: Student-t observation filter + Markov transition smoothing
- Usable rows: 1269
- Available feature count: 13
- Top statistical regime: R2
- Warnings: State R2 has only 5 pseudo-labeled rows; using global robust scale.

| Regime | Student-t Filter Probability | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 0.0% | High-rate absorption | 高利率吸收 |
| R1 | 0.0% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 100.0% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 0.0% | Rate decline / policy repair | 利率下行 / 政策修复 |

### Robust Change-Point / Transition Risk

- Used: **True**
- Risk level: **low**
- Risk score: **23.3%**
- Robust distance: 1.67
- Stress votes: 1/8
- Warnings: none

## 7. Signal Evidence

- **R0**: no strong evidence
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

