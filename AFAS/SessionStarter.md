# AFAS Project — Session Starter
> **Protocol:** Load MASTER_CLAUDE_PROTOCOL.md before this file.
> Repo: github.com/Whit19/dataforge-standards
**Load this file at the start of every session. Update pick-up pointer before closing.**
Last updated: 2026-12-01 (Session 35 — December monthly procedure, all leftover to Baird shares, Baird Share Plan, 401(k) fixed income classification fix. SQL watermark 202)

---

## Project in One Line
Serverless financial pipeline: Plaid → Azure Function (Python) → Azure SQL (FinanceDB) → Power BI → AI Agents

---

## Environment
| Item | Value |
|------|-------|
| Azure SQL Server | financeauto-sql-server.database.windows.net |
| Database | FinanceDB |
| Auth | SQL username/password (Managed Identity deferred) |
| Project Root (local) | C:\DEV_Projects\AFAS |
| Machines | Desktop (original) and a Windows **ARM64** laptop (set up 2026-11-01): Python 3.12 arm64 + ODBC Driver 18 via winget, project venv at `.venv` (pyodbc, python-dotenv, pandas, openpyxl, flask, plaid-python). The laptop runs **pandas 3.x** — pandas 2.x has no win-arm64 wheel; enrichment verified clean on it. Each machine's public IP needs its own Azure SQL firewall rule. |
| get_plaid_tokens.py | C:\DEV_Projects\AFAS\scripts\get_plaid_tokens.py — now supports Plaid Link update mode (existing-token field per institution) as of 2026-08-01 |
| Amount convention | Positive = credit/income, Negative = debit/expense |
| Manual override rule | category_source = 'manual' — pipeline NEVER overwrites |
| Pending column | Always use ISNULL(pending,0) = 0 in all queries |
| Azure SQL auto-pause | Free tier Serverless — resume before 1st-of-month imports (the Portal may show no Resume button; a connection attempt wakes it — see MonthlyProcedure Step 0). Can also collide with the automated monthly timer itself (ISSUE-032) — function status reports "Succeeded" even when this happens, so don't trust status alone |

---

## ⚠️ Critical Incident — 2026-09-01 (read before assuming a "Resolved" issue actually stopped)

Twice this session, an issue marked **Resolved** in a past session (ISSUE-019's
plaid_category_raw JSON bug, ISSUE-023's BANK_FEES/LOAN_PAYMENTS sign
regression) turned out to have a fix that was correctly written and
committed **locally**, but never actually deployed to Finance-ingest-Tom-v6.
Both bugs kept running silently for a full month after being marked
Resolved — the historical backfill fixed existing bad rows at the time, but
the ingestion-side bug that kept creating new ones was never stopped.

**Lesson: "Resolved" describes a fix being drafted/committed, not deployed.
Any CC prompt touching a Function-App-deployed file (plaid_sync.py,
timer_sync.py, monthly_sync.py, http_ingest.py, balance_sync.py,
nwm_sync.py, db.py, requirements.txt) needs an explicit deploy step AND a
verification step against the actual deployed file content — Kudu is not
available on this project's Flex Consumption plan; use VS Code's Azure
Functions extension "Files (Read-only)" remote view instead.** See
DecisionLog 2026-09-01 and BestMethods.md.

Both ISSUE-019 and ISSUE-023 are now genuinely deployed, fixed, and
historically corrected as of this session. ISSUE-023's live verification
against a real new transaction is still pending (no qualifying
LOAN_PAYMENTS/BANK_FEES transaction has occurred since deploy) — check
against the next Amex autopay (~9/25), Chase autopay (~9/26), or mortgage
payment.

---

## ISSUE-032: Azure SQL auto-pause vs the automated monthly timer — MANUAL WORKAROUND ADOPTED (real-world test 2026-09-03)

The db.py retry-with-backoff on Azure SQL error 40613 was tested for real
2026-09-03 (paused FinanceDB, triggered http_ingest via Portal). **It never
fired** — the actual failure is ODBC `HYT00` ("Login timeout expired"), a
client-side timeout that happens *before* Azure SQL can return 40613, because
the driver gives up waiting for the paused DB to wake. The 40613 retry works
exactly as designed; it just doesn't cover this failure shape, and catching
`HYT00`/`08001` would need the ODBC login timeout widened first.

**Decision: keep the manual monthly procedure as the standing solution** —
resume FinanceDB in the Portal, check freshness, manually retrigger
http_ingest / http_balance_ingest / http_nwm_sync if the automated run
failed. Not a broken fix — deliberately scoped. See ISSUE-032 (Resolved) and
DecisionLog 2026-09-03. **Now written up as the "Monthly DB Resume & Sync
Verification Procedure" below** (added Session 19).

**Lesson: function-level "Succeeded" status does not prove the internal SQL
work succeeded. Check Application Insights traces, not just the
top-level status, when verifying an automated sync actually ran.**

---

## Process notes — read before trusting taxonomy_audit.py output

1. **taxonomy_audit.py now parses Category_Taxonomy.md live** (ISSUE-041,
   fixed 2026-09-08 — AFAS 6c652ae). No more hardcoded canonical dict; it
   reads the doc's own `## Full Taxonomy` block on every run and exits 2 if
   that can't be parsed. So its "undocumented combo" flags are trustworthy
   again — still re-run the audit fresh at session start rather than
   trusting a prior session's count.
2. **Azure SQL's default collation is case-insensitive.** A taxonomy_audit.py
   flag like `Payment/AMEX` vs. canonical `Payment/Amex` can be a pure
   Python-string-comparison artifact, not a real distinct value in the
   database (confirmed for this exact case). Check with `COLLATE
   Latin1_General_CS_AS` before treating a "cosmetic casing" flag as real.
