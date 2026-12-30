# Portfolio engineering roadmap — 2026-12-30

Scope: all 16 repositories returned by the connected Avi0790 GitHub account. This is a living **initial desk audit**, not a completed security or runtime audit. Inspected default-branch file inventories and README files, plus the three latest commits and open-issue search for every nonempty repository (returned no open issues). Source-level inspection and execution proceed repository by repository. Scores below are provisional, not verified production quality.

Scoring rubric (100): functionality 20, business relevance 15, implementation 15, accuracy 15, usability 10, testing 10, documentation 10, deployment 5. Targets are objectives, not achieved scores.

| Repository | Classification / role | Initial desk score | Target | Evidence and priority change | Effort | Status |
|---|---|---:|---:|---|---|---|
| borrowing-base-model | Flagship finance analytics | 68 | 85 | Excel certificate, synthetic AR/inventory, formulas; no automated tests or dependency manifest; independent reconciliation and scenarios | M | [PR #1](https://github.com/Avi0790/borrowing-base-model/pull/1) |
| AskSQL | Flagship analytics engineering | 80 | 90 | Local spreadsheet SQL, model/referee, benchmarks and browser tests; verify date semantics and unsupported questions, reproducibility/CI | L | [PR #3](https://github.com/Avi0790/AskSQL/pull/3) |
| forecast-exception-triage | Flagship operations analytics | 81 | 90 | Cached/offline data and multiple providers, Azure/Databricks docs, tests; verify deterministic scoring, error paths and scenario value | M | [PR #2](https://github.com/Avi0790/forecast-exception-triage/pull/2) |
| enrollment-crm | Flagship business systems | 81 | 90 | Salesforce/Apex, Flask, SQLite, Power BI and UAT; review privacy, data lifecycle and reproducible demo | M | Queued |
| checkout-ab-test-analysis | Strong data analysis | 80 | 88 | Synthetic experiment, SQL, Tableau, reported lift, CI; verify inference/guardrails and decision thresholds | M | Queued |
| saas-churn-cohort-analysis | Strong BI | 80 | 88 | SQL cohorts, Power BI source and confounding check; review censoring, KPI definitions and repeatable refresh | M | Queued |
| supply-chain-demand-forecasting | Strong analytics | 80 | 88 | Prophet baseline, retail data backtest, Excel and tests; verify time split, stock assumptions and calibration | M | Queued |
| ad-home-lab | Strong systems | 75 | 86 | Azure/Bicep, PowerShell, Pester; audit least privilege, dry-run and lifecycle controls without provisioning | M | Queued |
| safe-circle | Strong engineering | 78 | 88 | Extensive mobile/web/backend and migrations; prioritize consent, authorization and retention regression tests | L | Queued |
| epl-match-prediction | Strong ML learning | 76 | 84 | Time-separated test, baseline and bookmaker comparison; verify leakage/calibration, distinguish selection and test | M | Queued |
| daymark-campus-planner | Strong engineering | 79 | 86 | Expo, REST/GraphQL, accessibility tests, demo; test scheduling conflicts/offline behavior | M | Queued |
| soul-trend | Strong app | 73 | 84 | Django catalog and payment integrations; test order/payment integrity, do not incur charges | L | Queued |
| -World-Cup-2026-AI-Predictor | Requires improvement | 55 | 75 | Streamlit, Firebase, model artifacts; no visible test suite, verify data lineage and dated predictions | L | Queued |
| Avi0790.github.io | Portfolio integration | 45 | 80 | Static index and headshot only, no README/test config; verify links and real portfolio source before changing | M | Queued |
| Avi0790 | Profile integration | 65 | 85 | Existing project table and technology list; prioritize validated work and accurate degree status | S | [PR #2](https://github.com/Avi0790/Avi0790/pull/2) |
| README.md | Empty / redundant | 0 | N/A | Git tree returns 409 empty; preserve repository, no deletion or visibility change | S | No implementation |

Priority order: borrowing-base-model → AskSQL → forecast-exception-triage → enrollment-crm → checkout A/B → SaaS churn → supply chain → AD lab → remaining apps/ML → portfolio synchronization. Provisional six pins: AskSQL, forecast-exception-triage, borrowing-base-model, enrollment-crm, checkout-ab-test-analysis, saas-churn-cohort-analysis. Consider supply-chain-demand-forecasting for a supply-chain application.

## Verification ledger
- Baseline of borrowing-base-model: generator and workbook builder executed locally using Python 3.12 and openpyxl 3.1.5; output reported 169 invoices and 48 SKUs; Excel calculation engine not available. Other repository scores are desk estimates only.
- No live demo, hosted credentials, paid service, or production deployment was exercised. Full dependency/security reviews, local test execution, and rendered UI checks remain pending.
- Work on dedicated branches; no force-push, default branch merge, renaming, deletion, or production deployment.

## Resume handoff
Before beginning the next repo, read its README and key source/tests at the current commit, capture baseline, identify one high-value defect or missing capability, implement on an improvement branch, test, record exact commands and observed results, then update this ledger. Do not claim reported README metrics or historical CI runs were independently reproduced until they are.

## Implementation record

The linked changes are on review branches. Scores above reflect the initial assessment.

### borrowing-base-model (initial 68, provisional post-change 80)
- Independent Decimal-based scenario calculator, preserving original Excel workbook; input validation, exclusion precedence, post-contra concentration cap, facility/inventory ceilings, optional separate GL reconciliation.
- Baseline generator and workbook builder ran; 169 invoices / 48 SKUs. All 12 new standard-library tests passed with Python 3.12.16.
- Independently reproduced $3,280,471.53675 borrowing base and $130,471.53675 excess availability. Loan stress of $3.2M gives -$69,528.46325. These are synthetic calculations, not real lending advice.
- GitHub Actions passed on the review branch. Existing workbook formulas were not evaluated in Excel; documented aging-bucket issue if cutoff changes. No workbook binary replaced.
- Resume talking point after merge: built a synthetic asset-based lending certificate and independent scenario/reconciliation validation; ask how each exclusion is ordered and why GL reconciliation is independent.

### AskSQL (initial 80, provisional post-change 85)
- Reproduced silent data correctness bug: stripping multiple spaces from quoted values could select a different category (99 vs intended 62, or 99 vs intended 10 in a month filter).
- Introduced shared grammar-space normalization preserving literal text in direct, adapted and model planner paths. Three regression tests demonstrated wrong answers and one demonstrated altered canonical query before the fix.
- Existing 56 JS tests passed on original snapshot; all 62 passed after fix on Node v24.24.0, including SQLite query execution on independently constructed tables. Rebuilt offline page and verified build --check; original reconstructed page SHA matched GitHub tree.
- GitHub Actions passed for the JS tests and offline build check. Browser rendering remains unverified.
- Resume talking point after merge: developed a browser-local natural-language SQL interface, identified a data-integrity defect, and verified a regression fix against independent SQL and 62 automated JS tests.

### Forecast exception triage

A duplicate pricing row increased the sample from 26 to 27 rows. The change validates SKU identity and pricing before joining, and enforces a one-to-one merge. The current ranking method requires nonnegative margin. Below-cost pricing needs separate handling before it can be ranked.

Seven new regression tests passed locally. Both offline and cached runs preserved 26 SKUs, eight flags and $95,312 in simulated exposure. The cached run passed `--fail-on-check`. The GitHub Actions tests job passed.

### Profile
- Proposed README focuses on the six strongest analyst projects with accurate capabilities already present in the current default branches, adds professional portfolio link, preserves attribution for enterprise internship work.
- No actual pins or website production changes were made. Verify the portfolio site source: Avi0790.github.io currently contains only an older static portfolio; the custom domain source was not established.
