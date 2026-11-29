# Notes to self — PPC Analyst runs

Keep this updated every run with anything that will help future runs.

## Account facts
- Advertiser: "Uzoebo Archbold E-Commerce" (seller). Three profiles exist:
  - **US — profileId `26765323558215` (USD)** ← the ACTIVE ad account. Daily budget $40. USE THIS.
  - CA — profileId `2840235221595557` (CAD), daily budget placeholder (999999999) — not actively managed.
  - MX — profileId `3892485344323414` (MXN), daily budget placeholder — not actively managed.
- All Sponsored Products campaigns run on one product: **ASIN B0FXW3GW5F** (cat deterrent spray / pet odor eliminator), SKU 6K-PZMX-MTDZ.
- Account region: **NA** → use `https://advertising-api.amazon.com`. EU/FE endpoints are blocked by the proxy anyway.

## Gotcha: AMZ_PROFILE_ID env var is WRONG
- `AMZ_PROFILE_ID` contains an LWA **application id** (`amzn1.application.dd42b8099dc749e2af846cb301ada5c5`), NOT a numeric profile id. It maps to no profile.
- Workaround (automatic): call `GET /v2/profiles`, pick the profile with a real (non-999999999) daily budget → US `26765323558215`. Pass that numeric id in the `Amazon-Advertising-API-Scope` header.
- If the env var is ever fixed to a numeric id, prefer it.

## Amazon Ads API how-to (v3 reporting)
- Token: POST https://api.amazon.com/auth/o2/token (grant_type=refresh_token). Works globally.
- Create report: POST /reporting/reports with header `Content-Type: application/vnd.createasyncreportrequest.v3+json` and `Amazon-Advertising-API-Scope: <numeric profileId>`.
- Poll: GET /reporting/reports/{id} until status COMPLETED, then download the `url`.
- **IMPORTANT:** the download `url` is a presigned S3 link — fetch it with NO Amazon auth headers, or you get HTTP 400. It is GZIP-compressed JSON.
- Campaign report: reportTypeId `spCampaigns`, groupBy `campaign`, timeUnit `SUMMARY`. `topOfSearchImpressionShare` only available at SUMMARY/campaign grouping.
- Search-term report: reportTypeId `spSearchTerm`, groupBy `searchTerm`.
- ACOS/ROAS are not pulled directly here — compute: ACOS = cost/sales, ROAS = sales/cost. Attribution window used: 7-day (purchases7d/sales7d).

## Gotcha: email step cannot run in this session
- STEP 4 asks to email the report. The **Gmail connector is connected at the org level but `enabledInChat: false`** for this automated session, so no Gmail/send tools load here and the email cannot be sent automatically.
- There is no SMTP egress and no other email tool available either.
- Workaround used: saved to repo + uploaded to the "PPC Reports" Google Drive folder, and notified the owner. The owner can enable the Gmail connector's tools for the scheduled session (claude.ai connector settings) to allow emailing in future runs.

## Observations log
- 2026-11-29 (2-day report, window Nov 25–26): Account essentially DORMANT. Only 5 impressions total across 7 campaigns, 0 clicks, $0 spend, 0 sales. Most campaigns got 0 impressions. Likely cause: bids too low to win placements, or recently-built structure not yet gaining traction. Flagged to owner. No prior 2-day report existed (first run).