3. **The pattern matcher only treats leading/trailing `%` as wildcards.**
   A `%` embedded mid-pattern (`%CASK%ALE%`) is deleted by
   `pattern.replace("%","")` and the pattern silently can't match. 31 such
   patterns were cleaned up 2026-09-08 (script 86); if you add a pattern,
   keep `%` at the ends only.

---

## Phase Status
| Phase | Description | Status |
|-------|-------------|--------|
| Phase 1 | Plaid ingestion → Azure SQL | ✅ Complete |
| Phase 2 | Enrichment, normalization, schema cleanup | ✅ Complete |
| Phase 3 | Automation, Power BI reporting | ✅ Complete |
| Phase 4 | Accounts/balances, investments/holdings | ✅ Complete (Tom, 2026-11-02) |
| Phase 5 | AI agent layer | 🔄 In Progress — Spending Intelligence ✅, Holdings Strategy ✅, Portfolio Rebalancing ✅, Estimated Tax ✅ (open items below) |

---

## Pick Up Here — Next Session

2026-12-01 (Session 35 — December monthly procedure and Baird share strategy). AFAS `main` latest `fc3bbbf`, SQL 189-202 (watermark 202).

**What changed:**
- **December monthly procedure done (Steps 0-11)**, reports held until the December Baird dividend is declared. Plaid re-logins for Amex, both NWM items and Principal (ITEM_LOGIN_REQUIRED). Principal then returned NO_ACCOUNTS: `get_plaid_tokens.py` update mode now turns on account selection, and the re-link gave Amy's 401(k) a new Plaid account_id, merged onto the existing account (script 189: display name kept, holdings and net worth history moved, old row deleted). Sector mapping 190; liability and physical snapshots 191-192; Uncategorized and Needs Review cleared (193-195); pending Baird Capital call cleared now that it is in the snapshot (196); Tesla charges recategorized, the Model Y deposit under Large Purchases (198).
- **`%MOBIL%` landmine (ISSUE-054):** the Dining Out pattern caught Chase's "Payment Thank You-Mobile" card payment, which pushed a huge false expense into the trailing-12 baseline. Fixed and the pattern deactivated (197).
- **All of the December leftover now buys Baird shares in May; the US Bank LOC is kept until Amy retires** (`baird_leftover_to_shares_pct` 100, script 199). Analysis at three dividend levels and three LOC rates (Notion page "Baird Shares vs. LOC Paydown (Dec 2026)" under Monthly Holdings Reviews, copy in agent_reports) — buying shares wins in every case; revisit if the declared dividend drops near the breakeven or the LOC rate rises well above today's. The page also lays out three ways to pay off the LOC at retirement (preferred: the Dec 2034 leftover plus a small share sale from the highest-cost lots).
- **Baird Share Plan (script 201):** `Baird Share Plan.xlsx` (AFAS OneDrive folder) holds per-December overrides for book value per share, dividend per share, Super-Roth and 401(k) catch-up to the Roth (blank = plan value; an edited book value carries forward). `update_plan.py` imports it (step 3b), writes `dbo.baird_share_purchase_plan` (one row per May and Baird account: current shares, dividend dollars, after-tax dollars, purchase dollars, shares bought, total shares) and re-exports the workbook (step 5). Dec 2026 inputs: Super-Roth and the 2026 catch-up, both buying Roth shares in May 2027. Tom is building the Power BI "Baird Share Plan" page on `vw_baird_share_purchase_plan`.
- **401(k) fixed income was counted as Equities (ISSUE-055, script 200):** Plaid types the bond and stable value funds as mutual funds; `vw_holdings_all` now lets a `security_sectors` Fixed Income row win (ticker, or fund name when Plaid has no ticker). The plan now reaches the 10% fixed income target at Dec 2032 (just under at Dec 2031); the 401(k) election revisit date (Dec 2031) is unchanged.
- **Blank asset types for new Baird positions (ISSUE-048 again):** BAI, NOW, IBDU and the Morgan Stanley CD were mapped after the import; script 202 backfilled them and is reusable (MonthlyProcedure Step 4).
- **Baird concentration:** Tom's limit is Baird at or under 35% of total financial assets. The current plan passes it around 2032 with no extra borrowing. Raising the LOC to buy more now was modelled (worth it in moderation) but deferred: Tom prefers to look at borrowing during the college-heavy years (2029-2030); revisit around the Dec 2028 dividend. No cap setting in the plan yet.

**Open:** small Tesla Supercharging charges still land in Subscriptions (Tom to decide Car / Charging); November payslip PDFs not yet loaded (latest 10/30); when the December dividend is declared: update the per-share amount in the tax workbook and run `update_plan.py --reports`; Tom to finish the Baird Share Plan Power BI page; Baird's rules for retired shareholders and the LOC terms at retirement (decide the payoff option); ISSUE-049, 050, 052, 053.

### Session 34 background (2026-11-17)

2026-11-17 (Session 34 — small follow-ups to Session 33). AFAS `main` then at `678909c`, no new SQL (watermark 188).

