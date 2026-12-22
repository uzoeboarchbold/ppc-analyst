# PPC 2-Day Report — Dec 18–19, 2026

**Marketplace:** Amazon US (Sponsored Products) · Currency: USD
**Dates covered:** 2026-12-18 → 2026-12-19 (2 full days)
**Report generated:** 2026-12-22 23:04 UTC (data lagged 48h as required)
**Account:** Uzoebo Archbold E-Commerce · Product ASIN B0FXW3GW5F (Azuna pet-odor / cat-deterrent)

---

## ⚠️ Read this first (what went wrong and what I did)

Two things needed fixing automatically this run:

1. **The configured profile ID was invalid.** The `AMZ_PROFILE_ID` setting is
   not a real Amazon profile ID (it ends in `a5c5`, which isn't a valid numeric
   ID), so the data request was rejected. I listed the account's real profiles,
   found three (US, Canada, Mexico), and detected that **only the US profile has
   any advertising activity**, so I pulled the US data. **Please correct the
   setting to the US profile ID `26765323558215`** so future runs don't rely on
   auto-detection.

2. **Email could not be sent.** The Gmail connector is connected to the account
   but its tools are not switched on inside this automated session, so I could
   not email the report. The report **was** saved to the repo and uploaded to
   the Google Drive "PPC Reports" folder. To get the email step working, the
   Gmail connector needs to be enabled for this scheduled session's environment.

All figures below are real data pulled from the Amazon Ads API — nothing is
estimated or invented.

---

## Part A — Data table (by campaign)

| Campaign | Impressions | Top-of-search imp. share | Clicks | CTR | Purchases | Sales | Total cost | CPC | ACOS | ROAS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| SP Auto 6K-PZMX-MTDZ B0FXW3GW5F | 41 | 37% | 0 | 0.00% | 0 | $0.00 | $0.00 | — | — | — |
| SP Isolated … Pet Odor Eliminator (Phrase) | 14 | 8% | 0 | 0.00% | 0 | $0.00 | $0.00 | — | — | — |
| SP Home + Eliminator + Brand Root … (Exact) | 7 | 0% | 0 | 0.00% | 0 | $0.00 | $0.00 | — | — | — |
| SP Isolated … Cat Deterrent Spray (Phrase) | 1 | 0% | 0 | 0.00% | 0 | $0.00 | $0.00 | — | — | — |
| SP KT \| ST w/ Sales | 1 | 0% | 0 | 0.00% | 0 | $0.00 | $0.00 | — | — | — |
| **TOTAL** | **64** | **—** | **0** | **0.00%** | **0** | **$0.00** | **$0.00** | **—** | **—** | **—** |

*(CPC, ACOS and ROAS are not calculable with zero clicks and zero spend.
Top-of-search share is a per-campaign figure and does not total.)*

### Targets with impressions (by target)

| Target / keyword | Match type | Campaign | Impressions | Clicks | Cost | Sales |
|---|---|---|---:|---:|---:|---:|
| loose-match (auto) | Auto | SP Auto | 33 | 0 | $0.00 | $0.00 |
| pet odor eliminator | Phrase | SP Isolated – Pet Odor Eliminator | 14 | 0 | $0.00 | $0.00 |
| substitutes (auto) | Auto | SP Auto | 6 | 0 | $0.00 | $0.00 |
| azuna pet odor eliminator | Exact | SP Home + Eliminator + Brand Root | 5 | 0 | $0.00 | $0.00 |
| angry orange pet odor eliminator | Exact | SP Home + Eliminator + Brand Root | 2 | 0 | $0.00 | $0.00 |
| complements (auto) | Auto | SP Auto | 2 | 0 | $0.00 | $0.00 |
| cat deterrent spray | Phrase | SP Isolated – Cat Deterrent Spray | 1 | 0 | $0.00 | $0.00 |
| cat odor eliminator for home | Exact | SP KT \| ST w/ Sales | 1 | 0 | $0.00 | $0.00 |

*No search-term rows were returned — with zero clicks there were no billable
search terms to report.*

---

## Part B — Summary in plain English

**The short version:** over these two days the ads barely ran. They were shown
**64 times**, got **zero clicks**, cost **$0.00**, and produced **zero sales**.
So there is no ACOS or ROAS to report, and there is no wasted spend because
nothing was spent.

- **Overall spend:** $0.00
- **Overall sales:** $0.00
- **ACOS / ROAS:** not applicable (no spend, no sales)
- **Best campaign:** the **Auto** campaign is the only one getting meaningful
  visibility — 41 of the 64 impressions and a 37% top-of-search share — but it
  still converted nobody to a click.
- **Worst campaigns:** the two "Isolated" phrase campaigns and the "KT" campaign
  are almost invisible (1–14 impressions each).
- **Wasted spend:** none — there was no spend. Nothing to add as negatives.
- **Well-converting search terms to add as exact-match:** none — there were no
  clicks or conversions this window, so there is nothing proven to promote yet.

**Why this is happening (most likely):** getting impressions but no clicks,
combined with very low overall impression volume, almost always means **bids are
too low to win competitive placements** and/or **daily budgets or the campaigns
themselves are effectively paused or throttled**. The ads are showing just often
enough to register impressions but not in positions that earn clicks. This is a
visibility/bid problem, not a conversion problem — we're not even getting the
traffic yet.

### What to do next
1. **Fix the profile ID setting** to `26765323558215` (US) so the automation is
   robust (see note at top).
2. **Check that the campaigns are actually active** and have live daily budgets
   — confirm none are paused or budget-capped at $0/near-$0.
3. **Raise bids** on the Auto campaign and the "pet odor eliminator" phrase
   target first — they already earn the most impressions, so a bid increase is
   most likely to convert impressions into clicks.
4. **Re-check in the next 2-day report**: if clicks are still zero after a bid
   increase, the issue is budget/eligibility, not bid level.

---

## Part C — Comparison to previous 2-day report

**No previous 2-day report exists — this is the first run, so it establishes the
baseline.** From the next 2-day run onward this section will show the change in
each headline metric (impressions, clicks, spend, sales, ACOS, ROAS) as both an
absolute number and a percentage, with a one-line verdict on whether things
improved or worsened.

| Metric | This report | Previous | Change |
|---|---:|---:|---|
| Impressions | 64 | — | baseline |
| Clicks | 0 | — | baseline |
| Spend | $0.00 | — | baseline |
| Sales | $0.00 | — | baseline |
| ACOS | n/a | — | baseline |
| ROAS | n/a | — | baseline |

**Verdict:** baseline established; nothing to compare yet.
