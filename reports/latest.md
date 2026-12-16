# Macro Regime Update v2

## 1. Timestamp

- Fetch time UTC: 2026-12-16T10:15:05.926765+00:00
- Latest market date: 2026-12-16
- Overall data freshness: Fresh
- Missing fields: none
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R2 — Credit / sovereign stress spillover / 信用 / 主权压力外溢**
- Ensemble probability: **46.2%**
- Previous regime: R2
- Model type: deterministic feature scoring + Markov prior + robust Student-t filter + change-point risk score

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | 4.860% | -15.0 bp | -29.0 bp | -15.0 bp | Long-end rate pressure |
| US 30Y yield | 5.240% | -13.0 bp | -23.0 bp | -11.0 bp | Term premium / fiscal supply pressure |
| DXY | 106.21 | 1.40% | 2.56% | 5.75% | Dollar pressure |
| SPY | 697.43 | -3.29% | -7.55% | -8.44% | Broad risk asset |
| QQQ | 631.80 | -1.92% | -7.07% | -12.34% | High-duration growth |
| IWM | 260.92 | -3.88% | -5.99% | -8.16% | Small-cap financing sensitivity |
| TLT | 82.34 | 2.12% | 4.14% | 2.59% | Long-duration bond stress |
| EEM | 56.46 | -2.71% | -7.32% | -15.77% | EM dollar/rate transmission |
| HYG | 76.10 | -0.08% | -0.58% | -1.65% | Credit market proxy |
| LQD | 104.00 | 0.77% | 1.59% | 0.57% | Investment-grade bond ETF |
| HY OAS | 3.85% | 22.0 bp | 51.0 bp | 119.0 bp | Credit spread stress |
| IG OAS | 1.01% | 5.0 bp | 11.0 bp | 24.0 bp | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | 1.56 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | 0.23 pp | n/a | EM relative stress |

## 4. Ensemble Regime Probability

| Regime | Ensemble Probability | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 11.3% | High-rate absorption | 高利率吸收 |
| R1 | 20.3% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 46.2% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 22.2% | Rate decline / policy repair | 利率下行 / 政策修复 |

## 5. Rule Engine Probability

| Regime | Rule Posterior | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 13.6% | High-rate absorption | 高利率吸收 |
| R1 | 28.7% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 23.4% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 34.3% | Rate decline / policy repair | 利率下行 / 政策修复 |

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
- Risk score: **38.0%**
- Robust distance: 1.94
- Stress votes: 3/8
- Warnings: none

## 7. Signal Evidence

- **R0**: no strong evidence
- **R1**: DXY strengthened over 20D
- **R2**: no strong evidence
- **R3**: TLT rallied over 20D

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
- R3 policy-repair signal: **ON**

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

