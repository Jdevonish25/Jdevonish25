# Supreme Ventures Performance Intelligence

**[Public report showcase](https://jdevonish25.github.io/Jdevonish25/power-bi/supreme-ventures/) · [Download interactive PBIX](https://github.com/Jdevonish25/Jdevonish25/raw/refs/heads/main/portfolio/Supreme-Ventures-Performance-Intelligence.pbix) · [Seven-page PDF](https://github.com/Jdevonish25/Jdevonish25/blob/main/portfolio/Supreme-Ventures-Performance-Intelligence.pdf) · [Full project package](https://github.com/Jdevonish25/Jdevonish25/blob/main/portfolio/Supreme-Ventures-Performance-Intelligence-Full-Project.zip)**

![Actual Power BI executive brief](Supreme-Ventures-Performance-Intelligence-overview.png)

An independent Power BI portfolio project by **Julian Devonish**, enhancing a business-performance case study originally prepared for a Business Intelligence Analyst interview assessment. The project extends the presentation into a reproducible analytical workflow and interactive decision-support report. It is not an official Supreme Ventures report, commissioned engagement, or claim of employment with the company.

## Business problem

Supreme Ventures reported higher FY2025 ticket-sales activity and stronger operating cash flow, but operating profit declined. The analysis asks where activity converts into retained income and returns, how one-off comparative effects change the interpretation, and what evidence management would need before approving further spending.

The assessment's four analytical areas—current state, areas of concern, recommendations and future outlook—are reflected in seven report pages. Instructions and submission details in the supplied assessment brief are context only; the original assessment and presentation are not redistributed in this project.

## Report pages and interaction

| Page | Question | Interaction |
| --- | --- | --- |
| Executive Performance Overview | Is growth converting into earnings and cash? | Financial year and comparison-metric dropdowns |
| Profitability & Earnings Quality | Why did Group profit rise while operating earnings fell? | Profit-change driver selection; reported vs selected-adjusted margin |
| Business Segment Performance | Which segments produce income and reportable returns? | Financial year and segment selection |
| Cash Flow, Liquidity & Financial Resilience | How were operating cash inflows used? | Financial year; full cash bridge including opening, FX and closing balances |
| Financial Scenario & Sensitivity Analysis | How sensitive is gross profit to income and margin assumptions? | Independent income-growth and margin-shift inputs |
| Strategic Priorities & Action Plan | What action, owner and internal evidence follow each concern? | Focus-area filter across the proposal and measurement registers |
| Data Sources, Definitions & Methodology | What can the evidence support? | Sources, definitions, defaults and boundaries |

Open the final `.pbix` in a current Power BI Desktop. Use **Ctrl+click** on page-navigation buttons in Desktop edit mode. Financial-year slicers save an explicit FY2025 single selection with Select All disabled. The comparison metric defaults to Gaming income; the scenario defaults to 0% income growth and 0.00 percentage points in gross margin (unchanged baseline). Pages have independent controls. Clear selections by clicking a selected mark again or the visual's blank area. Scenario inputs are assumptions, not approved targets or forecasts.

## Evidence and findings

The primary financial source is the [SVL 2025 Annual Report published through the Jamaica Stock Exchange](https://cdn.jamstockex.com/pd/2026/04/Supreme-Ventures-Limited-SVL-2025-Annual-Report.pdf). The report contains FY2024 comparatives. Audited financial observations retain their printed source page; PDF physical page is printed page plus two. Values are converted from J$000 to J$ million exactly once. Management's ticket-sales chart is rounded to J$m and is labelled separately.

- Gaming Income increased from **J$52,668.8m to J$54,497.4m**, approximately **3.5%**. Gross ticket sales increased approximately **7.3%**, but measure a different activity base.
- Operating profit fell **6.7%**, from **J$3,559.6m to J$3,321.4m**. Lower net finance and tax expense offset that decline, bringing Group net profit to **J$1,800.6m**, up **1.4%**.
- Reported gross margin moved from **23.44% to 22.34%**. Removing only the **J$451m FY2024 net lottery-tax benefit** gives a selected-adjusted FY2024 comparison of **22.58%**. This is a limited adjustment, not full normalisation or a causal attribution to promotions.
- Lottery supplied **69.8% of positive reportable segment results** in FY2025. Sports Betting's result grew **44.9%**; PIN Codes' result-to-income margin was **2.75%**. Unallocated activities and shared costs remain visible as a negative result.
- Operating cash flow rose to **J$2,791.8m**. After **J$874.9m cash capex** and **J$1,943.8m distributions**, the selected residual was **−J$26.8m**, before lease principal and other cash flows. This residual is not the full change in cash.
- The current ratio improved from **0.67x to 0.91x**, while current liabilities still exceeded current assets. The report describes a waiver for certain covenants on one facility; the dashboard does not infer compliance headroom for all borrowing.
- At unchanged FY2025 income, a **+0.50pp margin shift** mathematically adds **J$272.5m gross profit**. This is a sensitivity, not a forecast, promised saving or approved target.

## End-to-end analytical workflow

1. **Frame:** map the interview presentation's concerns to explicit business questions, definitions and proposed decisions.
2. **Acquire:** retain the public annual report and its SHA-256 hash; preserve the reviewed source snapshot date.
3. **Prepare:** Python extracts text for validation and creates typed financial, segment, direct-cost and proposal datasets. Source values are curated from the published tables, with automated value-presence checks against the correct pages.
4. **Validate:** check unique grain, profit identities, segment-income totals, direct-cost totals, profit-change bridge, full cash-flow bridge, and the balance-sheet cash/overdraft reconciliation.
5. **Model:** Power Query imports self-contained tables. DAX explicitly selects period and metric, separating audited facts, management-reported activity and analyst assumptions. Segment and cost tables retain their natural year/category grain.
6. **Analyse:** ratios, year-over-year changes, limited comparative adjustment, profit drivers, segment economics and cash commitments.
7. **Communicate:** seven native Power BI pages with consistent green, lime and gold styling inspired by the published brand palette, readable unit labels and interpretation notes.
8. **Act:** proposal register links priorities, owners, phases, proposed KPIs and required internal data. No operational achievements are claimed without records.

## Files and reproduction

- `prepare.py`: source-value checks, typed CSVs, financial reconciliations and source register.
- `financial.csv`, `segments.csv`, `direct-costs.csv`: historical observations with year and printed report page.
- `actions.csv`: analyst proposals and required internal evidence, clearly separated from actual results.
- `build.py`, `pbi_helpers.py`: generate the native Power BI project, embedded Power Query data and DAX.
- `Supreme Ventures Intelligence/`: editable `.pbip`, PBIR report and TMSL semantic-model definitions.
- `measures.json`: reviewable DAX measure definitions.
- `validate.py`, `validation.json`: arithmetic, source-hash, schema and layout checks.
- `analysis.sql`, `analyse_sql.py`, `sql-results.json`: SQL aggregation and reconciliation examples against the same curated observations.
- `DATA_DICTIONARY.md`: grain, units, types, evidence classification and calculation contracts.
- `requirements.txt`: Python dependencies.

Install the requirements, then run `python fetch_source.py`, `python prepare.py`, `python analyse_sql.py` and `python build.py` from this directory. The source downloader checks the reviewed snapshot hash; the third-party annual report is linked rather than redistributed in the ZIP. For JSON-schema validation, use the included Microsoft schemas under `schemas/fabric/` or obtain the official [Microsoft Fabric JSON schemas](https://github.com/microsoft/json-schemas/tree/main/fabric), preserving their directory structure, then run `python validate.py`. The authoring environment can also reuse the schema cache from the adjacent cost-of-living project. Native Power BI refresh, visual checks, PBIX save and PDF export are the final steps after rebuilding. The PBIX embeds the data and needs no source credentials or local file paths.

## Interpretation limits

This is a static FY2025 study with FY2024 comparatives, reviewed 8 December 2026—not a 2026 trading assessment. No monthly observations, transaction records, customer data, site-level returns, covenant buffers or outage logs are manufactured. Lost ticket sales of J$4bn are a management estimate, not audited realised revenue or recoverable profit. Receivables growth does not prove overdue balances. Sports Betting is a broad reportable segment. Fixed-odds income is already net of prizes, so those prizes must not be deducted twice. Group net profit differs from profit attributable to shareholders. Annual cash generation does not substitute for a 13-week cash forecast.

The roadmap and base/upside/downside narratives remain analyst proposals, dependent on permissions, budgets, internal data, financial review and relevant operational safeguards. No investment recommendation or gambling strategy is provided.

## Release 2.0 — executive clarity and usability

Rebuilt at 1600 × 900 with a light executive theme, six executive KPIs with historical context, dynamic period and takeaway, complete endpoint-and-movement bridges, direct-cost change analysis, segment reconciliation, liquidity snapshot, analyst-defined cash commitment coverage, zero-change scenario defaults and an independent two-variable sensitivity matrix. Native page navigation and reset bookmarks are included. The evidence register is filterable and links to the official report.

The bridge visuals deliberately show endpoint balances and signed movement bars: endpoints are not additional movements. Intermediate profit drivers equal the change between endpoints; opening cash plus movements including FX equals closing cash. Currency is J$m unless explicitly J$B. No monthly data or unsupported operational outcomes are introduced.

The semantic model remains intentionally disconnected: DAX chooses year/metric; segment measures respect marks; historical Group totals remain unaffected; scenario axes are independent of controls. Fact columns use summarizeBy none. Measures have display folders. Income assumptions range −10% to +10%, step 0.5%; margin assumptions −2pp to +2pp, step 0.25pp. Both default to zero. FY2024 growth is unavailable without FY2023 evidence.

The full-precision selected-adjusted margin movement rounds to **−0.25pp** (22.58% comparative versus 22.34% current after display rounding). The report uses unrounded underlying values.

## Public viewing

The public showcase displays actual native Power BI exports and links to the report, PDF and reproducible project. It is a static gallery. Interactive filtering and scenarios are available in the PBIX through Power BI Desktop. A Power BI service embed has not been published.
