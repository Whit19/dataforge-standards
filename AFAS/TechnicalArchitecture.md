# AFAS Project — Technical Architecture
**Update this file when any component, connection, or configuration changes.**
Last updated: 2026-09-22 (Session 24: full page-by-page Power BI review complete; the 4 retired summary views dropped from SQL entirely (script 124); a stale liability snapshot fixed (script 123); Net Worth history chart legend sorted by value via a new NetWorthCategorySort table)

---

## System Overview

AFAS (Automated Financial Analysis System) is a serverless pipeline that ingests financial data from Plaid, enriches and normalizes it in Azure, stores it in Azure SQL, and surfaces it through Power BI and AI agents.

```
Plaid API
    │
    ▼
Azure Function (Python)
  ├── Timer Trigger (monthly, 1st @ 03:00 UTC)
  └── HTTP Trigger (manual)
    │
    ├── Enrichment Engine (enrich_transactions.py — single enricher, all sources)
    │     ├── Merchant pattern matching (runs first)
    │     ├── Plaid category map (fallback)
    │     ├── Historical carry-forward
    │     ├── Bonus rule
    │     ├── Fallback → Uncategorized
    │     └── Manual override (never overwritten)
    │
    ▼
Azure SQL Database (FinanceDB)
  ├── Phase 1-3 (live)
  │     ├── transactions (primary)
  │     ├── merchant_patterns
  │     ├── category_map
  │     ├── accounts
  │     ├── holdings
  │     ├── institution_map
  │     ├── plaid_sync_state
  │     ├── run_log
  │     └── error_log
  │
  └── Phase 4 (created 2026-06-01)
        ├── securities
        ├── account_balances
        ├── liabilities
        ├── liability_balances
        ├── physical_assets
        ├── physical_asset_valuations
        ├── insurance_assets
        ├── insurance_asset_valuations
        ├── baird_holdings          ← ✅ Live (5,509 rows, 11 accounts, lot-level)
        ├── security_sectors        ← ✅ Live (115 tickers mapped)
        ├── budget_targets          ← ✅ Live, seeded 2026-09-15 (240 rows, 2026)
        └── net_worth_history       ← ✅ Live, added 2026-09-15 — 2011-2026 CSV backfill
    │
    ▼
External Valuation APIs (Phase 4 — not yet integrated)
  ├── Zillow API → physical_asset_valuations (real estate)
  └── KBB API   → physical_asset_valuations (vehicles)
    │
    ▼
Power BI (star schema)
  ├── Phase 3 (live — scheduled refresh 4:00 AM CT daily)
  │     ├── Calendar table (DAX hub)
  │     ├── vw_transactions_clean     (base view for every spending page as of 2026-09-21)
  │     └── vw_enrichment_quality
  │     (vw_monthly_spend, vw_cash_flow, vw_top_merchants, vw_category_yoy —
  │      retired from Power BI 2026-09-21, dropped from SQL 2026-09-22, script 124)
  │
  └── Phase 4 — Net Worth / Holdings / Asset Allocation pages built and
        verified 2026-09-14; Budget vs Actual page complete 2026-09-17
        (12-month matrix, current-month matrix, bar chart, plus a new
        Budget Pace page); Baird Activity page complete 2026-09-17;
        Liability page not needed (Tom, 2026-09-16 — only 2 liabilities)
        ├── vw_net_worth              (thin wrapper over vw_holdings_all as of 2026-09-15 — Cash/Investment/Retirement/Physical/Liability)
        ├── vw_holdings_all           (built 2026-09-14, consolidated Baird + Plaid Investments; extended 2026-09-15 with l1_group..l5_source Power BI account hierarchy columns)
        ├── vw_net_worth_all_time     (built 2026-09-15 — full 2011-2026 monthly history, net_worth_history + vw_holdings_all, forward-filled)
        ├── vw_account_freshness      (added 2026-09-16 — account-level freshness + latest_value across every monthly sync, incl. NWM/401k which vw_source_freshness never covered)
        ├── vw_account_balances
        ├── vw_holdings_summary       (dead — Baird-only, superseded by vw_holdings_all, removed from PBI model)
        ├── vw_asset_allocation       (dead — Baird-only, superseded by vw_holdings_all, removed from PBI model)
        ├── vw_liability_summary      (exists, unused — Liability page not needed per Tom, only 2 liabilities)
        └── vw_budget_vs_actual       (data verified working 2026-09-15 — budget_targets seeded; needs no Power BI relationship, joins internally; page complete 2026-09-17)
    │
    ▼
AI Agent Layer (Phase 5)
  ├── Spending Intelligence Agent
  ├── Portfolio Rebalancing Agent
  └── Holdings Strategy Agent
```

---

## Components

