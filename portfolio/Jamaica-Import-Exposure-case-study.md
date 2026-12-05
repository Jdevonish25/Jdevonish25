# Jamaica Import Exposure

**[Explore the Tableau dashboard](https://public.tableau.com/app/profile/jul.dev/viz/JamaicaImportExposure/01ImportBrief)** · [Workbook](Jamaica%20Import%20Exposure.twbx) · [Data, source responses and Python](Jamaica-Import-Exposure-source.zip)

![Actual published dashboard](Jamaica-Import-Exposure-overview.png)

## Business question

What does Jamaica import, which countries supply it, and where is sourcing concentrated? This independent portfolio project turns annual official merchandise-trade data into an executive brief, a product-and-origin explorer and a transparent sensitivity exercise. It demonstrates procurement, supply-chain and financial analysis without claiming to predict shortages.

## Views and interaction

1. **Import Brief:** national import bill, merchandise deficit, top-three origin concentration and mineral-fuel share. A year selector updates the indicators, top-ten origins and import/export history.
2. **Supplier Exposure:** selected-year top-ten HS chapters alongside the latest-year largest-supplier shares for the ten largest import chapters. The fixed 2025 scope is explicit on the exposure chart.
3. **Scenario Lab:** select a major HS chapter and a 0–30% hypothetical import-price increase. Inspect the baseline, incremental cost, revised bill, leading suppliers and chapter history. This is arithmetic sensitivity, not a forecast.
4. **Data Guide:** sources, units, denominators, calculations, controls and limits.

## What the latest data shows

For 2025, the downloaded UN Comtrade snapshot reports:

- Goods imports: **US$7.52 billion**.
- Goods exports: **US$1.65 billion**.
- Merchandise deficit, imports minus exports: **US$5.87 billion**.
- Three largest supplying origins: **USA, China, Brazil**, together **54.8%** of imports.
- Mineral fuels and oils, HS 27: **23.3%** of the import bill.

These observations identify areas for further sourcing research. Concentration alone cannot establish supply risk, available substitutes, inventories or causation. Changes in nominal trade value combine price, quantity and composition effects.

## Data and provenance

- **Provider:** [United Nations Comtrade](https://comtrade.un.org/en/api-docs); reporter Jamaica, code **388**.
- **Access:** public preview API, annual goods / HS classification. Every response is retained and checked to be below its 500-record cap; this is not an unverified sample of the first 500 rows.
- **Coverage:** annual **2015–2025**; 3,180 analytical rows. National totals, full world-partner HS two-digit chapter distributions and all reported supplying origins are retained for each year. Bilateral chapter distributions cover the ten largest import chapters in 2025.
- **Source snapshot:** 4 December 2026. This is a reproducible historical snapshot, not a live update feed.
- **Currency:** nominal current US dollars. Imports are CIF; exports FOB. The chart axes display millions. No JMD conversion, inflation adjustment, quantities or services are included.
- **Classification:** HS as reported; source classification codes are retained in raw responses. HS revisions can affect comparability; no claim of a perfectly constant product basket is made.
- `sources.json` records request URLs, file names and SHA-256 hashes. `quality-checks.json` retains annual reconciliation residuals. `validation.json` lists the checks performed.
- Country/area and HS chapter labels come from the official Comtrade reference lists. Short chart labels are editorial abbreviations; full descriptions are available on hover.

## Modeling and calculations

The tidy extract separates **Imports, Exports, Deficit, Product, Partner, Exposure and Supplier** fact types. Each worksheet filters to its intended grain. World totals, chapter totals and bilateral records are never summed together as if they were distinct trade flows.

| Measure | Definition |
| --- | --- |
| Merchandise deficit | World imports − world exports; positive is a deficit |
| Origin share | Imports from one origin / world imports |
| Top-three origin share | Sum of the three largest origin import values / world imports |
| Chapter share | World imports for an HS chapter / total world imports |
| Largest chapter supplier share | Largest bilateral chapter import value / world chapter imports |
| HHI | Sum of squared bilateral origin shares × 10,000, within a chapter |
| Scenario extra cost | Selected 2025 chapter import bill × assumed percentage rise |
| Scenario revised bill | Selected 2025 chapter import bill + extra cost |

The scenario fixes quantities, sourcing and exchange rates. It excludes substitution, tariffs, insurance changes, supplier responses and downstream pass-through. It is neither a cost-of-living estimate nor a lending or investment recommendation. Import exposure is not domestic import dependence: production, exports, inventories and substitution also matter.

## Engineering and quality assurance

Python downloads and caches source responses, checks preview completeness, reshapes facts, computes shares, validates identities and creates an embedded Tableau Hyper extract. National chapter and partner totals must reconcile to the world total within 0.1%; actual residuals are retained. All ten detailed chapter distributions are similarly reconciled. Validation also checks unique fact keys, Jamaica-only reporter scope, 70 scenario arithmetic cases, source hashes, workbook ZIP/XML structure and dashboard bounds.

The four 1440 × 810 Tableau dashboards use native worksheets, parameters and navigation. Aggregate-safe tooltips avoid ambiguous asterisk placeholders. Color separates import and export trends; labels specify periods, currencies and fixed-versus-selectable views. Screenshots in this case study are taken from the actual published workbook.

## Reproduce

Extract the source ZIP. With Python, `requests` and the official `tableauhyperapi` package installed, run:

```text
python prepare.py
python build.py
python validate.py
```

`prepare.py` reuses cached raw JSON for the documented snapshot. To refresh, archive the cache and fetch again; then review available years, classification changes and all labels before publishing. `build.py` also recognizes the local bundled runtime used during development; standard installations can import `tableauhyperapi` directly.

**Author:** Julian Devonish. Independent portfolio analysis; no affiliation with or endorsement by the United Nations or Jamaican statistical authorities.
