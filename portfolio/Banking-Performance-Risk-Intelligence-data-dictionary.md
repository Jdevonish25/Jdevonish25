# Data dictionary

Grain: one US bank charter × quarter end. No customer records. 207 records, nine banks, 23 periods. Financial source fields use USD thousands unless explicitly ratios.

| Field | Meaning | Unit / calculation |
| --- | --- | --- |
| CERT | FDIC certificate identifier | Integer, stable bank-charter key |
| REPDTE | Report date | YYYYMMDD |
| NAME / Bank | Published legal name / display alias | Text |
| ASSET | Total assets | USD thousands |
| DEP | Total deposits | USD thousands |
| LNLSGR / LNLSNET | Gross / net loans and leases | USD thousands |
| LNRE / LNCI / LNCON | Real estate / commercial & industrial / consumer loans | USD thousands |
| OtherLoans | Gross less the three categories above | Residual USD thousands; reconciles loan mix |
| NCLNLS | Noncurrent loans and leases | USD thousands |
| NCLNLSR | Published noncurrent loan ratio | FDIC percentage points; denominator LNLSGRJ |
| NTLNLSR | Net charge-offs / average loans | FDIC annualized/YTD percentage points |
| NIMY | Net interest margin | FDIC annualized/YTD percentage points |
| ROA | Return on average assets | FDIC annualized/YTD percentage points; source column renamed Source ROA in model |
| EEFFR | Efficiency ratio | FDIC percentage points |
| RBC1AAJ | Tier 1 leverage ratio | FDIC percentage points |
| EQ | Equity capital | USD thousands; retained source field |
| INTINC / EINTEXP | Interest income / expense | Source income fields; retained but not presented as standalone quarterly flows |

Balance KPIs divide source by 1,000,000 for US$bn. Ratios divide source by 100. Change in ratio × 10,000 yields basis points. YoY balance growth uses same quarter one year earlier; missing comparison is N/A. Peer medians exclude focus bank and are equal weighted. Scenario credit ratio uses unadjusted LNLSGR and is explicitly separate from NCLNLSR. See the official cached YAML dictionary for formula metadata.

Model: wide Bank fact table plus disconnected Focus, Period, Metric, Loan mix, Deposit stress, Credit stress and Guide tables. Disconnection is intentional: measures specify context and prevent a focus-bank control from collapsing the peer cohort. All imported columns disable automatic summarization. Scenario assumptions never overwrite historical facts.
