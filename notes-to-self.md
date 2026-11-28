# Notes to Self — PPC Analyst (Amazon Ads)

Running log of lessons so future runs are faster and more accurate.

## Credentials / account
- **`AMZ_PROFILE_ID` env var is WRONG.** It holds `amzn1.application...` (an app/client id),
  not a numeric profile id. Do NOT use it as the API scope. Call `GET /v2/profiles` and pick
  the right one.
- Region = **North America**: `https://advertising-api.amazon.com`. EU/FE hosts don't resolve.
- Profiles on this account (all seller "Uzoebo Archbold E-Commerce", acct A1C2I8MOP52E35):
  - **US = `26765323558215`** (USD) ← the only one with campaigns. **Use this.**
  - CA = `2840235221595557` (CAD) — 0 SP campaigns.
  - MX = `3892485344323414` (MXN) — 0 SP campaigns.
- OAuth token: POST `https://api.amazon.com/auth/o2/token` with refresh_token grant. Works fine.

## Reporting API (v3 async) — gotchas
- Flow: POST `/reporting/reports` → poll `GET /reporting/reports/{id}` until `COMPLETED` →
  download `url` (GZIP_JSON). Reports usually complete in <30s here.
- **Invalid columns for `spCampaigns`: `acosClicks7d`, `roasClicks7d` do NOT exist** (400 error).
  Only `acosClicks14d` / `roasClicks14d` exist. **Compute ACOS = spend/sales, ROAS = sales/spend
  yourself** from `spend` (or `cost`) and `sales7d`. `acosClicks7d`/`roasClicks7d` ARE valid for
  `spTargeting` and `spSearchTerm` reports though.
- `topOfSearchImpressionShare` is campaign-level only (valid in spCampaigns).
- Report type ids: `spCampaigns`, `spTargeting` (groupBy `targeting`), `spSearchTerm`
  (groupBy `searchTerm`). Use `timeUnit: SUMMARY` for totals, `DAILY` for per-day.

## Data availability / lag
- Stated lag is 48h but **actual lag is longer** — on the 2026-11-28 run, the latest date with
  any report rows was **2026-11-19** (~9 days). A DAILY report only emits rows through the last
  finalized date; requesting beyond it just returns fewer/zero rows.
- If the target window returns 0 rows, pull a wider DAILY window to find the real latest date
  and confirm whether it's a lag issue or genuinely no activity. Report honestly; never invent.

## Current account state (as of 2026-11-28)
- 54 SP campaigns: **15 ENABLED** (combined ~$23.50/day budget), 32 PAUSED, 7 ARCHIVED.
- **All 15 enabled campaigns served ZERO impressions / clicks / spend / sales** across the entire
  available window (Oct 28 – Nov 19). Account is set up but not delivering. This is an ANOMALY to
  flag to the owner, not a healthy "all's well". Likely causes to mention: out of stock / no Buy
  Box, bids too low to win placements, brand-new campaigns, or listing/ASIN not eligible.

## Report bookkeeping
- 2-day report: previous report to compare = `reports/ppc-2day-latest.md`.
- Save `reports/ppc-2day-latest.md` (overwrite) + dated `reports/ppc-2day-YYYY-MM-DD.md`, commit.
- Google Drive folder name: **"PPC Reports"** (id `1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo`). Upload works.
- **EMAIL STEP BLOCKED:** Gmail connector is connected at the org level but **`enabledInChat: false`**
  for these automated sessions, so no Gmail tool loads and the report can't be emailed from here.
  `ListConnectors` shows it; `ToolSearch` for Gmail returns nothing. To fix: enable the Gmail
  connector's tools for this chat/automation in claude.ai connector settings. Until then, delivery
  is via repo + Google Drive only, and the run should notify the user instead of emailing.
- First run was 2026-11-28 → no prior 2-day report existed, so no comparison baseline.
