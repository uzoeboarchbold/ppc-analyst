# PPC 2-Day Report — Dec 24–25, 2026

**Marketplace:** Amazon US (Sponsored Products) · **Account:** Uzoebo Archbold E-Commerce
**Coverage:** Wed Dec 24 – Thu Dec 25, 2026 (2 full days, ending 48h before the run to let Amazon's data finalise)
**Generated:** Dec 28, 2026 (automated) · **Attribution:** 7-day

---

## ⚠️ Notes on this run (plain English)

- **The data is real and was pulled successfully** from the Amazon Ads API — but the
  account was almost completely quiet over these two days (Christmas Eve and Christmas
  Day): **$0 spent, 0 clicks, 0 sales**, and only 42 ad impressions in total. That is
  most likely a deliberate holiday pause or simply very low holiday traffic, not a data
  error. See the summary for what to check.
- **The email step could not run this time.** The Gmail connector is not switched on for
  this automated session, so I couldn't auto-send the report by email. It **is** saved to
  the repo and uploaded to the "PPC Reports" Google Drive folder. (Fix: enable the Gmail
  connector's tools for the scheduled session.)
- One setup fix for later: the `AMZ_PROFILE_ID` credential is set to the wrong kind of
  value (an application ID, not the numeric advertising profile ID). I worked around it by
  using the correct US profile automatically, so the report is unaffected.

---

## Part A — Data table (by campaign)

Only campaigns that actually served impressions in the window are listed. All other
enabled campaigns had zero impressions over these two days.

| Campaign | Impr. | Top-of-Search IS | Clicks | CTR | Purchases | Sales | Cost | CPC | ACOS | ROAS |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| SP Auto (B0FXW3GW5F) | 19 | 1.12% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Home + Eliminator + Brand Root Exact (B0FXW3GW5F) | 12 | 0.00% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Isolated — Pet Odor Eliminator (Phrase, B0FXW3GW5F) | 10 | 0.00% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP KT \| ST w/ Sales | 1 | — | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Isolated — Cat Deterrent Spray (Phrase, B0FXW3GW5F) | 0 | — | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| **TOTAL** | **42** | **—** | **0** | **0%** | **0** | **$0.00** | **$0.00** | **—** | **—** | **—** |

*ACOS, ROAS, CPC and CTR are undefined where there were no clicks or no spend (shown as "—"). Top-of-Search impression share is a share metric and is not summed into the total.*

---

## Part B — Summary (plain English)

**Headline:** Over Dec 24–25 the Sponsored Products account spent **$0.00** and made
**$0.00** in ad sales. Ads were shown **42 times**, received **0 clicks**, and drove
**0 orders**. ACOS and ROAS can't be calculated because there was no spend.

- **Best campaign:** None stands out — nothing earned clicks or sales. The "SP Auto"
  campaign got the most exposure (19 impressions) and was the only one holding any
  top-of-search presence (1.12%).
- **Worst campaign:** Nothing performed "badly" in the sense of wasting money, because
  nothing spent money. The weak point is simply that almost nothing ran at all.
- **Wasted spend / negatives to add:** **None.** There was no spend and no clicks, so
  there are no money-draining search terms to turn into negatives this period.
- **Search terms to add as exact-match:** **None this period** — there were no
  converting (or even clicked) search terms. The search-term report came back empty.
- **Why it's quiet:** Christmas Eve/Day are low-traffic for most non-gift categories, and
  it's very likely campaigns were paused or budgets pulled back over the holiday. 15 of
  54 campaigns are enabled, but even those served only a handful of impressions.

**What to do next:**
1. **Confirm the quiet was intentional.** Check Campaign Manager: were campaigns paused
   or budgets set to $0 for the holiday? If yes, no action needed — just re-enable when
   you want to resume.
2. **If it was *not* intentional,** check for (a) exhausted/zeroed daily budgets, (b) an
   out-of-stock or buy-box-losing listing for ASIN B0FXW3GW5F (ads won't serve without
   the buy box), or (c) a billing/payment issue on the account.
3. **No optimisation moves are warranted from this data** — with zero clicks there's
   nothing to bid up, bid down, or negate. Revisit once normal post-holiday traffic
   resumes.

---

## Part C — Comparison to previous 2-day report

**No previous 2-day report exists — this is the first run, so it sets the baseline.**
There is nothing to compare against yet. The next 2-day report will show the change in
each headline metric (impressions, clicks, CTR, spend, sales, ACOS, ROAS) versus this one,
as both an absolute number and a percentage.

| Metric | This report (Dec 24–25) | Previous | Change |
|---|--:|--:|--:|
| Impressions | 42 | — | n/a (baseline) |
| Clicks | 0 | — | n/a |
| Spend | $0.00 | — | n/a |
| Sales | $0.00 | — | n/a |
| Orders | 0 | — | n/a |
| ACOS | — | — | n/a |
| ROAS | — | — | n/a |

---

*Data source: Amazon Advertising API (Sponsored Products, US profile 26765323558215),
7-day attribution. Generated automatically by the PPC Analyst routine.*
