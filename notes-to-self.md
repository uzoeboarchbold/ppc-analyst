# Notes to Self — PPC Analyst runs

Running log of lessons so future runs work better. Newest notes at the top of each section.

## Credentials & account (IMPORTANT)
- **`AMZ_PROFILE_ID` env var is WRONG.** It contains an LWA *application* id
  (starts with `amzn1.application.`), NOT a numeric Amazon Ads profile id. Do not
  pass it as `Amazon-Advertising-API-Scope` — the API will reject it.
- **Use the correct numeric profile id instead.** Discover profiles each run with
  `GET https://advertising-api.amazon.com/v2/profiles` and pick the US seller
  profile for "Uzoebo Archbold E-Commerce" (currency USD). It is the only one of
  the three (US / CA / MX) with active campaigns; CA and MX have none. Do not
  hard-code the id here — look it up from /v2/profiles at runtime and match on
  countryCode US + the account name.
- OAuth token exchange works at `https://api.amazon.com/auth/o2/token`
  (grant_type=refresh_token). Access token returned fine.
- Region/host: **NA = `advertising-api.amazon.com`** works. EU
  (`advertising-api-eu.amazon.com`) and FE hosts are BLOCKED by the egress proxy
  (403) — don't bother trying them; this account is NA anyway.

## Amazon Ads API (v3 reporting) gotchas
- Report creation: `POST /reporting/reports` with header
  `Content-Type: application/vnd.createasyncreportrequest.v3+json`.
- **Invalid columns:** `acosClicks7d` and `roasClicks7d` are NOT allowed for
  `spCampaigns`. `roasClicks14d` IS allowed. **Compute ACOS and ROAS yourself**
  (ACOS = cost / sales; ROAS = sales / cost). There is no acos column; derive it.
- Campaign report config that works: adProduct SPONSORED_PRODUCTS, reportTypeId
  `spCampaigns`, groupBy `["campaign"]`, timeUnit SUMMARY, format GZIP_JSON,
  columns: campaignName, campaignId, campaignStatus, impressions, clicks, cost,
  purchases7d, sales7d, clickThroughRate, costPerClick,
  topOfSearchImpressionShare, roasClicks14d.
- Search-term report: reportTypeId `spSearchTerm`, groupBy `["searchTerm"]`.
  **Returns 0 rows when there were 0 clicks in the window** — this is normal, not
  an error. No clicks ⇒ no attributed search terms.
- Poll `GET /reporting/reports/{id}` until status `COMPLETED`; download the `url`
  (gzip JSON). Reports usually complete within ~40–60s.
- `spCampaigns` SUMMARY report only returns campaigns that had a record in the
  window (often those with >0 impressions). Campaigns with literally no activity
  may be omitted.

## Date window
- Data lags ~48h. 2-day report covers the 2 full days ending 48h before run time.
  (e.g. run Mon 2026-12-07 23:09 UTC → window Dec 3–Dec 4.) Logic confirmed matches
  the spec example (run Sun 00:00 → Wed+Thu).

## Delivery / tooling
- Google Drive "PPC Reports" folder id = `1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo`
  (owner uzoebo.archbold@gmail.com, canAddChildren=true). Upload reports here.
- **No email/Gmail tool is available in this session.** The task asks to email the
  report to uzoebo.archbold@gmail.com, but there is no send-email capability
  connected. Report is saved to repo + Drive instead; email step cannot be done
  automatically until a Gmail/email connector is added. FLAG THIS to the user.

## Business context
- Single product line: ASIN B0FXW3GW5F — a cat deterrent spray / pet odor
  eliminator. Campaign naming uses SKU "6K-PZMX-MTDZ". Launch-stage account,
  small budgets ($1.50–$2.50/day per campaign, $40 account cap). Mix of Exact /
  Phrase / Auto / Root campaigns; ~14 enabled of ~50 total.
