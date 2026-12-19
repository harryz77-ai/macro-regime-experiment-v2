# Macro Regime Update v2

## 1. Timestamp

- Fetch time UTC: 2026-12-19T02:25:00.762699+00:00
- Latest market date: 2026-12-18
- Overall data freshness: Fresh
- Missing fields: us2y, us10y, us30y, hy_oas, ig_oas
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R1 — Bear steepening + dollar pressure / 熊市陡峭化 + 美元压力**
- Ensemble probability: **38.8%**
- Previous regime: R2
- Model type: deterministic feature scoring + Markov prior + robust Student-t filter + change-point risk score

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | missing | missing | missing | missing | Long-end rate pressure |
| US 30Y yield | missing | missing | missing | missing | Term premium / fiscal supply pressure |
| DXY | 106.44 | 0.88% | 2.45% | 5.09% | Dollar pressure |
| SPY | 719.14 | 2.22% | -1.51% | -6.34% | Broad risk asset |
| QQQ | 667.39 | 5.50% | 1.19% | -9.96% | High-duration growth |
| IWM | 264.92 | 0.71% | -1.53% | -5.65% | Small-cap financing sensitivity |
| TLT | 80.58 | -1.19% | 0.85% | 1.38% | Long-duration bond stress |
| EEM | 57.53 | 2.35% | 0.79% | -13.84% | EM dollar/rate transmission |
| HYG | 76.26 | 0.41% | 0.01% | -0.90% | Credit market proxy |
| LQD | 103.45 | -0.29% | 0.72% | 0.82% | Investment-grade bond ETF |
| HY OAS | missing | missing | missing | missing | Credit spread stress |
| IG OAS | missing | missing | missing | missing | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | -0.01 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | 2.31 pp | n/a | EM relative stress |

## 4. Ensemble Regime Probability

| Regime | Ensemble Probability | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 20.2% | High-rate absorption | 高利率吸收 |
| R1 | 38.8% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 24.4% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 16.6% | Rate decline / policy repair | 利率下行 / 政策修复 |

## 5. Rule Engine Probability

| Regime | Rule Posterior | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 15.9% | High-rate absorption | 高利率吸收 |
| R1 | 34.0% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 25.7% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 24.3% | Rate decline / policy repair | 利率下行 / 政策修复 |

## 6. Robust Statistical Layer

### Student-t Observation Filter

- Used: **True**
- Method: Student-t observation filter + Markov transition smoothing
- Usable rows: 1237
- Available feature count: 7
- Top statistical regime: R1
- Warnings: State R2 has only 0 pseudo-labeled rows; using global robust scale.

| Regime | Student-t Filter Probability | Interpretation | 中文解释 |
|---|---:|---|---|
| R0 | 23.0% | High-rate absorption | 高利率吸收 |
| R1 | 50.3% | Bear steepening + dollar pressure | 熊市陡峭化 + 美元压力 |
| R2 | 26.7% | Credit / sovereign stress spillover | 信用 / 主权压力外溢 |
| R3 | 0.0% | Rate decline / policy repair | 利率下行 / 政策修复 |

### Robust Change-Point / Transition Risk

- Used: **True**
- Risk level: **low**
- Risk score: **4.8%**
- Robust distance: 0.61
- Stress votes: 0/8
- Warnings: none

## 7. Signal Evidence

- **R0**: no strong evidence
- **R1**: DXY strengthened over 20D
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

- R1 continuation: **not confirmed**
- R2 upgrade warning: **not confirmed**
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

