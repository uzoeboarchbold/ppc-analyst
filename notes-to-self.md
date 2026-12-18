# Notes to Self — PPC Analyst runs

Lessons learned, newest at top. Read this before every run.

## Environment / credentials
- **AMZ_PROFILE_ID is MISCONFIGURED.** It contains an *application* ID
  (`amzn1.application....`), NOT a numeric advertising profile ID. Do not
  pass it as `Amazon-Advertising-API-Scope`. Instead, list profiles and
  pick the right one yourself.
- Correct profiles on this account (seller "Uzoebo Archbold E-Commerce",
  account A1C2I8MOP52E35), via `GET /v2/profiles`:
  - **US = `26765323558215`** (USD, dailyBudget 40) ← the active ad account; use this.
  - CA = `2840235221595557` (CAD, placeholder budget 9.99e8, no real activity).
  - MX = `3892485344323414` (MXN, placeholder budget 9.99e8, no real activity).
- Region = **NA** → base URL `https://advertising-api.amazon.com`.
  EU/FE endpoints are blocked by the session network proxy (403), so NA only.
- OAuth token refresh works: `POST https://api.amazon.com/auth/o2/token`
  with grant_type=refresh_token + client_id/secret. Token lasts 3600s.
- Set `REQUESTS_CA_BUNDLE=/root/.ccr/ca-bundle.crt` for HTTPS via the proxy.

## Amazon Ads API v3 reporting quirks
- `acosClicks30d` and `roasClicks30d` are NOT valid columns. Only 7d/14d
  ACOS/ROAS exist. **Compute ACOS = cost/sales and ROAS = sales/cost
  yourself** from `cost` and `sales30d`.
- Report types used: `spCampaigns` (groupBy campaign), `spTargeting`
  (groupBy targeting), `spSearchTerm` (groupBy searchTerm).
- `topOfSearchImpressionShare` comes back as a fraction (0.23 = 23%); can be null.
- `spSearchTerm` can return 0 rows when there were no clicks in the window
  (search-term rows only populate on click/attributed events).
- Async flow: POST /reporting/reports → poll GET /reporting/reports/{id}
  until status COMPLETED → download the presigned `url` (GZIP_JSON).

## Email / delivery
- **Gmail connector is NOT enabled in this scheduled session**
  (`enabledInChat: false`), so the report CANNOT be emailed automatically
  from here. Google Drive upload DOES work. Flag this to the user each run
  until the Gmail connector is enabled for the scheduled task's session.

## Data notes
- As of the Dec 14–15 2026 window, the US account was getting impressions
  but ZERO clicks / spend / sales — ads barely serving (likely bids too low).
  Watch whether this persists.
