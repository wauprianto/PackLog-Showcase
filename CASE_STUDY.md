# Case study · Packing efficiency and shipment forecasting
## Studi kasus · Efisiensi packing dan forecasting ekspedisi

The values below are fictional and independently constructed to illustrate the analytical methods. They are not PackLog's live operational records or measured product accuracy.

## 1. Normalize consumption

Compare two reporting windows of equal duration with verified records.

| Metric | Previous | Current | Change |
| --- | ---: | ---: | ---: |
| Packages | 260 | 300 | +40 |
| Mailers (pieces) | 300 | 330 | +30 |
| Mailing intensity (pieces/100 packages) | 115.38 | 110.00 | −5.38 |
| Tape (rolls) | 6 | 7 | +1 |
| Tape intensity (rolls/100 packages) | 2.31 | 2.33 | +0.02 |

Formula: recorded material quantity / recorded package count × 100.

For mailers:
- Previous = 300 / 260 × 100 = 115.38.
- Current = 330 / 300 × 100 = 110.00.
- Relative change = (110 / (300 / 260 × 100) − 1) × 100 = **−4.67%**.

Actual mailer consumption rose, but intensity fell. Tape is in a different unit and cannot be combined with mailer pieces. A smaller ratio may reflect package mix or missing records, not a causal productivity gain.

## 2. Illustrative rolling one-day evaluation

A hypothetical model makes each prediction before the evaluated day. A naïve benchmark predicts yesterday's actual packages; the preceding Day 0 count is 95.

| Day | Actual | Model forecast | Naïve forecast | Model absolute error | Naïve absolute error |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 100 | 110 | 95 | 10 | 5 |
| 2 | 120 | 105 | 100 | 15 | 20 |
| 3 | 80 | 90 | 120 | 10 | 40 |
| 4 | 110 | 100 | 80 | 10 | 30 |
| **Total** | **410** | **405** | **395** | **45** | **95** |

| Error metric | Model | Naïve |
| --- | ---: | ---: |
| MAE (packages/day) | 11.25 | 23.75 |
| RMSE (packages/day) | 11.46 | 27.04 |
| WAPE (%) | 10.98 | 23.17 |

MAE = sum of absolute errors / 4. RMSE = square root of mean squared errors. WAPE = sum of absolute errors / sum of actual packages × 100, when the denominator is positive.

The model performs better in this deliberately small example. It is not evidence of sustained forecasting improvement; use longer time-ordered windows, seasonal benchmarks and review irregular or incomplete days.

## 3. Illustrative restock review

A fictional item has average daily usage of 11 pieces, three-day lead time, 15 pieces of safety allowance and 35 pieces on hand.

Simplified review threshold = 11 × 3 + 15 = **48 pieces**. On-hand stock is **13 pieces below** this threshold. Check incoming deliveries, inventory counts, supplier terms and demand uncertainty before deciding the quantities to purchase. This example does not reproduce the application's complete forecast or reorder algorithm.

## Interpretation

The useful operational decision is to distinguish recorded usage from rate-based metrics, stock on hand from forecast alarms, and benchmark results from a plan. All three depend on reliable recordkeeping.

[Return to PackLog showcase](README.md)
