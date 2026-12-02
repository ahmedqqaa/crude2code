# U.S. Crude Oil Import Investigation & Margin Analysis

**Crude2Code | Phase 2: Screening Task | Investigator**

Documentation, cleaned dataset, valuation model, and investigative analysis of U.S. crude oil import shipments benchmarked against West Texas Intermediate (WTI) spot pricing.

---

## Repository Contents

- **`Ahmed Samir.xlsx`** — Cleaned shipment dataset, calculated valuation metrics, dimensional summaries, audit checks, and action plan across seven worksheets:
  - `Data` — 701 verified shipment records (`A2:L702`) with calculated purchase cost, WTI market value, total margin, and margin per barrel
  - `By_Supplier` — Supplier-country volume and margin breakdown
  - `By_Company` — Importing company volume and net margin breakdown
  - `By_Region` — U.S. import region performance (`Midwest`, `Rocky Mountain`, `West Coast`, `Gulf Coast`, `East Coast`)
  - `By_Year` — Year-over-year comparison (`2024` vs. `2025`)
  - `Cleaning_Log` — Automated data-integrity and reconciliation checks
  - `Problems_and_Solutions` — Quantified margin recovery recommendations
- **`Ahmed Samir report.pdf`** — 4-page summary report covering the data cleaning audit, WTI valuation methodology, charts, investigative findings, and quantified solutions.

---

## Key Portfolio Metrics

| Metric | Value |
| --- | --- |
| Clean Shipments | **701** (from 750 raw records) |
| Total Volume | **177.75M bbl** |
| Total Purchase Cost | **$11.98B** |
| WTI Market Value | **$12.74B** |
| Total Margin vs. WTI | **$769.28M** |
| Weighted Average Margin | **$4.33 / bbl** |

---

## Data Quality Audit & Cleaning Summary

The raw 750-row, 7-column dataset was audited in Excel and reduced to **701 verified shipments** with zero missing values and zero duplicates:

1. **`Report_Month`** — Converted 70 non-standard text dates (e.g., `December 2024`, `Oct 2024`) to `YYYY-MM` format for chronological sorting and monthly `SUMIFS` summaries.
2. **`Region` & `Supplier`** — Removed leading/trailing spaces and standardized casing via `TRIM` and Find & Replace.
3. **`Importer_Company`** — Standardized inconsistent company IDs to lowercase `company_XXX` and trimmed whitespace.
4. **`Quantity Barrels`** — Identified 6 extreme outliers (`11,000–524,000`) entered in barrels rather than kbbl; verified against country output and scaled normal rows by `1,000` to align all shipments to barrels.
5. **`Purchase & Market Price`** — Cleared 8 sentinel `-999` values and removed rows missing purchase or WTI prices.
6. **`Duplicates`** — Removed exact duplicate shipment rows via Excel *Remove Duplicates*.
7. **Reconciliation (`Cleaning_Log`)** — Confirmed 701 populated rows, 0 blank cells in `A2:L702`, 0 negative purchase prices, and exact accounting reconciliation (`Total Market Value − Purchase Cost − Margin = $0`).

---

## Investigative Findings

- **Suppliers:** Canada supplies **79.63M bbl** and generates **$607.5M** (over 80% of total positive margin). Low-price origins such as Ivory Coast (`671k bbl`) lack scale, while 10 OPEC+ and West African suppliers generate over **$107M** in negative margins, led by Saudi Arabia (**-$53.89M**).
- **Importing Companies:** `company_057` leads net margin (**+$132.99M**), whereas three importers—`company_003` (-$18.29M), `company_025` (-$16.26M), and `company_050` (-$11.07M)—account for **-$45.62M** in combined losses.
- **U.S. Regions:** Midwest (**$7.69/bbl**) and Rocky Mountain (**$7.33/bbl**) lead due to discounted Canadian crude, while East Coast earns **$0.32/bbl** ($8.08M on 25.09M bbl).
- **Time (`2024` vs. `2025`):** Total volume declined from **102.45M bbl** in 2024 to **75.30M bbl** in 2025, and total margin fell from **$456.65M** ($4.46/bbl) to **$312.63M** ($4.15/bbl).

---

## Identified Problems & Quantified Solutions

| ID | Issue & Tab | Magnitude | Proposed Solution | Expected Impact |
| --- | --- | --- | --- | --- |
| **P1** | Above-WTI Suppliers & Concentration (`By_Supplier`) | -$107M+ lost across 10 suppliers (Saudi Arabia -$53.9M); 80%+ profit relies on Canada | Shift 25%–40% of discretionary OPEC+/West African volume to Mexico, Brazil, and Guyana; cap spot spreads | **+$29.7M to +$47.5M** margin recovery |
| **P2** | Losses in 3 Importing Companies (`By_Company`) | 3 importers (`003`, `025`, `050`) lose -$45.6M combined | Require pre-trade approval below -$1.00/bbl vs. WTI and set a 30% Western Hemisphere sourcing target | **+$22.8M** recovery (50% loss reduction) |
| **P3** | East Coast Margin Lag (`By_Region`) | $0.32/bbl ($8.08M on 25.1M bbl) vs. $7.69/bbl Midwest (~$100M+ gap) | Diversify East Coast feedstocks toward Guyana/Brazil or rail/barge Canadian crude | **+$50M+** from a +$2.00/bbl margin lift |
