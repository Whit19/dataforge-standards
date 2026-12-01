# AFAS Project — Roadmap
**Living document. Update status and tasks as work completes.**
Last updated: 2026-11-05 (Session 32: Budget Scenario built) / 2026-11-03 (Session 29: Rebalancing agent built, Holdings agent reworked) / 2026-10-01 (Sessions 14-25 detail lives in SessionStarter.md / DecisionLog.md — this file tracks phase-level status only and is due a broader refresh; note Session 22 deregistered `timer_sync.py`/`monthly_sync.py` in favor of a manual `http_monthly_ingest_all` route — bullets below still referencing "monthly sync via monthly_sync.py" describe the sync logic, which is unchanged, not the now-inert automatic timer; Session 25 rewrote both the HSA and Apple Card CSV importers to insert-only — see BestMethods and DecisionLog 2026-10-01)

---

## Project Goal
Serverless financial data pipeline feeding AI agents that recommend:
- Spending habit adjustments (current and future spending needs)
- Portfolio rebalancing based on current market trends
- Holdings strategy based on current and evolving risk tolerance

---

## Phase Summary

| Phase | Description | Status |
|-------|-------------|--------|
| Phase 1 | Plaid ingestion → Azure SQL | ✅ Complete |
| Phase 2 | Enrichment, normalization, schema cleanup | ✅ Complete |
| Phase 3 | Automation, Power BI reporting | ✅ Complete |
| Phase 4 | Accounts/balances, investments/holdings | ✅ Complete (Tom, 2026-11-02) |
| Phase 5 | AI agent layer | 🔄 In Progress |

---

## Phase 1 — Plaid Ingestion ✅ Complete

### 1. Finalize Plaid Transactions Ingestion
- ✅ Full transaction payloads (moved beyond count-only)
- ✅ Pagination via offset/count through total_transactions
- ✅ Basic metadata logging (date range, total, pages fetched)

### 2. Write Transactions to Azure SQL
- ✅ SQL connection via pyodbc
- ✅ Transactions table created (idempotent script)
- ✅ Primary key: Plaid transaction_id
- ✅ Upsert / insert-if-not-exists guard in place

### 3. Wire In CSV Reference Tables
- ✅ merchant_patterns table loaded from CSV
- ✅ category_map table loaded from CSV
- ✅ Keys and indexes confirmed

---

## Phase 2 — Enrichment & Normalization ✅ Complete

### 4. Merchant Normalization
- ✅ merchant_patterns table: SQL LIKE match on merchant_name_raw, ordered by priority ASC
- ✅ Fallback: raw merchant name preserved in merchant_name_raw
- ✅ merchant_normalized column populated
- ✅ 7 duplicate pattern groups removed
- ✅ 139 Dining Out patterns fixed
- ✅ 4 broad patterns tightened

### 5. Category Enrichment
- ✅ category and subcategory columns assigned via enrichment pipeline
- ✅ type column: Income / Expense / Other
- ✅ category_source: plaid / merchant_pattern / historical / manual / bonus_rule
- ✅ category_confidence: all rows set to HIGH
- ✅ category_version column in category_map for future taxonomy versioning
- ✅ Full taxonomy cleanup: 29 categories, 136 subcategories (see AFAS_Category_Taxonomy.md)
- ✅ AMEX / AMEX DF sign flip completed
- ✅ Positive Expense decision framework established
- ✅ Hard Rule #6: Credits / Refunds / Matched Pairs policy

---

## Phase 3 — Automation & Analytics ✅ Complete

