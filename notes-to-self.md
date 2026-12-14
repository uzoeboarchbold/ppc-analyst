# PPC Analyst — Notes to Self

Living memory for automated PPC report runs. Read this first every run and apply the lessons.

## Account / API facts (confirmed 2026-12-14)
- **AMZ_PROFILE_ID env var is BROKEN.** It holds a 50-char, non-numeric string that the
  Amazon Ads API rejects (`400 "profile ID required"`). Do NOT use it as-is.
- **Correct profile to use: US seller `26765323558215`** (NA region). This is the primary
  US FBA account (54 SP campaigns). Also available on this login:
  CA seller `2840235221595557`, MX seller `3892485344323414`.
  Until the env var is fixed, hardcode/select the US profile `26765323558215`.
- **Region/host: NA only.** Use `advertising-api.amazon.com`.
  EU (`advertising-api-eu...`) and FE (`advertising-api-fe...`) hosts are **blocked by the
  session proxy (403)** — don't bother trying them.
- Token refresh endpoint `https://api.amazon.com/auth/o2/token` works fine with the
  CLIENT_ID / CLIENT_SECRET / REFRESH_TOKEN env vars. Access token lasts ~1h.

## Reporting API gotchas (v3 async `/reporting/reports`)
- Use `reportTypeId`: `spCampaigns` (groupBy `campaign`), `spTargeting` (groupBy `targeting`),
  `spSearchTerm` (groupBy `searchTerm`). `timeUnit: SUMMARY`, `format: GZIP_JSON`.
- **`spCampaigns` does NOT accept `acosClicks7d` / `roasClicks7d` columns** (400 error).
  It only offers 14d variants. `spTargeting` / `spSearchTerm` DO accept the 7d variants.
  Simplest fix: omit them everywhere and **compute ACOS = cost/sales, ROAS = sales/cost
  ourselves** from `cost` and `sales7d`. Done this way since 2026-12-14.
- `topOfSearchImpressionShare` is returned as a **fraction** (0.26 = 26%). Multiply by 100.
- `clickThroughRate` is returned as a **percent already** (e.g. 9.09 = 9.09%).
- Reports complete fast at this low volume (one ~20s poll). Content-Type on create:
  `application/vnd.createasyncreportrequest.v3+json`.

## Account behaviour / analysis notes
- **Volume is very low.** 2026-12-11→12 window: only 5 of 54 campaigns had any impressions;
  total 133 impressions, 2 clicks, $2.86 spend, 0 sales over 2 days. Numbers will be small;
  single clicks are not enough signal to confidently add negatives or exact-match terms.
- Brand looks like "Okoco natural pet care", product ASIN B0FXW3GW5F (cat deterrent spray /
  pet odor eliminator). Watch: auto campaign loose-match pulled search term "okocat"
  (a different brand — cat litter) — possible negative once more data accrues.
- Worth flagging to owner if it persists: so few active campaigns / impressions may mean
  budgets exhausted, campaigns paused, or low seasonal demand.

## File / delivery conventions
- Reports folder: `reports/`. 2-day report files: overwrite `ppc-2day-latest.md` and save
  dated `ppc-2day-YYYY-MM-DD.md` (date = run date). Commit both on branch
  `claude/great-hopper-uepkj9`.
- Google Drive: upload same report into folder named **"PPC Reports"**.
- Email to uzoebo.archbold@gmail.com, subject `PPC 2-Day Report — [dates]`.
- Compare each run against the previous report **of the same type** (2-day vs 2-day).

## KNOWN BLOCKER — email delivery (as of 2026-12-14)
- The **Gmail connector is installed/connected at org level but NOT enabled in this scheduled
  session** (`enabledInChat: false`), and no Gmail send tool can be loaded here. So the final
  "email the report" step **cannot be completed automatically** from this run.
- `ListConnectors` confirms: Gmail connected=true, enabledInChat=false. I can't enable it
  myself — the user must enable the Gmail connector's tools for this session/scheduled task
  (claude.ai connector settings) for emailing to work.
- Workaround in place: report is committed to the repo AND uploaded to the Drive "PPC Reports"
  folder, so it's always retrievable even when email can't send. Future runs: still attempt to
  find a Gmail tool; if absent, skip email, note it in the report, and flag it to the user.
