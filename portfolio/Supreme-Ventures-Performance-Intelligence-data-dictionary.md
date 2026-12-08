# Data dictionary and measure contracts

| Table | Grain | Main columns | Classification |
| --- | --- | --- | --- |
| Financial | Year × Metric; 78 observations | Year (integer), Metric (text), Value (J$m), Evidence, ReportPage, Note | Audited actual except management-reported rounded ticket sales |
| Segment | Year × reportable category; 8 observations | Income, Direct, Operating, Result (J$m); ReportPage | Audited segment note; Unallocated included |
| Costs | Year × direct-cost category; 26 observations | Category, Value (J$m), Order, ReportPage | Audited direct-cost note |
| Action | Proposed priority; 4 records | Focus, Owner, Action, KPI, DataNeeded, Evidence, Phase, Status | Analyst proposal, not operational actual |
| Year | One financial-year option | 2024, 2025 | Disconnected report parameter |
| Metric | One executive-comparison metric | Metric label | Disconnected report parameter |
| Margin assumption | One pp shift option | Change pp | Illustrative parameter |
| Income assumption | One nominal-growth option | Growth percent | Illustrative parameter |
| Bridge / Cash flow / Margin view | One presentation category | Label, display order | Disconnected analytical axes |

All currency fact values are J$ million. Published audited inputs are J$000 and are divided by 1,000 on ingestion. Expenditure values are stored as positive amounts in Financial; Investing cash flow, cash movements and FX effects preserve their signed cash-flow presentation. DAX introduces outflow signs explicitly in the cash waterfall. Segment Operating values preserve the FY2024 PIN Codes operating credit. Reported statement dashes representing nil are documented as zero; no missing operational data is filled with zero.

| Measure | Contract |
| --- | --- |
| Gross margin | Gross profit / Total Gaming Income |
| Operating margin | Operating profit / Total Gaming Income |
| Current ratio | Total current assets / total current liabilities |
| Net working capital | Current assets − current liabilities |
| YoY change | FY2025 / FY2024 − 1; selected-year cards are blank for FY2024 where prior-period evidence is absent |
| Selected-adjusted FY2024 margin | (Reported gross profit − J$451m) / FY2024 Gaming Income |
| Positive-result share | Positive selected-segment result / sum of positive reportable segment results; excludes Unallocated losses |
| Segment margin | Reportable segment result / segment income; not Group operating margin |
| Segment-to-operating reconciliation | Sum of all segment results, including Unallocated, + other income + investment-property revaluation gain = Group operating profit |
| Cash capex | Cash PPE additions + cash intangible additions; distinct from segment capex disclosure |
| Selected cash residual | OCF − cash capex − cash distributions; excludes leases and other flows |
| Pre-FX cash waterfall | OCF − cash capex + other investing + net borrowing − distributions − lease principal + share proceeds |
| Closing net cash | Opening net cash + pre-FX movement + FX effect; equals balance-sheet cash − overdraft |
| Scenario income | FY2025 Gaming Income × (1 + assumed growth) |
| Scenario margin | FY2025 reported gross margin + pp shift / 100 |
| Scenario gross profit | Scenario income × scenario margin |
| Incremental gross profit | Scenario gross profit − audited FY2025 gross profit |

Financial and scenario measures use explicit context rather than summing indices, ratios or unrelated metrics. The model intentionally keeps facts and parameter tables separate; no synthetic transaction-level star schema is presented as observed data. Page-local slicers and marks do not create a single shared cross-page selection state.

## Version 2 additions

- Cash commitment coverage = operating cash / (cash capex + distributions), approximately 0.99x in FY2025. Analyst-defined, not a covenant.
- Segment reconciliation = sum of segment results + other income + investment-property gain = Group operating profit, for both years. Source: statement p.90 and segment note pp.143–144.
- Zero scenario = 0% growth, 0.00pp margin shift; exactly reproduces full-precision audited gross profit.
- Independent Income axis and Margin axis feed the sensitivity matrix.
- Definition lookup filters by evidence category without filtering the financial facts.
- Profit/Cash bridge endpoints are balances; intermediate bars are signed movements.
