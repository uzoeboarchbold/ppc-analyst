# Notes to Self — PPC Analyst

Running log of lessons so future runs are faster and more reliable.

## Environment & credentials
- Credentials live in env vars: `AMZ_CLIENT_ID`, `AMZ_CLIENT_SECRET`,
  `AMZ_REFRESH_TOKEN`, `AMZ_PROFILE_ID`. The first three work.
- **IMPORTANT — `AMZ_PROFILE_ID` is misconfigured.** It is a 50-character
  non-numeric string, not a valid Amazon Ads profile ID. Sending it as the
  `Amazon-Advertising-API-Scope` header gives HTTP 400
  "Invalid Input exception ... profile ID required".
  - Diagnosed by calling `GET /v2/profiles` on the NA host. The account has
    three valid **seller** profiles:
    - `26765323558215` — US (marketplace ATVPDKIKX0DER) ← **use this one**
    - `2840235221595557` — CA
    - `3892485344323414` — MX
  - Fix applied in the pull script: if `AMZ_PROFILE_ID` isn't numeric, fall
    back to the US profile `26765323558215`. The env var should be corrected
    to `26765323558215` so this fallback isn't needed.
- Region: NA host `advertising-api.amazon.com`, token host `api.amazon.com`.
  The agent proxy BLOCKS the EU/FE hosts (403) — only NA is reachable, which
  is fine for this US account.
- Reading env vars via `echo`/`printenv` is blocked by auto-mode. Don't try to
  print them — just consume them inside a Python script that never echoes
  values (report only names/booleans when diagnosing).

## API mechanics that work
- LWA token refresh: `POST https://api.amazon.com/auth/o2/token`,
  form-encoded grant_type=refresh_token.
- Reporting v3: `POST https://advertising-api.amazon.com/reporting/reports`
  with content-type `application/vnd.createasyncreportrequest.v3+json`.
  Poll `GET /reporting/reports/{id}` until status COMPLETED, then download the
  gzipped JSON from the returned `url`.
- Campaign report: reportTypeId `spCampaigns`, groupBy `["campaign"]`,
  columns incl. `topOfSearchImpressionShare` (campaign level only).
  `topOfSearchImpressionShare` is returned as a PERCENT number already
  (e.g. 1.02 = 1.02%), not a 0–1 fraction.
- Search-term report: reportTypeId `spSearchTerm`, groupBy `["searchTerm"]`.
  Returns 0 rows when there were no clicks in the window — that's expected,
  not a failure.
- SP metric columns use the attribution-window suffix, e.g. `purchases14d`,
  `sales14d`. There is no bare `purchases`/`sales` column in v3.

## Report cadence / files
- Reports folder: `reports/`. Save `ppc-2day-latest.md` (overwrite) and a
  dated copy `ppc-2day-YYYY-MM-DD.md`. Commit on branch
  `claude/great-hopper-7438m3`.
- Google Drive: upload to folder "PPC Reports"
  (folder ID `1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo`). WORKS via the Drive
  connector's `create_file` (textContent, contentMimeType text/markdown,
  disableConversionToGoogleType=true).
- **EMAIL step cannot be done from this session.** The Gmail connector is
  installed/connected at org level but `enabledInChat: false`, so its tools
  are NOT loaded here — and its scope is only draft/summarize/search, not
  "send a new message". There is no SMTP/email send tool either. Each run
  should flag this to the user via PushNotification until either the Gmail
  connector is enabled in the session (and supports sending) or another email
  method is provided. Report delivery is covered by the repo commit + Drive
  upload in the meantime.
- Date window: 2 full days ending at the midnight at/before the 48h-ago mark.
  Run Sun Dec 20 → covered Dec 16 & Dec 17.

## Run history
- 2026-12-20 (first 2-day run): account nearly dormant — 75 impressions,
  0 clicks, $0 spend, $0 sales across 6 campaigns (all product B0FXW3GW5F).
  No previous report existed, so this is the baseline. Nothing to compare yet.