**What changed:**
- **`--publish-saved` on the four agents** (spending, holdings, rebalancing, tax): publishes the already-saved report to Notion with no database and no Claude call, so a Notion problem never costs another API run (helper `saved_report` in `notion_publish.py`). Monthly Claude usage should be one run of each agent; the Nov 3-5 spike on the usage page was development, the Nov 16 spike was reruns after the 404. All four agents use `claude-opus-5-5` (`MODEL` in `spending_agent.py`); Tom chose to leave the model, thinking effort and payload size alone and watch usage (options noted: Sonnet 5.5, compact JSON, lower effort).
- **College timing:** each school year's whole bill is paid in the spring it starts (calendar year of the first term), not half and half; applied in the Holdings plan, the Budget Scenario default for College and the report text. The 529 draws stay half and half across the two calendar years (Tom's note). Tom's hand-set College amounts are unchanged and still drive the cash gap.
- **Tom confirmed:** the Associated transfer stays rounded up to the next step; the Clothing change in his scenario is intentional (Amy refreshes her wardrobe every few years); Power BI items done (Dividend Per Share card, Gap % of Income and Gap Change measures, Cash Flow Gap table with years ascending).
- **401(k) contribution election** confirmed on the Principal site (40% Vanguard Short-Term Investment-Grade, 30% Morley Stable Value, 30% Baird Intermediate Bond). Keep it until overall fixed income reaches the 10% target: the November plan reaches it at Dec 2031 (9.8% in 2030, 10.0% in 2031, 10.1% in 2032); then move new money back to the normal mix. Needs the match and profit share to follow the election. The earlier December 2032 note was from an older plan.
- **MonthlyProcedure.md Step 11** added: the Excel edits, `update_plan.py`, Power BI refresh, monthly reports, `--publish-saved`.

**Open:** retirement income and spending after 2034 not modelled; plan-versus-actual matrix on the Dividend Allocation page; after the next Principal and Baird imports clear `pending_baird_capital_call` and confirm `pending_position_changes` expired; ISSUE-049, 050, 052, 053. When the December Baird dividend is declared: update the per-share amount in the workbook and run `update_plan.py --reports`.

### Session 33 background (2026-11-16)

2026-11-16 (Session 33 — update flow, College, Associated transfer, Notion token). AFAS `main` then at `3f2c284`, SQL 187-188.

**What changed:**
- **One command from Excel to Power BI: `python scripts/update_plan.py`** (flags `--dry-run`, `--reports`, `--baseline`). Steps: (0) `load_paystub.py` reads Amy's payslip PDFs (`AJ Payslip*.pdf` in the AFAS OneDrive folder) into `paystub_snapshots`, nothing typed; (1) the blue input cells of `Estimated Tax Calculation.xlsx` go into `tax_inputs` and the dividend per share into `baird_dividend_per_share_2026` (the workbook's own paystub block is no longer used); (2) the tax estimate is calculated and sets `tax_2026_projected_balance` and `baird_dec2026_tax_payment` itself, so nothing is copied by hand any more; (3) `Budget Scenario.xlsx` edits are imported; (4) `load_dividend_plan.py` rewrites the snapshot. Then Power BI Home > Refresh. Excel may stay open (workbooks are read from a temporary copy). The workbook's Payment Summary suggested payment uses the same rule as the agent, so the sheet and Power BI agree.
- **Budget Scenario set amounts are all editable in Excel and kept.** A hand-changed cell sets `derived = 0`, so the loader never overwrites it. The category "College (from cash)" is now **College** (script 187). Tom's college numbers drive the cash gap; the Holdings plan's own college section still uses the schedule's half-fall / half-spring split (open item).
- **Cash moved to Associated** = the budget gap less the projected Associated Checking balance at the start of the year (no Baird money market or sweep), rounded up to steps of `associated_transfer_round_dollars` (script 188); the Associated balance carries forward each year. Tom to confirm whether true nearest-step rounding is wanted instead of rounding up.
- **Power BI:** the Dividend Allocation page gained a dividend per share line (`dividend_per_share`, not included in totals); new measures Gap % of Income and Gap Change vs Prior Year (Budget Scenario page) are in `Dividend Allocation - Power BI measures.txt`. Tom still has to add the Dividend Per Share card, the two gap measures and cards, and rebuild the Cash Flow Gap table (copy the top summary matrix so years ascend left to right).
- **Notion publishing:** the agents now read `AFAS_NOTION_TOKEN` first and fall back to `NOTION_TOKEN` (a different integration, Highlight Fixer). A 404 means the token's integration is not connected to the parent page; check which integration a token is with `GET /v1/users/me`. The three November reports were republished.
- Notion instruction pages ("Estimated Tax and Paystub - How to Update", "Budget and Estimated Taxes Updates") describe the flow above.

### Session 32 background (2026-11-05)

2026-11-05 (Session 32 — Budget Scenario by category). AFAS `main` then at `bc40b1f`, SQL 185-186.

