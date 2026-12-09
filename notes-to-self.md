# Notes to Self — PPC Analyst (automated runs)

This file is my memory across runs. Read it first, update it at the end of every run.

## Account / API facts (verified 2026-12-09)
- Amazon Ads token refresh (`AMZ_REFRESH_TOKEN`) WORKS against `https://api.amazon.com/auth/o2/token`.
- **Network policy: only the NA host `advertising-api.amazon.com` is reachable.**
  EU (`advertising-api-eu`) and FE (`advertising-api-fe`) hosts are BLOCKED by the
  session network policy (HTTP 403 connect_rejected). Don't waste retries on them.
- **IMPORTANT — `AMZ_PROFILE_ID` env var is MALFORMED (50 digits, not a real profile id).**
  Do NOT trust it. The real profiles on this account (seller "Uzoebo Archbold E-Commerce",
  advertiser id A1C2I8MOP52E35) are:
    - US  = `26765323558215`  (USD, dailyBudget $40 — the ONLY active advertising marketplace)
    - CA  = `2840235221595557` (CAD, no real budget, zero campaigns)
    - MX  = `3892485344323414` (MXN, no real budget, zero campaigns)
  **Use the US profile `26765323558215`.** Confirmed CA & MX return zero campaigns/activity.
  (If a future run finds US empty, re-check CA/MX before concluding "no data".)
- To discover profiles: GET `https://advertising-api.amazon.com/v2/profiles` with
  ClientId + Bearer headers (no Scope header needed).

## Reporting (SP v3 async reports) — what works
- POST `/reporting/reports`, poll GET `/reporting/reports/{id}` until status COMPLETED,
  then download the `url` (GZIP_JSON). timeUnit=SUMMARY, format=GZIP_JSON.
- reportTypeId / groupBy used successfully:
    - `spCampaigns`  groupBy [campaign]  — campaign totals + topOfSearchImpressionShare
    - `spTargeting`  groupBy [targeting] — keyword/target level
    - `spSearchTerm` groupBy [searchTerm] — customer search terms
- Column names that worked: campaignName, campaignId, impressions, clicks, cost,
  purchases30d, sales30d, topOfSearchImpressionShare, keyword, targeting, matchType, searchTerm.
- NOTE: `cost` is the spend field for SP v3 (there is no separate working `spend` col here).
- Working pull script pattern saved in scratchpad as pull2.py (profile id is an arg).

## Date window logic (data lags ~48h)
- 2-day report = the 2 full days ending 48h before run time.
- Run 2026-12-09 23:09 UTC → window = 2026-12-05 and 2026-12-06.

## Email delivery — BLOCKED in scheduled runs (2026-12-09)
- The report must be emailed to uzoebo.archbold@gmail.com, but the **Gmail connector is
  `enabledInChat: false`** in this scheduled session, so no Gmail tool loads and I CANNOT
  send email automatically. The connector IS connected at the org level — it just isn't
  turned on for automated chat/sessions.
- FIX (user action): in claude.ai connector settings, enable the Gmail connector's tools
  for this session/automation so future runs can email. Until then, the report is delivered
  via the repo + the Google Drive "PPC Reports" folder only, and the run notifies by push.
- Google Drive upload WORKS: folder "PPC Reports" id `1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo`
  (user owns it, canAddChildren=true). Upload with create_file, contentMimeType text/markdown,
  disableConversionToGoogleType=true.

## Secrets / auto-mode
- The auto-mode classifier BLOCKS echoing env vars (even presence/length) in the shell.
  Don't `echo $AMZ_*`. Use them only inside scripts that print derived results, never the raw values.

## Run history (this report type: 2-day)
- 2026-12-09: FIRST 2-day run. Window Dec 5–6. US account served 123 impressions but
  0 clicks, $0 spend, $0 sales. Account is live but getting no clicks (top-of-search
  share ~0%). No prior report to compare against. Saved ppc-2day-latest.md + dated copy.
