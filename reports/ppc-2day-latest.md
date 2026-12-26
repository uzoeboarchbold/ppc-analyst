# PPC 2-Day Report — Dec 22–23, 2026

**Account:** Uzoebo Archbold E-Commerce — Amazon US (USD)
**Ad product:** Sponsored Products
**Window covered:** 22 Dec 2026 – 23 Dec 2026 (2 full days)
**Generated:** 26 Dec 2026 (data finalised through the 48-hour lag)
**Compared against:** _No previous 2-day report exists — this is the first run, so there is no prior period to compare against._

---

### Note on setup (plain English)
The `AMZ_PROFILE_ID` provided to this task was not a usable profile ID — it held a 50-character `amzn…` account identifier, which the Amazon Ads API rejects ("profile ID required"). I resolved the correct profile automatically from the account's profile list. Of the three marketplaces on this account (US, Canada, Mexico), only **US** is active (54 campaigns; Canada and Mexico have none), so this report uses the US profile. No numbers were invented. A fix note has been added to `notes-to-self.md` so future runs handle this automatically.

**Email delivery:** This report was saved to the repo and uploaded to the Google Drive "PPC Reports" folder, but it could **not** be emailed automatically — the Gmail connector's tools are not available to this scheduled session, so there is no way to send mail hands-off. To receive these by email, the Gmail tools need to be enabled for the automated environment that runs this task.

---

## Part A — Data table (by campaign)

All figures are for 22–23 Dec 2026 combined, in USD.

| Campaign | Impressions | Top-of-search imp. share | Clicks | CTR | Purchases | Sales | Total cost | CPC | ACOS | ROAS |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| SP Auto — B0FXW3GW5F | 35 | 0.95% | 0 | 0.00% | 0 | $0.00 | $0.00 | $0.00 | — | — |
| SP Isolated — Pet Odor Eliminator (Phrase) | 23 | 0.03% | 1 | 4.35% | 0 | $0.00 | $0.85 | $0.85 | — | 0.00 |
| SP Home+Eliminator+Brand Root (Exact) | 14 | 0.00% | 0 | 0.00% | 0 | $0.00 | $0.00 | $0.00 | — | — |
| SP KT \| ST w/ Sales | 1 | 0.00% | 0 | 0.00% | 0 | $0.00 | $0.00 | $0.00 | — | — |
| SP Isolated — Cat Deterrent Spray (Phrase) | 0 | 0.00% | 0 | — | 0 | $0.00 | $0.00 | $0.00 | — | — |
| **TOTAL (5 active campaigns)** | **73** | **—** | **1** | **1.37%** | **0** | **$0.00** | **$0.85** | **$0.85** | **—** | **0.00** |

_The other 49 of the account's 54 Sponsored Products campaigns served **zero impressions** in this window and are omitted from the table. ACOS/ROAS show "—" where there were no sales to measure._

---

## Part B — Summary (plain English)

**The big picture:** This was an extremely quiet two days. The account spent just **$0.85**, got **73 impressions and 1 click**, and made **no sales**. Because there were no sales, ACOS and ROAS can't be calculated — effectively the spend returned nothing, but the spend was tiny.

**The thing worth your attention:** Delivery is almost switched off. Only **5 of 54 campaigns** showed any impressions at all, and the whole account drew just 73 impressions across two days despite a ~$40/day budget. That is far below what a healthy account should do. This usually means one of: most campaigns are paused, bids are set too low to win auctions, a budget/billing issue, or the product listing lost the Buy Box / went out of stock. This is the headline item to check.

**Best campaign:** None stood out — the only campaign to earn a click was *SP Isolated – Pet Odor Eliminator (Phrase)* (1 click, $0.85, no sale). The *SP Auto* campaign got the most impressions (35) but no clicks.

**Worst campaign / wasted spend:** There is essentially no wasted spend to act on — total spend was under a dollar. The single $0.85 click on "pet odor eliminator" did not convert, but one click is far too little data to call it wasteful or to add as a negative keyword yet.

**Search terms to add as exact-match:** None. No search term converted (0 sales), so there is nothing proven to promote to exact-match this period.

**What to do next:**
1. **Check why delivery is so low** — confirm campaigns are enabled, budgets aren't exhausted/paused, and that the product is in stock with the Buy Box. This is the priority; nothing else matters while the account is barely serving.
2. **Review bids** — 73 impressions in two days suggests bids may be too low to enter auctions. Consider raising bids on the main keyword campaigns.
3. **Give it data before optimising** — with only 1 click, there's nothing yet to prune or scale. Once delivery recovers, revisit converting search terms and wasted spend.

---

## Part C — Comparison to previous 2-day report

There is **no previous 2-day report** to compare against — this is the first report of this type. From the next run onward, this section will show the change in each headline metric (spend, sales, ACOS, ROAS, impressions, clicks) as both an absolute number and a percentage, with a one-line read on whether things improved or worsened.

**Baseline set this period (for next time):**

| Metric | This period (Dec 22–23) |
|---|--:|
| Impressions | 73 |
| Clicks | 1 |
| CTR | 1.37% |
| Total cost | $0.85 |
| CPC | $0.85 |
| Purchases | 0 |
| Sales | $0.00 |
| ACOS | — |
| ROAS | 0.00 |

---
_Data source: Amazon Advertising API (Sponsored Products, v3 reporting). Profile: US / 26765323558215._
