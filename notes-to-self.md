# Notes to Self — PPC Analyst

Lessons learned across runs. Read this first every run and apply.

## Account / credentials
- **`AMZ_PROFILE_ID` env var is MISCONFIGURED.** It contains an *application* ID
  (`amzn1.application...`), NOT a numeric advertising profile ID. Do not pass it as the
  `Amazon-Advertising-API-Scope`.
- The account (`A1C2I8MOP52E35`, seller "Uzoebo Archbold E-Commerce") has 3 profiles:
  - **US** `26765323558215` — USD, daily budget $40 → **this is the active/live account. Use this.**
  - CA `2840235221595557` — CAD, placeholder budget 999999999, no SP campaigns.
  - MX `3892485344323414` — MXN, placeholder budget 999999999, no SP campaigns.
- Product under advertising: Cat Deterrent Spray / Pet Odor Eliminator, ASIN **B0FXW3GW5F**.
- Token refresh works fine against `https://api.amazon.com/auth/o2/token`.

## Endpoints / network
- Only the **NA** endpoint `https://advertising-api.amazon.com` is reachable.
  EU (`-eu`) and FE (`-fe`) hosts are **blocked by the agent proxy** (403). US account is NA, so fine.

## SP v3 reporting API gotchas
- Create report: `POST /reporting/reports`,
  Content-Type `application/vnd.createasyncreportrequest.v3+json`.
- Headers: `Authorization: Bearer`, `Amazon-Advertising-API-ClientId`, `Amazon-Advertising-API-Scope: <numeric profileId>`.
- **`acosClicks7d` / `roasClicks7d` are NOT valid columns.** Omit them and compute
  ACOS = cost / sales7d, ROAS = sales7d / cost yourself. (`roasClicks14d` exists if ever needed.)
- `topOfSearchImpressionShare` only works with `timeUnit=SUMMARY` and `groupBy=["campaign"]`
  on `spCampaigns`. It is a fraction (0.14 = 14%). Not available on targeting/search-term reports.
- Campaign report valid cols used: campaignName, campaignId, impressions, clicks, cost,
  purchases7d, sales7d, clickThroughRate, costPerClick, topOfSearchImpressionShare.
- Targeting report: `reportTypeId=spTargeting`, `groupBy=["targeting"]`.
- Search-term report: `reportTypeId=spSearchTerm`, `groupBy=["searchTerm"]`. **Returns only rows with
  activity (clicks)** — expect 0 rows on low-traffic days.
- Report download URL is a presigned S3 link — fetch WITHOUT auth headers; body is GZIP JSON.

## Date window (data lags ~48h)
- 2-day report = the 2 full calendar days ending 48h before run. Confirmed via finalisation logic:
  a day is finalised ~48h after it ends, so pick the 2 most-recent fully-finalised days.

## Files / delivery
- Reports folder: `reports/`. Overwrite `ppc-2day-latest.md`; dated copy `ppc-2day-[run-date].md`.
- Compare against previous `reports/ppc-2day-latest.md` (the one being overwritten).
- Google Drive folder for upload: **"PPC Reports"** (id `1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo`).
  Upload works via `create_file` with a `sha256:<hash>:<abspath>` file reference, mimeType text/markdown,
  disableConversionToGoogleType=true.
- Email recipient: uzoebo.archbold@gmail.com.
- **EMAIL CANNOT BE SENT from this session.** The Gmail connector is connected at the org level but
  its tools are `enabledInChat: false`, and there is no email/send tool available to this run (ToolSearch
  for gmail/send finds nothing). **Action for user:** enable the Gmail connector's tools for Claude Code
  sessions in claude.ai connector settings so future runs can email the report. Until then, the report is
  still saved to the repo and uploaded to the "PPC Reports" Drive folder.

## Run history
- 2026-12-03: FIRST RUN. Window Nov 29–30. Fixed the profile-ID misconfig by selecting US.
  Window had 217 impressions but 0 clicks / $0 spend / $0 sales → essentially no activity.
  No prior 2-day report existed, so no comparison was possible.