**What changed:**
- **Budget Scenario data layer.** `dbo.budget_scenario_baseline` (trailing 12 months by category, income AND expense; the mortgage is its own line; Pay is split Amy / other), `dbo.budget_scenario` (one row per plan year, section and category: `pct_change` compounding on the prior year, or `fixed_amount` with a `note`) and `dbo.vw_budget_scenario` (actuals 2023-2025, the trailing-12 baseline as plan year 2026 and the scenario 2027+ in one long table, plus `sort_rank` = categories largest to smallest by the first scenario year, within Income / Expense). Scripts 185-186.
- **Defaults (Tom):** expenses grow at the expense growth setting, Amy's pay at her own setting, other income flat; property tax prior year plus a safe increase; travel and everything else historical with an adjustable percent. **Large Purchases is a single set value per year with a note** (new car, new roof, ...), seeded from the one-time plan adjustments. College comes from the education schedule (the 529s are used only from the twins' last two years; the notes say when it starts). The mortgage is removed after its last payment. The bonus is the after-tax setting. **There is no separate Adjustments line:** the Marquette removal is applied to the Children category in the year it starts, as an editable percent.
- **Notes appear only in the year a change first applies** (not repeated each year), so clicking the cell shows what changed.
- **The scenario drives the Holdings plan** (`holdings_agent.py` reads `vw_budget_scenario`): income, expenses, college, mortgage and large purchases per year come from it, and the cash floor excludes large purchases. Changing a percent changes the cash gap, the December allocation and the milestones.
- **Edit loop:** `scripts/budget_scenario_xlsx.py export` writes `Budget Scenario.xlsx` (AFAS OneDrive folder; blue/yellow cells are editable: a percent sheet and a set-amounts-and-notes sheet). After editing, Tom says "imported"; run `budget_scenario_xlsx.py import`, then `load_dividend_plan.py` and `holdings_agent.py`, then refresh Power BI. `scripts/load_budget_scenario.py` rewrites the baseline and the derived rows but inserts scenario rows only if missing, so Tom's edits are never overwritten (re-run it when the baseline or assumptions change).
- **Power BI page "Budget Scenario"** built in AFAS.pbix: summary matrix (income, expense, gap by year), income / expense / gap chart, category matrix sorted by next year's amount with dollars and percent change versus prior year side by side (a text `Pct Color` measure colors the percent by section: expense up is red, income up is green), notes table, filter plan year 2025-2034 (2035 is the internal extra year). All measures are in `Dividend Allocation - Power BI measures.txt`.
- Tom entered his first edits (Clothing and others) and the plan was re-run each time.

### Session 31 background (2026-11-05)

2026-11-05 (Session 31 — Dividend Allocation page, May share purchase, suggested tax payment rule). AFAS `main` latest `f492084`, SQL 179-184.

**What changed:**
- **Baird shares are bought once a year in May**, in BAIRD Stock and both Baird IRAs (a Session 30 claim that no shares were bought was wrong: the check only looked at the weeks after the December dividend). The May price is set at a premium to book value, so it is unknown: the plan fixes the dollars set aside from the December dividend (kept in the Baird money market until May) and counts shares at book value. Shares bought in May earn that December's dividend (script 181).
- **Where the dividend goes (Tom confirmed):** it lands in BAIRD Stock; cash for the budget gap and the estimated tax payments goes BAIRD Stock to MAIN - BKG to Associated Checking (ACH); share purchases stay in BAIRD Stock; LOC paydown goes BAIRD Stock to MAIN - PIM to US Bank. The quarterly LOC payments are interest only, paid from MAIN - PIM (ACH/ATM Activity), outside the Associated budget. `dbo.vw_baird_dividend_flow` (scripts 179-180) reports each December's actual split and reconciles to zero for 2024 and 2025.
- **The dividend is deliberately NOT a Budget vs Actual income row** (it would double count with the transfer to checking and distort monthly pages). A separate allocation layer holds it: `dbo.dividend_allocation_plan` (plan snapshots written by `scripts/load_dividend_plan.py`) and `dbo.vw_dividend_allocation` (latest plan next to actual, same line keys; script 182).
- **Power BI page "Dividend Allocation"** built in AFAS.pbix on that view: year slicer, cards (dividend, taxes with federal and state, cash to Associated, May purchase, LOC paydown) and a tax range chart (minimum, suggested, maximum for federal and Wisconsin). All measures are saved in `Dividend Allocation - Power BI measures.txt` in the AFAS OneDrive folder.
- **Cash moved to Associated is the budget gap rounded up to a round amount** (`associated_transfer_round_dollars`); the Associated account also receives the tax payments.
- **Suggested Q4 tax payment:** a set percentage below the projected balance (the maximum), never below the safe-harbor minimum and never above the maximum, rounded up to whole thousands, federal and Wisconsin separately (`tax_suggested_pct_of_max`, `tax_suggested_round_dollars`; script 183). Later years use the same rule: the unpaid share is due the following April and the plan sets it aside as cash (script 184). Tom's reason: avoid both a penalty and a large April bill; he will move toward paying the calculated amount as the estimates prove accurate.

### PRIORITY #1 — automate the tax settings, then keep inputs current
1. **DONE in Session 33 (`update_plan.py` sets both settings from the tax agent). Original note:** `tax_2026_projected_balance` and `baird_dec2026_tax_payment` are typed settings copied from the tax agent's output; `load_dividend_plan.py` only warns when they drift. Make the Holdings plan read them from the tax agent's calculation directly (the suggested payment and the projected balance), so the plan, the tax review and the Power BI page always agree.
2. **Paystub:** now automatic: drop the new payslip PDF in the AFAS folder and run `update_plan.py`. Previously: add each new Amy paystub to `paystub_snapshots`; update `tax_inputs` (estimated payments made, realized gains) after each payment or 1099; keep `Estimated Tax Calculation.xlsx` closed when the tax agent runs (it cannot read a locked file; the cross-check section is skipped).
3. **When the December Baird dividend is declared:** update `baird_dividend_per_share_2026`, re-run `holdings_agent.py`, `rebalancing_agent.py`, `tax_agent.py` and `load_dividend_plan.py`, then refresh Power BI.
4. **After the next Principal and Baird holdings imports:** confirm `pending_position_changes` stopped applying, set `pending_baird_capital_call` to 0 and lower `baird_capital_unfunded_commitment` as calls are paid.
5. **Budget Scenario** is built (Session 32). Keep it current: re-run `load_budget_scenario.py` when the baseline changes; after each Excel edit run the import, the dividend plan and the Holdings agent. Open: retirement income and spending after 2034 are not modelled.
6. Tax assumptions to confirm (ISSUE-053) and the remaining ISSUE-052 items.

### Session 30 background (2026-11-04)

