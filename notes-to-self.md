# PPC Analyst — Notes to Self

Lessons learned across runs. Read this first every run and apply it.

## Account & credentials (IMPORTANT)
- Credentials come from env vars: `AMZ_CLIENT_ID`, `AMZ_CLIENT_SECRET`, `AMZ_REFRESH_TOKEN`, `AMZ_PROFILE_ID`.
- **`AMZ_PROFILE_ID` is MISCONFIGURED.** It is set to an *application* ID (`amzn1.application.dd42b8099dc749e2af846cb301ada5c5`), NOT a numeric advertising profile ID. Do not pass it as the scope header.
- The correct profile to use is the **US seller profile: `26765323558215`** (currency USD, marketplace ATVPDKIKX0DER). To find it: LWA token → `GET /v2/profiles`. The account has 3 profiles:
  - US `26765323558215` — USD — has all the Sponsored Products campaigns (USE THIS).
  - CA `2840235221595557` — CAD — no SP campaigns.
  - MX `3892485344323414` — MXN — no SP campaigns.
- If future runs still see the bad `AMZ_PROFILE_ID`, hard-code/use `26765323558215` (verify it still has campaigns via `POST /sp/campaigns/list`).

## API mechanics that worked
- Token exchange: `POST https://api.amazon.com/auth/o2/token` with `grant_type=refresh_token`, `refresh_token`, `client_id`, `client_secret`. Returns `access_token` (valid ~1h).
- Region endpoint: **NA = `https://advertising-api.amazon.com`** is correct for this account. The EU (`advertising-api-eu…`) and FE (`advertising-api-fe…`) hosts are **blocked by this session's network policy (403 connect_rejected)** — do NOT try them; it just wastes time.
- Headers for API calls: `Amazon-Advertising-API-ClientId: <client_id>`, `Amazon-Advertising-API-Scope: <numeric profile id>`, `Authorization: Bearer <access_token>`.
- Python `requests` works through the proxy automatically (`REQUESTS_CA_BUNDLE` is preset). No extra TLS config needed.

## v3 reporting (async) — what worked
- Create: `POST /reporting/reports` with `Content-Type: application/vnd.createasyncreportrequest.v3+json`. Body: `{name, startDate, endDate, configuration:{adProduct:"SPONSORED_PRODUCTS", groupBy:[...], columns:[...], reportTypeId, timeUnit:"SUMMARY", format:"GZIP_JSON"}}`.
- Poll: `GET /reporting/reports/{reportId}` until `status == COMPLETED` (gives `url`) or `FAILED`. Took ~1–2 min each.
- Download: GET the returned S3 `url` with **no** Authorization header; gunzip; it's JSON (a list of row objects).
- Report types / groupBy used: `spCampaigns`/`["campaign"]`, `spTargeting`/`["targeting"]`, `spSearchTerm`/`["searchTerm"]`.
- **Column gotcha:** `spCampaigns` does NOT accept `acosClicks7d`/`roasClicks7d` (only the 14d variants). `topOfSearchImpressionShare` IS valid for `spCampaigns`. `spTargeting` and `spSearchTerm` DO accept `acosClicks7d`/`roasClicks7d`. Safest: pull `cost` + `sales7d` + `purchases7d` and compute ACOS (=cost/sales) and ROAS (=sales/cost) yourself for consistency across all tables.
- Valid-ish column set that worked:
  - campaigns: `campaignName, campaignId, impressions, clicks, cost, purchases7d, sales7d, costPerClick, clickThroughRate, topOfSearchImpressionShare`
  - targeting: `campaignName, keywordId, keyword, keywordType, targeting, matchType, impressions, clicks, cost, purchases7d, sales7d, costPerClick, clickThroughRate, acosClicks7d, roasClicks7d`
  - searchterm: `campaignName, keyword, matchType, searchTerm, impressions, clicks, cost, purchases7d, sales7d, costPerClick, clickThroughRate, acosClicks7d, roasClicks7d`

## Date window logic
- Data lags ~48h. For the 2-day report, cover the 2 fully-finalised calendar days ending 48h before the run.
- Worked example: run Sun 27 Dec 2026 23:03 UTC → 48h back = 25 Dec 23:03 → last fully-settled day is 24 Dec → window = **23–24 Dec**.

## Delivery
- **Email cannot be sent from this scheduled session.** Gmail connector is connected at the org level but `enabledInChat:false`, so no Gmail tool is loaded. State this in the report + notification. (If this changes, search tools for a Gmail send/draft tool.)
- **Google Drive IS available** (`enabledInChat:true`). Upload with `mcp__Google-Drive__create_file`. Find/create the 'PPC Reports' folder via `mcp__Google-Drive__search_files`, then pass its id as `parentId`. Use `textContent` with `contentMimeType:text/markdown` and set `disableConversionToGoogleType:true` to keep it as a .md file (otherwise it converts to a Google Doc).
- Git branch for commits: `claude/great-hopper-qt6ki9`. Do NOT open a PR unless asked.

## Business context
- Single ASIN in focus so far: **B0FXW3GW5F** (pet odor eliminator / cat deterrent niche; brand terms seen: "azuna", competitor "angry orange").
- Activity is very low. 23–24 Dec 2026 produced 49 impressions, 0 clicks, $0 spend, $0 sales. Zeros here are REAL (holiday + low bids/budgets), not an API error. Don't panic-flag zeros; do flag that impressions-with-no-clicks suggests bids too low.

## Previous reports (for comparison)
- `reports/ppc-2day-latest.md` is always the newest; dated copies are `reports/ppc-2day-YYYY-MM-DD.md`.
- First 2-day report = 2026-12-27 (covering 23–24 Dec). No earlier baseline existed.
