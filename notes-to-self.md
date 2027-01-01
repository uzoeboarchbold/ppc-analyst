# Notes to self — PPC Analyst (automated runs)

Running log of lessons so future runs are faster and more reliable. Newest notes at top.

## Environment / API facts (confirmed 2027-01-01)
- **Amazon Ads API region is NA**: `https://advertising-api.amazon.com`. EU and FE endpoints are
  BLOCKED by the session network policy (proxy 403) — do not waste time trying them.
- **Token refresh works**: POST `https://api.amazon.com/auth/o2/token` with grant_type=refresh_token
  + client_id/secret. Access token lasts ~1h; just refresh at the start of each run.
- **Profiles on this account** (from `/v2/profiles`, all "Uzoebo Archbold E-Commerce", type=seller):
  - US: `26765323558215`  ← the only one with campaigns. USE THIS.
  - CA: `2840235221595557` (no campaigns)
  - MX: `3892485344323414` (no campaigns)
- **`AMZ_PROFILE_ID` env var is MISCONFIGURED**: it's a 50-char string that matches none of the real
  profile IDs, so the Scope header is rejected with `400 "profile ID required"`. Until the user fixes
  the env var, hard-default to the US profile `26765323558215`. Re-check each run in case it's fixed
  (compare the env value against the 3 known IDs; use it only if it matches one).
- **Reporting = async v3**: POST `/reporting/reports` (Content-Type
  `application/vnd.createasyncreportrequest.v3+json`), poll `/reporting/reports/{id}` until
  status COMPLETED, then GET the `url` (GZIP_JSON). reportTypeIds used: `spCampaigns` (groupBy
  campaign), `spTargeting` (groupBy targeting), `spSearchTerm` (groupBy searchTerm). timeUnit SUMMARY.
- Columns that work: impressions, clicks, cost, purchases30d, sales30d, topOfSearchImpressionShare,
  campaignName/Id/Status, keyword, matchType, targeting, searchTerm. CTR/CPC/ACOS/ROAS are computed
  locally (clicks/impr, cost/clicks, cost/sales, sales/cost) to stay consistent.
- The search-term report can legitimately return **0 rows** when there was little/no click activity.

## Date window logic (2-day report)
- Data lags ~48h. End the reliable window 48h before run time, then take the 2 fully-completed days
  before that point. Run 2027-01-01 23:03 UTC → window = **2026-12-28 to 2026-12-29**.

## Report naming
- Dated copy uses the **window end date**: `ppc-2day-YYYY-MM-DD.md` (e.g. ppc-2day-2026-12-29.md).

## Delivery
- Save to repo `reports/`, commit on branch `claude/great-hopper-1gvn31`.
- Upload same report to Google Drive folder "PPC Reports".
- Email to uzoebo.archbold@gmail.com, subject "PPC 2-Day Report — [dates]".
  **BLOCKED (2027-01-01):** the Gmail connector is installed/connected at the org level but is
  `enabledInChat: false` in these automated runs, so no Gmail send/draft tool is available here and
  the email could NOT be sent. Drive upload + repo commit still work. To enable email, the Gmail
  connector's tools need to be turned on for this session/routine (and note its stated capability is
  "draft replies", which may not allow sending). Until then, skip email gracefully and report it.

## History
- 2027-01-01: First run. US account was effectively idle for 28–29 Dec (88 impressions, 0 clicks,
  $0 spend, $0 sales across 15 enabled campaigns; 10 campaigns had 0 impressions). No previous report
  to compare against. Flagged the broken AMZ_PROFILE_ID to the user.
