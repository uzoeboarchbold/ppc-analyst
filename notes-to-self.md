# Notes to Self — PPC Analyst

Running log of lessons so future runs are smoother. Newest first.

## 2026-12-01 (first run, 2-day report)
- **Environment / API setup that works:**
  - Region is **NA**: `https://advertising-api.amazon.com`. EU/FE hosts are BLOCKED by the
    agent proxy (403 "no rule allows this host") — do not try them.
  - OAuth token: POST `https://api.amazon.com/auth/o2/token` with grant_type=refresh_token
    + client_id/secret/refresh_token. Token lasts 1h.
  - Use the system CA bundle `/root/.ccr/ca-bundle.crt` for TLS through the proxy.
  - Reports use the **v3 async reporting API**: POST `/reporting/reports`, poll GET
    `/reporting/reports/{id}` until COMPLETED, then download the presigned `url` (GZIP_JSON).
    Content-Type/Accept must be `application/vnd.createasyncreportrequest.v3+json`.
    Reports take ~15-60s each; run the whole pull as a background task (it exceeds 120s).
- **AMZ_PROFILE_ID is MISCONFIGURED.** The env var holds an *application* id
  (`amzn1.application.…`), NOT a numeric advertising profile id. The reporting API needs a
  numeric `Amazon-Advertising-API-Scope`. The real profiles under this account (from
  `/v2/profiles`) are:
  - **US 26765323558215 (USD)** ← the only one with any activity; use as primary.
  - CA 2840235221595557 (CAD) — no campaigns.
  - MX 3892485344323414 (MXN) — no campaigns.
  Hardcoding the US profile id is the fix until the env var is corrected. Flag it in the report.
- **Account is near-dormant / fresh launch.** Only ASIN B0FXW3GW5F (Cat Deterrent Spray /
  Pet Odor Eliminator) has campaigns (9 SP campaigns). Nov 27-28 delivered just 100 impressions,
  0 clicks, $0 spend, $0 sales. With 0 clicks there are NO search terms / wasted spend / keyword
  opportunities to report — say so plainly rather than padding.
- **Report locations:** reports/ppc-2day-latest.md + reports/ppc-2day-[YYYY-MM-DD].md.
  Google Drive folder "PPC Reports". Email to uzoebo.archbold@gmail.com.
- **Previous report of this type:** none yet — this run is the baseline.
