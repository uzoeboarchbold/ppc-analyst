# PPC 2-Day Report — 27–28 November 2026

**Marketplace:** Amazon US (USD) · Sponsored Products
**Window covered:** 27 Nov 2026 – 28 Nov 2026 (2 full days, finalised data; run 01 Dec 2026)
**Report type:** 2-day · **Compared against:** n/a (first report of this type — baseline)

---

## ⚠️ Please read first — two housekeeping notes
1. **Nothing is broken with the data — the ads are just barely running.** Over these two days
   the account showed **100 ad impressions, 0 clicks, $0.00 spend and $0.00 sales**. The numbers
   are real and final; there simply was almost no ad activity to report. See "What this means" below.
2. **A credential setting is mislabelled.** The `AMZ_PROFILE_ID` value in the environment is an
   *application* ID, not an advertising *profile* ID, so it can't be used to pull reports directly.
   I worked around it by looking up the account's real profiles and using the **US** profile
   (the only one with any campaigns). CA and MX profiles exist but have no campaigns. Worth fixing
   the setting when convenient, but it did **not** stop this report from running.
3. **This report was NOT emailed.** It is saved in the repo (`reports/`) and uploaded to the
   Google Drive folder "PPC Reports", but the automatic email to uzoebo.archbold@gmail.com could
   not be sent: the Gmail connector is connected but its tools are not enabled for this automated
   session. To get emailed delivery, enable the Gmail connector's tools for this scheduled task in
   your claude.ai connector settings. Until then, read the report in Drive or the repo.

---

## Part A — Data table (by campaign)

| Campaign | Impr. | Top-of-search IS | Clicks | CTR | Purchases | Sales | Spend | CPC | ACOS | ROAS |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| SP Cat Deterrent Spray — Phrase | 35 | 0.00% | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | — | — |
| SP Auto | 34 | 0.21% | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | — | — |
| SP KT \| ST w/ Sales | 15 | 0.00% | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | — | — |
| SP Home+Eliminator+Brand Root — Exact | 9 | 0.00% | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | — | — |
| SP Pet Odor Eliminator — Phrase | 3 | 7.14% | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | — | — |
| SP Cat Root — Exact | 2 | 0.00% | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | — | — |
| SP Odor Root 50k+ — Exact | 1 | 0.00% | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | — | — |
| SP Litter+Urine Root — Exact | 1 | 0.00% | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | — | — |
| SP Cat Deterrent Spray — Exact | 0 | — | 0 | 0% | 0 | $0.00 | $0.00 | $0.00 | — | — |
| **TOTAL** | **100** | **~0.2% (wtd)** | **0** | **0%** | **0** | **$0.00** | **$0.00** | **$0.00** | **—** | **—** |

All 9 campaigns promote one product: ASIN **B0FXW3GW5F** (SKU 6K-PZMX-MTDZ) — a cat deterrent /
pet-odor-eliminator spray. ACOS and ROAS are blank because there was no spend to measure them against.

---

## Part B — Plain-English summary

- **Overall:** We spent **$0.00** and made **$0.00** in ad sales over the two days. Ads were shown
  100 times but got **zero clicks**, so no one reached the product page through ads and there were
  no ad-driven orders.
- **Best campaign:** None stood out — the "Pet Odor Eliminator – Phrase" campaign had the healthiest
  top-of-search share (7.14%) but only 3 impressions, so it's not meaningful yet.
- **Worst campaign:** "SP Cat Deterrent Spray – Exact" served **0 impressions** — it isn't reaching
  anyone at all.
- **Wasted spend / negatives to add:** None. There was no spend, so there's nothing to cut and no
  negative keywords to suggest this period.
- **Search terms to add as exact-match:** None available. With zero clicks there are no converting
  search terms to harvest yet.

### What this means
This looks like a **brand-new or stalled launch**. The campaigns are switched on but are winning
almost no placements (total top-of-search impression share is a fraction of a percent), and the few
impressions they do get aren't being clicked. The usual cause is **bids set too low to compete**,
and sometimes a **daily budget or listing issue**. Nothing here suggests over-spending — the opposite:
the ads aren't getting off the ground.

### What to do next
1. **Raise bids** on the core exact/phrase campaigns (and the Auto campaign) so ads actually win
   placements. Current top-of-search share near 0% means we're being outbid on essentially every auction.
2. **Check the "Cat Deterrent Spray – Exact" campaign** — 0 impressions usually means it's paused,
   out of budget, has bids far below market, or its keywords have no search volume. Confirm it's
   enabled and funded.
3. **Confirm the listing is healthy and buyable** (in stock, Buy Box, good main image/price). Ads
   can't convert clicks the listing can't earn.
4. **Give it 3–5 days after a bid increase, then re-check.** Once clicks start, the next report can
   begin flagging wasted spend and harvesting converting search terms.

---

## Part C — Comparison to previous 2-day report

No previous 2-day report exists — **this is the baseline.** Future 2-day reports will show the change
in impressions, clicks, spend, sales, ACOS and ROAS as both a number and a percentage against this one.

Starting baseline to beat next time:

| Metric | This report (27–28 Nov) |
|---|--:|
| Impressions | 100 |
| Clicks | 0 |
| Spend | $0.00 |
| Sales | $0.00 |
| ACOS | — |
| ROAS | — |

---
*Data source: Amazon Advertising API (Sponsored Products v3 reporting), US profile 26765323558215.
Generated automatically on 2026-12-01.*
