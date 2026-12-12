# Notes to self — PPC Analyst runs

Running log of lessons so each run gets smoother. Newest notes at the top.

## Account facts (confirmed)
- **Login region:** North America (`https://advertising-api.amazon.com`). EU and FE endpoints are **blocked by this session's network policy** (403 at the proxy) — don't bother trying them.
- **Accessible profiles (all Seller):**
  - US: `26765323558215`  ← primary, use this for reports
  - CA: `2840235221595557`
  - MX: `3892485344323414`
- **Product in account:** single ASIN `B0FXW3GW5F` (pet odour eliminator / cat deterrent spray). 6 Sponsored Products campaigns, all low volume.

## Known issues & fixes
- **`AMZ_PROFILE_ID` is wrong.** The env var is a 50-char alphanumeric string, not a numeric Amazon Ads profile ID, and matches none of the accessible profiles. **Fix applied:** hard-fall back to the US Seller profile `26765323558215`. If someone fixes the env var to a real numeric ID, prefer it — but still sanity-check it against `/v2/profiles` before pulling.
- **No email connector in this session.** Can't email the report. Save to repo + upload to Google Drive "PPC Reports" folder, and flag in the report's Run Notes. If a Gmail/email tool appears later, add the email step back.
- **Classifier blocks printing secrets.** Running a script that prints any credential fragment or the access token gets denied ("Sensitive Information Leakage"). Never print tokens/credentials — only status codes and non-sensitive fields. The data pull itself is fine.

## How to pull the data (works)
- Token: POST `https://api.amazon.com/auth/o2/token` with refresh_token grant. Use CA bundle `/root/.ccr/ca-bundle.crt` on every request (`verify=` in requests).
- Reports: SP v3 async reporting at `POST /reporting/reports`, Content-Type `application/vnd.createasyncreportrequest.v3+json`, header `Amazon-Advertising-API-Scope: <profileId>`. Poll `GET /reporting/reports/{id}` until status COMPLETED, then download the presigned S3 `url` (no auth headers) and gunzip.
- Report types used: `spCampaigns` (groupBy campaign), `spTargeting` (groupBy targeting), `spSearchTerm` (groupBy searchTerm). timeUnit SUMMARY.
- **Scaling gotcha:** rate/share fields come back as percentage NUMBERS, not fractions. e.g. clickThroughRate `7.69` = 7.69%. So treat `topOfSearchImpressionShare` `0.03` as 0.03%.
- Working pull script lives (this run) at scratchpad `pull.py` — rewrite as needed; it's not committed.

## Date window logic (2-day report)
- Data lags ~48h. Cover the 2 full days ending 48h before the run. In practice: run day minus 3 and minus 4 calendar days.
- Example this run: fired 12 Dec 2026 23:08 UTC → covered **8 Dec and 9 Dec 2026**.

## Run history
- 2026-12-12: First 2-day report. Window 8–9 Dec. Very quiet: 107 impressions, 1 click, $2.19 spend, 0 sales. No prior report → baseline. Profile-ID workaround + no-email both applied and noted.
