# Notes to self — PPC Analyst

Running log of lessons so each run is a little smarter. Newest at top.

## 2026-12-15 (first run, 2-day report)
- **Account**: Amazon Ads NA region (`https://advertising-api.amazon.com`). EU/FE
  endpoints are BLOCKED by this session's network policy — don't waste tries on them.
- **Profile**: `AMZ_PROFILE_ID` env var is MISCONFIGURED. It holds a 50-char
  `amz...`-style string that matches NONE of the three real numeric profiles on the
  account. The real profiles are:
  - `26765323558215` — US / USD / "Uzoebo Archbold E-Commerce" (seller)  ← I use this one
  - `2840235221595557` — CA / CAD
  - `3892485344323414` — MX / MXN
  I operate on the **US (USD)** profile as the primary for a US FBA business.
  **TODO for owner**: fix `AMZ_PROFILE_ID` to `26765323558215` (or the intended one).
- **Token refresh**: `POST https://api.amazon.com/auth/o2/token` with
  grant_type=refresh_token + client_id/secret/refresh_token env vars. Works. Token
  lives 3600s; refresh once per run is plenty.
- **Reports**: v3 async reporting API. `POST /reporting/reports` with
  `Content-Type: application/vnd.createasyncreportrequest.v3+json`, header
  `Amazon-Advertising-API-Scope: <numeric profileId>`. Report types used:
  `spCampaigns` (groupBy campaign — this one carries `topOfSearchImpressionShare`),
  `spTargeting` (groupBy targeting), `spSearchTerm` (groupBy searchTerm).
  `timeUnit: SUMMARY` + `format: GZIP_JSON`. Poll `GET /reporting/reports/{id}` ~every
  30s; mine completed in ~60–90s. Download `url`, gunzip, parse JSON array.
  NOTE: with `timeUnit: SUMMARY` do NOT request a `date` column (API rejects it).
- **Metric columns**: `impressions, clicks, cost, purchases14d, sales14d,
  topOfSearchImpressionShare, clickThroughRate, costPerClick, acosClicks14d,
  roasClicks14d`. ACOS/ROAS come back `null` when there are no clicks/sales — compute
  "n/a" in the table rather than printing null.
- **Secrets**: the auto-mode classifier blocks echoing env var values (correct). Never
  print them. Use them directly in curl. `${#VARNAME}` prints the name length, not the
  value length — don't be fooled by that.
- **Account state (Dec 12–13)**: Very low volume. 152 impressions, 1 click, $2.00 spend,
  0 sales across 6 SP campaigns, all for ASIN B0FXW3GW5F (pet odor eliminator / cat
  deterrent). Problem is lack of clicks/volume (low ToS impression share, bids likely
  too low), NOT wasted spend. Watch whether volume picks up.
- **No previous 2-day report existed** — this run is the baseline.

## Delivery
- Save to `reports/ppc-2day-latest.md` (overwrite) + `reports/ppc-2day-YYYY-MM-DD.md`.
- Commit on branch `claude/great-hopper-kk95n8`. (Dated copy named by run date.)
- Upload same file to Google Drive folder "PPC Reports" — folder id
  `1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo` (canAddChildren=true). Use `create_file` with a
  sha256 file-reference in base64Content + `disableConversionToGoogleType: true` to keep
  it as a .md file. WORKS.
- **EMAIL BLOCKED**: the Gmail connector is installed + connected at org level but its
  tools are **not enabled in this scheduled session** (`enabledInChat: false`), and a
  scheduled run can't enable a connector. So the email step could NOT run this time.
  No email tool (gmail/smtp) is reachable from here. Reported via PushNotification.
  **TODO for owner**: enable the Gmail connector's tools for this scheduled task so
  future runs can email the report. Until then, the report is delivered via repo + Drive.
