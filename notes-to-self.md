# Notes to self — PPC Analyst runs

Lessons learned, newest first. Read before each run and apply.

## 2026-12-22 (first run — 2-day report)

**AMZ_PROFILE_ID is MISCONFIGURED.** The env var value is not a valid numeric
Amazon advertising profile ID (it ends in `a5c5` — looks hex/placeholder, not a
seller profile ID). Report creation fails with HTTP 400
`"profile ID required"` when that value is used as the Scope header.

- The account (`A1C2I8MOP52E35`, seller "Uzoebo Archbold E-Commerce") has **3
  valid profiles**, all reachable via the NA endpoint:
  - **US** — profileId `26765323558215` (USD)  ← the only one with SP activity
  - CA — profileId `2840235221595557` (CAD)  (no SP activity in window)
  - MX — profileId `3892485344323414` (MXN)  (no SP activity in window)
- **Fix applied:** auto-detect the right profile by listing `/v2/profiles` on
  the NA host and probing SP campaign data per profile; use the one with
  activity (US). Future runs: if `AMZ_PROFILE_ID` is still invalid, default to
  the **US** profile `26765323558215`. Ideally the env var should be corrected
  to `26765323558215`.

**Region/network:** Only the NA Ads host `advertising-api.amazon.com` is
allowed. `advertising-api-eu.amazon.com` and `-fe.amazon.com` are blocked by
the session network policy (HTTP 403) — do not retry them. This account is NA,
so NA is correct anyway.

**Auth / HTTP:** LWA token refresh works against
`https://api.amazon.com/auth/o2/token` (grant_type=refresh_token). Use Python
`urllib` with the agent proxy (`HTTPS_PROXY`) and CA bundle
`/root/.ccr/ca-bundle.crt`. Do NOT echo env vars to the shell — the auto-mode
classifier blocks reading secrets that way; just consume them inside a script.

**Reporting API v3:** POST `/reporting/reports` with
`Content-Type: application/vnd.createasyncreportrequest.v3+json`, body
`configuration.{adProduct:SPONSORED_PRODUCTS, reportTypeId, groupBy, columns,
timeUnit:SUMMARY, format:GZIP_JSON}`. reportTypeId values used: `spCampaigns`
(groupBy campaign), `spTargeting` (groupBy targeting), `spSearchTerm` (groupBy
searchTerm). Scope header = numeric profile id. Poll the report id ~every 12s,
download the gzip URL on COMPLETED. Metric columns: impressions,
topOfSearchImpressionShare, clicks, clickThroughRate, cost, costPerClick,
purchases14d, sales14d, acosClicks14d, roasClicks14d.

**EMAIL NOT POSSIBLE from this session.** Gmail connector is installed and
connected at the org level but `enabledInChat:false` — its tools are not loaded
in the scheduled session, so the report cannot be emailed automatically. Drive
upload works fine. Flag this to the user; it needs the Gmail connector enabled
for this session/environment, or an SMTP alternative, before email will work.

**Google Drive:** 'PPC Reports' folder id = `1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo`
(canAddChildren:true). Upload the .md there.

**Account state:** Near-dormant. In the Dec 18–19 window only 64 impressions,
0 clicks, $0 spend, 0 sales across 5 SP campaigns (product ASIN B0FXW3GW5F,
Azuna pet-odor/cat-deterrent). Bids almost certainly too low to win clicks.
