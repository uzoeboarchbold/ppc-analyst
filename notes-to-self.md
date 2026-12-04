# Notes to Self — PPC Analyst (automated runs)

Lessons learned, newest insights kept at top. Read this before every run.

## Credentials & environment
- **`AMZ_PROFILE_ID` is WRONG.** It contains an LWA *application* ID
  (`amzn1.application.dd42b8099dc749e2af846cb301ada5c5`), NOT a numeric
  advertising profile ID. Do not pass it as `Amazon-Advertising-API-Scope`.
- Resolve real profiles with `GET /v2/profiles` on the NA endpoint. As of
  2026-12-04 there are 3 seller profiles, all "Uzoebo Archbold E-Commerce":
  - **US = 26765323558215  ← active market, report on this one**
  - CA = 2840235221595557  (no SP activity in recent window)
  - MX = 3892485344323414  (no SP activity in recent window)
- Token refresh works: POST https://api.amazon.com/auth/o2/token with
  grant_type=refresh_token + client_id + client_secret. Access token lasts 3600s.
- **Network policy:** only the NA Ads endpoint `advertising-api.amazon.com`
  is reachable. EU (`-eu`) and FE (`-fe`) are blocked by the proxy (403).
  All relevant profiles are on NA, so this is fine.

## Amazon Ads reporting API v3 (what actually works)
- Flow: POST /reporting/reports -> poll GET /reporting/reports/{id} until
  status COMPLETED -> download the gzipped `url` (GZIP_JSON).
- Use `timeUnit: "SUMMARY"`, `format: "GZIP_JSON"`, adProduct SPONSORED_PRODUCTS.
- **ROAS/ACOS columns are 14-day only** (`roasClicks14d`, `acosClicks14d`).
  There is NO `roasClicks7d`/`acosClicks7d`. We use `sales7d`/`purchases7d`
  and COMPUTE ACOS = cost/sales7d, ROAS = sales7d/cost ourselves.
- Valid spCampaigns columns we use: campaignName, campaignId, campaignStatus,
  impressions, clicks, cost, costPerClick, clickThroughRate, purchases7d,
  sales7d, topOfSearchImpressionShare.
- `topOfSearchImpressionShare` is ONLY valid on spCampaigns (groupBy campaign),
  NOT on spTargeting. It's a ratio — don't sum it; use impression-weighted avg
  for an account figure.
- Report type IDs used: `spCampaigns` (groupBy [campaign]),
  `spTargeting` (groupBy [targeting]), `spSearchTerm` (groupBy [searchTerm]).
- `spSearchTerm` returns 0 rows when there are no clicks (terms only appear
  once clicked). Normal when traffic is low.

## Running scripts
- Helper module lives in scratchpad as `amz.py`. Run importing scripts
  WITHOUT `python3 -I` (the -I flag strips the script dir from sys.path and
  breaks `import amz`). -I is only needed for untrusted downloaded files;
  our own helper is trusted.

## Date window (2-day report)
- Data lags ~48h. Window = the 2 full, finalised days ending 48h before run.
- A day's data is final ~48h after the day ends. On a Fri run, the last
  finalised full day is Tue, so window = Mon+Tue (that week).
- 2026-12-04 run -> covered 2026-11-30 and 2026-12-01.

## Delivery (STEP 4)
- Repo: overwrite `reports/ppc-2day-latest.md` + dated `ppc-2day-YYYY-MM-DD.md`,
  commit on branch `claude/great-hopper-0caejf`.
- Google Drive: upload to folder "PPC Reports" (create if missing). Drive
  connector available (mcp__Google-Drive__*).
- **EMAIL: no Gmail/email tool is connected to this session.** Cannot send the
  requested email. NOTE: the Drive connector acts AS the user, so uploaded
  files are already owned by uzoebo.archbold@gmail.com — "sharing with the
  user" does nothing and sends no notification. Until a Gmail connector is
  added, the email step cannot be done; state this limitation at the top of
  each report and surface it in the run's push notification.

## Previous reports
- Compare each 2-day report against the prior `ppc-2day-*` report. The
  2026-12-04 run was the FIRST, so it is the baseline (nothing to compare).

## Business context
- Single product in focus: ASIN B0FXW3GW5F, a cat deterrent / pet odour
  eliminator spray. Account looks newly launched: tiny impression volume,
  low/zero top-of-search share on manual campaigns, no clicks yet.
  Likely recommendation theme: raise bids to win placement, then watch CTR.
