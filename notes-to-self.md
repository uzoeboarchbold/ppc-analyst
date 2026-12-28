# Notes to Self — PPC Analyst

Running log of lessons so each run is smoother than the last.

## Account / environment facts
- **Business marketplace: US only.** The Amazon Ads account (name "Uzoebo Archbold
  E-Commerce") has three seller profiles: US `26765323558215`, CA `2840235221595557`,
  MX `3892485344323414`. **Only US has campaigns** (54 total, ~15 enabled). CA and MX
  have **zero** campaigns. Always use the **US profile `26765323558215`** in the
  `Amazon-Advertising-API-Scope` header.
- **IMPORTANT — `AMZ_PROFILE_ID` env var is misconfigured.** It contains an
  `amzn1.ap...` application/entity identifier (50 chars), **not** the numeric
  advertising profile ID the API needs. Do **not** use it as the scope header. Use the
  numeric US profile above instead. (Owner should fix the env var to `26765323558215`.)
- **Only the NA endpoint is reachable** from this environment:
  `https://advertising-api.amazon.com`. The EU and FE endpoints are blocked by the
  network policy (proxy 403). That's fine — this is a US account.
- Auth: LWA token exchange at `https://api.amazon.com/auth/o2/token` with
  AMZ_CLIENT_ID / AMZ_CLIENT_SECRET / AMZ_REFRESH_TOKEN works. Token lasts ~1h.

## Reporting API (v3) gotchas
- Use async reports: POST `/reporting/reports`
  (Content-Type `application/vnd.createasyncreportrequest.v3+json`), poll
  GET `/reporting/reports/{id}`, download the gzipped-JSON `url` when COMPLETED.
  Reports finish in well under a minute for this small account.
- **`spCampaigns` report rejects `acosClicks7d` / `roasClicks7d`.** Only the 14d
  variants (`roasClicks14d`) are allowed there. Workaround: pull `cost` and `sales7d`
  and **compute ACOS = cost/sales, ROAS = sales/cost** myself. The `spTargeting` and
  `spSearchTerm` reports DO accept `acosClicks7d`/`roasClicks7d`.
- Attribution window used: **7-day** (`sales7d`, `purchases7d`).
- `topOfSearchImpressionShare` is available in the `spCampaigns` report (campaign
  groupBy); returned as a percentage number, and is `null` for campaigns with no
  top-of-search impressions.
- The report returns **rows only for campaigns/targets that had activity** in the
  window (e.g. got impressions). Campaigns with zero impressions simply don't appear.

## Delivery
- **Email is NOT possible from this session.** The Gmail connector is connected at the
  org level but `enabledInChat` is false, and no Gmail tool loads here. Each run must
  note in the report + notification that the email step could not run. (Owner: enable
  the Gmail connector's tools for the scheduled session to allow auto-email.)
- Google Drive upload **works**. Target folder "PPC Reports"
  id `1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo`. Upload the .md with contentMimeType
  `text/markdown` and `disableConversionToGoogleType: true` to keep it as a file.

## Date window logic (2-day report, 48h data lag)
- End the window 48h before the run, then take the 2 full days ending there.
- Run 2026-12-28 23:04 UTC → 48h back = 2026-12-26 23:04 → 2 full days = **Dec 24–25**.
- Equivalent shortcut that matched: cover (run_date − 4) through (run_date − 3).

## History
- 2026-12-28 run (covering Dec 24–25): first run, no prior 2-day report to compare.
  Account was essentially dark over the holiday — 42 impressions, 0 clicks, $0 spend,
  $0 sales across the 5 campaigns that served. Likely intentional holiday pause.
