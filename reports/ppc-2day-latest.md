# PPC 2-Day Report — Dec 14–15, 2026

**Account:** Uzoebo Archbold E-Commerce — US marketplace (Sponsored Products)
**Reporting window:** 14 Dec 2026 – 15 Dec 2026 (2 full days)
**Report generated:** 18 Dec 2026 23:03 UTC (data ends 48h before run)
**Currency:** USD

---

## Please read first — two setup issues

1. **Profile ID was misconfigured.** The `AMZ_PROFILE_ID` value provided to
   this job is an *application* ID (`amzn1.application...`), not a numeric
   advertising profile ID, so it could not be used directly. I listed the
   account's profiles and automatically selected the **US** advertising
   profile (`26765323558215`), which is the only one with real ad activity
   (the CA and MX profiles have placeholder budgets and no spend). If you
   intended a different marketplace, update the credential.

2. **The report could not be emailed automatically.** The Gmail connector is
   connected to your account but is **not enabled in this scheduled
   session**, so no email tool was available. The report has still been
   saved to the repo and uploaded to Google Drive. To get the email, enable
   the Gmail connector for this scheduled task's session.

Everything below is real data pulled live from the Amazon Ads API — no
figures are estimated.

---

## Part A — Campaign data table

| Campaign | Impressions | Top-of-search imp. share | Clicks | CTR | Purchases | Sales | Total cost | CPC | ACOS | ROAS |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| SP Auto (B0FXW3GW5F) | 61 | 23% | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | n/a | n/a |
| SP Home + Eliminator + Brand Root (Exact) | 30 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | n/a | n/a |
| SP Isolated — Cat Deterrent Spray (Phrase) | 13 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | n/a | n/a |
| SP Isolated — Pet Odor Eliminator (Phrase) | 6 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | n/a | n/a |
| SP Litter + Urine Root (Exact) | 2 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | n/a | n/a |
| SP KT \| ST w/ Sales | 2 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | n/a | n/a |
| SP Odor Root 25-50k SV (Phrase) | 0 | — | 0 | — | 0 | $0.00 | $0.00 | $0.00 | n/a | n/a |
| **TOTAL (7 campaigns)** | **114** | — | **0** | **0%** | **0** | **$0.00** | **$0.00** | **$0.00** | **n/a** | **n/a** |

*Notes: Top-of-search impression share is not additive, so no total is shown.
ACOS and ROAS are undefined when there is no spend and no sales. All 7
campaigns are in ENABLED status.*

---

## Part B — Plain-English summary

**The short version: your ads were shown ~114 times over the two days but got
zero clicks, spent $0, and made $0 in sales.**

- **Spend:** $0.00
- **Sales:** $0.00
- **ACOS / ROAS:** n/a (nothing was spent and nothing was sold)
- **Impressions:** 114 total

**What's happening.** The campaigns are switched on and Amazon is occasionally
showing your products (mostly through the Auto campaign, 61 impressions, and
the Brand/Eliminator Exact campaign, 30 impressions). But nobody clicked a
single ad, so there was no cost and no sales. Getting impressions but no
clicks over two days almost always means **your bids are too low to win a
competitive ad slot** — your ad appears far down the page where few shoppers
look. The one bright spot is the **Auto campaign holding a 23% top-of-search
impression share**, meaning when it does enter the top-of-search auction it is
reasonably visible there.

- **Best campaign:** None converted. On visibility alone, the **Auto
  campaign** is doing the most (most impressions + the only meaningful
  top-of-search share).
- **Worst campaign:** **SP Odor Root 25-50k SV (Phrase)** got 0 impressions —
  it isn't serving at all (likely bid far too low, or keyword has no volume at
  the current bid).
- **Wasted spend / negatives:** None to suggest — there was no spend to waste.
- **Well-converting search terms to add as exact-match:** None available — with
  zero clicks there were no converting search terms, and the search-term report
  returned no rows for this window.

**What to do next (priority order):**
1. **Raise bids** on the enabled keyword/exact campaigns so the ads can win
   clicks — impressions without clicks is the classic "bid too low" signal.
   Start with the Auto campaign (already most visible) and the Brand/Eliminator
   Exact campaign.
2. **Check the "SP Odor Root 25-50k SV (Phrase)" campaign** specifically — 0
   impressions means it isn't entering auctions. Review its bid and keyword.
3. **Confirm the listing is healthy** (in stock, Buy Box, good main image and
   price) — poor click-through can also come from the product tile itself, not
   just bids.
4. Re-check in the next report; if clicks are still zero after a bid increase,
   the issue is the listing/offer, not the ad settings.

---

## Part C — Comparison to previous 2-day report

**No previous 2-day report exists — this is the first run of this report
type**, so there is no prior period to compare against. The figures above
become the baseline for the next 2-day report.

| Metric | This period | Previous period | Change (#) | Change (%) |
|---|--:|--:|--:|--:|
| Impressions | 114 | — | — | — |
| Clicks | 0 | — | — | — |
| Spend | $0.00 | — | — | — |
| Sales | $0.00 | — | — | — |
| ACOS | n/a | — | — | — |
| ROAS | n/a | — | — | — |

**Verdict:** Baseline established. The headline concern to carry forward is
zero clicks despite active campaigns.

---
*Data source: Amazon Advertising API (Sponsored Products), US profile
26765323558215. Generated automatically by the PPC Analyst scheduled task.*