### 6. Timer-Based Ingestion
- ✅ timer_sync.py: daily 02:00 UTC timer trigger — multi-institution loop
- ✅ http_ingest.py: manual HTTP trigger retained for testing
- ✅ plaid_sync.py: shared sync module — sign convention fix deployed 2026-06-02
- ✅ Production Plaid tokens live: Chase, Associated Personal, Amex, NWM Tom, NWM Amy
- ✅ Azure Function deployed to Finance-ingest-Tom-v6 (East US 2, Flex Consumption)
- ✅ First production sync: Chase 913 rows, Associated Personal 111 rows, Amex 10 rows
- ✅ Source labels consolidated: ASSOCIATED → ASSOCIATED_PERSONAL, AMEX DF → AMEX
- ✅ Apple Card CSV import script created (import_apple_csv.py in imports\ folder)
- ✅ Apple Card March + April + May 2026 imported (444 rows total)
- ✅ enrich_transactions.py: bonus rule high-value threshold confirmed implemented (ISSUE-005 closed)
- ✅ enrich_transactions.py: retry path bug fixed — removed stale category_normalized parameter
- ✅ Manual review of 46 Uncategorized/VENMO-Review transactions complete (ISSUE-004 closed)
- ✅ ISSUE-043 fully resolved 2026-09-16 — Apple portion (31 rows, script 88) plus the HSA "Normal Distribution" backlog (61 rows, resolved via the CSV's previously-unused Consumer Note column)
- ⏳ Baird Plaid connection failed — Baird support replied 2026-06-15 (expected fix did not resolve issue); second email sent, awaiting response (ISSUE-008)
- ⚠️ 2026-08-01: discovered the deployed Function App had been silently crash-looping for 6+ weeks due to a missing python-dotenv dependency in requirements.txt — all timer-based sync was effectively dead during that window despite appearing operational in some tables. Fixed; see DecisionLog and BestMethods for full detail.

### 7. Power BI Reporting Layer
- ✅ Azure SQL connection established in Power BI (Import mode)
- ✅ All 6 views created and validated (16_powerbi_views.sql)
- ✅ Calendar table (DAX) built with correct sort orders
- ✅ Star schema data model complete
- ✅ Monthly Spend page complete
- ✅ Cash Flow page complete
- ✅ Year Over Year page complete
- ✅ Top Merchants page complete — COALESCE merchant fix applied
- ✅ Transaction Review page complete (added 2026-06-01)
- ✅ Active data issues resolved: reporting gap closed (see Power BI Data Health page), Sports/Clubs confirmed flat YoY, YoY review complete
- ✅ Report published to Power BI Service (My Workspace)
- ✅ Scheduled refresh live: daily 4:00 AM CT
- ✅ vw_top_merchants: COALESCE(merchant_normalized, merchant_name_raw, 'Unknown')
- ✅ vw_transactions_clean: same COALESCE applied
- ✅ Data Health page added (Session 13) — vw_source_freshness + vw_category_health, self-serve per-source freshness/categorization check, conditional formatting flags stale sources and taxonomy drift without needing ad-hoc SQL
- ⚠️ ISSUE-019 opened (Session 13): Monthly Spend page showing Apple-only data for June/July 2026 despite underlying data confirmed current — not yet diagnosed

---

## Phase 4 — Accounts, Balances & Holdings ✅ Complete (2026-11-02)

### 8. Accounts & Balances
- ✅ Phase 4 tables created in Azure
- ✅ accounts table ALTERed: asset_class, display_name, owner, include_in_net_worth added
- ✅ physical_assets seeded: HOUSE-WFB-BELLE, CAR-TSLA-NEBULA, CAR-TSLA-STORM, CAR-TSLA-TRINITY
- ✅ physical_asset_valuations seeded 2026-06-17: house + 3 Teslas (KBB estimates) — see Power BI Net Worth page for current figures
- ✅ insurance_assets + valuations seeded and live: NWM-TOM, NWM-AMY cash values both populated — see Power BI Net Worth page for current figures
- ✅ NWM Plaid tokens live — cash value syncs monthly via monthly_sync.py
- ✅ liabilities seeded: Rocket Mortgage, US Bank LOC
- ✅ Rocket Mortgage confirmed unsupported by Plaid — liability_balances updated manually
- ✅ accounts backfilled: 10 known accounts inserted
- ✅ Associated balance pull live — 7 accounts, monthly sync via monthly_sync.py (ISSUE-010 resolved)
- ✅ NWM balance pull live → insurance_asset_valuations via monthly_sync.py
- ✅ Principal Financial 401k Plaid token — connected 2026-08-01 (ISSUE-009 resolved)
- ⚠️ Baird Plaid connection (ISSUE-008) — CSV fallback operational

### 9. Investments / Holdings
- ✅ baird_holdings table created with lot-level detail (holding_id = account+symbol+date+lotN)
- ✅ security_sectors table created and seeded (115 tickers)
- ✅ import_baird_holdings.py created — CSV import pipeline for all Baird accounts
- ✅ Historical data imported: 2024-01 through 2026-06-17 (5,509 rows, 11 accounts)
- ✅ Net worth verified (Investment + Physical + Insurance + Cash - Liabilities) — see `vw_net_worth` / Power BI Net Worth page for current figures
- ✅ Phase 4 Power BI views created: vw_net_worth, vw_holdings_summary, vw_asset_allocation, vw_liability_summary, vw_budget_vs_actual
- ✅ Connect Phase 4 views to Power BI — Net Worth, Holdings, and Asset Allocation report pages built and live (2026-09-14, Session 20). vw_holdings_summary/vw_asset_allocation replaced by new vw_holdings_all (Baird + Plaid Investments consolidated); old views now dead SQL, still in the DB.
- ✅ vw_holdings_all reworked into the single source of truth for net worth (Session 21, 2026-09-15) — holding-level Cash reclassification, new Retirement category, full l1-l5 Power BI account hierarchy columns, 2011-2026 historical backfill (dbo.net_worth_history + vw_net_worth_all_time, forward-filled monthly).
- ✅ Budget vs Actual — page complete (2026-09-17): 12-month matrix, current-month matrix, bar chart, plus a new Budget Pace page (100%-stacked pace charts). ISSUE-046 (Expense mismatch vs vw_transactions_clean) root-caused and fixed 2026-09-21 — view was summing ABS(amount) per row instead of ABS(SUM(amount)), overstating Expense actuals in months with a refund/return.
- ✅ Baird Activity — new page complete (2026-09-17): Trades/Fees/Income sections built on vw_baird_activity.
- ❌ Liability Summary report page — not needed (Tom, 2026-09-16): only 2 liabilities, already visible on the Net Worth page.
- ✅ Principal Financial 401k Plaid Investments — connected 2026-08-01. Real account: Baird Profit Sharing and Savings Plan (401k), owner Amy. principal_sync.py created and wired into the pipeline 2026-09-14 (see item 7 below).
- ✅ HSA (Bank of America) added as a manual CSV-tracked account (Session 13) — Plaid confirmed unsupported for this institution outright ("Connectivity not supported"), not a stale-credential issue. import_hsa_transactions.py + import_hsa_holdings.py built and live: 461 transactions imported (full account history back to 2014), 2 holdings (both mutual funds) with tracked value populated — see Power BI Net Worth page for current figures. Same permanent-CSV-fallback model as Baird. **Enrichment: `enrich_hsa_csv.py` retired 2026-09-08 — `enrich_transactions.py` is now the single enricher for all sources.**
- ✅ New Baird account **IRA - PE Millennium** (a CAIS-administered private-equity feeder fund) onboarded 2026-10-01 — added to `import_baird_holdings.py`'s canonical account list; its one holding (symbol 3063340) mapped in `security_sectors` (script 132). `baird_holdings.sector` for October's already-imported row is still NULL since the mapping came after that import ran — tracked as ISSUE-048.
- ✅ **2026-10-01 (Session 25):** both `import_hsa_transactions.py` and `import_apple_csv.py` rewritten to insert-only after discovering their MERGE statements silently reverted manually-reviewed categorization work on routine monthly re-syncs — see BestMethods and DecisionLog 2026-10-01. HSA's last 9 rows on the old raw-text hash scheme re-keyed to the current scheme (script 134); all 466 HSA rows now on one scheme.
- ⏳ Plaid Investments for Baird (when ISSUE-008 resolves)
- ⏳ HSA-Baird and other non-canonical Baird accounts — confirmed never included in any monthly CSV import (new finding, 2026-08-01).

---

## Immediate Next Steps (Phase 4)
1. ✅ Connect Phase 4 Power BI views — Net Worth, Holdings, Asset Allocation report pages built (2026-09-14, Session 20)
1b. ❌ Liability Summary report page — not needed (Tom, 2026-09-16), only 2 liabilities
2. ✅ Seed budget_targets table with initial annual targets — done 2026-09-15 (240 rows, 2026). Budget vs Actual page complete 2026-09-17, plus a new Budget Pace page.
3. ✅ Acquire Principal Financial 401k Plaid token (ISSUE-009) — resolved 2026-08-01; pipeline wiring + vw_net_worth fix completed and deployed 2026-09-14
4. Monthly Baird CSV procedure — export, add Account Name + Date, run import_baird_holdings.py
5. Update physical asset valuations monthly (Zillow + KBB)
6. ✅ ISSUE-043 fully resolved 2026-09-16 — Apple portion (31 rows, script 88) plus the HSA Consumer Note backlog (61 rows)
7. ✅ Wire principal_sync.py into automated pipeline — done 2026-09-14 (now run via http_monthly_ingest_all as of Session 22). Sector/industry capture fix (AFAS commit 64e45cc) confirmed live in production 2026-09-16 — queried dbo.securities directly, 10 of 11 current 401k holdings carry real sector/industry data timestamped to a live run.
8. Add run_log logging to plaid_sync.py's daily transaction sync (gap discovered 2026-08-01)
9. Investigate ISSUE-019 (Power BI Monthly Spend Apple-only data)
10. Run ISSUE-022 diagnostic query — confirm extent of pre-existing March 2026 HSA merchant_patterns coverage
11. ✅ Spending pages (Monthly Spend, Cash Flow, Year Over Year, Top Merchants) consolidated onto `vw_transactions_clean` — 2026-09-21
12. ⏳ FUTURE Power BI page: project future years — cash flow by category with per-year overrides, plus an overall holdings/net worth roll-forward, modeled on Tom's Excel projection workbook. See SessionStarter Pick Up Here for scope and design notes.
13. ✅ Full page-by-page review of every built Power BI page against live data — 2026-09-22 (Session 24). Found and fixed one real gap (a stale liability snapshot, script 123) along the way; every other page confirmed accurate.
14. ✅ October monthly close — 2026-10-01 (Session 25). HSA/Apple importers rewritten insert-only after a MERGE-revert data-safety bug was found and fixed (scripts 134-135); IRA - PE Millennium onboarded; pending Plaid transactions no longer stored (plaid_sync.py) and the 40 already stored removed (script 131); Function App deploy data exposure fixed via a move-aside workaround (`scripts/deploy_function_app.ps1`). ISSUE-047 live confirmation (item 8/9 above, now tracked in IssuesTracker) still pending — no Chase/Amex credit has posted since the fix.

---

## Phase 5 — AI Agent Layer 🔄 In Progress

Built as local Python scripts (Azure SQL read-only; figures computed in Python,
Claude writes the narrative), reports saved locally and published to Notion.

### 10. Spending Intelligence Agent ✅ Built 2026-11-02 (`scripts/spending_agent.py`)
- ✅ Month vs budget, anomalies, household notes, YTD vs last-year by category (>= $1,000 and >= 10%)
- ✅ Publishes to Notion "Monthly Spending Reviews"; saves to agent_reports
- ✅ First review: October 2026

### 11. Portfolio Rebalancing Agent ✅ Built 2026-11-03 (`scripts/rebalancing_agent.py`)
- ✅ All accounts; positions, single-stock cap, fund-level 401(k) moves, free yfinance market context (returns vs SPY/AGG, 52-week-high distance, trailing P/E)
- ✅ Publishes to Notion "Monthly Rebalancing Reviews"
- ✅ Session 30: 401(k) fund-level plan from the plan's menu; Tom made the shift and contribution election (recorded); the 401(k) alone carries overall fixed income to 10%

### 12. Holdings Strategy Agent ✅ Built 2026-11-02 (`scripts/holdings_agent.py`) — open items are ISSUE-052 / SessionStarter priority #1
- ✅ Target allocation 80/10/3/7 (+/-5) excluding Baird stock, which is a separate book-value Alternative (Session 29); account buckets (Locked / Retirement / Earmarked / Insurance / Free)
- ✅ College schedule (Whit 2027-31, twins 2029-33, 3% inflation, 529s from Aug 2031)
- ✅ Annual cash plan, PIM-fee vs BKG money-market comparison, specific account-to-account moves
- ✅ Baird dividend counted as cash (shares x per-share, taxes the same December); Dec 2026 leftover split between more Baird shares and paying down the US Bank LOC
- ✅ Session 29: income/college/Tesla model, plan-cash exclusions, Baird Capital commitment, four-bucket December dividend with per-account detail
- ✅ Session 30: rolling 8-year plan (2027-2034), flat per-share dividend with rising book value, 3-month floor, mortgage payoff, Amy's 401(k)/Super-Roth/HSA model, cash flow and holdings-by-year tables
- ⏳ Close the ISSUE-052 items; run monthly and re-confirm the dividend assumptions each December

### 13. Estimated Tax Agent ✅ Built 2026-11-04 (`scripts/tax_agent.py`, `scripts/tax_engine.py`)
- ✅ Python port of Tom's tax workbook (matches to the dollar); federal incl. AMT, net investment income tax, additional Medicare tax; Wisconsin
- ✅ Estimate, payments, safe-harbor test, payment options, dividend sensitivity, extra-withholding idea, workbook cross-check, 8-year outlook; publishes to "Estimated Tax Reviews"
- ✅ December dividend taxes in the Holdings plan come from the engine
- ⏳ ISSUE-053: keep paystub and tax inputs current; consider loading realized gains and payments automatically

### 14. Dividend Allocation Power BI page and data ✅ Built 2026-11-05
- ✅ `dbo.vw_baird_dividend_flow` (actual December split, reconciled), `dbo.dividend_allocation_plan` + `dbo.vw_dividend_allocation` (plan vs actual), `scripts/load_dividend_plan.py`
- ✅ Page: slicer, cards, tax range chart (minimum / suggested / maximum, federal and Wisconsin)
- ⏳ Plan versus actual matrix for 2024-2025 history; automate the projected-balance and Q4 payment settings (ISSUE-053)

### 15. Budget Scenario Power BI page ✅ Built 2026-11-05
- ✅ `budget_scenario_baseline`, `budget_scenario`, `vw_budget_scenario` (scripts 185-186), `load_budget_scenario.py`, Excel edit path `budget_scenario_xlsx.py`; the Holdings plan reads the scenario
- ✅ `update_plan.py` one-command flow from Excel to Power BI, `load_paystub.py` reads payslip PDFs, College rename and editable set amounts, Associated transfer rule (scripts 187-188), `AFAS_NOTION_TOKEN` (Session 33). Open: the Holdings plan's college section to follow Tom's hand-set College numbers; Power BI Dividend Per Share card and gap measures to add.
- ✅ `--publish-saved` on the four agents; college paid in full in the spring the school year starts; MonthlyProcedure Step 11 (Session 34). Power BI follow-ups from Session 33 done by Tom.
- ✅ All December leftover to Baird shares (LOC kept to retirement); Baird Share Plan workbook, table and view with per-account May purchases; 401(k) fixed income classification fix (Session 35). 🔄 Power BI Baird Share Plan page (Tom). ⏳ Baird concentration cap setting (35%) and a college-years LOC draw — deferred.
- ✅ Page: summary matrix, chart, category matrix with percent change colored by section, notes table
- ⏳ Retirement income and spending after 2034 are not modelled
