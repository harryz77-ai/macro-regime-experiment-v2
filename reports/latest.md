# Macro Regime Update v2

## 1. Timestamp

- Fetch time UTC: 2026-12-01T11:57:56.213816+00:00
- Latest market date: 2026-12-01
- Overall data freshness: Fresh
- Missing fields: none
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R2 — Credit / sovereign stress spillover / 信用 / 主权压力外溢**
- Ensemble probability: **43.2%**
- Previous regime: R2
- Model type: deterministic feature scoring + Markov prior + robust Student-t filter + change-point risk score

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | 4.940% | -10.0 bp | -11.0 bp | 19.0 bp | Long-end rate pressure |
| US 30Y yield | 5.330% | -7.0 bp | -4.0 bp | 8.0 bp | Term premium / fiscal supply pressure |
| DXY | 104.19 | -0.12% | 2.40% | 5.07% | Dollar pressure |
| SPY | 732.92 | 6.25% | -3.02% | -4.97% | Broad risk asset |
| QQQ | 658.15 | 8.17% | -4.68% | -8.20% | High-duration growth |
| IWM | 273.60 | 6.62% | -2.05% | -7.07% | Small-cap financing sensitivity |
| TLT | 81.51 | 0.07% | 0.02% | 0.14% | Long-duration bond stress |
| EEM | 59.76 | 11.00% | -2.10% | -11.43% | EM dollar/rate transmission |
| HYG | 76.62 | 0.38% | -0.53% | -2.33% | Credit market proxy |
| LQD | 103.97 | 0.27% | 0.10% | -0.64% | Investment-grade bond ETF |
| HY OAS | 3.68% | -8.0 bp | 24.0 bp | 100.0 bp | Credit spread stress |
| IG OAS | 0.97% | -1.0 bp | 3.0 bp | 16.0 bp | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | 0.97 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | 0.92 pp | n/a | EM relative stress |

## 4. Ensemble Regime Probability

| Regime | Ensemble Probability | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 15.3% | High-rate absorption | 高利率吸收 |
| R1 | 28.2% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 43.2% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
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
| R0 | 0.2% | High-rate absorption | 高利率吸收 |
| R1 | 0.0% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 99.7% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 0.0% | Rate decline / policy repair | 利率下行 / 政策修复 |

### Robust Change-Point / Transition Risk

- Used: **True**
- Risk level: **low**
- Risk score: **6.9%**
- Robust distance: 0.86
- Stress votes: 0/8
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

