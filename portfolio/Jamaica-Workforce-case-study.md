# Jamaica Workforce & Opportunity

[Explore the dashboard](https://public.tableau.com/app/profile/jul.dev/viz/JamaicaWorkforceandOpportunity/01WorkforceBrief) · [Download workbook](Jamaica%20Workforce%20and%20Opportunity.twbx) · [Source and validation](Jamaica-Workforce-source.zip)

![Workforce overview](Jamaica-Workforce-overview.png)

## Purpose

How has Jamaica's labour market changed, where are the gaps between women and men, and how much of employment sits in each broad sector? This independent portfolio project demonstrates API extraction, grain-aware modelling, denominator design, validation and Tableau storytelling. It is evidence for further investigation, not a forecast or a list of current vacancies.

## Source and coverage

**240 real annual observations across 15 series, 2010–2025**, retrieved **4 December 2026** from the World Bank World Development Indicators API. The underlying source is **ILO modeled estimates**. API vintage metadata and SHA-256 hashes of all 15 responses are retained in the source manifest. All countries are Jamaica (JAM); no synthetic records or interpolated years were added.

The series cover unemployment, youth unemployment, labour-force participation and employment-to-population for total, female and male groups, plus employment shares in agriculture, industry and services. [World Bank unemployment metadata](https://databank.worldbank.org/metadataglossary/world-development-indicators/series/SL.UEM.TOTL.ZS) explains the modeled-estimate basis. [ILO concepts and definitions](https://ilostat.ilo.org/resources/concepts-and-definitions/) provides additional context. Source attribution: World Bank WDI / International Labour Organization; follow the linked World Bank dataset licence and attribution requirements when reusing.

These modeled annual rates can differ from Jamaica's national quarterly labour-force survey releases. The displayed snapshot is not represented as the latest national quarterly unemployment result. Prior annual observations may be revised in future model vintages.

## Viewer guide

- **Workforce brief:** four selected-year KPIs; total versus youth unemployment history; selected-year employment sector shares; participation by sex; dynamic analytical summary.
- **Gender & opportunity:** female and male unemployment, female youth unemployment and the participation gap, with two historical comparisons.
- **Data & methodology:** source coverage, denominator definitions, calculation rules, controls and limitations.

The selected-year parameter updates cards and bars. Histories end at that year. The first year displays unavailable prior-year comparisons rather than a fabricated zero. The fixed **1440 × 810** layout is designed for desktop full-screen viewing. The earliest-year control and navigation were exercised in Tableau; publication images were inspected separately. Hover details use aggregate-safe year/group fields rather than ambiguous ATTR values.

## Definitions and calculations

| Measure | Numerator / denominator |
|---|---|
| Unemployment | Unemployed / labour force, ages 15+ |
| Youth unemployment | Unemployed / youth labour force, ages 15–24 |
| Participation | Labour force / population, ages 15+ |
| Employment-to-population | Employed / population, ages 15+ |
| Sector share | Employment in the sector / total employment |
| Year-on-year change | Current rate minus previous annual rate, in percentage points |
| Participation gap | Male participation minus female participation, in percentage points |
| Youth / total rate ratio | Youth unemployment rate divided by total unemployment rate |

Sex-specific measures use their respective female or male populations/labour forces. Youth unemployment is **not the share of all young people without a job**; it excludes youth outside the labour force. A youth-to-total ratio compares rates with different age scopes, not the relative number of unemployed people.

Data remain at **Year × Indicator** grain. Percentages are converted from 0–100 source values to 0–1 fractions. Tableau uses MAX for each unique observation or conditional selected-year fact, never sums percentages across groups or years. Female and male rates must not be summed to obtain a total rate. No physical joins multiply observations.

## 2025 annual modeled-estimate findings

- Total unemployment: **3.3%** of the labour force aged 15+; youth unemployment: **10.8%** of the labour force aged 15–24.
- Youth unemployment was approximately **3.3 times** the total rate, using unrounded source values.
- Participation was **63.0% for women** and **76.3% for men**, a **13.3 percentage-point** gap.
- Female unemployment was **4.3%**, compared with **2.4%** for men.
- Services accounted for **68.9%** of employment, industry **17.1%** and agriculture **13.9%**.

These results can guide questions about youth pathways, participation barriers and sector concentration. They do not establish which intervention works or measure hiring demand, wages, productivity, informality, job quality or individual employability.

## Validation and reproducibility

`prepare.py` downloads or reuses cached raw API responses and creates the tidy CSV, source manifest and analysis summary. `build.py` is a standalone native Tableau workbook builder with an embedded Hyper extract. `validate.py` checks 240 unique facts, 15 complete series, 16 years, source hashes, country and modeled-ILO metadata, percentage bounds, all annual sector totals, 225 annual changes, missing-comparison labels, workbook ZIP/XML, dashboard bounds and tooltip definitions.

The source bundle includes raw JSON and all required scripts. Use Python 3 with `requests` and `tableauhyperapi`; run `prepare.py`, `build.py`, then `validate.py`. To request a fresh API vintage, remove the cached raw JSON first and review changed values and metadata before publication. The source manifest's retrieval date describes this published snapshot. No API keys, confidential employer data or individual-level records are included.

## Limitations

No parish detail, salary data, vacancies, individual records, causal estimates or forecasts. All percentages depend on their population scope. Sector totals are validated near 100%, preserving source precision and rounding. The series is a historical annual snapshot, not a live feed. Observed associations do not demonstrate causes, and a low unemployment rate alone does not demonstrate high participation or good job quality.

![Gender and opportunity](Jamaica-Workforce-gender.png)

![Definitions and methodology](Jamaica-Workforce-methodology.png)
