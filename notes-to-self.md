# Notes to Self — PPC Analyst

Running log of lessons so future runs are faster and more reliable.

## Account / API facts (verified 2026-12-29)
- **Advertising API region: NA** → `https://advertising-api.amazon.com`. EU and FE
  endpoints are BLOCKED by the session network proxy (403), so do not try them.
- **AMZ_PROFILE_ID env var is WRONG/misleading.** It contains an *application* ID
  (`amzn1.application....`), NOT a numeric advertising profile ID. The API's
  `Amazon-Advertising-API-Scope` header needs the numeric profile ID.
- Numeric profiles on this account (from `/v2/profiles`):
  - **US = `26765323558215`** (USD, daily budget $40, marketplace ATVPDKIKX0DER) ← the live/active account. **USE THIS.**
  - CA = `2840235221595557` (placeholder budget 999999999, not active)
  - MX = `3892485344323414` (placeholder budget, not active)
  - ACTION for future runs: skip straight to scope `26765323558215` unless a new
    active profile appears. If results look empty, re-list `/v2/profiles` to confirm.
- Account products: cat/pet odor eliminator spray + cat tunnel bed (ASIN B0FXW3GW5F etc.).

## Auth
- LWA token: POST `https://api.amazon.com/auth/o2/token`, grant_type=refresh_token
  with AMZ_REFRESH_TOKEN / AMZ_CLIENT_ID / AMZ_CLIENT_SECRET. Works fine.

## Reporting (v3 async)
- POST `/reporting/reports` with Content-Type
  `application/vnd.createasyncreportrequest.v3+json`.
- Report types used: `spCampaigns` (groupBy campaign — has topOfSearchImpressionShare),
  `spTargeting` (groupBy targeting), `spSearchTerm` (groupBy searchTerm).
- timeUnit SUMMARY, format GZIP_JSON. Poll GET `/reporting/reports/{id}` until COMPLETED,
  then fetch `url` (pre-signed, gzip) directly.
- Attribution window used: **14-day** (purchases14d, sales14d, acosClicks14d, roasClicks14d)
  for consistency with the API's native ACOS/ROAS columns. Keep this consistent across runs.
- spSearchTerm returns 0 rows when there were no clicks in the window (search-term data
  only populates on clicks). Empty is normal for a low-volume window, not an error.

## Date window logic (2-day report)
- Data lags ~48h. Window = the 2 full calendar days ending 48h before run time
  (profile TZ America/Los_Angeles ≈ matches UTC calc here).
- Run 2026-12-29 23:03 UTC → window **2026-12-25 to 2026-12-26**.

## Observations
- 2026-12-25/26: account essentially dormant — 71 impressions, 0 clicks, $0 spend,
  $0 sales. $40/day budget went unspent. Watch whether this persists (campaigns paused
  or bids too low) — if it continues it's worth flagging to the owner.

## Delivery (Drive + email)
- Google Drive "PPC Reports" folder ID = `1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo`. Upload with
  create_file, parentId = that, contentMimeType text/markdown, disableConversionToGoogleType=true.
- **EMAIL BLOCKED (2026-12-29):** Gmail connector is connected at the org level but
  `enabledInChat:false` for this scheduled session, and no gmail/email send tool is
  exposed (ToolSearch for gmail/email/smtp finds nothing). So the automated email step
  CANNOT run from here. Fix: the account owner must enable the Gmail connector's tools for
  this automation/session in claude.ai connector settings. Until then, skip email, note it
  in the report delivery, and flag it in the push notification. Don't waste time retrying.

## Reports folder
- Save `reports/ppc-2day-latest.md` (overwrite) + dated `reports/ppc-2day-YYYY-MM-DD.md`.
- Previous-report comparison: find the most recent dated `ppc-2day-*.md` before today.
- Also: upload to Google Drive folder "PPC Reports"; email to uzoebo.archbold@gmail.com.
