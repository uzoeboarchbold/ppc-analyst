# PPC 2-Day Report — 24–25 November 2026

**Dates covered:** 2026-11-24 and 2026-11-25 (2 full days)
**Marketplace:** Amazon US (Sponsored Products) — profile 26765323558215
**Generated:** 2026-11-28 (automated)

---

## ⚠️ Read this first

Two things you should know before the numbers:

1. **No ad activity to report.** Your Sponsored Products campaigns recorded **zero impressions,
   zero clicks, zero spend and zero sales** — not just for 24–25 Nov, but across every recent day
   the data covers. You have **15 active (enabled) campaigns** set up with a combined budget of
   about **$23.50/day**, but they are **not being shown to shoppers at all.** That is the headline
   and it needs attention (see "What to do next").

2. **A credentials setting is wrong.** The `AMZ_PROFILE_ID` value configured for this automation is
   not a valid account id (it's an application id by mistake). I worked around it automatically by
   looking up your accounts and using the correct US seller profile, so this report is accurate —
   but the setting should be fixed so future runs don't depend on the workaround. (Logged for next
   time.)

The Amazon data also lags more than the usual 48 hours right now — the most recent day with any
finalised figures was **19 Nov**. Even so, every one of those days reads zero, so the picture is
the same regardless of lag: the ads are not serving.

---

## Part A — Data table (per campaign)

For the requested window (24–25 Nov), Amazon returned **no rows** for any campaign. Across the
wider available window (28 Oct – 19 Nov) all 15 enabled campaigns returned **all-zero** metrics.
Rather than list 15 identical zero rows, here is the account summary:

| Campaign (group) | Impressions | Top-of-search IS | Clicks | CTR | Purchases | Sales | Spend | CPC | ACOS | ROAS |
|---|---|---|---|---|---|---|---|---|---|---|
| All 15 enabled campaigns | 0 | 0% | 0 | — | 0 | $0.00 | $0.00 | — | — | — |
| **TOTAL** | **0** | **0%** | **0** | **—** | **0** | **$0.00** | **$0.00** | **—** | **—** | **—** |

*CTR, CPC, ACOS and ROAS are undefined because there were no impressions, clicks or spend.*

**Campaign counts:** 54 Sponsored Products campaigns total — **15 enabled**, 32 paused, 7 archived.
The 15 enabled campaigns (mostly $1.50–$2.50/day budgets) are the ones that should be running.

---

## Part B — Plain-English summary

- **Overall spend:** $0.00. **Overall sales (from ads):** $0.00. **ACOS / ROAS:** not applicable
  (nothing was spent or sold through ads).
- **Best campaign / worst campaign:** none stand out — every enabled campaign is equally at zero.
- **Wasted spend / negatives to add:** none, because nothing was spent. (No negative keywords to
  suggest this period.)
- **Well-converting search terms to add as exact-match:** none available — with zero clicks there
  are no search terms to harvest.

**The real issue:** your campaigns are switched on but getting **no impressions**. On Amazon, ads
that get zero impressions almost always point to one of these:
- the product is **out of stock or doesn't hold the Buy Box** (ads can't serve without it);
- **bids are too low** to win any placement in a competitive category;
- the campaigns were **recently created / recently enabled** and haven't started delivering;
- a **listing or account eligibility** problem (e.g. suppressed listing, ineligible ASIN).

### What to do next
1. **Check stock and Buy Box** for the advertised ASIN(s) first — this is the most common cause of
   zero impressions. If you don't own the Buy Box, ads won't show.
2. **Check bids vs. suggested bids.** With $1.50/day budgets and low bids, you may be priced out of
   every auction. Raise a couple of key exact-match campaigns to the suggested bid and watch.
3. **Confirm the listings are active and eligible** (not suppressed, has images/price, is in stock).
4. **Fix the `AMZ_PROFILE_ID` setting** to the US profile `26765323558215` so this automation
   doesn't rely on a workaround.
5. Once impressions start flowing, the next report will have real performance to optimise.

---

## Part C — Comparison to previous 2-day report

**No previous 2-day report exists** — this is the first run of this report, so there is no baseline
to compare against. Headline metrics (spend, sales, ACOS, ROAS) are all $0 / n.a. this period.
From the next run onward, this section will show the change in each metric as a number and a
percentage (up/down) versus the prior 2-day report.

| Metric | This report | Previous | Change |
|---|---|---|---|
| Spend | $0.00 | — | n/a (first report) |
| Sales | $0.00 | — | n/a (first report) |
| ACOS | n/a | — | n/a (first report) |
| ROAS | n/a | — | n/a (first report) |

**Verdict:** Baseline established. The actionable finding is that enabled campaigns are serving
zero impressions — address stock/Buy Box and bids to get ads delivering.

---

*Data source: Amazon Advertising API (Sponsored Products), US seller profile 26765323558215.
Attribution: 7-day. Figures are finalised Amazon reporting; where the window returned no rows this
is stated rather than estimated.*