### Plaid API
| Setting | Value |
|---------|-------|
| Environment | Production |
| Endpoints — Phase 3 | /transactions/sync |
| Endpoints — Phase 4 | /accounts/balance/get (blocked — ISSUE-010, Balance product not authorized in Production), /investments/holdings/get (✅ Live for Principal/Baird 401k as of 2026-08-01 via principal_sync.py. Still blocked for Baird's other accounts (ISSUE-008, CSV fallback in use)), /investments/transactions/get, /liabilities/get |
| Sync method | Incremental via cursor (/transactions/sync) |
| Tokens — Live | Chase (ins_56), Associated Personal (ins_116823), Amex (ins_10), NWM Tom, NWM Amy, Principal Financial 401k (connected 2026-08-01, real account = Baird Profit Sharing and Savings Plan (401k), owner Amy) |
| Tokens — Blocked | Baird (ins_117067) — INTERNAL_SERVER_ERROR, Baird-side issue (ISSUE-008) |
| Tokens — Unsupported | Rocket Mortgage — confirmed not supported by Plaid (manual liability updates only) |
| Tokens — Pending | None |
| Token storage | Environment variables in local.settings.json (local) and Azure Function App Settings (cloud) |

---

### Azure Function App
| Setting | Value |
|---------|-------|
| Runtime | Python |
| SDK | Azure Functions v2 |
| App name | Finance-ingest-Tom-v6 |
| Region | East US 2 (Flex Consumption) |
| Local folder | `C:\DEV_Projects\AFAS` |
| Deployment method | VS Code Azure Functions extension |
| Managed Identity | NOT configured — deferred to future phase |
| Auth (current) | SQL username/password via environment variables (local); Managed Identity in Azure (db.py updated) |

#### Triggers
| Trigger | File | Schedule / Endpoint |
|---------|------|-------------------|
| ~~Timer~~ | ~~timer_sync.py~~ | **Deregistered 2026-09-16** — removed from `function_app.py`. Ran the same `0 0 3 1 * *` schedule as `monthly_sync.py`; both fired while Azure SQL was still auto-paused (ISSUE-032), so the timer never actually completed a run. File left in place, inert. |
| HTTP | http_ingest.py | Manual triggers. New `http_monthly_ingest_all` route (added 2026-09-16) runs all 4 syncs (transactions, balances, NWM, Principal 401k) in one call — this is now the documented monthly entry point (see MonthlyProcedure.md). Individual routes (`http_ingest`, `http_balance_ingest`, `http_nwm_sync`, `http_principal_ingest`) remain for targeted retries. |

#### Python Files
| File | Purpose | Status |
|------|---------|--------|
| function_app.py | Azure Functions v2 entry point | ✅ Ready |
| plaid_sync.py | Shared sync module (de-duplicated from timer + HTTP) | ✅ Live. Sign logic reworked 2026-09-21 (ISSUE-047, deployed; live confirmation pending the next sync): INCOME/TRANSFER_IN store `abs`, LOAN_PAYMENTS (transfers) store `-abs` as before, every other category stores `-amount` — Plaid's sign is uniform across credit-card and checking/savings accounts (positive = money out, negative = money in), verified against live Chase and Associated data; the previous blanket `-abs` stored refunds and statement credits as charges. `plaid_category_raw` now stores the extracted category string (ISSUE-019, fixed and deployed 2026-09-01); the `description` column stores Plaid's raw `name` field (ISSUE-024). |
| enrich_transactions.py | **The single enricher for every source** (Plaid CHASE/ASSOCIATED_PERSONAL/AMEX, Apple Card CSV, HSA CSV). Note: previously listed here as "enrichment.py" — corrected 2026-08-03. | ✅ 2026-09-16 (AFAS 3b6989d): fixed a false-positive "changed" bug in `main()`'s before/after comparison — `enrich_from_merchant_patterns()`/`enrich_from_history()` both reorder rows via `pd.concat(..., ignore_index=True)`, which broke the comparison's positional alignment against the pre-pipeline snapshot and misreported up to 9,604 of 16,754 untouched rows as changed (wasted writes only — verified live that no prior enrichment/`category_reviewed` data was actually overwritten). Comparison now keys off `transaction_id` instead of row position. 2026-09-08: `enrich_apple_csv.py` + `enrich_hsa_csv.py` retired — this file already had no source filter and is now the sole enricher (AFAS b1a3ef3). `load_transactions()` date cutoff (`date >= '2024-01-01'`) removed so a backdated pre-2024 CSV row isn't permanently skipped. `apply_fallback()` now only fills `in_budget`/`type` where NULL, preserving an importer's deliberate classification for an unmatched row. 2026-09-03: docstring order corrected; `enrich_from_history()` added between category_map and bonus_rule → `category_source = 'historical_carryforward'` / `MEDIUM` (AFAS 557cdd1 + 4f0c052). 2026-09-02: write-back scoped to changed rows (ISSUE-035). 2026-08-03: apply_fallback() defaults corrected; `--unenriched-only` retry fixed. |
| import_apple_csv.py | Apple Card CSV import script (manual monthly). Stores Apple's CSV "Category" column in `plaid_category_raw` (despite the column name — no Plaid involvement). | ✅ 2026-09-08: inserts `category_source = NULL` (was `'historical'`, which collided with the ~6k genuinely backfilled `'historical'` rows); MERGE re-default guard now treats only `NULL` / `'unmatched'` as "not yet enriched" (AFAS b1a3ef3). 2026-09-01: MERGE fixed to protect already-enriched rows via CASE. |
| plaid_client.py | Plaid SDK wrapper — created 2026-06-15 (did not previously exist despite this entry). _make_plaid_client() (duplicated from plaid_sync.py) + get_account_balances() | ✅ Ready — prior "plaid_category_raw fix" note likely describes logic actually in plaid_sync.py, needs verification |
| balance_sync.py | Phase 4 — sync_account_balances(): /accounts/balance/get → upsert account_balances; logs run_log/error_log. Created 2026-06-15. | ✅ Live — tested 2026-06-17 |
| nwm_sync.py | Phase 4 — sync_nwm_valuations(): NWM Tom + Amy cash values → insurance_asset_valuations. Fixed account_id→insurance_id map. Created 2026-06-17. | ✅ Live |
| monthly_sync.py | Monthly timer (1st of month 03:00 UTC) — runs balance_sync + nwm_sync. Created 2026-06-17. | ⚠️ Deregistered 2026-09-16 from `function_app.py` — superseded by the manual `http_monthly_ingest_all` route in http_ingest.py (both this and timer_sync.py fired on the same schedule while Azure SQL was still auto-paused, so neither ever completed). File left in place, inert. |
| import_baird_holdings.py | Phase 4 — Baird holdings CSV import → baird_holdings. Lot-level holding_id (account+symbol+date+lotN). Created 2026-06-17. | ✅ Ready |
| import_baird_activity.py | Phase 4 — **NEW 2026-09-16.** Baird Activity CSV import → `dbo.baird_activity` (buys/sells, fees, dividends/interest/capital gains) — a different export than Holdings (transaction-level, not point-in-time positions). Pure review/visibility for Tom, not wired into Budget vs Actual. Auto-detects two column layouts Baird has used across export vintages, plus a plain-signed vs accounting-style Amount/Price format difference between them; `activity_id` hashes parsed values + an occurrence counter (never raw text) for idempotent re-import of Tom's normal overlapping monthly export window. Reuses `import_baird_holdings.py`'s account-name normalization and currency parser. | ✅ Live — 673 rows (2026-01-01 to present), verified idempotent |
| principal_sync.py | Phase 4 — Pulls Principal/Baird 401k holdings via Plaid Investments (/investments/holdings/get), upserts dbo.accounts/dbo.securities/dbo.holdings. Created 2026-08-01. | ✅ 2026-09-14 (ISSUE-009 closed, AFAS 0cee6b6): wired into the pipeline, deployed to Finance-ingest-Tom-v6 and verified via Application Insights (real HTTP-triggered run) — now run via `http_monthly_ingest_all` as of Session 22 rather than the deregistered `monthly_sync.py` timer. Also captures Plaid's `sector`/`industry` per security into `dbo.securities` (AFAS 64e45cc) — **confirmed live in production 2026-09-16**: 10 of 11 current 401k holdings carry real sector/industry data with `updated_at` timestamped to a real `http_monthly_ingest_all` run. Confirmed via a direct raw-API check that Plaid returns `cost_basis: null` and empty `tax_lots` for all 11 holdings — genuinely unavailable from this institution, not a pipeline gap. |
| import_hsa_transactions.py | Imports Bank of America HSA cash-ledger CSV export into dbo.transactions. type/in_budget set deterministically at import (4 known non-spending description types whitelisted; everything else treated as real spending/income, typed by amount sign). category/subcategory left NULL for `enrich_transactions.py`. Created 2026-08-01. | ✅ Live — 461 rows |
| import_hsa_holdings.py | Imports Bank of America HSA "Fund Summary" CSV into dbo.holdings — value-only (no units/price in this export). Snapshot date parsed from filename. Created 2026-08-01. | ✅ Live — 2 holdings |
| db.py | DB connection — username/password local, Managed Identity in Azure | ✅ Ready |
| timer_sync.py | Monthly timer trigger (1st @ 03:00 UTC) | ⚠️ Deregistered 2026-09-16 — see Triggers table above. File left in place, inert. |
| http_ingest.py | Manual HTTP trigger — added http_balance_ingest route 2026-06-15 (/api/balance_ingest) | ✅ 2026-09-16: added `http_monthly_ingest_all` route (combines transaction/balance/NWM/Principal syncs into one manual call) + `_result_has_error` helper. Now the documented monthly entry point. |
| get_plaid_tokens.py | Local Flask tool for Plaid token acquisition | ✅ Ready — located at C:\DEV_Projects\AFAS\scripts — hardcoded PLAID_CLIENT_ID/PLAID_SECRET removed 2026-08-01, now loaded from local.settings.json at module scope. 2026-09-16: `index()` route now pre-fills each institution's existing-token text box from `os.environ`, preventing an accidental fresh Link session (instead of update/reauth mode) when the box was left blank. |
| scripts/taxonomy_audit.py | Read-only taxonomy-drift diagnostic. 4 checks: undocumented category/subcategory combos in merchant_patterns / category_map / live transactions, and same-priority pattern pairs where one pattern's text is a substring of another's (shadowing). Check 4 output split `[DIFFERENT DEST]` (real bugs) vs `[same dest]` (harmless). Exit 0 = clean, 1 = issues, 2 = error. DB creds via `.env` / `get_connection()`. AFAS 13b959e. | ✅ 2026-09-08: (a) ISSUE-041 (AFAS 6c652ae) — the hardcoded `CANONICAL_TAXONOMY` dict replaced with `load_canonical_taxonomy()`, which parses `Category_Taxonomy.md`'s `## Full Taxonomy` block at runtime, fresh in `main()` every run, exits 2 on a parse failure (no hardcoded fallback); (b) AFAS 1db78e4 — Check 4's `_would_match()` now mirrors the enricher's matcher, so a no-wildcard exact-match pattern (`ACT`, `IRS`) is only flagged as a shadow pair when the other pattern actually matches its literal text. Session-end state: Checks 1/2/3 = 0; Check 4 = 207 (8 benign `[DIFFERENT DEST]` + 199 cosmetic `[same dest]`). |
| scripts/plaid_transaction_name_check.py | **NEW 2026-09-03** — Read-only diagnostic. Queries Plaid /transactions/get for CHASE/ASSOCIATED_PERSONAL/AMEX over a date range and prints raw `name` / `merchant_name` / personal_finance_category (plus full JSON for the first 5). Used to check whether Plaid retains fuller merchant text than what's stored. No DB writes, no Plaid write endpoints, not wired into any pipeline. Config via local.settings.json Values block. AFAS 2ad1bf2. | ✅ Live — confirmed the Associated DDA truncation (Bayshore D / Musa I / Sheboygan) happens upstream of Plaid; processor-routed names (Toast) do carry more detail. |
| requirements.txt | Pinned dependencies | ✅ Ready |

#### Environment Variables (local.settings.json + App Settings)
| Variable | Purpose |
|----------|---------|
| DB_SERVER | financeauto-sql-server.database.windows.net |
| DB_NAME | FinanceDB |
| DB_USERNAME | SQL auth username |
| DB_PASSWORD | SQL auth password |
| PLAID_CLIENT_ID | Plaid client ID |
| PLAID_SECRET | Plaid secret (production) |
| PLAID_ENV | production |
| PLAID_ACCESS_TOKEN_CHASE | Chase production token |
| PLAID_ACCESS_TOKEN_ASSOCIATED_PERSONAL | Associated Bank Personal production token |
| PLAID_ACCESS_TOKEN_AMEX | American Express production token |
| PLAID_ACCESS_TOKEN_NWM_TOM | NW Mutual Tom whole life token (acquired 2026-06-02) |
| PLAID_ACCESS_TOKEN_NWM_AMY | NW Mutual Amy whole life token (acquired 2026-06-02) |
| PLAID_ACCESS_TOKEN_PRINCIPAL | Principal Financial 401k token (pending — ISSUE-009) |
| ZILLOW_API_KEY | Zillow API key for real estate valuations (Phase 4 — pending) |
| KBB_API_KEY | KBB API key for vehicle valuations (Phase 4 — pending) |

**Note:** Local scripts split configuration loading between `.env` (DB credentials, via `load_dotenv()`) and `local.settings.json` (Plaid tokens and other App-Settings-equivalent values, loaded manually in each script's `__main__` block). This split is a real source of confusion — a new script (`principal_sync.py`) was initially built using only `load_dotenv()` and failed to find a token that was correctly present in `local.settings.json`.

---

### External Valuation APIs (Phase 4 — Not Yet Integrated)

| API | Purpose | Trigger | Target Table |
|-----|---------|---------|--------------|
| Zillow | Real estate valuation for WFB-Belle | Weekly or monthly Azure Function trigger | `physical_asset_valuations` |
| KBB | Vehicle valuation for TSLA Nebula, Storm, Trinity | Weekly or monthly Azure Function trigger | `physical_asset_valuations` |

**Note:** Both APIs require feasibility scoping before integration — confirm rate limits, authentication method, and response format before building the ingestion function.

---

### Account Map — Plaid Coverage
| Account | Institution | Plaid Coverage | Phase |
|---------|-------------|----------------|-------|
| MAIN - Brokerage (BKG) | Baird | ⚠️ Plaid blocked (ISSUE-008) — CSV fallback operational via import_baird_holdings.py | 4 |
| MAIN - PIM | Baird | ⚠️ Blocked — INTERNAL_SERVER_ERROR (ISSUE-008) | 4 |
| HSA - Baird | Baird | ⚠️ Blocked — INTERNAL_SERVER_ERROR (ISSUE-008) | 4 |
| BAIRD Capital (PE) | Baird | ⚠️ Private equity — Plaid may not reach | 4 |
| BAIRD Stock | Baird | ⚠️ Blocked — INTERNAL_SERVER_ERROR (ISSUE-008) | 4 |
| 529 - Alex / Brooke / Whit | Baird | ⚠️ Blocked — INTERNAL_SERVER_ERROR (ISSUE-008) | 4 |
| 401k Baird Profit Share | Baird | ⚠️ Blocked — INTERNAL_SERVER_ERROR (ISSUE-008) | 4 |
| IRA - Baird Stock / Tom | Baird | ⚠️ Blocked — INTERNAL_SERVER_ERROR (ISSUE-008) | 4 |
| IRA ROTH - Baird Stock / Tom | Baird | ⚠️ Blocked — INTERNAL_SERVER_ERROR (ISSUE-008) | 4 |
| Vanguard (money market in PIM/Brokerage) | Baird | ⚠️ Blocked — shows as cash position when Baird resolves | 4 |
| NWM - Tom (whole life cash value) | NW Mutual | ✅ Token acquired 2026-06-02 — cash value via balance pull | 4 |
| NWM - Amy (whole life cash value) | NW Mutual | ✅ Token acquired 2026-06-02 — cash value via balance pull | 4 |
| Principal Financial 401k | Principal | ⏳ Token pending (ISSUE-009) | 4 |
| Associated - Money Market | Associated | ⚠️ Code ready, blocked — ISSUE-010 (Balance product not authorized) | 4 |
| Associated - Savings (Alex/Brooke/Whit) | Associated | ⚠️ Code ready, blocked — ISSUE-010 (Balance product not authorized) | 4 |
| Associated - Checking / Checking-Whit | Associated | ✅ Live (transactions) | 3 |
| DF Checking | Associated | ✅ Live (transactions) | 3 |
| Chase | Chase | ✅ Live (transactions) | 3 |
| American Express | Amex | ✅ Live (transactions) | 3 |
| Apple Card | Apple | ✅ Monthly CSV import (no Plaid support) | 3 |
| House — WFB-Belle | N/A | ❌ Not on Plaid — Zillow API (Phase 4) | 4 |
| TSLA Nebula / Storm / Trinity | N/A | ❌ Not on Plaid — KBB API (Phase 4) | 4 |
| HSA (Bank of America) | Bank of America | ❌ Plaid confirmed unsupported for this institution ("Connectivity not supported") — permanent CSV-only pipeline, same model as Baird | 4 |
| Rocket Mortgage | Rocket | ❌ Confirmed unsupported by Plaid — manual updates only | 4 |
| US Bank LOC (Baird Stock Loan) | US Bank | ✅ Liabilities endpoint | 4 |

---

### Azure SQL Database
| Setting | Value |
|---------|-------|
| Server | financeauto-sql-server.database.windows.net |
| Database | FinanceDB |
| Auth | SQL username/password (Managed Identity deferred) |
| Total rows | ~15,090+ transactions as of 2026-06-02 |
| Date range | 2020-01-01 → 2026-05-31 |

#### Connection String Pattern
```python
# pyodbc — used in db.py
conn_str = (
    f"DRIVER={{ODBC Driver 18 for SQL Server}};"
    f"SERVER={os.environ['DB_SERVER']};"
    f"DATABASE={os.environ['DB_NAME']};"
    f"UID={os.environ['DB_USERNAME']};"
    f"PWD={os.environ['DB_PASSWORD']};"
    "Encrypt=yes;TrustServerCertificate=no;"
)
```

**Note:** Azure SQL Free tier Serverless auto-pause is a known constraint. FinanceDB must be manually resumed via Azure Portal on the first of each month before importing the Apple Card CSV or Power BI refresh will fail.

---

### Power BI
| Setting | Value |
|---------|-------|
| Data source | Azure SQL (Import mode) |
| Refresh | Scheduled — daily 4:00 AM CT (live since 2026-05-27) |
| Data model | Star schema — Calendar table as hub |
| Calendar table | DAX-calculated |
| Published to | Power BI Service — My Workspace |

#### Data Model Relationships
All relationships: One-to-Many, Single cross-filter direction, Calendar as hub.

| View | Connects to Calendar via | Notes |
|------|--------------------------|-------|
| vw_transactions_clean | date | Base view for every spending page as of 2026-09-21 (Monthly Spend, Cash Flow, Year Over Year, Top Merchants, plus the transaction-level drill). Live definition is the script-26 shape (`yr`, `mo`, `month_name`, `account_name`, `institution_name`; `merchant_normalized` already COALESCEd) — `sql/16_powerbi_views.sql` does NOT match what is deployed |
| ~~vw_monthly_spend, vw_cash_flow, vw_category_yoy, vw_top_merchants~~ | — | **Retired from Power BI 2026-09-21, dropped from SQL 2026-09-22** (script 124) — no page used them, no SQL dependents, no code references. Three summed `ABS(amount)` per row (refunds overstated as spend); `vw_top_merchants` had no date column so its Year slicer never filtered |
| vw_enrichment_quality | — | Standalone |

Shared measures on `vw_transactions_clean` (2026-09-21): `Net Spend` and `Txn Count` (Expense, `in_budget` = TRUE), `Total Income`, `Total Expense`, `Net Cash Flow` (all Income/Expense rows, no `in_budget` filter — cash flow includes taxes, fees and HSA deposits by design). `Category Sort` is a small calculated table (Expense categories ranked by trailing-12-month net spend) related to `vw_transactions_clean[category]` purely so the category slicer can be ordered by spend; it is a snapshot at model refresh. Theme file: `powerbi/AFAS_Theme.json` in the AFAS repo.

#### Report Pages
| Page | Status |
|------|--------|
| Monthly Spend | ✅ Rebuilt 2026-09-21 on `vw_transactions_clean` — Net Spend/Txn Count cards, category bars, subcategory table, and a transaction table that follows slicers and bar clicks (drill to individual transactions) |
| Cash Flow | ✅ Rebuilt 2026-09-21 on `vw_transactions_clean` — Total Income / Total Expense / Net Cash Flow measures, no `in_budget` filter (unlike Budget vs Actual) |
| Year Over Year | ✅ Rebuilt 2026-09-21 on `vw_transactions_clean` — Net Spend by category and Calendar year; category slicer restricted to Expense categories |
| Top Merchants | ✅ Rebuilt 2026-09-21 on `vw_transactions_clean` — Top 25 merchants by Net Spend, month legend, category slicer ordered by spend via `Category Sort`; the Year slicer now actually filters (the old view had no date) |
| Transaction Review | ✅ Complete (added 2026-06-01) — Source/Year/Month slicers |
| Data Health | ✅ Complete (added Session 13) — built on vw_source_freshness + vw_category_health |
| Needs Review | ✅ Complete (added Session 17) — built on `vw_needs_review` (all `category_reviewed = 0` rows, with computed `suggested_category`/`suggested_subcategory` and a `review_priority` 1–4 tier). Backlog cleared 421 → 0 on 2026-09-03. See SessionStarter "Data Health (Power BI)". Table visuals on this page **must** include `transaction_id` (hidden) with numerics set to "Don't summarize" — see BestMethods. |
| Net Worth | ✅ Complete (added Session 20, 2026-09-14; categories reworked Session 21, 2026-09-15) — built on `vw_net_worth`, across Cash/Investment/Retirement/Physical/Liability (category set changed this session — see vw_net_worth below). |
| Holdings / Asset Allocation | ✅ Complete (added Session 20, 2026-09-14; hierarchy columns added Session 21) — built on `vw_holdings_all` (`vw_holdings_summary`/`vw_asset_allocation` dropped 2026-09-16, script 110 — see below). Grouped by `account_name`, `sector`, `asset_classification`, `asset_type`, or the new `l1_group`..`l5_source` hierarchy. |
| Net Worth History (full 2011-2026 trend) | ✅ Data ready, page not yet built (Session 21, 2026-09-15) — `vw_net_worth_all_time`, one row per account per calendar month, forward-filled. |
| Liability Summary | ❌ Not needed (Tom, 2026-09-16) — only 2 liabilities, already easily visible on the Net Worth page. `vw_liability_summary` exists in SQL, unused, no plan to connect it. |
| Baird Activity | ✅ Complete (2026-09-17) — 3 sections on one page (Trades / Fees / Income) built on `vw_baird_activity`, filtered by `activity_category`, with a shared Account slicer (sorted by each account's latest total value via a small `AccountLatestValue` dimension table — see below). Pure review/visibility, deliberately not wired into Budget vs Actual. |
| Budget vs Actual | ✅ Complete (2026-09-17) — 12-month matrix (Year/Month rows, Expense\|Income column groups, Amount/Budget/A-B), a current-month matrix (Type/Category rows, same 3 values, with data bars), and a bar chart (Actual-minus-Budget, Expense only, last 12 months). Built on 3 new measures — `Signed Actual`/`Signed Budget`/`Signed Variance (A-B)` — that flip sign for Expense only, since `actual_amount`/`budget_amount` are stored as positive magnitudes for both types. Surfaced a real budget_targets gap — Sep-Dec 2025 had actuals but no budget line at all, fixed by backfilling from 2026's same months (script 116) — and ISSUE-046 (script 119, 2026-09-21): `vw_budget_vs_actual`'s `actual` CTE summed `ABS(amount)` per row before aggregating, so a refund/return (positive-signed row within an Expense category) added to spend instead of netting against the original purchase; fixed via `ABS(SUM(amount))` instead. Income was never affected (rows are already virtually all positive-signed). |
| Budget Pace | ✅ Complete (new page, 2026-09-17) — two 100%-stacked bar charts (Expense, Income), one bar per category = that category's full annual budget, split into YTD-spent/earned vs remaining, with a constant reference line at "% of year elapsed" (`Day of Year Pct` measure) so pace can be read at a glance regardless of each category's own budget size. Categories at or past their annual budget get an inline "(OVER $X)" / "(AHEAD $X)" label via a calculated column (`CategoryWithOverspend`/`CategoryWithIncomeAhead`) rather than breaking the 100%-stacked segments. Surfaced 2 isolated HSA misclassifications (script 118) and the missing Property Tax budget target (script 117, a lump-sum-in-January category the original 20-category seed never covered). |
| Dividend Allocation | ✅ Complete (2026-11-05) — built on `dbo.vw_dividend_allocation` (latest plan snapshot next to actual from `vw_baird_dividend_flow`): dividend year slicer (single select), cards (dividend, total/federal/state suggested tax, cash to Associated, May share purchase, LOC paydown) and a clustered column chart of the tax range (minimum / suggested / maximum by federal and Wisconsin) via a small `Tax Range` helper table. The dividend is deliberately kept out of Budget vs Actual. Measures are saved in `Dividend Allocation - Power BI measures.txt` (AFAS OneDrive folder). Refresh the page after `load_dividend_plan.py`. |
| Baird Share Plan | 🔄 Tom building (2026-12-01) — on `dbo.vw_baird_share_purchase_plan`: matrix with rows May year then account (sorted by `account_sort`), values current shares, dividend dollars, after-tax dollars (catch-up + Super-Roth), purchase dollars, shares bought, total shares; inputs come from `Baird Share Plan.xlsx` via `update_plan.py`. |
| Budget Scenario | ✅ Complete (2026-11-05) — built on `dbo.vw_budget_scenario`: summary matrix (income, expense, gap by year), income/expense/gap chart, category matrix (sorted by `sort_rank`, dollars and percent change versus prior year, percent colored by a `Pct Color` text measure), notes table; plan year filter 2025-2034. Measures are in `Dividend Allocation - Power BI measures.txt` |

#### vw_holdings_all (added 2026-09-14, script 95; extended 2026-09-15, scripts 99-103)
Consolidates `dbo.baird_holdings` (CSV, flat) and `dbo.holdings` + `dbo.accounts` + `dbo.securities` (Plaid Investments — Principal 401k, HSA, any future connection) into one shape. Full history (every snapshot date), not just latest — built for equity-performance trending, not just a point-in-time number; downstream consumers filter to `MAX(snapshot_date)` per account themselves. Columns: `source`, `institution_id`, `account_key`, `holding_id`, `account_name`, `owner`, `account_subtype`, `snapshot_date`, `symbol`, `description`, `asset_type`, `asset_classification`, `sector`, `quantity`, `price`, `value`, `cost_basis`, `unit_cost`, `unrealized_gl`, `unrealized_gl_pct`, `term`, `est_annual_income`, `date_acquired`, `currency`, `include_in_net_worth`, `lender_name`, `net_worth_category`, `l1_group`..`l5_source`. Fields that only exist on one side (`sector`/`asset_classification`/`term`/`est_annual_income`/`date_acquired` are Baird-only) are `NULL` on the other; `unrealized_gl`/`unrealized_gl_pct`/`unit_cost` are computed from `cost_basis` for the Plaid side to keep parity (NULL when Plaid doesn't return `cost_basis`, e.g. the entire Principal 401k). `sector` for any fund-type Plaid holding (mutual fund/ETF, or Plaid's generic `'Miscellaneous'`) is normalized to `'Diversified'`, matching Baird's own convention (script 96). `asset_classification` for the Plaid side is derived from `security_type` (script 97) since Plaid has no equivalent field — mapped onto Baird's own bucket names (Equities/Fixed Income/Alternatives/Cash and Cash Equivalents). Superseded `vw_holdings_summary` and `vw_asset_allocation` as the source of truth for holdings — both were `FROM dbo.baird_holdings` only (same gap `vw_net_worth` had before Session 20's fix), removed from the Power BI model, and formally dropped from SQL 2026-09-16 (script 110, Tom's call — confirmed no other object referenced either first).

#### vw_baird_activity (added 2026-09-16, scripts 111-113)
Categorizes `dbo.baird_activity` (raw Baird Activity CSV import — see `import_baird_activity.py`) for Tom's review needs, independent of any budget logic. `activity_category` buckets Baird's raw `activity_type` values into `Trade` / `Fee` / `Income` / `Cash Movement` / `Other` (anything unmapped falls to `Other` rather than silently vanishing — a genuinely new Baird activity type stays visible). `trade_direction` (`Buy`/`Sell`, Trade rows only) reads off the sign of `quantity`. `is_reinvestment` flags `Asset Bought-reinv` (DRIP) rows specifically, since they fire on every dividend across every fund position and would otherwise swamp genuine discretionary buy/sell activity in a "recent trades" view — `Asset Bought` (a real discretionary purchase, added script 113) stays `Trade`/`Buy` but `is_reinvestment = 0`. Kept as a view rather than baked into the import so categorization can be refined without re-importing, same pattern as `net_worth_category` over `vw_holdings_all`.

As of Session 21 (2026-09-15), also carries the non-holding net-worth sources (bank cash, insurance, physical, liabilities) as pseudo-holding rows (symbol/quantity/price/cost NULL, `value` = the balance/valuation) — this view is now the single source of truth for all net worth data, not just holdings. `account_key` is a real unique-per-account grouping key (Plaid `account_id` for Plaid-backed rows, the source's own PK for insurance/physical/liability, `'BAIRD-' + account_name` for Baird since it has no account table) — required because `dbo.accounts` had 3 rows literally named "Kids Savings Account" with different `account_id`s (since renamed, see DecisionLog), and grouping "latest snapshot per account" by `account_name` alone would silently collapse or drop rows for any account sharing a display name.

`net_worth_category` (Cash/Investment/Retirement/Physical/Liability) is computed **per row**, not per account — a cash-equivalent holding inside an Investment or Retirement account (e.g. a money market fund inside `MAIN - BKG`) shows under Cash, not its account's usual category. Insurance rolls into Cash. This is a separate, flatter field from the `l1_group`..`l5_source` Power BI account hierarchy (script 102) built to match Tom's target Account Type tree (Assets/Liabilities → Financial/Physical/Cash → Investments/HSA/PE & Baird/Education 529/Retirement/Insurance/Bank → asset-type or account-specific subgroup → friendly institution label) — both are maintained independently; see DecisionLog for the specific derivation rules and documented deviations from Tom's original sketch.

#### vw_net_worth (updated 2026-09-14 scripts 94+98; rebuilt as a thin wrapper 2026-09-15, script 99)
Now just a latest-snapshot-per-account wrapper over `vw_holdings_all`'s `net_worth_category`/`account_key` — `SELECT account_name, net_worth_category AS asset_category, snapshot_date, SUM(value) FROM vw_holdings_all ... WHERE include_in_net_worth = 1`, grouped to the latest date per `account_key`. Kept so existing Power BI relationships built on it keep working; new Power BI work should point at `vw_holdings_all` directly (one table, full history, the l1-l5 hierarchy available) and this view can eventually be retired the same way `vw_holdings_summary`/`vw_asset_allocation` were. Categories are now Cash/Investment/Retirement/Physical/Liability (Insurance folded into Cash, script 103; Retirement split out of Investment, script 100) — different from the Investment/Cash/Insurance/Physical/Liability set as of Session 20.

#### vw_net_worth_all_time (added 2026-09-15, script 105)
Unions `dbo.net_worth_history` (2011-2026 CSV backfill + interpolated gap-fill — see `net_worth_history` in Phase 4 Tables) with `vw_holdings_all` for one continuous account-level **monthly** series. Forward-fills each account's last known value across every calendar month with no snapshot — a plain "latest date in month" approach breaks badly for the pre-2020 years, where most accounts in Tom's CSV were only recorded annually (January): without forward-fill, April-December of those years would collapse to whatever one or two accounts happened to have an off-cycle update, swinging the "monthly total" from millions to near-zero. Doesn't fabricate anything past an account's latest known snapshot (a physical asset or liability whose last sync was last month simply carries that value forward, same forward-fill logic — not a gap, just not re-measured yet). Columns: `account_key`, `account_name`, `net_worth_category`, `month_start`, `as_of_date` (the actual snapshot date the month's value came from), `value`.

The historical Net Worth stacked-column chart's legend/stacking order is driven by a small calculated table, `NetWorthCategorySort` (added 2026-09-22) — one row per `net_worth_category`, ranked by that category's value in the most recent `month_start`, related to `vw_net_worth_all_time[net_worth_category]` with `Sort by Column` set inside the dimension table. Same technique as the Top Merchants page's `Category Sort` table — see BestMethods.

**Power BI modeling note:** don't relate `vw_net_worth_all_time` and `vw_holdings_all` to each other directly — they're two different grains of the same underlying data (one is literally built by aggregating the other) and relating two fact tables causes fan-out. Use whichever table fits the visual; relate each independently to the Calendar table instead. See BestMethods for the Calendar-table-date-range lesson this surfaced.

#### vw_account_freshness (added 2026-09-16, scripts 106-107)
Account-level freshness across every source `vw_holdings_all` covers (Baird, Plaid Investments, bank cash, insurance, physical, liability) plus `dbo.transactions`, in one place. Fills a gap `vw_source_freshness` never covered: that view only ever queried `dbo.transactions`, so it had no visibility into non-transactional monthly syncs like NWM (insurance) or the Principal 401k — an account could go stale there with nothing surfacing it. Adds `latest_value` (script 107) so a freshness check also shows what the last-known balance/valuation was, not just the date. Used in Step 2 of MonthlyProcedure.md as the pre-ingest freshness check, and referenced from the SessionStarter Data Health section.

#### Calendar Table Sort Orders
| Column | Sort By |
|--------|---------|
| MonthName | Month |
| MonthShort | Month |
| YearMonth | YearMonthSort |
| YearQuarter | YearQuarterSort |

---

### Enrichment Pipeline — Logic Order
Enrichment runs in strict priority order. Higher steps win; manual never gets overwritten.
Corrected 2026-08-03 — this table previously documented merchant_pattern and
plaid_category in the reverse of their real execution order, matching a stale
docstring inside enrich_transactions.py itself
rather than what the code actually executes (confirmed by reading the code
and its own inline comment: "merchant_patterns runs FIRST — specific
merchant match beats generic Plaid category / category_map runs SECOND —
Plaid category as fallback only").

**Corrected again 2026-09-03 (Session 17):** the "Historical carry-forward"
step had been in this table for 6+ months but **never existed in the
code** — the module docstring documented 4 steps and `main()` called 4
steps (see BestMethods "A documented pipeline step ... is not evidence it
was ever built"). It is now genuinely implemented as
`enrich_from_history()`, wired into `main()` **between category_map and
bonus_rule** (not after bonus, where this table used to place it). It
carries forward from the most recent prior row for the same
`merchant_name_raw` whose own `category_source` is a real decision
(`manual` / `merchant_pattern` / `historical` / `category_map` /
`bonus_rule` — `'unmatched'` excluded), writes
`category_source = 'historical_carryforward'` (distinct from legacy
pre-2024 `'historical'` from historical_mapping.sql) and
`category_confidence = 'MEDIUM'`. AFAS commits 557cdd1 + 4f0c052.

**Session 19 (2026-09-08):** `enrich_transactions.py` is now the **single
enricher for every source** — `enrich_apple_csv.py` / `enrich_hsa_csv.py`
were retired (they were drifted duplicates; see BestMethods "Duplicate
per-source enrichment scripts..."). The pattern matcher is the existing
Python-side one, which treats **only leading/trailing `%` as wildcards**
— a `%` embedded mid-pattern is deleted and the pattern silently can't
match (31 such patterns cleaned up, script 86). `load_transactions()`
no longer filters by date. `apply_fallback()` now only fills
`in_budget`/`type` where NULL, so an importer's own classification on an
unmatched row (e.g. HSA Employer Contribution → Income / not-in-budget)
survives. AFAS b1a3ef3.

| Step | Source | Logic |
|------|--------|-------|
| 1 | Merchant pattern | merchant_name_raw LIKE match in merchant_patterns, ordered by priority ASC then pattern ASC — runs first; a specific merchant match beats a generic Plaid category. **Same-priority note:** first textual match wins, so a broad pattern that is a substring of a specific one shadows it — more-specific patterns must sit at a strictly lower priority number (see ISSUE-012 / BestMethods). |
| 2 | Plaid category | plaid_category_raw → lookup in category_map table — fallback only, applied to rows merchant_patterns did not match |
| 3 | Historical carry-forward | `enrich_from_history()` — most recent prior real categorization for the same merchant_name_raw; `category_source = 'historical_carryforward'`, `category_confidence = 'MEDIUM'`. Implemented 2026-09-03. |
| 4 | Bonus rule | Hardcoded: Baird payroll → Pay/Amy; large Baird deposits → Bonus/Amy (threshold >[amount]) |
| 5 | Manual | Human override — category_source = 'manual', never overwritten by pipeline (a protection, not a pipeline step) |
| 6 | Fallback | Unmatched rows → category='Uncategorized', subcategory='General', type='Expense', in_budget=1, category_source='unmatched', category_confidence='LOW' (corrected 2026-08-03 — previously set type='Other'/in_budget=0, contradicting Category_Taxonomy.md's documented default) |

**Sign convention (as documented — enforcement currently has a known bug, see ISSUE-023):**
- INCOME and TRANSFER_IN Plaid categories → stored as positive (abs value)
- LOAN_PAYMENTS and BANK_FEES → should be stored as negative (outflows) per this
  documented convention, but plaid_sync.py's INFLOW_CATEGORIES set currently
  includes both incorrectly, causing them to post positive. Not yet fixed
  as of 2026-08-03 — see ISSUE-023.
- All other debits → negated at ingestion (-tx["amount"])

---

### AI Agent Layer (Phase 5 — all three agents built; see Python Scripts Inventory)
Three agents, each reading from FinanceDB views and external inputs:

| Agent | Primary Data Sources | External Input | Output |
|-------|---------------------|----------------|--------|
| Spending Intelligence | vw_category_yoy, vw_monthly_spend, vw_cash_flow, vw_budget_vs_actual | User-defined budget targets (budget_targets table) | Spending adjustment recommendations |
| Portfolio Rebalancing | vw_holdings_all, positions, retirement_plan_funds, pending_position_changes | yfinance (free, delayed) | Rebalancing recommendations |
| Estimated Tax | tax_inputs, paystub_snapshots, tax_return_history, holdings plan | Tom's Estimated Tax Calculation workbook (cross-check) | Estimated tax, payments, safe harbor, outlook |
| Holdings Strategy | vw_holdings_summary, vw_net_worth, vw_liability_summary | Risk tolerance profile | Holdings add/reduce/reallocate recommendations |

**Risk tolerance profile:** To be defined as a structured input — either a document or a dedicated `risk_profile` table in FinanceDB with target allocations, time horizon, and liquidity needs.

**Net worth inputs for AI agents:**
- Financial assets: `vw_holdings_summary` + `vw_account_balances`
- Physical assets: `physical_asset_valuations` (latest per asset)
- Insurance assets: `insurance_asset_valuations` (latest per policy) — NWM Tom + Amy seeded
- Liabilities: `vw_liability_summary` — Rocket Mortgage + US Bank LOC seeded

---

## Python Scripts Inventory

*Moved from SessionStarter.md (Section 5c — keep SessionStarter lean).*

| File | Purpose | Status |
|------|---------|--------|
| scripts/spending_agent.py | **NEW 2026-11-02** — Phase 5 Spending Intelligence agent. Read-only; computes month vs budget, anomalies and YTD vs last year in Python, Claude (`claude-opus-5-5`) writes the narrative; saves to `AGENT_REPORT_DIR` and publishes to Notion "Monthly Spending Reviews". Flags `--month`, `--dry-run`, `--no-notion`. Needs ANTHROPIC_API_KEY (expires 2027-02-03) and NOTION_TOKEN in `.env`. | ✅ 2026-11-02 (`3a6da77`) |
| scripts/notion_publish.py | **NEW 2026-11-02** — stdlib Notion publisher: Markdown (headings, bullets, numbered lists, tables, bold, code) to blocks; creates or replaces a same-titled child page. Connection must be added to the parent page (404 otherwise). | ✅ 2026-11-02 |
| scripts/holdings_agent.py | **NEW 2026-11-02** — Phase 5 Holdings Strategy agent. Read-only. Reads `vw_holdings_all`, `risk_profile_*`, `account_buckets`, `education_schedule`, `cash_plan_adjustments`, `vw_baird_activity` (PIM fees). Computes allocation drift, bucket-aware liquidity, annual cash plan, PIM-vs-VUSXX fee comparison, Baird dividend plan (shares x per-share, taxes the same December, break-even dividend), the December leftover split (shares vs LOC paydown) and account-to-account moves; Claude writes the narrative; publishes to "Monthly Holdings Reviews". Open assumptions: ISSUE-052. | ✅ 2026-11-02 (`d21bbe4`, `54d3bab`) |
| scripts/rebalancing_agent.py | **NEW 2026-11-03** — Phase 5 Portfolio Rebalancing agent. Imports `holdings_agent` as H for allocation and buckets; reads all positions (including 401(k) mutual fund tickers); yfinance (free, delayed, unofficial) for 1/3/6/12-month returns vs SPY/AGG, 52-week-high distance and trailing P/E; single-stock cap, 27.2% capital-gain tax estimate; Claude writes the six-section narrative; publishes to "Monthly Rebalancing Reviews" (env NOTION_REBALANCE_PAGE_ID). Flags `--dry-run`, `--no-notion`, `--no-market`. requirements.txt gained `yfinance`. | ✅ 2026-11-03 (`628ac4e`) |
| scripts/load_dividend_plan.py | **NEW 2026-11-05** — writes a dated snapshot of the Holdings plan's December dividend allocation (taxes split federal/Wisconsin with minimum/suggested/maximum, cash to Associated, kept in the Baird money market, LOC paydown, May share purchase, April tax balance) to `dbo.dividend_allocation_plan` for the Power BI Dividend Allocation page. No model calls; `--dry-run`. Warns if the plan's December tax setting differs from the tax agent's suggested payment. | ✅ 2026-11-05 (`049d630`, latest `f492084`) |
| scripts/tax_agent.py (Session 31 changes) | Suggested Q4 payment rule (percentage of the balance, never below the minimum, whole thousands, federal and Wisconsin separately) and `q4_payment_range`; cross-check skipped when the workbook is locked in Excel. | ✅ 2026-11-05 |
| scripts/holdings_agent.py (Session 31 changes) | May share purchase (dollars set aside in December, shares counted at book value, IRAs buy in May too), rounded transfer to Associated, suggested tax rule for later years with the unpaid share set aside for April. | ✅ 2026-11-05 |
| scripts/load_budget_scenario.py | **NEW 2026-11-05** — rewrites `budget_scenario_baseline` (trailing 12 months by category) and inserts scenario rows only if missing; derived rows (college, mortgage, bonus, large purchases from one-time items, the Marquette removal on Children) are refreshed; notes are shown only in the year they first apply. `--dry-run` prints the baseline |
| scripts/budget_scenario_xlsx.py | **NEW 2026-11-05** — `export` writes `Budget Scenario.xlsx` (percent change sheet; set amounts and notes sheet) to the AFAS OneDrive folder; `import` reads Tom's edits back (derived rows are not editable) |
| scripts/update_plan.py | **NEW 2026-11-16** — one command from the Excel sheets to Power BI: loads paystub PDFs, reads the blue inputs of `Estimated Tax Calculation.xlsx` into `tax_inputs` and the dividend per share into settings, sets `tax_2026_projected_balance` and `baird_dec2026_tax_payment` from the tax agent, imports `Budget Scenario.xlsx`, rewrites the dividend plan snapshot. Flags `--dry-run`, `--reports`, `--baseline`. Workbooks are read from a temporary copy so Excel can stay open. |
| scripts/load_paystub.py | **NEW 2026-11-16** — parses Amy's payslip PDFs (`AJ Payslip*.pdf`, AFAS OneDrive folder) with pypdf and inserts new check dates into `paystub_snapshots` |
| scripts/notion_publish.py (addition) | **2026-11-17** — `saved_report(report_dir, prefix, month)` returns the latest saved report; each agent's `--publish-saved` uses it to publish with no database or Claude call. Agents read `AFAS_NOTION_TOKEN` first, then `NOTION_TOKEN`. |
| scripts/baird_share_plan_xlsx.py | **NEW 2026-12-01** — `export` writes `Baird Share Plan.xlsx` (one row per December: plan and your-value columns for book value per share, dividend per share, Super-Roth, 401(k) catch-up to the Roth, note); `import` stores your values in `dbo.baird_share_plan_inputs` (blank = plan; Dec of the first year's dividend stays with the tax workbook). Read from a temporary copy. |
| scripts/holdings_agent.py (Session 35 changes) | Applies `baird_share_plan_inputs` to the main plan run (book value chains from the prior year so an edited year carries forward; dividend overrides from the second December; Roth adds Super-Roth plus catch-up); at `baird_leftover_to_shares_pct` 100 the rounding remainder stays as cash and no LOC paydown is made; `holdings_projection` returns `baird_may_purchases` (per May and account: current shares, dividend dollars, catch-up, Super-Roth, purchase dollars, shares bought, held after) and the report has a Baird Shares Bought Each May table. |
| scripts/load_dividend_plan.py (Session 35 addition) | Also writes `dbo.baird_share_purchase_plan` (27 rows: nine Mays x three Baird accounts) from the same plan run. |
| scripts/update_plan.py (Session 35 addition) | Step 3b imports `Baird Share Plan.xlsx`; step 5 re-exports it with the new plan values (skipped while the workbook is open). |
| scripts/get_plaid_tokens.py (Session 35 change) | Update mode sets `account_selection_enabled` so an item that returns NO_ACCOUNTS can re-select its accounts. |
| scripts/holdings_agent.py (Session 32 changes) | Reads `vw_budget_scenario`: when a plan year has scenario rows, income, expenses, college, mortgage and large purchases come from it; cash floor excludes large purchases |
| scripts/tax_engine.py | **NEW 2026-11-04** — Pure-Python estimated federal + Wisconsin income tax (married filing jointly, 2026 law): regular tax with qualified dividends and long-term gains, itemized vs standard deduction (charity floor, 2/37 limit), AMT, net investment income tax, additional Medicare tax; Wisconsin with the 30% gain exclusion and credits; `dividend_tax()` (tax with vs without the Baird dividend); `project_paystub()` (year-to-date plus remaining paychecks). A port of `Estimated Tax Calculation.xlsx`, verified to match its federal and Wisconsin totals to the dollar. Brackets/deductions index at a planning rate after 2026. | ✅ 2026-11-04 |
| scripts/tax_agent.py | **NEW 2026-11-04** — Phase 5 Estimated Tax agent. Imports `holdings_agent` and `tax_engine`; reads `tax_inputs`, `paystub_snapshots`, `tax_return_history`, the Taxes category; estimate, payments, safe-harbor test, payment options, dividend sensitivity, extra-withholding idea, workbook cross-check (reads the workbook's Payment Summary), 8-year outlook; Claude writes the narrative; publishes to "Estimated Tax Reviews" (env NOTION_TAX_PAGE_ID, the connection must be added to that page). Flags `--dry-run`, `--no-notion`. | ✅ 2026-11-04 (`d4ae34c`) |
| scripts/holdings_agent.py (Session 30 changes) | Rolling 8-year plan with one extra internal year; flat per-share dividend with rising book value; Baird Capital over five years; 3-month floor; mortgage payoff; `retirement_contributions()` (pre-tax vs after-tax); `holdings_projection()` (holdings by year with drivers, fixed income path, milestones); pro-forma `apply_pending_changes()`; tax engine drives December taxes; cash flow, holdings, fixed income path and tax tables. | ✅ 2026-11-04 (latest `4b2b9fe`) |
| scripts/rebalancing_agent.py (Session 30 changes) | Fund-level 401(k) plan from `retirement_plan_funds` (now shown as done), IRA ETF plan when shifts exist, contribution election and revisit note, fixed income path table; positions include the pro-forma changes. | ✅ 2026-11-04 |
| scripts/holdings_agent.py (Session 29 changes) | Baird stock as its own class outside targets; ex-Baird targets 80/10/3/7; actual Baird dividends and shares read from data; income model (Amy pay/bonus, flat Whit college, Marquette and Tesla one-time adjustments); plan cash exclusions and reserve; Baird Capital pending call and unfunded commitment; four-bucket December dividend (`dividend_cash_plan`) with a per-account bucket-2 breakdown. Settings live in `risk_profile_settings` (scripts 157-165). | ✅ 2026-11-03 (latest `29c9994`) |
| plaid_sync.py | Shared sync module | ✅ 2026-10-01 (commit `6f232b9`): `_sync_institution()` now skips any transaction Plaid reports as `pending` (added/modified) instead of storing it — eliminates the pending/settled duplicate-row class at the source; logged via `skipped_pending` in the returned dict. `removed` transaction_ids from Plaid are still only counted (`len(removed)`), never acted on — no DELETE is issued for them; this is by design, not a gap (confirmed by code read 2026-10-01). Earlier: both known bugs fixed AND deployed 2026-09-01 (confirmed via VS Code's "Files (Read-only)" remote view — both had been drafted-but-undeployed since Session 14): (1) plaid_category_raw now extracts a clean category string instead of storing full JSON; (2) INFLOW_CATEGORIES no longer includes BANK_FEES/LOAN_PAYMENTS (ISSUE-023). Still does not write to run_log (ISSUE-016, carried over). |
| enrich_transactions.py | **The single enricher for every source** (Plaid CHASE/ASSOCIATED_PERSONAL/AMEX, Apple Card CSV, HSA CSV) as of 2026-09-08 | ✅ 2026-09-16 (AFAS 3b6989d): fixed the "only write real changes" comparison — it compared rows by *position*, not `transaction_id`, so a full run flagged 9,604 of 16,754 rows as changed (most were untouched — `enrich_from_merchant_patterns`/`enrich_from_history` both reorder rows via `pd.concat(ignore_index=True)`, breaking positional alignment with the pre-pipeline snapshot). Not a data-safety bug (`write_results()` targets `transaction_id`) but destroyed `updated_at` as a "genuinely modified" signal. Verified: an immediate full re-run now reports "0 of 16,754 rows actually changed." Earlier: 2026-09-08 (AFAS b1a3ef3) `enrich_apple_csv.py` + `enrich_hsa_csv.py` retired — this file already had no source filter; `load_transactions()` date cutoff removed; `apply_fallback()` now only fills `in_budget`/`type` where NULL. **Matcher note:** only leading/trailing `%` are wildcards; a mid-pattern `%` is dead. Earlier still: `enrich_from_history()` carry-forward step (2026-09-03, AFAS 557cdd1 + 4f0c052); write-back scoped to changed rows (ISSUE-035); apply_fallback() defaults + `--unenriched-only` retry (2026-08-03). |
| scripts/taxonomy_audit.py | Read-only taxonomy-drift diagnostic (4 checks: undocumented category/subcategory combos in merchant_patterns / category_map / transactions; same-priority pattern shadowing). AFAS 13b959e. | ✅ 2026-09-08: (a) ISSUE-041 (AFAS 6c652ae) — parses `Category_Taxonomy.md`'s `## Full Taxonomy` block live every run, no hardcoded dict, exits 2 on parse failure; (b) AFAS 1db78e4 — Check 4 no longer false-flags no-wildcard exact-match patterns (`ACT`, `IRS`) as substring collisions. As of session end: Checks 1/2/3 = 0, Check 4 = 207 (8 benign `[DIFFERENT DEST]` + 199 cosmetic `[same dest]`). |
| scripts/plaid_transaction_name_check.py | **NEW 2026-09-03** — read-only Plaid /transactions/get diagnostic (CHASE/ASSOCIATED_PERSONAL/AMEX); prints raw name / merchant_name / PFC. No writes, not in any pipeline. AFAS 2ad1bf2. | ✅ Live |
| plaid_client.py | Plaid SDK wrapper | ✅ Ready |
| balance_sync.py | Associated balance pull | ✅ Live |
| nwm_sync.py | NWM Tom + Amy cash value sync | ✅ Live — both Items reconnected 2026-08-01 |
| principal_sync.py | Pulls Principal/Baird 401k holdings via Plaid Investments (/investments/holdings/get), upserts dbo.accounts/dbo.securities/dbo.holdings. Created 2026-08-01. | ✅ 2026-09-14 (ISSUE-009 closed, AFAS 0cee6b6): wired into the pipeline, now run via `http_monthly_ingest_all` (Session 22) rather than the deregistered `monthly_sync.py` timer. Also captures Plaid's `sector`/`industry` fields into `dbo.securities` (sql/96) — **confirmed live in production 2026-09-16**: queried `dbo.securities` directly after a real `http_monthly_ingest_all` run and found 10 of 11 current 401k holdings carrying real sector/industry data (`Miscellaneous` / `Investment Trusts or Mutual Funds`) with `updated_at` timestamped that same run. The 11th (MINGX) is a holding sold out of the account before August — its security row is a stale pre-fix leftover, not evidence the fix is missing; harmless since it's no longer an active holding. |
| import_hsa_transactions.py | Imports Bank of America HSA cash-ledger CSV (Run_Monthly/imports/HSA/HSA_Transactions_*.csv) into dbo.transactions. type/in_budget set deterministically at import (not enrichment-dependent) — 4 known non-spending description types whitelisted, everything else treated as real spending/income typed by amount sign. category/subcategory left NULL for `enrich_transactions.py`. Created 2026-08-01. transaction_id hashes normalized (parsed) date/amount — fixed 2026-09-01 after BofA export-formatting drift caused ~400 duplicate groups; watermark check warns on unexpectedly-new IDs. UTF-8 stdout fix applied. | ✅ **Rewritten insert-only 2026-10-01** (commit `b1fd9aa`) — the prior `MERGE ... WHEN MATCHED THEN UPDATE` unconditionally overwrote `merchant_name_raw`/`type`/`in_budget` on every re-sync, silently reverting manually-reviewed work (found when today's resync reverted script 118's corrections and 60 ISSUE-043 merchant-text restorations — restored via script 135). Now a plain INSERT, guarded by an in-memory existing-ID set; a new ID dated on/before the HSA watermark is logged for manual review instead of inserted. `merchant_name_raw` now falls back Merchant Name → Consumer Note → Description. Supports `--dry-run`. Also: the last 9 rows on the pre-2026-09-01 raw-text hash scheme re-keyed to the current normalized scheme (script 134) — 466/466 HSA rows now on one scheme. Live — 466 canonical rows |
| import_hsa_holdings.py | Imports Bank of America HSA "Fund Summary" CSV (value-only, no units/price available in this export) into dbo.holdings. Snapshot date parsed from filename. Created 2026-08-01. UTF-8 stdout fix applied 2026-09-01. | ✅ Live — 2 holdings, value confirmed reconciled to the CSV export. |
| import_baird_holdings.py | Baird holdings CSV → baird_holdings | ✅ Ready — Total-row detection bug fixed 2026-08-01 (was checking wrong column). **2026-10-01:** added `"IRA - PE Millennium"` (new CAIS-administered private-equity feeder account) to `CANONICAL_ACCOUNT_NAMES`; blank Cost/Unit Cost/Unrealized G/L cells on that account's holding confirmed to parse to NULL cleanly. |
| import_baird_activity.py | **NEW 2026-09-16** — Baird Activity CSV (buys/sells, fees, dividends/interest/cap gains) → `dbo.baird_activity`, categorized by `vw_baird_activity`. Pure review/visibility, does not feed Budget vs Actual. Reuses `import_baird_holdings.py`'s account-name normalization + currency parser. Handles two different column layouts Baird has already used across export vintages (auto-detected from the CSV header), plus a plain-signed vs accounting-style Amount/Price format difference between them. `activity_id` hashes parsed values + an occurrence counter (never raw CSV text) so Tom's normal overlapping monthly export window is idempotent on re-import. | ✅ Live — 673 rows backfilled (2026-01-01 through 2026-09-16, BKG/PIM history plus all 9 other Baird accounts from May onward); verified idempotent by reimporting both files with no row-count change. **2026-10-01:** added `Deposit-journal`/`Withdrawal-journal`/`Other-adjust` (new activity types from funding IRA - PE Millennium) to `KNOWN_ACTIVITY_TYPES`; `vw_baird_activity` maps all three to Cash Movement (script 133). |
| monthly_sync.py | Monthly timer (1st of month, 03:00 UTC) — balance_sync + nwm_sync + principal_sync | ⚠️ **Deregistered 2026-09-16** (AFAS bd3ce83) — no longer imported in `function_app.py`, so this timer does not fire. Deliberately disabled: it fired on the same schedule Azure SQL was still auto-paused (ISSUE-032), always needing a manual DB resume beforehand anyway. `http_monthly_ingest_all` (in `http_ingest.py`) now covers the same syncs, plus transactions, as one manual call. File left in place for reference, not deleted. |
| import_apple_csv.py | Apple Card monthly CSV import. Lives in Run_Monthly\, auto-discovers files, auto-moves to imported\. Stores Apple's CSV "Category" column in `plaid_category_raw` (no Plaid involvement — the column name is a legacy misnomer). | ✅ **2026-11-01 (commit `700e390`): old-dated hold now compares each row's Clearing Date against `MAX(authorized_date)`** (fallback to purchase date) — purchases clearing after the prior export and refunds Apple back-dates to the original purchase were being held every month. **Rewritten insert-only 2026-10-01** (commit `9516e44`), mirroring the same-day HSA importer fix — the prior MERGE's `WHEN MATCHED` partially protected `category_source`/`category_confidence`/`in_budget` but still unconditionally overwrote `merchant_name_raw`/`type` on every re-sync (same flaw class as the HSA bug). Now a plain INSERT with an existing-ID guard and a watermark check (new-but-old-dated rows logged for review, not inserted); supports `--dry-run`. `transaction_id` hashing itself (raw-text, not normalized) deliberately left unchanged — out of scope for this fix. Earlier: 2026-09-08 (AFAS b1a3ef3): inserts `category_source = NULL` (was `'historical'` — collided with the ~6k genuinely backfilled `'historical'` rows); MERGE re-default guard now treats only `NULL`/`'unmatched'` as "not yet enriched". Enrichment is now `enrich_transactions.py` (the Apple-specific enricher was retired). 2026-09-01: MERGE CASE protection for already-enriched rows; UTF-8 stdout fix. |
| timer_sync.py | Monthly timer trigger (1st @ 03:00 UTC) — Plaid transactions (Chase/Amex/Associated Personal) | ⚠️ **Deregistered 2026-09-16** (AFAS bd3ce83) — same reasoning as `monthly_sync.py` above; no longer imported in `function_app.py`. `http_monthly_ingest_all` covers this too. File left in place for reference. |
| http_ingest.py | Manual HTTP triggers — http_ingest, http_balance_ingest, http_nwm_sync, http_principal_ingest, and (2026-09-16, AFAS bd3ce83) **http_monthly_ingest_all** — runs all four in one call, the one-click replacement for the two now-deregistered timers. The 4 single-source routes stay for targeted retries (e.g. only one source hit `ITEM_LOGIN_REQUIRED`). | ✅ Live |
| get_plaid_tokens.py | Local Flask tool for Plaid token acquisition | ✅ 2026-09-16 (AFAS 602f0d3): each institution's existing-token box now pre-fills automatically from `local.settings.json` (the script already loaded these into the environment for `PLAID_CLIENT_ID`/`PLAID_SECRET` — no reason the reauth boxes couldn't too). Fixes a live failure: an empty token box launched a brand-new Link session instead of true update mode, and institution search matched the wrong entity ("Kabbage" instead of Amex). Earlier: added Plaid Link update-mode support (existing-token field per institution) and NW Mutual Tom/Amy cards, both 2026-08-01. |
| db.py | DB connection | ✅ Ready — retry-with-backoff on Azure SQL error 40613 (auto-pause collision) added 2026-09-02, confirmed present in live code. Largely moot as of 2026-09-16 — the automated timers that used to collide with auto-pause (ISSUE-032) are deregistered; every sync is now a manual trigger run after an explicit DB resume (Step 0 of MonthlyProcedure.md). |
| scripts/deploy_function_app.ps1 | **NEW 2026-10-01** — wraps VS Code's "Deploy to Function App" step. `.funcignore` is confirmed NOT honored by this app's Flex Consumption deploy path (verified by downloading and unzipping the actual deployed package twice), so this script physically moves non-runtime folders (`Run_Monthly\imports`, `scripts`, `sql`, `.claude`, `powerbi`, plus any stray `*.csv`/`*.xlsx`) to a location genuinely outside the repo before the manual VS Code deploy step, then restores everything afterward (`finally` block, always runs, verifies each path on restore). Self-relaunches from a temp copy first since it needs to move its own parent folder (`scripts\`). Warns loudly but does not move `local.settings.json`/`.env`. **Use this for every future Function App deploy** — a prior deploy had shipped raw financial CSVs and this repo's own scripts folder inside the deployed package. | ✅ Live — `-WhatIf` dry-run tested, one real deploy completed clean (verified via direct package download/unzip). |

---

## Security Notes
| Item | Current State | Target State |
|------|--------------|--------------|
| SQL Auth | Username/password via env vars | Managed Identity (deferred) |
| Plaid tokens | Production — Chase, Associated Personal, Amex, NWM Tom, NWM Amy live | Baird pending (ISSUE-008); Principal pending (ISSUE-009) |
| Plaid product authorization | Balance product requested 2026-06-15 (Production, use case: Other / account aggregation) | Pending Plaid approval (ISSUE-010) |
| Function auth | Default (function key) | Review before Phase 5 |
| Power BI | Scheduled refresh live (4:00 AM CT) | Service principal auth (future) |

---

## Incident History

### 2026-08-03 — plaid_category_raw JSON-vs-string mismatch (ISSUE-019 root cause)
plaid_sync.py's _sync_institution() has been storing the entire
personal_finance_category JSON object (via json.dumps()) in
dbo.transactions.plaid_category_raw since Plaid's v2 personal finance
category API was adopted, rather than a single clean category string.
DB_Schema.md documents this column as "Plaid's raw category string"
(singular value) and enrich_transactions.py's category_map matching does
an exact string comparison — meaning this lookup has effectively never
succeeded for any Plaid-synced transaction (CHASE/ASSOCIATED_PERSONAL/AMEX),
not just the June/July 2026 backlog that originally surfaced the issue.
Scoping confirmed impact contained to 2026 (64 rows) — the JSON blob
formatting appears to postdate whatever Plaid API version bump introduced
personal_finance_category in its current form. Fix: extract
personal_finance_category.detailed (fallback .primary, then the legacy v1
category list) at ingestion. Historical rows backfilled via script 59.
**Lesson: a documented column description ("raw category string") is not
the same as a verified one — the actual stored format should be spot
-checked directly against what a downstream consumer (category_map) expects
to match, not assumed from the column's name or comment.**

---

### 2026-08-01 — Silent production outage (dotenv)
python-dotenv was added to db.py's local dependencies during the July session but never added to requirements.txt. The deployed Function App crashed on every cold start (ModuleNotFoundError: No module named 'dotenv'), causing the trigger indexer to find 0 functions — not a portal display quirk, a genuine failure. This silently killed all automated syncing (daily transactions, monthly balance/NWM sync) for at least 6 weeks, discovered only when investigating an apparently-isolated Amex sync failure. Fixed by adding python-dotenv to requirements.txt, reinstalling into .python_packages\lib\site-packages, and redeploying.
**Lesson: local script success does not guarantee deployed Function App success — .env and local.settings.json can mask a dependency gap that only surfaces in the deployed environment.**

### 2026-08-01 — Hardcoded production credentials in get_plaid_tokens.py

get_plaid_tokens.py hardcoded PLAID_CLIENT_ID and PLAID_SECRET as plain-
text literals rather than loading them from local.settings.json, violating
Master Protocol section 6. Found and fixed same session it was discovered
— TechnicalArchitecture.md's own Environment Variables table already
documented these two keys as expected in local.settings.json, so the fix
was a straightforward swap to the existing established values rather than
a new credential to generate. **Lesson: standalone local-only scripts
(never deployed to Azure) can accumulate security debt that deployment-
focused reviews won't catch, since they're outside the Function App's own
audit surface.**

---

## SQL Scripts — Run Order Reference

*Moved from SessionStarter.md (Section 5c — keep SessionStarter lean).*

Phase 1–4 through Session 11: 01–45_*.sql (see DecisionLog for details)

Session 12 (2026-08-01):
                           46_physical_asset_valuations_august2026.sql
                           47_us_bank_loc_balance_august2026.sql
                           48_mortgage_rate_correction_and_backfill.sql
                           49_mortgage_balance_august2026.sql
                           50_baird_main_brokerage_rename_fix.sql
                           51_holdings_table_add_missing_columns.sql

Session 13 (2026-08-01):   52 through 58 (see DecisionLog 2026-08-01 Session 13 for detail)

Session 14 (2026-08-03):
                           59_backfill_plaid_category_raw_json_fix.sql
                           60_category_map_generic_fallbacks_backlog.sql
                           61_merchant_patterns_recognized_vendors_backlog.sql

Session 15 (2026-09-01):
                           55_hsa_ticker_update.sql (run 2026-08-01, file itself
                             not committed until this session — repo gap fixed)
                           62_hsa_transaction_duplicate_cleanup.sql
                           63_august_uncategorized_backlog.sql
                           64_issue023_sign_correction.sql
                           65_apple_merchant_pattern_and_duplicate.sql

Session 16 (2026-09-02):
                           66_backfill_missing_account_id_pre_fe.sql
                           67_baird_main_brokerage_rename_fix_ju.sql
                           68_hsa_orphaned_null_account_id_dupli.sql
                           69_marquette_payroll_misclassificatio.sql
                           70_venmo_check_review_backlog_classif.sql
                           71_category_reviewed_reset.sql

Session 17 (2026-09-03): **no numbered scripts committed.** All SQL this
session was run ad-hoc: `CREATE VIEW dbo.vw_needs_review` and
`dbo.vw_potential_duplicates`; the 421-row Needs Review backlog cleanup;
taxonomy-drift corrections (U-club / Airlines / Hotels / Fitness pattern
renames, `%MARQUETTE UN%` priority → 40); 5 new merchant_patterns
(WISCONSINGOV, Dave's Hot Chicken, ATM W D U S BANK, 1-800-FLOWERS,
INDULGENCE CHOCOLAT); ~40 manual transaction corrections; 10 duplicate-row
deletions. **Gap accepted 2026-09-16** — Tom's call: this SQL is already
live in the DB; reconstructing it as numbered scripts now is paperwork
with no functional benefit. Not being reconstructed.

Session 18 (2026-09-04):
                           72_work_expense_pattern_cleanup.sql
                           73_shadow_pattern_priority_fixes.sql
                           74_ascension_donation_pattern_removal.sql
                           75_shadow_pattern_batch2.sql
                           76_issue040_gifts_subcategory_normali.sql
                           77_bucket1_taxonomy_renames.sql
                           78_transfer_savings_pattern_fix.sql

Session 19 (2026-09-08):
                           79_marquette_sixt_taxonomy_cleanup_session19.sql
                           80_shadow_pair_priority_fixes_session19.sql
                           81_pattern_destination_fixes_session19.sql
                           82_issue042_books_gaming_manual_recategorize.sql
                           83_issue039_act_pattern_exact_match.sql
                           84_issue038_apple_enrichment_cleanup.sql
                           85_issue038_irs_pattern_exact_match.sql
                           86_python_matcher_broken_pattern_cleanup_session19.sql
                           87_issue038_shopping_category_map_remap.sql

Session 19 cont. (2026-09-08):
                           88_issue043_apple_uncategorized_backlog.sql
                           89_issue012_checks1-3_undocumented_combos.sql
                           90_issue012_check4_shadow_collisions.sql
                           91_issue012_final_check1-2_items.sql
                           92_issue012_check4_hotel_summerfest_cluster.sql
                           93_issue012_check_pattern_and_rent_map_cleanup.sql

Session 20 (2026-09-14):
                           94_vw_net_worth_add_principal_401k.sql
                           95_vw_holdings_all_consolidated.sql
                           96_securities_sector_industry_diversified_fix.sql
                           97_securities_type_normalize_and_asset_classification.sql
                           98_vw_net_worth_include_hsa.sql

Session 21 (2026-09-15):
                           99_vw_holdings_all_single_net_worth_table.sql
                           100_vw_holdings_all_retirement_category.sql
                           101_df_checking_include_kids_rename.sql
                           102_vw_holdings_all_account_hierarchy.sql
                           103_net_worth_category_insurance_to_cash.sql
                           104_net_worth_history_table.sql
                           105_vw_net_worth_all_time_monthly.sql

Session 22 (2026-09-16):
                           106_vw_account_freshness.sql
                           107_vw_account_freshness_add_value.sql
                           108_tesla_monthly_depreciation_september2026.sql
                           109_house_valuation_september2026.sql
                           110_drop_dead_holdings_views.sql
                           111_baird_activity_table.sql
                           112_vw_baird_activity.sql
                           113_vw_baird_activity_add_asset_bought.sql
                           114_ira_tom_missing_pim_fees.sql
                           115_ira_roth_tom_missing_pim_fees.sql
                           116_backfill_2025_budget_sep_dec_from_2026.sql
                           117_property_tax_budget_2026.sql
                           118_hsa_income_type_and_in_budget_fixes.sql

Session 23 (2026-09-21):
                           119_fix_budget_vs_actual_refund_netting.sql
                           120_budget_vs_actual_signed_net_by_type.sql
                           121_rideshare_credit_to_travel_transportation.sql
                           122_credits_stored_as_charges_sign_fix.sql

Session 24 (2026-09-22):
                           123_liability_balances_september2026.sql
                           124_drop_retired_summary_views.sql

Session 25 (2026-10-01):
                           125_hsa_drift_duplicate_cleanup_october2026.sql
                           126_liability_balances_october2026.sql
                           127_physical_asset_valuations_october2026.sql
                           128_september2026_uncategorized_review.sql
                           129_september2026_needs_review_corrections.sql
                           130_vw_needs_review_pending_filter.sql
                           131_pending_transaction_cleanup.sql
                           132_security_sectors_cais_millennium.sql
                           133_vw_baird_activity_journal_adjust_types.sql
                           134_hsa_rekey_old_hash_scheme.sql
                           135_hsa_restore_reverted_review_work.sql

Session 26 (2026-10-06 — undocumented; descriptions from AFAS commit messages only):
                           136-137 Apple type/in_budget mapping; Other is always out of budget
                           138 category_map Cash Advance row to Other / out of budget
                           139-141 October review follow-ups (Avis rule, Showtownapparel, bulk confirm, exact TOWN pattern)
                           142 illy coffee at or above a threshold -> Groceries / General
                           143 vw_baird_activity: 2025 activity layout, Sold - Cancel -> Trade
                           144_projection_tables.sql
                           145_vw_projection_cashflow.sql
                           146_projection_account_map_category_key.sql

Session 27 (2026-11-01):
                           147_liability_balances_november2026.sql
                           148_physical_asset_valuations_november2026.sql
                           149_november2026_uncategorized_review.sql
                           150_november2026_needs_review_and_grand_geneva.sql

Session 28 (2026-11-02):
                           151_tesla_oct_service_to_car_maintenance.sql
                           152_holdings_strategy_profile_tables.sql
                             (risk_profile_targets, risk_profile_settings,
                              account_buckets, education_schedule)
                           153_cash_plan_settings.sql
                             (plan settings + empty cash_plan_adjustments)
                           154_baird_dividend_cash_plan_settings.sql
                             (shares 66,180, price 37.55, $7.50/$7.00 dividend,
                              $135K Dec taxes, 2,300 shares added, loan 6.25%)

Session 29 (2026-11-03):
                           155_baird_stock_dividend_2025.sql
                           156_vw_baird_activity_baird_stock_dividend.sql
                             (Baird Stock Dividend category + 7 activity types)
                           157_risk_targets_ex_baird_fi10.sql
                           158_plan_income_college_and_one_time_items.sql
                             (cash_plan_adjustments gains is_one_time)
                           159_baird_shares_added_50_50.sql
                           160_plan_cash_reserved_current_year.sql
                           161_rebalancing_agent_settings.sql
                             (single_stock_max_pct, cap_gain_tax_rate_pct)
                           162_pending_baird_capital_call.sql
                           163_baird_capital_unfunded_commitment.sql
                           164_baird_capital_commitment_and_pim_sweep.sql
                           165_round_share_purchase.sql

Session 30 (2026-11-04):
                           166_holdings_review_amy_notes_and_401k_menu.sql
                             (new settings; dbo.retirement_plan_funds, the 401(k) menu)
                           167_holdings_review_flat_dividend_and_projection.sql
                           168_amy_bonus_230k_pretax_equals_base.sql
                           169_amy_bonus_2027_multiple.sql
                           170_pending_position_changes_and_contribution_elections.sql
                             (dbo.pending_position_changes, dbo.contribution_elections)
                           171_holdings_plan_to_2034_mortgage_hsa_book_value.sql
                           172_rolling_8_year_plan_and_book_value_note.sql
                           173_tax_switch_and_return_history.sql
                             (dbo.tax_return_history)
                           174_tax_q4_160k_and_amy_base_255k.sql
                           175_cash_floor_3_months.sql
                           176_tax_inputs_and_paystub_snapshots.sql
                             (dbo.tax_inputs, dbo.paystub_snapshots)
                           177_tax_payments_made_and_hsa_stub_amount.sql
                           178_paystub_2026_10_30.sql

Session 31 (2026-11-05):
                           179_vw_baird_dividend_flow.sql
                           180_vw_baird_dividend_flow_may_purchases.sql
                           181_may_share_purchase_dollars.sql
                           182_dividend_allocation_plan_and_view.sql
                             (dbo.dividend_allocation_plan, dbo.vw_dividend_allocation)
                           183_tax_suggested_payment_rule.sql
                           184_tax_2026_projected_balance.sql
Session 32 (2026-11-05):
                           185_budget_scenario.sql
                             (dbo.budget_scenario_baseline, dbo.budget_scenario, dbo.vw_budget_scenario)
                           186_budget_scenario_no_adjustments.sql
                             (Adjustments line removed; Marquette removal applied to Children; sort_rank added to the view)
Session 35 (2026-12-01):
                           189_principal_401k_new_account_id.sql
                           190_security_sectors_dec_2026.sql
                           191_liability_balances_december2026.sql
                           192_physical_asset_valuations_december2026.sql
                           193_december2026_uncategorized_review.sql
                           194_december2026_venmo_paypal_review.sql
                           195_december2026_needs_review.sql
                           196_clear_pending_baird_capital_call.sql
                           197_chase_payment_mobil_pattern.sql
                           198_tesla_november_charges.sql
                           199_baird_leftover_all_to_shares.sql
                           200_plaid_fixed_income_classification.sql
                             (vw_holdings_all: security_sectors Fixed Income wins for Plaid funds)
                           201_baird_share_plan_tables.sql
                             (dbo.baird_share_plan_inputs, dbo.baird_share_purchase_plan, dbo.vw_baird_share_purchase_plan)
                           202_baird_holdings_sector_backfill.sql
                             (reusable: NULL sector / asset_type in baird_holdings filled from security_sectors)

Current high watermark: **202** (2026-12-01, Session 35: 189-202). Previous note: 188 (2026-11-16, Session 33: 187_rename_college_category.sql, 188_associated_transfer_round_10k.sql); 186 (2026-11-05, Session 32); 184 (2026-11-05, Session 31); 178 (2026-11-04). Earlier note: 165 (2026-11-03). Earlier note: 154 (2026-11-02). Earlier note: 150 (2026-11-01 — re-confirm live rather than
trust this number. Earlier note, as of watermark 135: re-confirm
live rather than trust this number next session too. Note: code changes
committed to AFAS `main` this session that are NOT numbered SQL scripts —
plaid_sync.py (pending-transaction skip, commit `6f232b9`),
import_hsa_transactions.py + import_apple_csv.py (rewritten insert-only,
commits `b1fd9aa`/`9516e44`), import_baird_holdings.py (IRA - PE
Millennium canonical name), import_baird_activity.py (new
KNOWN_ACTIVITY_TYPES), scripts/deploy_function_app.ps1 (new, move-aside
deploy workaround), .funcignore/.gitignore (financial-data exclusion —
`.funcignore` confirmed to have no effect on this app's deploy path;
`.gitignore` fix is the one that actually works), 23 financial CSV/XLSX
files untracked from git via `git rm --cached` (kept on disk, no history
rewrite). Session 17's ad-hoc SQL gap was formally accepted 2026-09-16,
not reconstructed — see DecisionLog.)

---

## Key Constraints & Decisions
| Constraint | Detail |
|------------|--------|
| No category_normalized column | Removed — was 100% null. Do not re-add. |
| Upsert only | Never INSERT without upsert guard. PK = transaction_id. |
| pending column | NULL for all existing rows — always use ISNULL(pending,0)=0 in queries |
| amount sign convention | Positive = credit/income, Negative = debit/expense |
| type column | Income / Expense / Other — not free text |
| Manual overrides | category_source = 'manual' — pipeline never overwrites |
| Azure SQL auto-pause | Free tier Serverless pauses monthly — resume manually via Azure Portal before 1st-of-month Apple CSV import |
| Rocket Mortgage | Confirmed unsupported by Plaid — liability_balances updated manually |
| Work-Expense merchant_patterns | Dual-use merchants (hotels, restaurants, airlines) must NEVER be mapped to Work-Expense in merchant_patterns — work trips corrected manually with category_source = 'manual' |
| Subcategory naming | Subcategory must never mirror parent category name — use 'General' instead |
| merchant_patterns priority | More specific patterns must fire at higher priority (lower number) than broad ones |
