# Notes to Self — PPC Analyst

Running log of lessons so each run is smoother than the last. Append, don't delete.

## Account / credentials
- Credentials come from env vars: `AMZ_CLIENT_ID`, `AMZ_CLIENT_SECRET`, `AMZ_REFRESH_TOKEN`, `AMZ_PROFILE_ID`.
- **IMPORTANT:** `AMZ_PROFILE_ID` is NOT a numeric v2 profileId — it is a 50-char `amzn1…` Ads account-level id. Do **not** send it in the `Amazon-Advertising-API-Scope` header. Instead:
  1. Exchange the refresh token at `https://api.amazon.com/auth/o2/token`.
  2. Call `GET /v2/profiles` on the NA endpoint and pick the profile with campaigns.
- Resolved mapping (as of 2026-12-17): one seller account `A1C2I8MOP52E35` with three NA profiles — CA `2840235221595557`, MX `3892485344323414`, **US `26765323558215`**. Only the **US** profile has campaigns; CA/MX are empty. **Report on US profile `26765323558215`.**
- Region: **NA** endpoint `https://advertising-api.amazon.com`. EU (`-eu`) and FE (`-fe`) endpoints are BLOCKED by the session network policy — don't try them.
- Product under advertising: ASIN `B0FXW3GW5F` — a pet odor eliminator / cat deterrent spray line. Competes vs. brands like "angry orange" and "azuna".

## Reporting API (v3 async)
- Endpoint: `POST /reporting/reports`, content-type `application/vnd.createasyncreportrequest.v3+json`. Poll `GET /reporting/reports/{id}` until status `COMPLETED`, then download the presigned `url` (GZIP_JSON, no auth headers on the S3 download).
- **Column gotcha:** `spCampaigns` report does NOT accept `acosClicks7d` / `roasClicks7d` (only the 14d variants). `spTargeting` DOES accept the 7d variants. To stay consistent, pull `cost` + `sales7d` + `purchases7d` and compute ACOS = cost/sales and ROAS = sales/cost myself.
- `topOfSearchImpressionShare` is only available on the `spCampaigns` (campaign groupBy) report, not targeting.
- Attribution: using **7-day** attribution window (`sales7d`, `purchases7d`). For dates within ~a week of the run, conversions are still maturing, so recent-window sales may tick up slightly later. Keep using 7d for consistency across reports.

## Report types pulled
- `spCampaigns` groupBy `["campaign"]` → campaign table (+ TOS IS).
- `spTargeting` groupBy `["targeting"]` → keyword/target performance (for negatives + exact-match candidates).
- `spSearchTerm` groupBy `["searchTerm"]` → customer search terms. **Returns 0 rows when there were no clicks in the window** (Amazon only reports terms that drew clicks). Expected on quiet days; not an error.

## Delivery channels
- **Google Drive:** working. "PPC Reports" folder id `1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo`. Upload with the Drive connector `create_file` (text/markdown, `disableConversionToGoogleType: true`).
- **Email: NOT available in this scheduled session.** The Gmail connector is installed/connected at the org level but shows `enabledInChat: false`, so no Gmail send tool loads here, and there is no other email tool. The report therefore cannot be emailed from an automated run as currently configured. To fix: the account owner needs to enable the Gmail connector's tools for this session/automation context (connector settings in claude.ai), or add an email-capable tool. Until then, report the email as not sent and point the user to the Drive copy + committed repo copy.

## Run history
- **2026-12-17 (first 2-day run, covered Dec 13–14):** Succeeded. Account very quiet — 139 impressions, 0 clicks, $0 spend, $0 sales across 7 serving campaigns (15 enabled total). No previous report, so this is the baseline. Zero clicks despite impressions → bids likely too low to win clicks, or early-stage/low-traffic product. Worth watching.
- Date window logic: run time minus 48h, snap back to the most recent midnight, cover the 2 full days before that. (Run Dec 17 23:03 UTC → Dec 15 00:00 cutoff → Dec 13 & 14.)
