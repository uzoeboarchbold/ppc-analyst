# PPC Analyst — Notes to Self

Running notes so each automated run gets smarter. Append lessons; don't delete useful ones.

## Environment / API
- **Amazon Ads API region:** NA endpoint `https://advertising-api.amazon.com` works. EU and FE endpoints are BLOCKED by this session's network policy (HTTP 403 at proxy) — do not try them.
- **Token refresh:** `POST https://api.amazon.com/auth/o2/token` with grant_type=refresh_token + client_id + client_secret + refresh_token. Access token lasts 3600s. Works fine.
- **IMPORTANT — AMZ_PROFILE_ID env var is MALFORMED.** The env var holds a 50-char `amzn...` account-style identifier, NOT a numeric profile ID. The reporting API rejects it with HTTP 400 "profile ID required". 
  - **Fix applied:** list profiles via `GET /v2/profiles`, pick the active advertising profile. The account "Uzoebo Archbold E-Commerce" (seller A1C2I8MOP52E35) has 3 profiles: US (26765323558215, USD), CA (2840235221595557, CAD), MX (3892485344323414, MXN).
  - **Only the US profile is active:** 54 SP campaigns; CA and MX have 0 campaigns. US profile has a real $40 daily budget; CA/MX show the default uncapped ~$1B budget.
  - **=> Always use numeric profile `26765323558215` (US/USD) as the `Amazon-Advertising-API-Scope` header.** If a future run has a corrected env var, prefer it, but fall back to resolving US profile as above.

## Reporting (v3 async)
- `POST /reporting/reports` with header `Content-Type: application/vnd.createasyncreportrequest.v3+json`.
- Report types used: `spCampaigns` (groupBy campaign), `spTargeting` (groupBy targeting), `spSearchTerm` (groupBy searchTerm).
- `topOfSearchImpressionShare` column is only valid on `spCampaigns` (not on targeting/search-term reports).
- Metric column names: impressions, clicks, clickThroughRate, cost, costPerClick, purchases30d, sales30d, acosClicks14d, roasClicks14d.
- Poll `GET /reporting/reports/{reportId}` until status COMPLETED, then GET the `url` (gzipped JSON). URL host is an S3/CloudFront bucket — if proxy blocks it, see README fixes.
- Reports for a 2-day window usually complete within a couple of minutes.

## Date window logic (2-day report)
- Data lags ~48h. End window 48h before run time, then take the 2 full days ending at/before that point.
- E.g. run 2026-12-26 23:03 UTC → 48h back = Dec 24 23:03 → last safe full day Dec 23 → window = **Dec 22–23, 2026**.

## Reporting cadence / files
- Save `reports/ppc-2day-latest.md` (overwrite) + `reports/ppc-2day-YYYY-MM-DD.md` (dated, by window END date).
- Compare against the previous ppc-2day-*.md (by filename date). First run (this one) has no prior → note "no prior report".
- Deliver: commit to branch `claude/great-hopper-e4wzgf`, upload to Google Drive folder "PPC Reports", email uzoebo.archbold@gmail.com.

## Delivery channels
- **Google Drive upload WORKS.** "PPC Reports" folder ID = `1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo` (owner uzoebo.archbold@gmail.com, canAddChildren=true). Upload with `create_file`, parentId = that folder, contentMimeType text/markdown, disableConversionToGoogleType=true.
- **EMAIL CANNOT BE SENT from this automated session.** The Gmail connector is connected at the org level but its tools are NOT loaded in this session (`enabledInChat: false`), and no mcp__Gmail__ / email send tool is available via ToolSearch. So STEP 4's "email it to uzoebo.archbold@gmail.com" cannot be completed hands-off. Report is still delivered via the repo commit + Google Drive. Each run should flag the un-sent email to the user via PushNotification. To fix permanently, the user needs to enable the Gmail connector's tools for the environment/session that runs this scheduled task (e.g. make its tools available to automated runs), or provide an SMTP/email-send method via env vars.

## Run history
- 2026-12-26: First run. Window Dec 22–23. Set up everything above. Report committed + uploaded to Drive. Email NOT sent (no Gmail tool in session — see Delivery channels).
