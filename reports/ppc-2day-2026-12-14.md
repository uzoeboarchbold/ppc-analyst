# PPC 2-Day Report — Dec 11–12, 2026

**Dates covered:** 2026-12-11 and 2026-12-12 (UTC), 2 full days.
**Run date:** 2026-12-14 (data ends 48h before run, to let Amazon finalise).
**Account:** Sponsored Products, US seller profile `26765323558215`.
**Report type:** 2-day.

> **Setup note (plain English):** The `AMZ_PROFILE_ID` saved in the environment is not a
> valid Amazon profile ID — the API rejected it ("profile ID required"). I identified the
> real accounts on your login and used your **US seller account (`26765323558215`)**, which
> is the main one (54 campaigns). Everything below is real data from that account. Please fix
> the stored `AMZ_PROFILE_ID` to `26765323558215` so future runs are automatic. (Your CA and
> MX accounts also exist if you want them reported separately later.)

---

## Part A — Data table (by campaign)

Only the 5 campaigns that had any impressions in the window are shown; the other 49 had no
activity. "TOS share" = Top-of-search impression share.

| Campaign | Impressions | TOS share | Clicks | CTR | Purchases | Sales | Cost | CPC | ACOS | ROAS |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| SP Isolated — Pet Odor Eliminator (Phrase) | 11 | 26% | 1 | 9.09% | 0 | $0.00 | $2.00 | $2.00 | n/a | 0.00 |
| SP Auto — B0FXW3GW5F | 57 | 3% | 1 | 1.75% | 0 | $0.00 | $0.86 | $0.86 | n/a | 0.00 |
| SP Home + Eliminator + Brand Root (Exact) | 58 | 0% | 0 | 0.00% | 0 | $0.00 | $0.00 | $0.00 | n/a | 0.00 |
| SP Isolated — Cat Deterrent Spray (Phrase) | 6 | 0% | 0 | 0.00% | 0 | $0.00 | $0.00 | $0.00 | n/a | 0.00 |
| SP KT \| ST w/ Sales | 1 | 0% | 0 | 0.00% | 0 | $0.00 | $0.00 | $0.00 | n/a | 0.00 |
| **TOTAL** | **133** | **—** | **2** | **1.50%** | **0** | **$0.00** | **$2.86** | **$1.43** | **n/a** | **0.00** |

*ACOS and ROAS are "n/a"/0 because there were no sales. TOS share is per-campaign and is not
additive, so the total is left blank.*

---

## Part B — Summary (plain English)

- **Overall spend:** $2.86 over the two days. **Sales:** $0.00. **ACOS:** n/a (you can't have an
  advertising-cost-of-sale with no sales). **ROAS:** 0.
- **Activity was very light.** The account got 133 ad views (impressions) and just **2 clicks**
  in two days, and made no sales from ads. Only 5 of your 54 campaigns showed at all.
- **Best campaign:** nothing truly "won" (no sales), but the **Pet Odor Eliminator (Phrase)**
  campaign got the strongest engagement — 1 click from 11 views (a 9% click rate) and held 26%
  of top-of-search placement. Its $2.00 click was expensive, though.
- **Worst / most wasteful:** **Pet Odor Eliminator (Phrase)** also spent the most ($2.00) with
  no sale, and the **Auto** campaign spent $0.86 with no sale. Combined "no-return" spend = $2.86
  (i.e. all of it). But two clicks is far too little data to call anything genuinely wasteful yet.
- **Negatives to add:** none recommended yet — one click each is not enough signal to block a
  keyword. One to **watch**: your Auto campaign matched the search term **"okocat"** (a different
  brand — cat litter), 1 click, no sale. If it keeps spending with no sales over coming reports,
  add **"okocat"** as a negative to the Auto campaign.
- **Converting search terms to add as exact-match:** none — there were **no conversions** in the
  window, so there's nothing proven to promote yet.
- **What to do next:**
  1. **Fix `AMZ_PROFILE_ID`** to `26765323558215` so these reports run without manual help.
  2. **Check why volume is so low** — only 5 of 54 campaigns served ads. Likely causes: paused
     campaigns, exhausted/low daily budgets, or low bids losing auctions. Worth a 5-minute look
     in the console.
  3. **Let data build** before cutting anything. Revisit "okocat" and the $2.00 Phrase click in
     the next report.

---

## Part C — Comparison to previous 2-day report

**No previous 2-day report exists — this is the first one.** It establishes the baseline below;
the next 2-day run will compare against it.

| Metric | This report | Previous | Change (#) | Change (%) |
|---|--:|--:|--:|--:|
| Impressions | 133 | — | — | — |
| Clicks | 2 | — | — | — |
| Cost | $2.86 | — | — | — |
| Purchases | 0 | — | — | — |
| Sales | $0.00 | — | — | — |
| ACOS | n/a | — | — | — |
| ROAS | 0.00 | — | — | — |

*Baseline established 2026-12-14. Improvement/worsening comparison will appear from the next run.*

---

## Delivery note

This report was committed to the repo (`reports/`) and uploaded to the Google Drive folder
**"PPC Reports"**. The automatic **email could not be sent**: the Gmail connector is connected
to your account but its tools are **not enabled in this scheduled session**, and this run has no
way to turn them on. To get these reports emailed automatically, enable the Gmail connector's
tools for this scheduled task in your claude.ai connector settings. The report is always
available in the repo and in Drive regardless.
