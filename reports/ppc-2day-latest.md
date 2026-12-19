# PPC 2-Day Report — Dec 15–16, 2026

**Marketplace:** Amazon US (Sponsored Products) · Account: Uzoebo Archbold E-Commerce · Currency: USD
**Window covered:** 2026-12-15 to 2026-12-16 (2 full days, ending 48h before the run to let data finalise)
**Generated:** 2026-12-19 23:03 UTC · Report type: 2-day

---

## ⚠️ Please read — two things need your attention

1. **Configuration fix applied automatically.** The `AMZ_PROFILE_ID` setting held an *application* ID
   (`amzn1.application.dd42b8…`), not a valid Amazon Ads profile ID, so it matched no account. I found three
   real profiles on your login (US, Canada, Mexico) and used the **US seller profile (`26765323558215`)**,
   which is the only one with an active daily budget ($40). **Action:** update the `AMZ_PROFILE_ID` environment
   variable to `26765323558215` so future runs don't rely on this auto-fix.

2. **The account served almost no ads and got zero clicks.** Over these two days your Sponsored Products
   campaigns delivered only **86 impressions, 0 clicks, $0 spend, and $0 sales**. For an account with a
   $40/day budget this is effectively dormant — see "What to do next" below.

All numbers below are real figures pulled from the Amazon Ads API. Nothing is estimated.

---

## Part A — Campaign data table

| Campaign | Impressions | Top-of-Search Impr. Share | Clicks | CTR | Purchases | Sales | Total Cost | CPC | ACOS | ROAS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| SP Auto 6K-PZMX-MTDZ B0FXW3GW5F | 35 | 95% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Home + Eliminator + Brand Root (Exact) | 27 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Isolated — Cat Deterrent Spray (Phrase) | 12 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Isolated — Pet Odor Eliminator (Phrase) | 10 | 3% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Litter + Urine Root (Exact) | 1 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP KT \| ST w/ Sales | 1 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| **TOTAL** | **86** | **~39%** (impr.-weighted) | **0** | **0%** | **0** | **$0.00** | **$0.00** | **—** | **—** | **—** |

*CPC, ACOS and ROAS are undefined ("—") because there were no clicks and no spend. Totals TOS share is an
impression-weighted approximation; share is not strictly additive across campaigns.*

---

## Part B — Plain-English summary

- **Overall:** You spent **$0** and made **$0** in ad sales over the two days. ACOS and ROAS cannot be
  calculated (no spend, no sales). Your ads were shown 86 times but nobody clicked.
- **Best campaign:** None stood out — none drove clicks or sales. The **Auto campaign** at least got the most
  exposure (35 impressions) and held a strong 95% top-of-search impression share, so when it did show, it
  showed prominently.
- **Worst campaign:** Two campaigns (Litter + Urine Root Exact, and KT | ST w/ Sales) each got just 1
  impression — essentially invisible.
- **Wasted spend / negatives to add:** None to flag. There was no spend, so there is nothing being wasted and
  no search terms to negate this period.
- **Well-converting search terms to add as exact-match:** None available. With zero clicks there were no
  customer search terms to harvest this period (the search-term report returned no rows).

### What to do next
The real issue isn't efficiency — it's that your ads are barely running. Two days of near-zero impressions and
**zero clicks** on a $40/day account almost always means one of these:
1. **Campaigns paused or out of budget** — check Campaign Manager that these 6 campaigns are *Enabled* and not
   hitting a $0 or tiny daily budget.
2. **Bids too low to win placements** — 86 impressions in 48 hours suggests bids are far below market. Consider
   raising bids (especially on the Auto and Exact campaigns) to re-enter auctions.
3. **Listing / ASIN issue** — if the product (ASIN B0FXW3GW5F) went out of stock, lost the Buy Box, or was
   suppressed, Amazon stops serving its ads. Worth confirming the listing is live and in stock.
4. **Confirm the profile fix** — update `AMZ_PROFILE_ID` to `26765323558215` so reporting stays reliable.

**Priority:** confirm campaigns are enabled and in stock first; then revisit bids. Until ads are serving and
earning clicks, there's no efficiency data (ACOS/ROAS) to optimise.

---

## Part C — Comparison to previous 2-day report

**No previous 2-day report exists** — this is the first run of this report type, so there is no prior period to
compare against. Headline metrics to carry forward as the baseline:

| Metric | This period (Dec 15–16) |
|---|---:|
| Impressions | 86 |
| Clicks | 0 |
| Spend | $0.00 |
| Sales | $0.00 |
| Purchases | 0 |
| ACOS | n/a |
| ROAS | n/a |

The next 2-day run will compare against these figures.

---
*Data source: Amazon Advertising API (Sponsored Products, v3 reporting). Attribution window: 7-day. Figures for
very recent days can still mature slightly as late conversions attribute.*