2026-11-04 (Session 30 — rolling 8-year Holdings plan, 401(k) shift recorded, Python tax estimate, Estimated Tax agent). All agents are in AFAS `main` (latest `4b2b9fe`) and publish to Notion; each parent page needs the Notion connection added (a 404 means it was not).

**What changed (details in DecisionLog 2026-11-04 and TechnicalArchitecture):**
- **Holdings plan is a rolling 8-year forecast (2027-2034).** The plan runs one extra internal year so the last December column exists. Each year move `plan_first_year` / `plan_last_year` forward one and add that year's Marquette adjustment row. Amy retires at the end of 2034; retirement income and spending after that are NOT modelled yet.
- **Dividend:** actual December 2026 per-share amount, then a flat per-share planning amount (Tom: err on the safe side). Book value per share (price of new shares and the value of Baird stock) rises at a conservative planning rate; it is NOT derived from Tom's six percentages (those were dividend as a percent of book value). Each December: taxes, then cash for next year (gap + Baird Capital call + floor), then Baird shares (half the rest, rounded to 50 shares), then LOC paydown.
- **Cash floor is 3 months** of that year's budgeted spend (setting `core_floor_months`; it is a planning rule, not an outside source). Mortgage (principal and interest only) stops after the 9/1/2031 payment and is not grown. Baird Capital commitment is called evenly over five years from 2027, paid from cash.
- **Amy's pay model:** base pay from the paystub; bonus pre-tax is 1.4x base in 2027 and 1.0x after; after-tax bonus figures are separate settings; profit share = flat + 3.5% of base + bonus; pre-tax 401(k) additions (deferral at the limit, match, profit share) are separate from the after-tax 401(k), which is converted (Super-Roth) to Baird stock inside IRA ROTH - Baird Stock. No catch-up (Tom wants the cash flow). HSA uses the paystub amount plus the employer contribution. IRA Baird accounts reinvest their dividends.
- **401(k) fixed income:** Tom made the fund shift and the new contribution election on 2026-11-04. They are recorded in `pending_position_changes` (pro-forma until the next Principal import; it stops applying by itself once that account has a newer snapshot) and `contribution_elections`. Plan: the 401(k) alone carries overall fixed income to the 10% target (no moves in the other retirement accounts); the projection reaches the target around Dec 2031 if the match and profit share follow the election (Tom confirmed they do). Revisit the 401(k) allocations then.
- **Taxes:** `scripts/tax_engine.py` is a Python port of Tom's `Estimated Tax Calculation.xlsx` (federal incl. AMT, net investment income tax and additional Medicare tax; Wisconsin), verified to match the workbook to the dollar. The December 2026 tax bucket is the workbook's Q4 payment; later Decembers use the extra tax the dividend causes from the engine. New agent `scripts/tax_agent.py` publishes "Estimated Tax Reviews" (env NOTION_TAX_PAGE_ID) with the estimate, payments, safe-harbor test, payment options, dividend sensitivity, an extra-withholding idea, a workbook cross-check and the 8-year tax outlook.
- The Holdings review shows a milestones list, cash flow by year, holdings by year with where each change comes from, a fixed income path table and an estimated-tax-by-year table.

### Other open items
See ISSUE-052 (holdings/rebalancing assumptions) and ISSUE-053 (tax estimate inputs). The Anthropic API key expires 2027-02-03 (`ANTHROPIC_API_KEY` in `.env`). yfinance is free, delayed and unofficial: treat market context as indicative.

### Previous session — Session 29 (2026-11-03)
All three Phase 5 agents built and published; Baird stock reclassified as a private book-value alternative outside the allocation targets (80/10/3/7 ex-Baird); Baird Capital commitment; four-bucket December dividend; SQL 155-165. Superseded in part by Session 30 (flat dividend per share, rolling 8-year plan, 3-month floor, tax method).

### Previous session — Session 28 (2026-11-02)
Phase 4 declared complete; Spending Intelligence and Holdings Strategy
agents first built (`3a6da77`, `d21bbe4`, `54d3bab`), Notion publishing via
`scripts/notion_publish.py`, SQL 151-154. The 75/15/3/7 target and
"Baird counts as Equities" decision from that session are superseded by
Session 29 (DecisionLog 2026-11-03).

### Previous session — Session 27 (2026-11-01)
2026-11-01 (Session 27 — November monthly close): ran the full
MonthlyProcedure.md end to end, for the first time from the new ARM64
laptop (environment set up from scratch — see Environment above). Every
step closed: Plaid syncs current for all sources, Apple / Baird holdings
+ activity / HSA transactions + holdings imported, liabilities and
physical assets posted (scripts 147-148), all 29 Uncategorized rows
worked (script 149), Needs Review cleared to 0 (script 150), Power BI Data
Health confirmed clean by Tom.

Changes this session:
- **`import_apple_csv.py` watermark now compares Clearing Date against
  `MAX(authorized_date)`** instead of purchase date vs `MAX(date)`
  (commit `700e390`). The insert-only rewrite's old-dated hold fired on 5
  genuinely new rows on its first real month — 3 purchases dated the last
  day of September that cleared in October, and 2 Southwest refunds Apple
  back-dated to the original purchase date. A clearing-date watermark lets
  those through while still holding a drifted re-send. Dry run went
  169 + 5 held → 174 + 0 held.
- **Baird now exports `.xlsx`** (both Holdings and Activity). Converted to
  CSV with accounting-style negatives — `_parse_currency()` strips a bare
  minus sign and would have flipped 344 unrealized losses to gains.
  MonthlyProcedure Steps 4/4a updated.
