# A Five-Year Financial Performance Analysis of Selected Nigerian Listed Banks (2021–2025)

An Excel-based comparative analysis of five Nigerian listed banking groups — GTCO, Zenith Bank, Access Holdings, UBA, and First HoldCo — over 2021–2025, asking: **which banks are most profitable and efficient, and where is risk concentrating?**

## Data

- 25 bank-years (5 banks × 2021–2025), Group figures from audited annual reports / audited-results releases, in NGN billions.
- `data/bank_financials_2021_2025.csv` — extracted financials with source document and URL per row.
- `data/bank_ratios_2021_2025.csv` — computed ratios.
- Operating income before impairment and operating expenses excluding impairment are calculated on a locked definition (net interest income + net fee & commission income + net trading/FX gains + other income) so cost-to-income is comparable across banks. Every bank-year reconciles to reported profit before tax.

## Ratios

ROA, ROE, cost-to-income, NPL ratio (as reported), loan-to-deposit, equity ratio, NIM proxy (net interest income ÷ total assets), and PAT growth YoY. Ratios use closing (year-end) balances.

## Key findings (2025)

- **Size ≠ profitability.** Access Holdings maintained the largest asset base throughout the five years (339.5% growth, ₦11.7trn to ₦51.6trn), while GTCO — the smallest by assets — recorded the highest returns on assets and equity (ROA 4.87%, ROE 25.4%). Access Holdings' ROA was 1.44% in 2025.
- **PAT growth split.** Profit after tax growth decreased for most banks in 2025, with First HoldCo's decline the steepest (−79.40%). Access Holdings (+15.70%) and Zenith Bank (+0.74%) were exceptions. A bank can still have relatively strong ROA/ROE while experiencing declining year-on-year profit.
- **Efficiency gap.** For every ₦100 of operating income earned, GTCO incurred approximately ₦27.58 in operating expenses; UBA incurred approximately ₦59.39. Most banks improved in cost efficiency up to 2023–24, followed by deteriorating performance in 2025. GTCO and Zenith Bank maintained the strongest efficiency positions.
- **Risk concentration.** Against the Central Bank of Nigeria's 5% NPL threshold on gross loans, Access Holdings (2.82%) and Zenith Bank (3.80%) sit below it, while GTCO, UBA, and First HoldCo sit on or above it. First HoldCo recorded the highest NPL ratio (12.00%) and also the highest net loan-to-deposit ratio.

## Limitations

1. Balances are closing-year balances, not averages.
2. NPL ratios are reported figures, not computed, and definitions may differ by bank.
3. FX/devaluation gains in 2023–2024 distort profit trends.
4. Access/FirstBank restructured into holdings during the period, affecting comparability.

## Further study

Correlation between loan-to-deposit ratio and NPL ratio.

## Author

Teslim Makinde — Statistics graduate, University of Ibadan. Part of a data science × finance portfolio.
