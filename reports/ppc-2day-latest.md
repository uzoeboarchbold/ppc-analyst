# PPC 2-Day Report — 26–27 November 2026

**Account:** Uzoebo Archbold E-Commerce (US marketplace, Sponsored Products)
**Dates covered:** Wednesday 26 Nov – Thursday 27 Nov 2026 (2 full days)
**Report generated:** 30 Nov 2026 · Attribution: 14-day · Currency: USD

> **Note on setup (please read):** The `AMZ_PROFILE_ID` provided to the automation is misconfigured — it is not a valid Amazon profile ID, so using it was rejected by the API ("profile ID required"). I worked around it automatically by looking up the account's profiles and using the correct **US advertising profile (26765323558215)** — the only one with active campaigns. Everything below is real data for that profile. To make future runs cleaner, set `AMZ_PROFILE_ID` to `26765323558215`.

---

## Headline: the ads barely ran

Over these two days the account served only **41 impressions, got 0 clicks, and spent $0.00** — so there were no sales from ads either. This is **not** a budget problem (the $40/day budget was nowhere near used). The ads simply aren't winning auctions, which almost always means **bids are set too low** or the **product listing isn't fully eligible** to show (e.g. out of stock, lost Buy Box, or a suppressed listing).

---

## Part A — Data table (by campaign)

| Campaign | Impr. | ToS Impr. Share | Clicks | CTR | Purchases | Sales | Cost | CPC | ACOS | ROAS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| SP Auto — B0FXW3GW5F | 12 | 16% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Isolated — Cat Deterrent Spray (Phrase) | 21 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP KT \| ST w/ Sales | 6 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Isolated — Pet Odor Eliminator (Phrase) | 1 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Odor Root 50k+ SV (Exact) | 1 | 0% | 0 | 0% | 0 | $0.00 | $0.00 | — | — | — |
| SP Home + Eliminator + Brand Root 10–25k SV (Exact) | 0 | — | 0 | — | 0 | $0.00 | $0.00 | — | — | — |
| SP Litter + Urine Root 10–25k SV (Exact) | 0 | — | 0 | — | 0 | $0.00 | $0.00 | — | — | — |
| SP Odor Root 25–50k SV (Exact) | 0 | — | 0 | — | 0 | $0.00 | $0.00 | — | — | — |
| **TOTAL** | **41** | **~5%** | **0** | **0%** | **0** | **$0.00** | **$0.00** | **—** | **—** | **—** |

*All campaigns advertise ASIN B0FXW3GW5F (cat deterrent / pet odor eliminator). ACOS, ROAS, CTR and CPC are undefined because there was no spend and no clicks. ToS = Top-of-search. Account has 14 enabled campaigns in total; only those that registered any delivery (or an enabled record) are shown.*

---

## Part B — Plain-English summary

- **Overall spend:** $0.00 · **Sales:** $0.00 · **ACOS:** not applicable (no spend) · **ROAS:** not applicable.
- **Best campaign:** None produced sales. By sheer visibility, **SP Auto** performed "best" — it was the only campaign with a meaningful top-of-search presence (16% share) across 12 impressions. The **Cat Deterrent Spray (Phrase)** campaign got the most impressions (21).
- **Worst campaigns:** The four **Exact-match "Root"** campaigns got essentially **zero impressions** — their keywords aren't showing at all, pointing to bids well below the going rate for those terms.
- **Wasted spend:** None — nothing was spent, so there is nothing to cut as negatives yet.
- **Search terms to add as exact-match:** None — there were no clicks or converting search terms to harvest this period.

### What to do next (priority order)
1. **Confirm the listing is live and in stock** for ASIN B0FXW3GW5F, with the Buy Box. If the listing is ineligible, ads can't serve no matter the bid — this is the first thing to rule out.
2. **Raise bids.** $0 spend against a $40/day budget means bids are losing every auction. Increase keyword/target bids (start ~25–50%) on the enabled campaigns, especially the four Exact "Root" campaigns getting 0 impressions.
3. **Check the Auto campaign's bid strategy** — it already shows a 16% top-of-search share, so a modest bid increase there should start buying clicks fastest.
4. **Fix the setup:** set `AMZ_PROFILE_ID` to `26765323558215` so future runs don't need the workaround.

---

## Part C — Comparison to previous 2-day report

**No previous 2-day report exists — this is the first run of this report type.** There is nothing to compare against yet. From the next run onward this section will show the change in each headline metric (impressions, clicks, spend, sales, ACOS, ROAS) as a number and a percentage, versus the prior 2-day report.

For the record, this run's baseline is: **Impressions 41 · Clicks 0 · Spend $0.00 · Sales $0.00 · ACOS n/a · ROAS n/a.**

---
*Generated automatically by the PPC Analyst routine. Data pulled live from the Amazon Advertising API (Sponsored Products, v3 reporting).*
