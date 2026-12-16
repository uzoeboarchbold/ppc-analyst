# PPC Analyst — Notes to Self

Running log of lessons so future runs are smoother. Newest notes at top.

## Account facts (confirmed 2026-12-16)
- Business: "Uzoebo Archbold E-Commerce" (Amazon seller account id A1C2I8MOP52E35).
- Brand appears to be "OKOCO Natural Pet Care"; lead product ASIN B0FXW3GW5F
  (cat deterrent spray / pet odor eliminator).
- **AMZ_PROFILE_ID env var is WRONG.** It contains an application id
  (`amzn1.application.dd42b8099dc749e2af846cb301ada5c5`), NOT a numeric profile id.
  Do not use it as the Amazon-Advertising-API-Scope.
- Correct profiles come from GET /v2/profiles on the NA endpoint:
  - **US = 26765323558215 (USD) — the only active advertising profile. USE THIS.**
  - CA = 2840235221595557 (CAD) — no SP activity.
  - MX = 3892485344323414 (MXN) — no SP activity.
- Account is tiny/early-stage: only a handful of impressions, ~$2 spend over 2 days,
  0 sales so far. ACOS is undefined when sales = 0; report ROAS as 0.

## API how-to (works)
- Region endpoint: NA only — https://advertising-api.amazon.com
  (EU and FE hosts are blocked by the session network policy; don't retry them).
- Auth: POST https://api.amazon.com/auth/o2/token with grant_type=refresh_token,
  AMZ_REFRESH_TOKEN, AMZ_CLIENT_ID, AMZ_CLIENT_SECRET -> access_token (valid ~1h).
- Reporting v3: POST /reporting/reports with Content-Type
  application/vnd.createasyncreportrequest.v3+json; poll GET /reporting/reports/{id}
  until COMPLETED; download the presigned `url` (GZIP_JSON) with NO auth headers.
- Report types used: spCampaigns (groupBy campaign — has topOfSearchImpressionShare),
  spTargeting (groupBy targeting), spSearchTerm (groupBy searchTerm).
- **Invalid columns to avoid:** acosClicks7d, roasClicks7d are NOT valid.
  Compute ACOS = cost/sales7d and ROAS = sales7d/cost yourself.
  Valid sales/purchase columns: sales7d, purchases7d, cost, costPerClick,
  clickThroughRate, impressions, clicks, topOfSearchImpressionShare.

## Delivery status / blockers (2026-12-16)
- **EMAIL COULD NOT BE SENT.** The Gmail connector is connected at the account level
  but `enabledInChat: false` for this session, so no Gmail/send-email tool is loaded.
  There is no other email tool available. To fix: enable the Gmail connector's tools
  for the scheduled-task session (claude.ai connector settings), or add an email-capable
  connector/tool. Until then, the report is delivered via repo commit + Google Drive only.
- Google Drive upload WORKS: folder "PPC Reports" id 1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo.
  Note: Drive `update_file` only edits metadata, not content. To change a file's content,
  trash it and re-create with create_file (textContent or base64Content), or just upload
  a fresh dated copy each run (dated filenames avoid clobbering anyway).

## Report mechanics
- Data lag: end the window 48h before run time; 2-day report covers the 2 full days
  ending there. (Run 2026-12-16 23:03 UTC -> covered Dec 12-13, 2026.)
- Reports saved to reports/ppc-2day-latest.md and reports/ppc-2day-YYYY-MM-DD.md.
- Still TODO to verify on future runs: Google Drive 'PPC Reports' folder upload and
  the email send actually have working connectors in this environment.
