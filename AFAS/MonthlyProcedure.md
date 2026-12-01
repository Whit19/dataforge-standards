# AFAS Project — Monthly Procedure
**Run this in order at the start of every month — covers every account/source
that needs monthly attention.** Rewritten 2026-09-16 to match Tom's actual
standing routine (superseded an earlier first draft the same day, which was
extracted from SessionStarter.md's older per-source procedures and had
drifted from real practice in a few places); Step 1 updated same day after
the two monthly timers were deregistered in favor of a single combined
manual trigger (`http_monthly_ingest_all`); institution hyperlinks and the
liability/physical-valuation update mechanism added 2026-09-16. Steps 3
and 5 updated 2026-10-01: both CSV importers are now insert-only (never
touch an already-imported row), and Step 4's snapshot-date convention was
corrected to the 1st of the month. Updated 2026-11-01: Step 0 (no Resume
button on serverless; firewall rule per machine), Step 3 (watermark now
compares clearing dates), Steps 4/4a (Baird now exports .xlsx — convert
to CSV with accounting-style negatives), Step 5 (BofA's default
filenames). Step 11 added 2026-11-17 (update_plan.py flow and report publishing); Baird Share Plan.xlsx added 2026-12-01; Step 1 re-link note 2026-12-01; Step 4 sector backfill 2026-12-01. See DecisionLog.md for the history and
rationale behind individual steps; see BestMethods.md for the lessons
several of these steps encode.

**To run this interactively:** tell Claude Code "Run Monthly AFAS
Procedure" — it reads this file and walks through it step by step,
presenting each step's action (with the relevant link) and waiting for
confirmation before moving to the next one, rather than dumping the whole
file at once.

---

## 0. Resume the Database (do this first — blocks everything else)
Azure SQL Free tier Serverless auto-pauses between uses. Every other step in
this procedure will fail (or silently produce a stale result) if FinanceDB is
paused. Both sub-steps below are required, not alternatives to each other.

1. **Resume FinanceDB in the [Azure Portal](https://portal.azure.com)** —
   SQL databases > FinanceDB > Resume. Do this before anything else in the
   monthly routine.
2. **In VS Code, reconnect the SQL Server extension** to FinanceDB (enter the
   Azure password when prompted).

**If there's no Resume button** (confirmed 2026-11-01 — the Free/Serverless
tier's Overview toolbar often has none): connecting is what wakes it. The
first VS Code connect attempt may fail with "database not currently
available" (40613) — wait 30-60 seconds and connect again; the Portal
status then flips from Paused to Online.

**New machine or new network:** Azure SQL's firewall rejects an unknown
client IP ("Client with IP address … is not allowed"). Accept the VS Code
extension's *Add Firewall Rule* prompt (single client IP, not the subnet
range), or Portal → SQL servers → financeauto-sql-server → Networking →
Add your client IPv4 address. Needed for the Python importers too, not
just VS Code.

---

## 1. Trigger the Plaid Syncs
There is no automated monthly timer anymore — `timer_sync` and
`monthly_sync` were deregistered 2026-09-16 (they fired on the same
schedule Azure SQL was still auto-paused, ISSUE-032, and always needed a
manual DB resume beforehand anyway). Every monthly sync is now a deliberate
manual trigger, run here after Step 0's DB resume, from the
[Azure Portal](https://portal.azure.com).

**Normal case — one click:** open `http_monthly_ingest_all`, click Run/Test.
The Test/Run panel opens with the Key dropdown defaulted to **`_master`
(Host Key)** — change it to **`default` (Function Key)** before clicking
Run, or the call may not authenticate as expected. This runs all four
sources in one call: transactions (Chase/Amex/Associated Bank), Associated
Bank balances, NW Mutual (Tom + Amy) valuations, and Principal 401k
holdings. Check the JSON response — it reports `"status": "success"` or
`"status": "partial_failure"` with a per-source breakdown.

**If it reports a partial failure**, retrigger just the source(s) that
failed, the same way (Run/Test → default (function key) → Run):
- `http_ingest` — Chase / Amex / Associated Bank transactions
- `http_balance_ingest` — Associated Bank balances
- `http_nwm_sync` — NW Mutual (Tom + Amy) insurance cash values
- `http_principal_ingest` — Principal 401k holdings

### If the error is `ITEM_LOGIN_REQUIRED`
This means one institution's Plaid connection needs re-authentication —
routine, not a bug or a Plaid-wide outage (confirmed against Amex
2026-09-16). Fix:
1. Run `python scripts/get_plaid_tokens.py` locally — opens a local page in
   your browser. Each institution's current access token is pre-filled
   automatically from `local.settings.json`.
2. Click that institution's **Connect** button. With the token already
   filled in, this launches Plaid Link in *update mode* — straight to that
   institution's login screen, no institution search. **If you clear that
   box first, it launches a brand-new connection instead** and the search
   can match the wrong institution (e.g. searching "AMEX" surfaced
   "Kabbage (now AmEx Business Line)" — a different, unsupported
   institution — instead of going straight to the existing American
   Express item).
3. Complete the re-login. The script prints the token to the terminal — if
   it changed, update it in both `local.settings.json` and the Azure
   Function App's Application Settings.
4. Retrigger just that source's individual route (e.g. `http_ingest` for
   Amex) to pick it up — no need to re-run the combined
   `http_monthly_ingest_all` again.

