# PPC 2-Day Report — Dec 23–24, 2026

**Account:** Uzoebo Archbold E-Commerce (Amazon US marketplace, USD)
**Ad product:** Sponsored Products
**Window covered:** Wed 23 Dec 2026 – Thu 24 Dec 2026 (2 full days)
**Report generated:** Sun 27 Dec 2026, 23:08 UTC
**Why these dates:** Amazon PPC data takes ~48 hours to finalise, so this report ends 48 hours before the run and covers the two fully-settled days before that.

---

## Notes on this run (please read)

- **Which account was used:** The `AMZ_PROFILE_ID` environment variable is set to an *application* ID (`amzn1.application.…`), not a numeric Amazon advertising profile ID, so it could not be used directly. I looked up the account's real profiles and found three (Canada, Mexico, United States). Only the **US** profile (`26765323558215`) has any Sponsored Products campaigns; Canada and Mexico are empty. I used the US profile. **Action for you:** update `AMZ_PROFILE_ID` to `26765323558215` so future runs are unambiguous.
- **Email was not sent automatically:** the Gmail connector is connected to your account but its tools are not switched on inside this scheduled session, so I could not send the email. The report has been saved to the repo and uploaded to Google Drive. To enable automatic emailing, allow the Gmail connector in this session/automation.
- **The numbers are real, not an error:** this was an extremely quiet two days (the pre-Christmas period). The account served only 49 ad impressions in total and received **zero clicks**, so spend and sales were both **$0.00**.

---

## Part A — Data table (by campaign)

All figures in USD. CPC, ACOS and ROAS are shown as "—" where there was no spend or no sales (the maths is undefined).

| Campaign | Impressions | Top-of-search imp. share | Clicks | CTR | Purchases | Sales | Total cost | CPC | ACOS | ROAS |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| SP Auto — B0FXW3GW5F | 26 | 44% | 0 | 0.00% | 0 | $0.00 | $0.00 | — | — | — |
| SP Home + Eliminator + Brand Root (Exact) — B0FXW3GW5F | 13 | 0% | 0 | 0.00% | 0 | $0.00 | $0.00 | — | — | — |
| SP Isolated — Pet Odor Eliminator (Phrase) — B0FXW3GW5F | 8 | 4% | 0 | 0.00% | 0 | $0.00 | $0.00 | — | — | — |
| SP KT \| ST w/ Sales | 2 | 0% | 0 | 0.00% | 0 | $0.00 | $0.00 | — | — | — |
| SP Isolated — Cat Deterrent Spray (Phrase) — B0FXW3GW5F | 0 | 0% | 0 | — | 0 | $0.00 | $0.00 | — | — | — |
| **TOTAL** | **49** | **~24%*** | **0** | **0.00%** | **0** | **$0.00** | **$0.00** | **—** | **—** | **—** |

\* Total top-of-search impression share is an impression-weighted average across the campaigns; it is an approximation, not an account-level figure Amazon reports directly.

**Also note:** The account has 15 enabled campaigns in total (plus 32 paused and 7 archived). Only the 5 above registered any activity in this window; the other 10 enabled campaigns served no impressions.

---

## Part B — Plain-English summary

**Headline:** Over Wednesday and Thursday the ads were almost completely dormant. They were shown 49 times, nobody clicked, so you spent nothing and sold nothing through Sponsored Products. There is no ACOS or ROAS to report because there was neither spend nor sales.

**Best / worst campaigns:** With no clicks or sales there is no genuine "best" or "worst" on performance. The only campaign getting meaningful visibility was the **SP Auto** campaign (26 impressions, 44% top-of-search share) — it is winning top placements but not converting those into clicks.

**Wasted spend / negatives to add:** None — nothing was spent, so there is no wasted spend and nothing to add as a negative keyword this period.

**Well-converting search terms to add as exact-match:** None available — there were no clicks and no search-term-level data in this window, so there is nothing to promote to exact match yet.

**What to do next:**
1. **Check delivery.** 49 impressions across the whole account in two days is very low. Confirm the enabled campaigns actually have live daily budgets and that bids haven't been set so low they can't win clickable placements.
2. **The keywords getting shown aren't getting clicks.** Terms like "pet odor eliminator" (phrase) and branded/competitor exacts ("azuna pet odor eliminator", "angry orange pet odor eliminator") are earning impressions but zero clicks — a classic sign bids are too low or the listing's main image/price isn't compelling at the placement shown. Consider a modest bid increase on the enabled exact/phrase keywords and the Auto campaign to buy back click volume, then re-measure.
3. **Allow for the calendar.** This covers 23–24 December, typically a slow stretch for many categories. Treat this as a baseline and watch whether volume returns after the holiday.
4. **Housekeeping:** fix `AMZ_PROFILE_ID` (see note above) and enable Gmail so the report emails itself.

---

## Part C — Comparison to previous 2-day report

There is **no previous 2-day report** to compare against — this is the first one. It establishes the baseline. From the next run onward, each headline metric (impressions, clicks, CTR, spend, sales, ACOS, ROAS) will be shown as a change versus this report, in both absolute and percentage terms.

| Metric | This report | Previous | Change |
|---|--:|--:|--:|
| Impressions | 49 | — | n/a (baseline) |
| Clicks | 0 | — | n/a |
| CTR | 0.00% | — | n/a |
| Purchases | 0 | — | n/a |
| Sales | $0.00 | — | n/a |
| Total cost | $0.00 | — | n/a |
| ACOS | — | — | n/a |
| ROAS | — | — | n/a |

*Overall: no prior baseline, so no improvement/worsening can be stated yet.*
