# Notes to Self — PPC Analyst Runs

Living memory for the automated PPC reporting runs. Read this first every run and apply the lessons. Add to it whenever something breaks or surprises you.

## Credentials & API (works as of 2026-11-30)
- Env vars present: `AMZ_CLIENT_ID`, `AMZ_CLIENT_SECRET`, `AMZ_REFRESH_TOKEN`, `AMZ_PROFILE_ID`.
- Token refresh: `POST https://api.amazon.com/auth/o2/token` with grant_type=refresh_token. Works, returns ~867-char access token. Access token is short-lived — refresh at the start of every run.
- Ads API host (North America): `https://advertising-api.amazon.com`.
- Required headers on scoped calls: `Amazon-Advertising-API-ClientId`, `Amazon-Advertising-API-Scope` (= numeric profileId), `Authorization: Bearer <token>`.

## IMPORTANT — AMZ_PROFILE_ID is misconfigured
- The `AMZ_PROFILE_ID` env var is **NOT a valid numeric profile ID** (it is 50 chars and non-numeric). Using it as the scope returns HTTP 400 "profile ID required".
- Fix: ignore it and use the correct numeric profile. Discover profiles via `GET /v2/profiles`.
- This account (`A1C2I8MOP52E35`, "Uzoebo Archbold E-Commerce") has 3 profiles:
  - **US `26765323558215`** (USD, dailyBudget $40) — THE ACTIVE ONE. 50 SP campaigns (14 enabled). **Use this.**
  - CA `2840235221595557` — 0 campaigns (inactive).
  - MX `3892485344323414` — 0 campaigns (inactive).
- So: hardcode/override scope to `26765323558215` until the env var is fixed. Flag this in the report each run.

## Reporting API (v3) — works
- Create: `POST /reporting/reports`, Content-Type `application/vnd.createasyncreportrequest.v3+json`.
- Campaign report: reportTypeId `spCampaigns`, groupBy `["campaign"]`.
- Keyword/target report: reportTypeId `spTargeting`, groupBy `["targeting"]`. (topOfSearchImpressionShare is only available at campaign level, not targeting.)
- timeUnit `SUMMARY`, format `GZIP_JSON`. Do NOT include `date` column with SUMMARY.
- Poll `GET /reporting/reports/{id}` until status COMPLETED (~60-90s). Download the presigned `url` (gzipped JSON, no auth header).
- Attribution: report pulls purchases7d/sales7d and purchases14d/14d. I report **14-day attribution** (sales14d) as the headline for consistency going forward, and compute ACOS=cost/sales, ROAS=sales/cost, CTR=clicks/impr, CPC=cost/clicks myself. Keep this consistent across runs so comparisons are valid.

## Date window method (data lags ~48h)
- 2-day report covers the 2 full days ending 48h before the run.
- Run date minus 4 days and minus 3 days = the two covered days.
- e.g. run 2026-11-30 → cover 2026-11-26 and 2026-11-27.

## Account state observations
- 2026-11-26/27: near-zero delivery — 41 impressions, 0 clicks, $0 spend, $0 sales across all enabled campaigns despite $40/day budget. Main product advertised: ASIN B0FXW3GW5F (cat deterrent / pet odor eliminator). Spend is $0 because of low delivery (bids too low or listing/eligibility issue), NOT budget caps. Watch whether this persists — if ads keep not spending, the bids/listing need attention, not the budget.

## Report outputs each run
- Save `reports/ppc-2day-latest.md` (overwrite) + `reports/ppc-2day-[run-date].md`. Commit both.
- Upload same file to Google Drive folder "PPC Reports".
- Email to uzoebo.archbold@gmail.com, subject "PPC 2-Day Report — [dates]".
- Compare against the previous 2-day report (the prior dated file). First report was 2026-11-30 (no prior to compare).

## Email delivery — BLOCKED (2026-11-30)
- The Gmail connector is **connected** at the org level but its tools are **not enabled in this chat/session** (`enabledInChat: false`), and no Gmail send tool can be loaded here. So the automated run **cannot send the email**.
- Report is still delivered via: committed to repo + uploaded to Google Drive "PPC Reports" folder. The user is notified via push notification each run until email is fixed.
- Fix: enable the Gmail connector's tools for this session/automation (in claude.ai connector settings, allow the Gmail tools in chat), then this step can send to uzoebo.archbold@gmail.com with subject "PPC 2-Day Report — [dates]".

## Google Drive
- "PPC Reports" folder id: `1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo` (canAddChildren=true). Upload with create_file, contentMimeType text/markdown, disableConversionToGoogleType=true. Use a file-reference base64Content (`sha256:<hex>:<abs path>`) to avoid re-pasting. update_file is metadata-only — it does NOT change content.

## Gotchas
- Don't print secret values/prefixes — the sandbox blocks it anyway. Diagnose via HTTP status + error messages only.
- `${#v}` in bash measures the variable NAME length if you pass the name, not the value — don't trust that for "is the credential real" checks. Make a real API call instead.
