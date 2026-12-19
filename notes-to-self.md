# PPC Analyst — Notes to Self

This file is my running memory across runs. Read it first, append lessons learned.

## Setup facts
- Repo: uzoeboarchbold/ppc-analyst, work branch `claude/great-hopper-izu4bo`.
- Credentials in env: AMZ_CLIENT_ID, AMZ_CLIENT_SECRET, AMZ_REFRESH_TOKEN, AMZ_PROFILE_ID (all present as of 2026-12-19).
- Reports saved to `reports/`: `ppc-2day-latest.md` (overwrite) + dated `ppc-2day-YYYY-MM-DD.md`.
- Also: upload to Google Drive folder "PPC Reports"; email to uzoebo.archbold@gmail.com.

## Date window logic (2-day report)
- Data lags ~48h. Cutoff = run_time - 48h.
- Cover the 2 most-recent FULLY-FINALIZED calendar days (each day's data must be >=48h old).
- Example check: run Sun 00:00 -> cover Wed & Thu.

## Amazon Ads API notes
- Token refresh: POST https://api.amazon.com/auth/o2/token (NA region).
- Reporting API v3: async. POST /reporting/reports, poll, download GZIP_JSON.
- Report types: spCampaigns (campaign level), spTargeting (keyword/target level).
- Top-of-search impression share column: `topOfSearchImpressionShare` (campaign report, requires that column group).

## IMPORTANT LESSONS (apply every run)
- **AMZ_PROFILE_ID env var is WRONG**: it holds an application id
  (`amzn1.application.dd42b8099dc749e2af846cb301ada5c5`), not a numeric profile id.
  Do NOT pass it as the Scope. The real profiles on this login (all NA endpoint,
  account "Uzoebo Archbold E-Commerce"):
    - US (USD, $40/day, ACTIVE)  = 26765323558215   <-- use this one
    - CA (CAD)                   = 2840235221595557
    - MX (MXN)                   = 3892485344323414
  Use US `26765323558215` as Amazon-Advertising-API-Scope. Flag in report that the
  env var should be corrected to this value.
- EU and FE advertising-api endpoints are BLOCKED by the proxy. Only NA
  (https://advertising-api.amazon.com) is reachable. All 3 profiles are NA anyway.
- Token refresh endpoint https://api.amazon.com/auth/o2/token works (NA). access_token
  lasts 3600s.
- **spCampaigns report: acosClicks7d / roasClicks7d are INVALID columns** -> 400 error.
  Do NOT request them. Request impressions,clicks,cost,purchases7d,sales7d,costPerClick,
  clickThroughRate,topOfSearchImpressionShare and COMPUTE ACOS=cost/sales, ROAS=sales/cost
  yourself. (spTargeting DOES accept acosClicks7d/roasClicks7d.)
- v3 reporting flow confirmed working: POST /reporting/reports (ctype
  application/vnd.createasyncreportrequest.v3+json), poll GET /reporting/reports/{id},
  download presigned url (GZIP_JSON). S3 download host IS reachable through proxy.
- spSearchTerm report returns 0 rows when there were no clicks (no search terms to show).
- Report scripts live in scratchpad: token_test.py, pull_reports.py, pull_campaigns.py.

## DELIVERY CHANNELS
- Google Drive "PPC Reports" folder: id `1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo` (canAddChildren=true).
  Upload via create_file with parentId=that, contentMimeType text/markdown,
  disableConversionToGoogleType=true. WORKS.
- **EMAIL: NO email/Gmail tool is connected in this environment.** Cannot send the
  report by email automatically. Searched tools — only Google-Drive connector exists.
  Each run: deliver via Drive + repo, and tell the user email couldn't be sent and that
  they should connect a Gmail/email connector (or I can share the Drive file to their
  address instead). Do NOT claim email was sent.

## Run log
- 2026-12-19: FIRST RUN. Covered Dec 15-16, 2026 (US profile). Account DORMANT:
  86 impressions, 0 clicks, $0 spend, $0 sales across 6 SP campaigns. No prior 2-day
  report to compare. Baseline set. Notified user (dormant account + bad profile-id env).
