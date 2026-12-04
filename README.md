# DPCI-2026.4 — U.S. Dental Price Cost Index (inputs and results)

State-level (50 states + District of Columbia) cost multiplier for dental care, with every input used to compute it.
Model: DPCI-2026.4 ("Balanced Operatory Model"), last recalibrated 2026-09-28.
Methodology: https://dentalcostscalculator.com/methodology — Changelog: https://dentalcostscalculator.com/methodology/changelog — Data page: https://dentalcostscalculator.com/data

## Files
| File | Contents |
|---|---|
| `dpci_2026_4_inputs.csv` | 51 rows x 21 columns: inputs, raw index, final multiplier, rank |
| `data_dictionary.csv` | Type, unit, definition and source for every column |
| `CITATION.cff` | Machine-readable citation |

## Method in brief
`dpci_raw = 0.25*(RPP_all/100) + 0.25*(RPP_housing/100) + 0.30*mean(DA_wage/US_DA_wage, HYG_wage/US_HYG_wage) + 0.20*(DDUI/DDUI_US)`
`dpci_final = dpci_raw / mean(dpci_raw over the 51 jurisdictions)`, so the 51-jurisdiction mean is 1.0000.
Rank 1 = highest dpci_final.

## Sources
BEA Regional Price Parities (SARPP, 2024), BEA personal consumption expenditures by state (SAPCE2, 2024), BLS OEWS May 2025 state estimates.

## Known limitations
- Kansas: BLS suppressed May 2025 dental assistant and hygienist wages; May 2024 values are carried forward (not imputed).
- The RPP housing/rents series is a regional price proxy, not a measurement of dental-office rent.
- DDUI uses total health-care spending per capita as a demand proxy; it is not dental-specific.
- dpci_final is rounded to four decimals. For IL, OH and PA the published value is 0.0001 lower than direct rounding of dpci_raw / 0.97117536; this makes the 51 published values sum to exactly 51.0000 (direct rounding sums to 51.0003). Ranks are unaffected.
- Values are model estimates, not price quotes.

## License
Creative Commons Attribution 4.0 International (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/

## How to cite
Ayub, R. (2026). *U.S. Dental Price Cost Index (DPCI) by State (Dataset, Model DPCI-2026.4)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24845403  <!-- replace after publishing -->
