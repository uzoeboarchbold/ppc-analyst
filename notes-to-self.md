# Notes to Self — PPC Analyst (Amazon FBA)

Memory for the automated PPC reporting routine. Read this first on every run and apply the lessons.

## Account / API facts (learned 2026-12-02)
- **Region is NA.** Use host `advertising-api.amazon.com`. The agent proxy BLOCKS the EU
  (`advertising-api-eu`) and FE (`advertising-api-fe`) hosts (403, no rule) — do not waste time on them.
- **LWA token endpoint:** `https://api.amazon.com/auth/o2/token` with grant_type=refresh_token.
  Token works, expires in 3600s. Env vars AMZ_CLIENT_ID / AMZ_CLIENT_SECRET / AMZ_REFRESH_TOKEN are correct.
- **IMPORTANT — `AMZ_PROFILE_ID` is MISCONFIGURED.** It contains an *application* id
  (`amzn1.application.dd42b8099dc749e2af846cb301ada5c5`), NOT a numeric advertising profile id.
  Do NOT pass it as `Amazon-Advertising-API-Scope`. Instead resolve the profile from `/v2/profiles`.
  The account has 3 profiles under seller "Uzoebo Archbold E-Commerce":
    - **US (USD): profileId `26765323558215`  <-- the only ACTIVE one; use this.**
    - CA (CAD): `2840235221595557` — 0 campaigns (empty)
    - MX (MXN): `3892485344323414` — 0 campaigns (empty)
  Until the env var is fixed, hardcode/resolve the US profile `26765323558215`.
- **Product:** single ASIN `B0FXW3GW5F` — a Cat Deterrent Spray / Pet Odor Eliminator.
  Account has 54 SP campaigns (≈15 enabled). No SB/SD seen; report covers Sponsored Products.

## Reporting API (v3) — what works
- Create: `POST /reporting/reports` with header
  `Content-Type: application/vnd.createasyncreportrequest.v3+json`.
- Poll: `GET /reporting/reports/{id}`; success status is `COMPLETED`. Download `url`, gunzip, JSON.
- Reports used: `spCampaigns` (groupBy campaign, has `topOfSearchImpressionShare`, SUMMARY),
  `spTargeting` (groupBy targeting), `spSearchTerm` (groupBy searchTerm).
- `topOfSearchImpressionShare` only available in the campaign report with SUMMARY time unit.
- ACOS/ROAS/CTR/CPC are NOT direct columns — compute them (ACOS=cost/sales, ROAS=sales/cost,
  CTR=clicks/impr, CPC=cost/clicks). Attribution columns: `purchases7d`, `sales7d`.
- For DAILY breakdowns include `date` in columns, else all rows collapse to one undated bucket.
- `spSearchTerm` returns 0 rows when there were no clicks (no search terms attributed). Normal here.

## Date window
- Data lags ~48h. 2-day report = the 2 full days ending 48h before run time (UTC).
- Compute: cutoff = now-48h; last full day is the day whose midnight-end is <= cutoff; window = that day and the prior day.

## Performance context (as of the 2026-11-28/29 report)
- Account was DARK (0 impressions) Nov 16–24, began serving ~Nov 26, impressions ramping
  (5 -> 36 -> 64 -> 112) but **ZERO clicks, $0 spend, $0 sales every day**. ToS impr share very low (0–15%).
- Looks like a fresh (re)activation / ramp. Watch for clicks to start. If impressions keep climbing
  with zero clicks, suspect listing/creative (main image, price, title) or bids only winning
  bottom-of-page. No wasted spend to cut and no converting terms to promote yet (no clicks).

## Delivery
- Reports folder: `reports/`. Save `ppc-2day-latest.md` (overwrite) + dated `ppc-2day-YYYY-MM-DD.md`. Commit.
- Google Drive: upload same file into folder "PPC Reports" = folder id **`1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo`**
  (owned by uzoebo.archbold@gmail.com, canAddChildren=true). Use Google-Drive `create_file` with
  `base64Content` = `sha256:<hash>:<abs path>`, contentMimeType `text/markdown`, disableConversionToGoogleType=true.
  Confirmed working on 2026-12-02.
- Email to uzoebo.archbold@gmail.com, subject `PPC 2-Day Report — [dates]`.
  **CONFIRMED: no email tool is enabled in this session.** The Gmail connector exists at org level but is
  `enabledInChat: false`, and no gmail send/draft tool is loadable. Cannot auto-email. State this in the
  report's top note each run until the Gmail connector is enabled for the session. A PushNotification to
  the owner is the available alternative for alerting.

## Open TODOs for future runs
- [ ] Ask owner to fix the `AMZ_PROFILE_ID` env var to `26765323558215` (US) so scope resolution is clean.
- [ ] Confirm an email-sending capability exists in the environment (no SMTP/Gmail send tool confirmed yet as of first run).
