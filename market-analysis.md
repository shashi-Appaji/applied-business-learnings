# Comparative Market Analysis: Python for Finance

## Learning context

In a 2026 MBA finance learning project, I explored historical daily closing-price trends across four Indian logistics companies: Blue Dart, CONCOR, Mahindra Logistics and Allcargo Logistics. I worked with Python dataframes and line charts, interpreting patterns while recognizing that a nominal price chart alone cannot capture investor performance.

The retained study reviewed historical observations from January 2020 to October 2026. Its printed output did not include every original row; consequently this public note does not distribute a reconstructed series or assert unverified full-period correlations.

## Business question

How can an analyst compare several companies meaningfully when share prices differ in absolute rupees and may be affected by corporate actions?

## Reusable workflow

1. Define universe, observation period, data source, frequency and adjustment convention.
2. Load and inspect the price table. Use consistent dates, validate missing observations, and avoid duplicate dates.
3. Plot each close-price series and inspect discontinuities. Check whether a split, restructuring or other corporate action may explain a break.
4. Rebase comparable price series to 100 at the first shared observation. This makes relative movements visually comparable.
5. Compute daily percentage returns; analyze variability and Pearson correlation of returns, not raw share-price levels.
6. Record how gaps and corporate actions were handled. Separate observed patterns from explanations that would require event-level evidence.

Tools explored: Python, pandas, NumPy, Matplotlib, Seaborn and market-data retrieval.

## Worked example — fictional price path

| Trading day | Close | Rebased index | Daily price return |
|---|---:|---:|---:|
| A | 100 | 100 | N/A |
| B | 105 | 105 | 5.00% |
| C | 102 | 102 | -2.86% |

- Rebased index = closing price / first comparable price × 100.
- Daily return = current close / previous close − 1.
- End-to-end price change = 102 / 100 − 1 = 2%.
- End-to-end price change is not necessarily total shareholder return, because dividends and corporate actions matter.

## Learning takeaway

A defensible financial interpretation starts with defining what is measured. A large change in a chart is a reason to verify the data and investigate business events, not automatic evidence of superior or inferior company performance.

## Next-step analysis

A full reproducible return and correlation study should use appropriately adjusted, authorized price observations; align shared dates; disclose the exact period, sampling frequency and missing-value policy; and include sensitivity to corporate actions and benchmark choice.

Educational note, not financial advice or a stock recommendation.
