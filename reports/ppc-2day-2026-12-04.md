# PPC 2-Day Report — 30 Nov to 1 Dec 2026

**Account:** Uzoebo Archbold E-Commerce — Amazon US (Sponsored Products)
**Dates covered:** Monday 30 Nov 2026 and Tuesday 1 Dec 2026 (2 full days)
**Report generated:** 4 Dec 2026 (data ends 48h before run, so the two most recent finalised days are reported)
**Currency:** USD

> **Read me first — two operational notes (not data problems):**
> 1. **Delivery:** This report was saved to the repo and uploaded to your "PPC Reports" Google Drive folder (https://drive.google.com/drive/folders/1lm39VQ4yqDL0bfEEjl0X4E7w1nTeHzKo). It could **not** be emailed: this automated session has no email/Gmail tool connected, so the "email to uzoebo.archbold@gmail.com" step could not be completed. To enable emailed delivery with the requested subject line, add a Gmail connector to the session. (Logged in notes-to-self for future runs.)
> 2. **Credentials:** The `AMZ_PROFILE_ID` environment variable holds an application ID (`amzn1.application.…`), not a numeric advertising profile ID, so it can't be used directly. I resolved the real profiles from the Ads API and found the active market is **US** (profile `26765323558215`). The CA and MX profiles had zero Sponsored Products activity in this window. No numbers were invented.

---

## Part A — Data Table (by campaign)

All eight campaigns promote the same product (ASIN **B0FXW3GW5F**, a cat deterrent / pet odour eliminator spray). Over these two days the account served **147 impressions but received 0 clicks**, so spend, sales, CPC, ACOS and ROAS are all zero/not applicable.

| Campaign | Impr. | Top-of-search IS | Clicks | CTR | Purchases | Sales | Cost | CPC | ACOS | ROAS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| SP Auto — B0FXW3GW5F | 45 | 17% | 0 | 0% | 0 | $0.00 | $0.00 | — | n/a | n/a |
| SP Home + Eliminator + Brand Root 10–25k SV — Exact | 34 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | n/a | n/a |
| SP Isolated — Cat Deterrent Spray (Phrase) | 32 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | n/a | n/a |
| SP KT \| ST w/ Sales | 23 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | n/a | n/a |
| SP Isolated — Pet Odor Eliminator (Phrase) | 12 | 1% | 0 | 0% | 0 | $0.00 | $0.00 | — | n/a | n/a |
| SP Cat Root 1–10k SV — Exact | 1 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | n/a | n/a |
| SP Odor Root 25–50k SV — Phrase | 0 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | n/a | n/a |
| SP Litter + Urine Root 10–25k SV — Exact | 0 | n/a | 0 | 0% | 0 | $0.00 | $0.00 | — | n/a | n/a |
| **TOTAL / account** | **147** | **~5%** * | **0** | **0%** | **0** | **$0.00** | **$0.00** | **—** | **n/a** | **n/a** |

\* Top-of-search impression share is a ratio, not a sum. The account figure is the impression-weighted average across campaigns. ACOS and ROAS need spend and sales; with neither, they cannot be calculated.

---

## Part B — Plain-English Summary

**The short version:** The account is live and showing ads, but it is only getting a trickle of visibility and nobody clicked. Across the two days it was shown **147 times, got 0 clicks, spent $0.00, and made $0.00 in sales.** Because there was no spend and no sales, there is no ACOS or ROAS to report yet.

**What this means:** This looks like a newly launched product (ASIN B0FXW3GW5F) whose campaigns are switched on but are barely competing. Most campaigns are winning almost no top-of-search placement (0% for six of eight). The only campaign getting real visibility is the automatic one (45 impressions, 17% top-of-search share), which suggests bids on the manual keyword campaigns are too low to win good ad slots.

- **Best campaign:** "SP Auto" — the only one with meaningful reach (45 impressions, 17% top-of-search share). Still no clicks, but it's the one actually being seen.
- **Weakest:** "SP Odor Root 25–50k SV (Phrase)" and "SP Litter + Urine Root (Exact)" — zero impressions, so they're contributing nothing at all.
- **Wasted spend / negatives to add:** None. Nothing was spent, so there is nothing to cut and no negative keywords to suggest this period.
- **Well-converting search terms to add as exact-match:** None available. With zero clicks there are no search terms in the report to harvest yet.

**What to do next (priority order):**
1. **Raise bids** on the manual keyword/exact campaigns. Six of eight are at 0% top-of-search share — the ads aren't getting seen, so clicks can't happen. Nudge bids up and/or add a top-of-search bid adjustment, especially on the Exact campaigns targeting your core terms ("cat deterrent", "cat deterrent spray", "pet odor eliminator").
2. **Check the two zero-impression campaigns** ("SP Odor Root 25–50k SV Phrase" and "SP Litter + Urine Root Exact") — confirm they aren't out of budget, paused at ad-group level, or bidding far below market.
3. **Review the listing/offer.** 147 impressions with 0 clicks over two days is a very low click rate for any main image/price/title combination — once bids win more placements, watch whether clicks follow. If impressions rise but clicks stay flat, the problem is the listing, not the ads.
4. **Keep the Auto campaign running** — it's the one gathering placement data and will surface search terms to harvest once clicks start.

---

## Part C — Comparison to Previous 2-Day Report

**No previous 2-day report exists — this is the first run of this report type.** There is nothing to compare against yet, so this report establishes the **baseline**:

| Metric | This report (30 Nov–1 Dec) | Previous | Change |
|---|---:|---:|---|
| Impressions | 147 | — | baseline |
| Clicks | 0 | — | baseline |
| Spend | $0.00 | — | baseline |
| Sales | $0.00 | — | baseline |
| ACOS | n/a | — | baseline |
| ROAS | n/a | — | baseline |

The next 2-day run will compare against these figures and report the change as both a number and a percentage.

---

*Prepared automatically by the PPC Analyst. Data source: Amazon Advertising API (Sponsored Products, 7-day attribution for purchases/sales). ACOS and ROAS computed from cost and sales.*
