# Jamaica Cost of Living & Purchasing Power | Power BI

**[Public report showcase](https://jdevonish25.github.io/Jdevonish25/power-bi/jamaica-cost-of-living/) · [Download Power BI report](https://github.com/Jdevonish25/Jdevonish25/raw/refs/heads/main/portfolio/Jamaica-Cost-of-Living.pbix) · [View all five pages (PDF)](https://github.com/Jdevonish25/Jdevonish25/blob/main/portfolio/Jamaica-Cost-of-Living.pdf) · [Source package](https://github.com/Jdevonish25/Jdevonish25/blob/main/portfolio/Jamaica-Cost-of-Living-source.zip)**

![Power BI price brief](Jamaica-Cost-of-Living-overview.png)

## The business question
How have Jamaican consumer prices changed, which categories show the largest increases, and how much would a fixed household budget need to rise to retain its reference purchasing power?

This five-page native Power BI report translates official CPI data into an executive brief, category and regional comparisons, and an illustrative budget scenario. It demonstrates source reconciliation, Python data preparation, Power Query ingestion, DAX measures, interaction design and documented interpretation.

## Evidence and scope
- **Producer:** Statistical Institute of Jamaica (STATIN); distributed through the [Bank of Jamaica CPI tables](https://boj.org.jm/statistics/real-sector/consumer-price-indices/).
- **Snapshot:** 7 December 2026. Latest observation: October 2026. This is a fixed snapshot, not an automatically refreshed feed.
- **Coverage:** All Jamaica, January 2020–October 2026; Kingston Metropolitan Area, Other Urban and Rural, April 2020–October 2026.
- **Grain:** one monthly index per region and category; 4,466 observations across 14 categories, including the all-items aggregate.
- **Consistent base:** December 2019 = 100. The older CDMS Linked / 2006-base sheets are deliberately excluded.

## Findings in the latest national snapshot
Annual inflation is **8.2%**, while the monthly price change is **0.3%**. The all-items index is **156.4**, implying a **56.4%** increase since December 2019. A nominal J$10,000 has about **J$6,395** in December 2019 purchasing power.

Transport shows the largest annual category change (**15.0%**), followed by food and non-alcoholic beverages (**10.9%**). This does not establish which category contributed most to total inflation: contribution analysis requires appropriate official basket weights.

The fixed-basket scenario estimates that an illustrative **J$50,000 April 2020 budget** would require about **J$75,373 in October 2026**, an additional **J$25,373**. Budget amounts and income changes are user assumptions; the underlying CPI series are observed official data.

## Explore the report
1. **Price brief:** select a month and region; read the annual and monthly changes separately.
2. **Category lens:** compare cumulative change since the index base and choose a category for its history.
3. **Regional picture:** compare matched inflation rates and price journeys normalized to April 2020.
4. **Purchasing power:** change the April 2020 budget and assumed nominal income growth; compare the implied real change.
5. **Data guide:** review sources, formula definitions, defaults and limitations.

When a slicer shows All, DAX applies documented defaults: latest month, All Jamaica, Food & beverages for category history, J$50,000 baseline budget, and 0% assumed income growth. Page controls are independent. Use single selections and clear chart selections to reset cross-filtering. Ctrl+click navigation buttons in Power BI Desktop edit mode.

## Model and calculations
The imported CPI fact table connects to the Category dimension. Disconnected Period, Region, Focus, Budget and Income tables drive explicit DAX measures, preventing accidental summation of indices or mixing of time periods. All data are embedded in the PBIX; no credentials or absolute source-file paths are required to open it.

| Measure | Definition |
| --- | --- |
| Annual inflation | Current index / index 12 months earlier − 1 |
| Monthly change | Current index / previous-month index − 1 |
| Cumulative price change | Current index / 100 − 1 |
| J$10,000 purchasing power | 10,000 × 100 / current index |
| Fixed basket cost | Assumed April 2020 budget × current index / April 2020 index |
| Illustrative real income change | (1 + assumed nominal income growth) / CPI price ratio − 1 |

Missing lag periods remain blank. Scenario results before April 2020 remain blank. Price indices are never added. Regional CPI cannot show which region is absolutely cheapest; national CPI is an aggregate, not a fourth local region. Actual household costs differ with spending patterns and substitution.

## Validation and reproducibility
The package includes original source workbooks and SHA-256 hashes, typed CSV, transformation and report-building scripts, 29 DAX measures, and validation results. Checks cover unique grain, valid positive indices, source hashes, price-change and purchasing-power identities, scenario arithmetic, all five page bounds, and official Microsoft PBIR JSON schemas. The latest headline index and monthly rate were cross-checked against STATIN's October 2026 bulletin. All five exported pages were visually reviewed; native page navigation, category selection and an income-assumption change were exercised in Power BI Desktop.

Open the PBIX in a recent Power BI Desktop. Alternatively unzip the source package and open `Jamaica Cost of Living/Jamaica Cost of Living.pbip`; refresh if prompted. The project uses documented PBIP/PBIR structures and a TMSL semantic model. Python dependencies are listed in `requirements.txt`; schema validation also requires the Microsoft schemas described in `README.md`.

## Public access
The public showcase provides actual Power BI exports and report/source downloads without requiring a Microsoft account. It is a **static report gallery**, not an interactive Power BI service embed. Interactive filtering is available in the downloadable PBIX. A Power BI Publish to web embed can be added when an eligible account and tenant permit it.

Independent portfolio analysis by Julian Devonish. No endorsement by STATIN or BOJ is implied.
