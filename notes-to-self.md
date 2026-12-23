# Notes to Self — PPC Analyst

Running log of lessons so each run goes smoother. Newest first.

## 2026-12-23 (first run, 2-day report)

**Environment / credentials**
- All four `AMZ_*` env vars are present. Token refresh works via
  `POST https://api.amazon.com/auth/o2/token` (grant_type=refresh_token).
- **Region:** This account is Amazon Ads **North America**. Only
  `https://advertising-api.amazon.com` (NA) is reachable through the egress
  proxy — the EU and FE hosts are blocked by network policy (403). Don't
  waste time retrying EU/FE.
- **`AMZ_PROFILE_ID` IS MISCONFIGURED.** The configured value (50 chars) is
  not a valid profile for this account — Amazon returns
  `400 "profile ID required"` when it's used as the scope header.
- **Valid NA profiles on this account** (from `GET /v2/profiles`):
  - **US seller `26765323558215`** ← the only one with campaigns; use this.
  - CA seller `2840235221595557` — no campaigns.
  - MX seller `3892485344323414` — no campaigns.
- **Workaround in use:** fall back to the US profile `26765323558215` and
  flag it loudly at the top of the report. **Ask the user to set
  `AMZ_PROFILE_ID=26765323558215`** so the fallback isn't needed.

**Reporting API (v3, async)**
- Create: `POST /reporting/reports` with header
  `Content-Type: application/vnd.createasyncreportrequest.v3+json`.
- Report type IDs used: `spCampaigns` (groupBy `campaign`),
  `spTargeting` (groupBy `targeting`), `spSearchTerm` (groupBy `searchTerm`).
- `topOfSearchImpressionShare` is available on the campaign report (it's a
  fraction, e.g. 0.41 = 41%).
- Pull sales/purchases as `sales7d` / `purchases7d`.
- Compute CTR, CPC, ACOS (cost/sales), ROAS (sales/cost) yourself; they're
  undefined when clicks/spend/sales are 0.
- Reports take ~30–90s to finish; poll `GET /reporting/reports/{id}` until
  status `COMPLETED`, then download `url` (GZIP_JSON) and gunzip.
- The search-term report returns **0 rows when there were no clicks** — that's
  normal, not an error (Amazon only attributes search terms to clicks).

**Business context**
- Single product advertised: ASIN **B0FXW3GW5F** (cat deterrent / pet-odor
  eliminator), 6 SP campaigns.
- This window (Dec 19–20) had 68 impressions, **0 clicks, $0 spend, $0 sales**.
  So "wasted spend", "negatives" and "search terms to add" were all N/A.

**Process**
- Date window for 2-day report: run time − 48h, then the two full calendar
  days before that point. Run 2026-12-23 23:03 UTC → window Dec 19–20.
- Dated report file named by RUN date: `ppc-2day-2026-12-23.md`.
- Reports folder didn't exist on first run; create it.
- Google Drive folder 'PPC Reports' exists
  (id `1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo`) and I can add files to it.
  Upload worked via `create_file` (contentMimeType `text/markdown`,
  `disableConversionToGoogleType: true`) so it stays a `.md` file.
- **EMAIL CANNOT BE SENT.** There is NO email/Gmail connector in this
  session — only Google-Drive and Claude artifacts. STEP 4's "email it to
  uzoebo.archbold@gmail.com" could not be completed. The user needs to add
  a Gmail/email connector/integration if they want the email leg to work.
  Until then, the report is delivered via the repo + Google Drive only.
