# Enhanced Time Series: nowcast archive

Every month, [Enhanced Time Series](https://enhancedtimeseries.substack.com) publishes load-factor nowcasts for the 150 busiest US domestic routes: estimates for months that have already happened, or are under way, but that the official data (BTS T-100) does not yet cover.

This repository is the **write-once record** of those calls. Each month's file is added before BTS publishes the months it covers, and is never edited afterwards. When the official figures arrive, the calls are scored in the newsletter against what actually happened, misses included.

## How to check the record

- **Unchanged files.** `SHA256SUMS` lists a fingerprint of every file. `sha256sum -c SHA256SUMS`, run inside `vintages/`, confirms that nothing was altered. The git history shows when each file was added.
- **Before the data.** Compare the date a file appeared here with the date BTS released the T-100 data for its target months.

## Files

| File | Data through | Archived on | Target months | Status |
|---|---|---|---|---|
| `vintages/nowcast_vintage_2026-08.csv` | August 2026 | 11 Dec 2026 | Sep–Nov 2026 | **Out-of-sample check, not live.** BTS had already published September (2 Dec 2026) when this file was made, although the model never saw those figures. |
| `vintages/nowcast_vintage_2026-09.csv` | September 2026 | 14 Dec 2026 | Oct–Dec 2026 | **First live set.** Archived before BTS published any of its months. |

The public record in this repository starts on 14 December 2026. The archive dates before that come from the files' own `archived_on` column.

## Columns

| Column | Meaning |
|---|---|
| `vintage` | Last month of official data the model saw (first day of the month) |
| `archived_on` | Date the file was written |
| `route` | Directional airport pair (LAX-JFK and JFK-LAX are separate routes) |
| `rank` | Route's rank by traffic among the 150 |
| `h` | Months ahead of the vintage (1 to 3) |
| `target_month` | Month being estimated |
| `nowcast` | Estimated load factor (share of seats filled, 0 to 1) |
| `lo`, `hi` | 80% range, from the method's backtest errors, capped at 0 and 1 |
| `benchmark` | Simple benchmark: the same month last year |
| `model_used` | Model variant used for the call |
| `capacity_signal` | Source of the capacity information used |

Method: a direct regression per horizon on recent route and national load-factor gaps, capacity and jet-fuel changes, compared with the same-month-last-year benchmark; described in the newsletter.