---

**If an item returns NO_ACCOUNTS after a re-login:** run `get_plaid_tokens.py`
in update mode (account selection is on) and re-select the account. If the
account comes back with a new account_id, merge the history onto the new id
(pattern: script 189) before the next import.

## 2. Re-verify
Query `vw_account_freshness` (added 2026-09-16) — one row per **account**,
not just per source, covering every monthly sync including NW Mutual and
the Principal 401k (which `vw_source_freshness` never covered — it only
queries `dbo.transactions`, and neither of those write there). Confirm
every account under each of the four sources shows a current `max_date`,
not just that the source as a whole looks current — a source can report
success while one specific account under it (e.g. one of several Associated
Bank accounts) still didn't actually get captured.

`latest_value` (added 2026-09-16) sits alongside `max_date` for a complete
check in one query — not just "did it sync" but "does the resulting number
look right." Populated for every balance/holdings/insurance/physical/
liability account (summed across all of that account's rows at its own
latest snapshot date); left blank for transaction-type sources (Chase,
Amex, Apple, HSA, Associated transactions) since a transaction stream
doesn't have one single "current value" the way a balance does.

Also check the **JSON response from each endpoint** for errors
(e.g. `ITEM_LOGIN_REQUIRED`) before moving on — don't trust the
[Azure Portal](https://portal.azure.com) Test/Run panel's "Succeeded" status
alone; that doesn't reflect whether the internal SQL work actually
completed.

---

## 3. Apple Card CSV Import
1. Copy the CSV file to `Run_Monthly\imports\AppleCC\`.
2. Rename it with no spaces — use underscores.
3. Run `python import_apple_csv.py` (auto-discovers the file regardless of
   exact name, auto-moves it to `imported\` once processed). **Insert-only
   as of 2026-10-01** — an already-imported row is never updated, so a
   prior month's manual categorization work is never at risk from this
   month's overlapping export. Check the console output for an
   "old-dated, needs review" warning list — a row with a genuinely new
   `transaction_id` but a **Clearing Date** on/before the latest clearing
   date already stored (`MAX(authorized_date)`) is deliberately not
   inserted and needs a manual look (almost always export-formatting
   drift, not a real backdated transaction). Add `--dry-run` to preview
   without writing or moving anything.

   **As of 2026-11-01 the watermark compares clearing dates, not purchase
   dates.** Apple dates rows by purchase date, so last-day-of-month
   purchases that clear after the export, and refunds Apple back-dates to
   the original purchase, used to be held every month (5 real rows in
   November's run). They always clear after the prior export, so they now
   go straight in; a drifted re-send keeps its old clearing date and is
   still held.

---

## 4. Baird Holdings Export and Import
1. [Baird Online](https://bol.rwbaird.com/sign-in): **Investments →
   Holdings → Unrealized Gain/Loss → Export.** Account names are already
   included natively in this export — no manual `Account Name` column
   needed (see the canonical-name reference table below only to spot-check
   the export, not to fill anything in by hand).
2. Rename the file to `holdings_YYYY-MM-DD_ALL`, save as CSV, and add a
   `Date` column (all rows, **the 1st of the current month** — confirmed
   2026-10-01 against live `baird_holdings.snapshot_date` values that this
   is the actual running convention, not month-end as an earlier draft of
   this file said).

   **Baird now exports `.xlsx`, not CSV (first seen 2026-11-01).** Convert
   with Claude Code rather than Excel's Save As: drop the trailing `Total`
   row, write dates as M/D/YYYY, and write **negative numbers in
   accounting style `(123.45)`, never `-123.45`** —
   `import_baird_holdings._parse_currency()` strips a bare minus sign, so a
   plain-minus loss imports as a gain (344 negative values in November's
   export alone). Reconcile the imported `SUM(value)` against the export's
   own Total row afterward (a few cents of rounding is expected — the xlsx
   carries 4-decimal values, the table stores 2).
3. Move the file to `Run_Monthly\imports\baird\`.
4. Add cash sweep rows: **Holdings → Asset Class → Cash and Cash
   Equivalents → All Cash Sweeps** — add one row per cash sweep (symbol=CASH,
   Asset Classification=Cash and Cash Equivalents). As of 2026-11-01 Tom
   adds only the MAIN - BKG sweep.
5. Run `python import_baird_holdings.py`. Check `unmapped_tickers` is
   empty. If it is not: add the symbols to `security_sectors` (numbered SQL
   script), then run the backfill pattern in
   `sql/202_baird_holdings_sector_backfill.sql` (copy it with the next number
   and set `@expected` to the number of new positions). The import reads
   `security_sectors` only while it runs, so without the backfill the new
   positions show as blank rows under Equities / Fixed Income in Power BI.
6. Move the processed file (and the original `.xlsx`) to
   `imports\baird\_Archive\` — **this script does not auto-move files**
   (unlike `import_apple_csv.py`), so this is a manual step every time.

### Baird Account Name Conventions (reference — for spot-checking the export, not manual entry)
| Account | Account Name |
|---------|-------------|
| Main Brokerage | MAIN - BKG |
| Main PIM | MAIN - PIM |
| IRA Tom | IRA - TOM |
| IRA Roth Tom | IRA Roth - TOM |
| IRA Baird Stock | IRA - Baird Stock |
| IRA ROTH Baird Stock | IRA ROTH - Baird Stock |
| Baird Stock | BAIRD Stock |
| Baird Capital | BAIRD Capital |
| 529 Alex | 529 - ALEX |
| 529 Brooke | 529 - BROOKE |
| 529 Whit | 529 - WHIT |

**Use "MAIN - BKG" for the main brokerage, not "MAIN - Brokerage"** — a wrong
name in a past export required a SQL correction after the fact.

---

## 4a. Baird Activity Export and Import (review only — not a Budget input)
Added 2026-09-16. Separate from Holdings above — this is transaction-level
activity (buys/sells, fees, dividends/interest/capital gains), not
point-in-time positions. Pure visibility/review for Tom (trades, fees, and
tax-planning income detail); nothing here feeds Budget vs Actual.
1. [Baird Online](https://bol.rwbaird.com/sign-in): **Investments →
   Activities → Export**, for all accounts, date range = last export's
   end date through today (overlap with the prior export is fine and
   expected — the import is idempotent, re-importing an already-seen row
   is a no-op).
2. Save the file as `activity_<start>_<end>.csv` (any descriptive name
   starting with `activity_` works — the import script globs
   `activity_*.csv`). Also `.xlsx` as of 2026-11-01 — convert the same way
   as Holdings (drop the `Total` row). This export added `Account Number`
   (already masked) and `Description` columns; the importer's "new" layout
   detection ignores extra columns, and `_parse_money_flexible()` handles
   plain-minus negatives here, so no code change was needed.
3. Move the file to `Run_Monthly\imports\baird\`.
4. Run `python import_baird_activity.py`. Check the output for
   `unknown_activity_types` — an empty list means every row categorized
   cleanly; a non-empty list means Baird used an activity type not yet
   seen and it needs a quick review (see `import_baird_activity.py`'s
   `KNOWN_ACTIVITY_TYPES` and `vw_baird_activity`'s categorization).
5. No archive-move step needed yet — small volume so far; revisit if this
   folder gets noisy.

---

## 5. HSA (Bank of America) Exports
Portal: [BofA HSA login](https://myhealth.bankofamerica.com/Login.aspx?ReturnUrl=%2fMain.aspx)

**Account Activity (transactions):**
1. Export account activity from the portal above (downloads as
   `HSA_PaymentData.csv`).
2. Rename to `HSA_Transactions_YYYY-MM-DD`. Run with `--dry-run` first.
   "Already present" running one higher than the table's HSA row count is
   expected — two identical 2017 rows share one ID (ISSUE-051).
3. Run `python import_hsa_transactions.py`. type/in_budget are set
   deterministically at import (4 known non-spending description types
   whitelisted; everything else treated as real spending/income, typed by
   amount sign) — category/subcategory are left NULL for the enricher.
   **Insert-only as of 2026-10-01** — same reasoning and the same
   "old-dated, needs review" warning list and `--dry-run` flag as the
   Apple import above. (A prior MERGE-based version of this script had
   been silently reverting manually-reviewed HSA rows on every re-sync —
   see BestMethods and DecisionLog 2026-10-01; this is now fixed.)

**Fund Summary (holdings):**
4. Export via **Accounts → Investment Summary → Fund Activity Details →
   Export** (downloads as `HSA_Fund_Activity.csv`).
5. Rename to `HSA_Fund_Summary_YYYY-MM-DD`.
6. Run `python import_hsa_holdings.py` (value-only import — no units/price in
   this export; snapshot date parsed from the filename).

---

## 6. Update Liabilities
No dedicated import script exists for either liability — these have always
been a small, freshly-written SQL `MERGE` into `dbo.liability_balances`, one
numbered script per month (see `sql/47_us_bank_loc_balance_august2026.sql`
and `sql/49_mortgage_balance_august2026.sql` for the exact pattern). Do this
with Claude Code: give it the new balance(s) and it writes/runs the next
numbered script.

1. **US Bank LOC** — no online login for this account; get the current
   balance from the quarterly statement/report instead.
2. **Mortgage** — current balance from
   [Rocket Mortgage](https://auth.rocketaccount.com/u/login).

---

## 7. Physical Asset Valuations
Same mechanism as Step 6 — no dedicated script, a small `MERGE` into
`dbo.physical_asset_valuations` written fresh each month (see
`sql/46_physical_asset_valuations_august2026.sql` for the pattern). Do this
with Claude Code: give it the new value(s) and source, it writes/runs the
next numbered script.

- **House:** [Zillow](https://www.zillow.com) zestimate — Claude Code can't
  fetch this automatically (Zillow blocks automated requests), so paste the
  current Zestimate figure in directly.
- **Teslas (Nebula, Storm, Trinity):** as of 2026-09-16, **no more manual
  KBB lookup every month** — Tom's standing decision is a flat **1%/month
  depreciation** applied to each vehicle's own last recorded value instead
  (not meant to be exact). `valuation_source = 'monthly_depreciation_1pct'`
  distinguishes these from a real check. Do a real [KBB](https://www.kbb.com)
  lookup only if Tom wants to recalibrate against an actual value
  periodically — in that case, get the actual VIN/mileage-specific number,
  not KBB's generic "typical mileage" figure, which can be significantly
  off for high-mileage vehicles.

---

## 8. Enrichment
Run `python enrich_transactions.py --unenriched-only` **once, after every CSV
import above is done** (Apple, Baird, HSA) — not after each one individually.
This is the single enricher for every source (Chase/Amex/Associated Plaid
transactions, Apple Card CSV, HSA CSV) as of 2026-09-08; `enrich_apple_csv.py`
and `enrich_hsa_csv.py` were retired the same day. `--unenriched-only`
processes whatever's currently unenriched regardless of which import it came
from, so there's no need to run it per-source — confirmed this is the only
enrichment script in the pipeline.

---

## 9. Audit New Transactions (Interactive Uncategorized Review)
Pull **all** rows still at `category = 'Uncategorized'` — not just the
newly-imported ones — with `plaid_category_raw` (the source's raw
categorization field) **alongside** `merchant_name_raw`, not merchant name
alone. Work the list with Claude:
- confident merchant→category matches: a single yes/no batch confirmation
- genuinely ambiguous ones: an option card, best guess + alternatives
- if a recurring merchant turns up, add a `merchant_patterns` rule in the
  same pass so it doesn't reappear next month
- **before adding a new merchant_patterns rule off a verbal description,
  confirm the exact live `merchant_name_raw` text first.** A 2026-10-01
  instruction to fix "Center" broadly, based on a remembered pattern,
  turned out to mean "North Shore Center" specifically — applying it
  broadly would have touched unrelated "Center" transactions. Query the
  actual string before writing the pattern, not after.

Anything genuinely unclear stays `Uncategorized / General`
(`category_reviewed = 0`) — never invent a subcategory to fit it
(Category_Taxonomy.md's "closed list" rule).

**Dual-use merchants** (e.g. gas stations that also sell groceries/snacks)
are classified manually per-transaction, not given a blanket
`merchant_patterns` entry — same logic as the Work-Expense dual-use rule.
**Household has no gas-purchasing vehicles (all electric)** — a
gas-station-branded charge (Marathon, Raceway, ExxonMobil, …) is a
convenience-store purchase, not gasoline — Tom's call 2026-11-01:
Groceries / General. **Also check already-categorized rows**: Apple's own
"Gas" category goes through `category_map` to Car / Gas, so an Apple
gas-station charge can arrive categorized (and miss the Uncategorized
list) despite this rule (ISSUE-050).

---

## 10. Power BI Refresh and Final Review
1. Manual refresh in Power BI Desktop to confirm everything loaded cleanly —
   check the Data Health page first for any freshness or
   categorization-quality flags before trusting the rest of the report
   pages. If a table fails to load, don't assume the underlying data is
   broken — check whether the errors are a generic connection error (Azure
   SQL free tier hiccup during a big parallel refresh — retry the refresh)
   versus something specific (e.g. a Power BI relationship built on a
   non-unique column, which needs fixing in the model, not the SQL).
2. **Check the Needs Review page (`vw_needs_review`).** Every unreviewed
   transaction (`category_reviewed = 0`) shows up here with a computed
   `suggested_category`/`suggested_subcategory` and a `review_priority`
   tier: 1 = no suggestion + currently Uncategorized; 2 = no suggestion +
   already has a category; 3 = suggestion disagrees with current category;
   4 = suggestion already matches current category. Most rows here are
   priority 4 — the automated pipeline categorized them correctly via a
   merchant pattern or historical match, but `category_reviewed` only gets
   set to 1 by a manual action, never by an automated match. Bulk-confirm
   those rather than reviewing each one:
   ```sql
   UPDATE dbo.transactions
   SET category_reviewed = 1, updated_at = GETDATE()
   WHERE transaction_id IN (
       SELECT transaction_id FROM dbo.vw_needs_review WHERE review_priority = 4
   );
   ```
3. **Review whatever's left** (priority 1-3 — genuinely no suggestion, or
   the suggestion disagrees) the same way as Step 9's Uncategorized
   review: confident matches as a quick batch confirmation, ambiguous ones
   as an option card, a new `merchant_patterns` rule for any recurring
   merchant. Confirm each (`category_reviewed = 1`) once resolved.
4. Confirm the Needs Review page is back to 0 rows before considering the
   month closed out.

---

## 11. Update the Plan and Phase 5 Reports (Excel to Power BI to Notion)
1. **Edit in Excel only.** `Estimated Tax Calculation.xlsx` (blue input cells:
   realized gains, joint-account dividends and interest, estimated payments
   made, dividend per share), `Budget Scenario.xlsx` (percent changes, set
   amounts and notes) and `Baird Share Plan.xlsx` (per December: book value,
   dividend per share, Super-Roth, 401(k) catch-up to the Roth; blank = plan). Drop any new Amy payslip PDF (`AJ Payslip*.pdf`) into
   the AFAS OneDrive folder; nothing from a paystub is typed. Excel may stay
   open.
2. **Preview, then apply:** `python scripts/update_plan.py --dry-run` shows
   what would change; `python scripts/update_plan.py` applies it (payslips,
   tax inputs, the two plan tax settings from the tax agent, the Budget
   Scenario and Baird Share Plan imports, the dividend allocation and Baird
   share purchase snapshots, then re-exports Baird Share Plan.xlsx). First of the month,
   add `--baseline` to rebuild the trailing-12-month budget baseline.
3. **Refresh Power BI** (Home > Refresh) and check the Dividend Allocation,
   Budget Scenario and Baird Share Plan pages.
4. **Monthly reports (uses Claude, once a month):**
   `python scripts/update_plan.py --reports`, or run `spending_agent.py`,
   `holdings_agent.py`, `rebalancing_agent.py` and `tax_agent.py` directly.
   Each saves Markdown to the agent_reports folder and publishes to its
   Notion parent page.
5. **If a Notion publish fails** (404 = the integration behind
   `AFAS_NOTION_TOKEN` is not connected to that parent page): fix the
   connection, then run the agent with `--publish-saved` to publish the
   already-saved report without a database or Claude call.
6. When the December Baird dividend is declared, update the dividend per share
   in the workbook and repeat steps 2-4.

---

## Notes
- Steps 3-5 (Apple/Baird/HSA imports) can run in any order relative to each
  other — they don't depend on one another. Steps 0-2 (DB resume, sync
  triggers, re-verify) must always run first; Step 8 (enrichment) must run
  after all three imports, not interspersed between them. Step 4a (Baird
  Activity) can also run any time after Step 0 — it writes to
  `dbo.baird_activity`, not `dbo.transactions`, so it's independent of
  Step 8's enrichment pass entirely.
- See `BestMethods.md` for the lessons behind several of these steps
  (transaction_id normalization, MERGE overwrite protection, the taxonomy
  closed-list rule, etc.) and `IssuesTracker.md` for open issues these
  procedures touch (ISSUE-032, ISSUE-043, and ISSUE-044 — all resolved as
  of 2026-09-16, kept here for the history behind these steps).
- No dollar/currency figures belong in this file — see
  MASTER_CLAUDE_PROTOCOL.md Section 6a.
