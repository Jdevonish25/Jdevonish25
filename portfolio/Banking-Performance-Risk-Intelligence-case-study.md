# Banking Performance & Risk Intelligence

**[Public showcase](https://jdevonish25.github.io/Jdevonish25/power-bi/banking-intelligence/) · [Interactive PBIX](https://github.com/Jdevonish25/Jdevonish25/raw/refs/heads/main/portfolio/Banking-Performance-Risk-Intelligence.pbix) · [Six-page PDF](https://github.com/Jdevonish25/Jdevonish25/raw/refs/heads/main/portfolio/Banking-Performance-Risk-Intelligence.pdf) · [Full project](https://github.com/Jdevonish25/Jdevonish25/raw/refs/heads/main/portfolio/Banking-Performance-Risk-Intelligence-Full-Project.zip)**

![Executive Banking Pulse](Banking-Performance-Risk-Intelligence-overview.png)

An independent end-to-end Power BI portfolio project by **Julian Devonish**, showing the reporting and analytical work a bank analyst could perform across funding, credit quality, profitability and peer context. This is a public-data demonstration, not employment with any bank or a confidential client engagement.

## Business decisions supported

- Is the deposit franchise keeping pace with lending growth?
- Is the reported credit-quality trend deteriorating, and how does it compare with other selected banks?
- How do net interest margin, return on assets, cost efficiency and leverage differ across banks?
- What questions would an illustrative deposit outflow or migration into noncurrent status raise?

## Data scope

**207 genuine FDIC bank-quarter records**, covering **nine selected US bank charters × 23 quarters**, from **2021 Q1 through 2026 Q3**. Retrieved **10 December 2026**. The cohort includes PNC, U.S. Bank, Truist, Citizens, Fifth Third, Regions, Huntington, KeyBank and Manufacturers & Traders Trust (M&T). These are bank-charter filings, not holding-company consolidated financials. The cohort is deliberately selected for a manageable comparative demonstration; it is not a market census, official FDIC peer group or representative sample.

Source: [FDIC BankFind API documentation](https://api.fdic.gov/banks/docs/) and its [official financial field dictionary](https://api.fdic.gov/banks/docs/risview_properties.yaml). The exact request URL, source index timestamp and SHA-256 are preserved in `sources.json`; the JSON response is included for reproducibility. No customer information or synthetic financial observations are used.

## Report pages

| Page | Purpose | Native interactions |
| --- | --- | --- |
| Executive pulse | Deposit franchise, lending, margin and credit context | Bank and quarter selectors, historical trends and peer table |
| Funding & growth | Balance-sheet scale, YoY funding growth and loan/deposit structure | Bank, quarter and peer comparison |
| Credit watch | Noncurrent exposure, charge-offs, loan mix and change | Bank/quarter, loan category marks and historical chart |
| Peer workbench | ROA, efficiency, leverage and same-quarter peer context | Bank/quarter, selectable trend metric and cohort matrix |
| Stress lens | Deposit outflow and performing-loan migration sensitivity | Independent assumptions, zero baseline and peer funding-gap view |
| Data guide | Definitions, limitations and reproducible workflow | Native page navigation |

The saved default is PNC at 2026 Q3, with zero scenario assumptions. Each analytical page has independent controls and a reset bookmark. In Desktop edit mode, use Ctrl+click to activate navigation/reset buttons. Historical lines end at the selected quarter. Peer charts deliberately retain the full selected cohort rather than being reduced to the focus bank.

## Analytical contracts

- Monetary source fields are **USD thousands**. Divide by **1,000,000** for US$ billion or **1,000** for US$ million. These values are not Jamaican dollars.
- FDIC ratio fields are percentage-point values; the semantic model divides by 100 and applies percentage formatting. Ratios are not summed across banks or quarters.
- Published NIM, ROA and net charge-off ratios use FDIC annualized/YTD conventions. They are not standalone-quarter income metrics.
- Gross loans/deposits is an analyst-defined funding-structure ratio, not a liquidity coverage ratio or regulatory limit.
- The noncurrent-loan ratio `NCLNLSR` uses the FDIC adjusted gross-loan denominator `LNLSGRJ`. The scenario's simple noncurrent/gross-loans ratio uses `LNLSGR` and is labelled separately. Zero migration reconciles to this simple baseline, not necessarily the published adjusted ratio.
- Peer medians use the other eight banks, equally weighted, at the same reporting date. They do not establish a best bank or imply a regulatory threshold.
- Year-on-year growth compares the same quarter a year earlier. When that period is outside the dataset, the card shows N/A.
- Real estate, C&I, consumer and residual other loans reconcile exactly to reported gross loans. The real-estate category includes multiple property exposures and is not labelled commercial real estate.

## Scenario limits

Deposit outflow reduces reported deposits by an illustrative percentage. The positive loan/deposit funding gap is `max(0, gross loans − stressed deposits)`. It ignores cash, securities, wholesale funding, collateral, timing and management responses; it is not an estimate of a bank run or a regulatory liquidity assessment.

Performing-loan migration adds an assumed basis-point proportion of the performing gross loan balance to noncurrent exposure, capped at gross loans. It is a balance reclassification sensitivity, not a default prediction, credit-loss estimate, provisioning calculation or probability-weighted forecast. Zero inputs reproduce the historical scenario baseline.

## Reporting interpretation

The default PNC snapshot shows US$472.54bn deposits and a gross loan/deposit ratio of approximately 80.8%. Its published noncurrent ratio is about 0.76%. These figures frame investigation rather than action: product mix, acquisitions, charter transfers, policy changes and reporting definitions can explain differences. Deposit or loan growth is not necessarily organic.

A bank analyst would use the report to identify questions, validate material movements and request internal product, vintage, customer, campaign and cost information. The project does not invent such internal detail. No solvency, investment or customer-level lending decision is made.

## Reproduction and technical work

1. Run `python prepare.py` to verify the cached source hash, panel completeness, unique grain, loan reconciliation and balance-sheet relationships, then reproduce the SQLite peer analysis.
2. Run `python build.py` to generate the editable PBIP, PBIR, embedded Power Query tables and explicit DAX measures.
3. Open `Banking Intelligence/Banking Intelligence.pbip` in Power BI Desktop; refresh the embedded tables, verify interactions, save as PBIX and export the six-page PDF.
4. Review the native exports and run the schema/layout and financial checks before publication.

The model intentionally uses disconnected bank, reporting-period, metric and scenario parameter tables. Explicit DAX controls focus-bank values and same-quarter comparisons. All imported columns use `summarizeBy: none`; measures are organized into display folders. The PBIX embeds the data and requires no credentials or local data paths.

The public gallery shows actual Power BI exports. It is a static showcase; filters operate in the downloadable PBIX in Power BI Desktop. No Power BI Service public embed is claimed.
