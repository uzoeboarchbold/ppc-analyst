# PPC 2-Day Report — 3–4 December 2026

**Account:** Uzoebo Archbold E-Commerce (US marketplace, Sponsored Products)
**Product:** ASIN B0FXW3GW5F — Cat Deterrent Spray / Pet Odor Eliminator
**Date window covered:** 2026-12-03 to 2026-12-04 (2 full days, ending 48h before run)
**Report generated:** 2026-12-07 (run time 23:09 UTC)
**Currency:** USD

---

## Note on this run (please read)

Two things future-you / the owner should know:

1. **Configured profile ID was wrong, and I fixed it.** The `AMZ_PROFILE_ID`
   environment variable holds an LWA *application* ID (`amzn1.application.…`),
   not an Amazon Ads profile ID, so the API rejected it. I looked up the real
   profiles and used the correct **US Sponsored Products profile** — the only one
   with active campaigns. Please update the env var to the numeric US profile ID
   (find it via the Amazon Ads `/v2/profiles` endpoint — it's the USD seller
   profile for this account) so this isn't re-derived every run.

2. **The email step could not run.** There is no email/Gmail tool connected in
   this environment, so I could not automatically email this report to
   uzoebo.archbold@gmail.com. The report **was** saved to the repo and uploaded
   to the Google Drive "PPC Reports" folder. To enable auto-email, connect a
   Gmail/email tool.

The ad data itself pulled cleanly from the Amazon Ads API — numbers below are real.

---

## Part A — Data table (by campaign)

Window: **Dec 3–4, 2026**. All figures are 2-day totals.

| Campaign | Impr. | Top-of-search IS | Clicks | CTR | Purchases | Sales | Cost | CPC | ACOS | ROAS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| SP Auto (B0FXW3GW5F) | 33 | 11% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Home + Eliminator + Brand Root 10–25k SV · Exact | 30 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Isolated · Cat Deterrent Spray · Phrase | 18 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Isolated · Pet Odor Eliminator · Phrase | 7 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Cat Root 1–10k SV · Exact | 1 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Litter + Urine Root 10–25k SV · Exact | 1 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Odor Root 25–50k SV · Phrase | 0 | — | 0 | — | 0 | $0.00 | $0.00 | — | — | — |
| SP KT \| ST w/ Sales | 0 | — | 0 | — | 0 | $0.00 | $0.00 | — | — | — |
| **TOTAL** | **90** | **~4%*** | **0** | **0%** | **0** | **$0.00** | **$0.00** | **—** | **—** | **—** |

\* Top-of-search impression share is a per-campaign measure; only the Auto
campaign registered any (11%). The "~4%" total is a rough impression-weighted
blend and is not an official account figure.

Other enabled campaigns (≈6 of them, e.g. the Odor Root 50k+ Exact, Pet Odor
Eliminator Exact, Cat Deterrent Exact) returned no records at all for this
window — effectively zero activity.

ACOS, ROAS, CPC and CTR are shown as "—" because there was **no spend and no
clicks**, so these ratios are undefined (not zero).

---

## Part B — Plain-English summary

**The headline: the account was effectively asleep over these two days.**

- **Total spend: $0.00. Total sales: $0.00. Clicks: 0.**
- The ads were shown **90 times** across all campaigns over the two days, but
  **nobody clicked** — so no money was spent and no sales came from ads.
- Because there was no spend, there is nothing wasted and no ACOS/ROAS to report.

**What this means in simple terms:** your ads are barely being shown, and when
they are shown, shoppers aren't clicking. For a product that's still getting
established, 90 impressions over two days is very low visibility. The main issue
is **not** wasted money — it's a **lack of reach**. Bids and/or budgets are
likely too low to win competitive placements, so the ads rarely appear where
shoppers can see and click them.

- **Best campaign:** None stood out, but the **Auto campaign** was the only one
  getting any premium placement (11% top-of-search impression share, 33
  impressions) — it's the closest thing to a bright spot and the one to lean on.
- **Worst campaigns:** Several enabled campaigns got **0 impressions**
  (e.g. "Odor Root 25–50k SV Phrase", "KT | ST w/ Sales") — they're switched on
  but invisible, probably out-bid.
- **Wasted spend / negatives to add:** None this period — there was no spend to
  waste and no clicks, so no search terms to negate.
- **Search terms to add as exact match:** None available — with zero clicks there
  are no converting search terms to harvest yet.

### What to do next
1. **Raise bids on the Auto campaign** (and a couple of the best Exact campaigns)
   so ads actually win clickable placements. Impressions without clicks usually
   means the ad is showing in low-visibility slots.
2. **Check budgets aren't capping too early.** Most campaigns are at $1.50–$2.50
   a day; if a campaign is spending out early in the day it will stop showing.
3. **Consolidate the "0 impression" campaigns.** Half a dozen enabled campaigns
   are getting no impressions at all — either raise their bids or pause them and
   put that budget behind the Auto + top Exact campaigns to build click data.
4. **Re-check in 2 days.** Once there are real clicks, we can start harvesting
   converting search terms and cutting wasteful ones — impossible until traffic
   flows.

---

## Part C — Comparison to previous 2-day report

**No previous 2-day report exists — this is the first run, so this report is the
baseline.** Future 2-day reports will compare each headline metric (spend, sales,
ACOS, ROAS, impressions, clicks) against this one as a number and a percentage.

For the record, the baseline figures to beat next time:

| Metric | This report (Dec 3–4) |
|---|---:|
| Impressions | 90 |
| Clicks | 0 |
| Spend | $0.00 |
| Sales | $0.00 |
| Purchases | 0 |
| ACOS | n/a |
| ROAS | n/a |

---

*Data source: Amazon Advertising API (Sponsored Products), US seller profile.
Figures reflect Amazon's ~48-hour attribution lag at time of pull.*