- **Grand Geneva is Work - Expense / Amy** (Tom's standing rule): May and
  October 2026 rows recategorized, all 6 Grand Geneva patterns repointed,
  exact pattern added for the new `Grande Geneva` spelling. 2024-2025 rows
  deliberately left as they were.
- **ISSUE-048 resolved** (October sector backfilled in script 150;
  November's import picked the mapping up on its own).
- **ISSUE-047 confirmed live for Chase** — two real Chase credits since
  the fix (a refund and a Pay Yourself Back credit) both stored positive.
  Amex still unverified.
- Amex needed a 4th Link update-mode re-login (`ITEM_LOGIN_REQUIRED`);
  token unchanged, so no settings update needed.

**Session 26 (2026-10-06) was never synced to these docs** — no Pick Up
Here, DecisionLog or TimeLog entry, and no Notion daily note was found.
From the AFAS git log only: scripts 136-146 (Apple type/in_budget mapping,
category_map Cash Advance, October review follow-ups, illy coffee rule,
2025 Baird activity layout + Sold - Cancel, Future Projections tables /
view / account map), the shared `account_scrub.py` account-number masker
for Baird activity text, and the Future Projections tooling in `scripts/`
(assumptions workbook generator, loader, history seeder). See the SQL
run-order list in TechnicalArchitecture.md. The projections work means
the "Future work" item below is no longer "not started".

**Needs action next session or next month's regular downloads:**
1. **ISSUE-049 — Chase autopay stored positive.** Plaid has labeled the
   Chase card autopay `INCOME_SALARY` since August, so `plaid_sync.py`'s
   inflow branch stores it as `+abs` (June/July were `LOAN_PAYMENTS`,
   negative). Categorized Payment / Other (out of budget), but any view
   summing raw amounts sees it as an inflow. Likely fix: treat
   `AUTOMATIC PAYMENT - THANK` as a card payment regardless of Plaid's
   label, plus a backfill of the Aug-Oct rows. Function-App file — needs
   deploy + deployed-content verification.
2. **ISSUE-050 — Apple "Gas" → Car / Gas via category_map** conflicts with
   the no-gas-vehicles rule (one October Quick Mart row needed manual
   correction). Decide whether to repoint that category_map row to
   Groceries / General or to Uncategorized for per-transaction review.
3. **ISSUE-047 (Amex half):** still waiting on a real Amex credit.
4. Optional: teach the Baird importers to read `.xlsx` directly (would
   remove the manual conversion and the minus-sign trap).
5. Optional, carried over: scrub the 23 financial CSV/XLSX files from git
   history; root-cause why `.funcignore` has no effect on this Function
   App's deploy path.
6. Backfill Session 26 (2026-10-06) into DecisionLog/TimeLog if Tom
   remembers the reasoning behind it.

**Future work — started in Session 26, 2026-10-06 (Tom, 2026-09-21): a Power BI page that
projects future years.** Tom built the model in Excel and wants it in
Power BI. The Excel workbook is the spec; it has two halves:
1. *Cash flow by category by year, with the ability to change a category's
   assumption for any year.* Columns are historical years (2020 through
   last year, actuals) then estimate years (current year through five
   years out), each with an amount and a percent-change-vs-prior-year
   column. Rows: **Budgeted Expenses** (Housing, Groceries / Dining Out,
   Sports / Clubs, Travel, Personal Care / Clothing, Gifts / Charity,
   Children, Entertainment / Subscription, Car, Medical / Health,
   Work - Expense, ATM / Cash Spending) with a total; **Budgeted Income**
   (Pay, Bonus, Work - Reimb, Mobile Deposit) with a total; Budgeted Cash
   Flow; **Other Expenses** (One Time, Taxes, Fee, LOC Interest Payment)
   with a total; **Other Income** (Baird Stock Div, Dividend, HSA Deposit,
   Interest) with a total; Other Cash Flow; and All Annual Cash Flow.
2. *Overall holdings / net worth roll-forward, year-end by year.* Rows:
   Fixed Assets (Car, Home), Cash (Checking, DF Checking, Insurance,
   Savings, Equities), Equity (Baird Stock, Education 529, HSA, Equities),
   Retirement (401k/IRA, Roth IRA), Loans (LOC, Mortgage), Net Worth Year
   End; plus household age rows (parents, each child) and a per-year Notes
   row holding the life-event assumptions that drive the numbers (college
   start and finish, loan payoff, contribution changes, and similar).

Design notes for when this is picked up:
- The workbook's "Budgeted" vs "Other" split lines up with the
  `in_budget` flag, and its current-year estimate column lines up with
  `dbo.budget_targets` — both already exist in SQL. Its category names are
  the older combined ones (e.g. Groceries / Dining Out), not the current
  taxonomy, so a mapping is needed.
- Editable per-year assumptions need somewhere to live: Power BI cannot
  write back. Options are an assumptions table in SQL (like
  `budget_targets`, edited by script), what-if parameters, or a writeback
  tool — decide before building.
- The balance-sheet half can start from the latest `vw_holdings_all` /
  `vw_net_worth` snapshot plus a growth rate and contribution per account;
  `vw_net_worth_all_time` already has monthly history back to 2011.
- The workbook's later-year Total Liabilities and Net Worth cells show
  `#REF!` errors — compute them, don't copy them.
- The workbook itself is not in the repo; ask Tom for a copy when this
  starts.

## Active Data Issues
| Issue | Priority | Description | Next Step |
|-------|----------|-------------|-----------|
| ISSUE-047 | High | `plaid_sync.py` stored refunds/statement credits as charges (`-abs`); fix deployed 2026-09-21 | **Chase confirmed live 2026-11-01** (two real credits stored positive). Amex half still unverified — confirm on the first real Amex credit |
| ISSUE-049 | Medium | Chase card autopay labeled `INCOME_SALARY` by Plaid since August, so stored positive (inflow) instead of negative | Payment-text override in `plaid_sync.py` + Aug-Oct backfill; deploy + verify deployed content |
| ISSUE-050 | Low | Apple CSV "Gas" category → Car / Gas via `category_map`, conflicting with the no-gas-vehicles rule | Repoint the category_map row (Groceries / General, or Uncategorized for per-transaction review) |
| ISSUE-052 | Medium | Holdings / Rebalancing agents: remaining unconfirmed assumptions (narrowed Session 30) | Walk the list with Tom; store confirmed values in settings |
| ISSUE-053 | Medium | Estimated tax: typed inputs and later-year assumptions | Keep paystub and tax inputs current; re-run tax_agent.py after each change |
| ISSUE-016 | Medium | run_log missing entries for all daily transaction syncs | Add run_log writes to plaid_sync.py |

---

## Production Plaid Tokens (live, verified 2026-09-01)
| Token Variable | Institution | Status |
|----------------|-------------|--------|
| PLAID_ACCESS_TOKEN_CHASE | Checking/credit issuer A | ✅ Live |
| PLAID_ACCESS_TOKEN_ASSOCIATED_PERSONAL | Checking issuer B | ✅ Live |
| PLAID_ACCESS_TOKEN_AMEX | Credit card issuer C | ✅ Live — reconnected via Link update mode 2026-11-01 (`ITEM_LOGIN_REQUIRED` again — fourth occurrence for this institution; token unchanged after re-login, so no settings update needed); synced 4 rows same day |
| PLAID_ACCESS_TOKEN_NWM_TOM | Whole life insurer — Tom's policy | ✅ Live — reconnected via Link update mode 2026-08-01 (was ITEM_LOGIN_REQUIRED) |
| PLAID_ACCESS_TOKEN_NWM_AMY | Whole life insurer — Amy's policy | ✅ Live — reconnected via Link update mode 2026-08-01 (was ITEM_LOGIN_REQUIRED) |
| PLAID_ACCESS_TOKEN_PRINCIPAL | 401k provider, owner Amy — recordkept via a separate plan administrator | ✅ Live — first connection 2026-08-01 (ISSUE-009 resolved after being open since 2026-06-02). Resolves a prior naming ambiguity between two names for the same account — confirmed same account. |
| *(no Plaid token — CSV fallback)* | Brokerage institution (transactions/investments via Plaid) | ⚠️ Still blocked — CSV fallback operational (unrelated to the 401k row above, which connects independently) |
| *(no Plaid token — unsupported)* | Mortgage lender | ❌ Confirmed unsupported — manual updates only |

---

## Monthly Procedure

See `MonthlyProcedure.md` (new file, same repo/folder) for the full
start-of-month checklist — DB resume, Apple/HSA imports, the shared
Uncategorized review, Baird holdings, and physical asset valuations, all in
one place and in run order.

---

## Python Scripts & SQL Script Log

Moved to TechnicalArchitecture.md (Section 5c — keep SessionStarter lean): the per-script status table (**Python Scripts Inventory**) and the session-by-session **SQL Scripts — Run Order Reference**. Current SQL high watermark: **150** (2026-11-01 — re-confirm live rather than trust this number).

---

## Phase 4 Tables
| Table | Status | Notes |
|-------|--------|-------|
| securities | ✅ Live | Populated via principal_sync.py (14 rows as of 2026-09-14 — 12 Principal, 2 HSA). `sector`/`industry` columns added 2026-09-14 (script 96) — Plaid returns a generic 'Miscellaneous' sector for all 11 Principal holdings (no fund look-through); `vw_holdings_all` normalizes fund-type/Miscellaneous to 'Diversified' for display. `security_type` casing normalized 2026-09-14 (script 97) — was 'mutual fund' (Principal, live Plaid) vs 'mutual_fund' (HSA, hand-seeded Session 13), now one value. Cost basis is genuinely unavailable from Plaid for the 401k (confirmed via raw API check — `cost_basis: null`, `tax_lots: []` for all 11 holdings) — not a pipeline bug. |
| holdings | ✅ Live | Was missing cost_basis and updated_at columns despite being documented — added 2026-08-01 (script 51). Populated via principal_sync.py (11 rows, Principal 401k) and import_hsa_holdings.py (2 rows, HSA Bank of America, value-only — no units/price in that export). `vw_holdings_all` (script 95, 2026-09-14) is now the consolidated read path across this table and `baird_holdings` — see TechnicalArchitecture. |
| account_balances | ✅ Live | Associated 7 accounts |
| liabilities | ✅ Live | Rocket Mortgage (rate corrected to 2.625%, origination_principal backfilled), US Bank LOC |
| liability_balances | ✅ Live | Mortgage and US Bank LOC balances updated as part of the monthly procedure (MonthlyProcedure.md Step 6) — most recently 2026-11-01 for both (script 147); see the Power BI Net Worth page for current figures (no dollar totals kept in this file — Section 6a). |
| physical_assets | ✅ Live | WFB-Belle, TSLA Nebula/Storm/Trinity |
| physical_asset_valuations | ✅ Live | House valuation via Zillow Zestimate, pasted in monthly (Claude Code can't fetch Zillow directly — 403 to automated requests). Teslas switched 2026-09-16 to a flat 1%/month depreciation policy instead of a monthly KBB lookup — see MonthlyProcedure.md Step 7. |
| insurance_assets | ✅ Live | NWM-TOM, NWM-AMY |
| insurance_asset_valuations | ✅ Live | Both reconnected 2026-08-01, synced monthly via `http_monthly_ingest_all` (or `http_nwm_sync` individually). |
| baird_holdings | ✅ Live | 737 rows as of 2026-08-01 snapshot, reconciled to Baird's own CSV total + manual cash row to the penny. MAIN - Brokerage naming corrected to MAIN - BKG. |
| security_sectors | ✅ Live | 116 tickers mapped — CAIS Millennium (symbol 3063340, the IRA - PE Millennium account's holding) added 2026-10-01 (script 132); the October row's NULL `baird_holdings.sector` was backfilled 2026-11-01 (script 150, ISSUE-048 resolved) |
| budget_targets | ✅ Live | Seeded 2026-09-15 (seed_budget_targets.py) — 240 rows, 20 categories × 12 months, `budget_year = 2026`. Combined old-budget categories (Groceries/Dining Out, Personal Care/Clothing, Entertainment/Subscriptions, Housing blending Housing+Bills & Utilities) split using real trailing-12-month actual spend ratios from `dbo.transactions`, not guessed. `is_default = 0` (month-specific override — required by `vw_budget_vs_actual`'s join logic) and `target_amount` stored positive (view computes `actual_amount` as always-positive `SUM(ABS(amount))`) — both discovered as real bugs against the pre-existing view, not assumed. |
| net_worth_history | ✅ Live | New 2026-09-15 (script 104). 2011-2026 backfill from Tom's manually-tracked CSV, `account_key` matching `vw_holdings_all`'s own scheme so historical + live union cleanly. `source_detail` = `CSV_IMPORT` or `INTERPOLATED` (linear interpolation across the interior gap between each account's last CSV value and first live value). Loaded via scripts/load_net_worth_history.py + scripts/interpolate_net_worth_gaps.py — see DecisionLog for the account-lineage decisions (Tom 401k rollover, HSA custodian history, NWM Tom/Amy split, the Vanguard/MAIN-BKG carve-out). |

---

## Data Health (Power BI)

Self-serve report page (added Session 13) built on:
- **vw_source_freshness** — row_count / max_date / min_date /
  days_since_last_transaction per source. Only ever queries
  `dbo.transactions` — has no rows for NW Mutual or the Principal 401k
  (see `vw_account_freshness` below).
- **vw_account_freshness** (added 2026-09-16, script 106/107) —
  account-level freshness across *every* monthly sync, including the two
  `vw_source_freshness` misses. One row per (source, account), not per
  source, plus `latest_value` (the value at that account's own latest
  snapshot) so freshness and "does the number look right" check in one
  query. See TechnicalArchitecture for the full column list.
- **vw_category_health** — uncategorized / manual_override / low_confidence /
  subcategory_mirror_violation counts per source
- **vw_needs_review** (added Session 17) — every `category_reviewed = 0` row,
  with a computed `suggested_category` / `suggested_subcategory` (from
  merchant_patterns + historical carry-forward, `'unmatched'` sources
  excluded) and a `review_priority` tier: 1 = no suggestion + currently
  Uncategorized; 2 = no suggestion + has a value; 3 = suggestion disagrees
  with current; 4 = suggestion matches current. Drives the **Needs Review**
  page. Backlog was cleared 421 → 0 on 2026-09-03; a fresh batch (49 rows,
  all priority 4 — the auto-suggestion already agreed, just needed
  `category_reviewed` flipped) was bulk-confirmed 2026-09-16 as part of
  MonthlyProcedure.md's new Step 10 "Final Review" — do this every month
  rather than letting priority-4 rows accumulate. **Any table visual on
  this page must include `transaction_id` (hidden) with numeric columns
  set to "Don't summarize"** — without the key, the visual silently
  groups + SUMs `review_priority`/`amount` (see BestMethods).
- **vw_potential_duplicates** (added Session 17) — flags two shapes:
  `legacy_vs_plaid` (a legacy bulk-import row sharing date/amount with a row
  that has a genuine non-null `pending` flag) and `pending_vs_settled` (the
  known pending/settled pattern). As of 2026-09-03: 0 legacy_vs_plaid (all 5
  real ones cleaned), 0 pending_vs_settled (4 cleaned). **Not yet a Power BI
  tile** — planned follow-up.

All standalone, no Calendar relationship. Check this page first before
running ad-hoc SQL to verify a data load — that's what it's for.

---

## Net Worth Summary
Net worth is tracked live in `vw_net_worth` (current snapshot) and
`vw_net_worth_all_time` (full 2011-2026 monthly history) — see the Power BI
Net Worth page for current figures. This file intentionally no longer
hardcodes dollar totals (see MASTER_CLAUDE_PROTOCOL.md Section 6a) since a
specific net worth figure doesn't belong in a doc fetched via a public raw
GitHub URL.

As of the 2026-09-15 session, category structure is Cash / Investment /
Retirement / Physical / Liability (Retirement split out from Investment;
Insurance folded into Cash; DF Checking included; cash-equivalent holdings
inside Investment/Retirement accounts correctly counted under Cash). See
DecisionLog 2026-09-15 for the reclassification detail.

As of 2026-09-16, the Teslas' Physical valuation no longer comes from a
monthly KBB lookup — a flat 1%/month depreciation is applied to each
vehicle's own last recorded value instead (Tom's standing decision, not
meant to be exact). See MonthlyProcedure.md Step 7 and DecisionLog
2026-09-16.
*Excludes HSA-Baird and any other non-canonical Baird accounts (never
captured in any import — see ISSUE-017). This is a different account from
"HSA - Bank of America" above.*

Full 2011-2026 monthly history (not just the current snapshot) is available in `dbo.vw_net_worth_all_time` — see Phase 4 Tables (`net_worth_history`) and DecisionLog for how it's built.
