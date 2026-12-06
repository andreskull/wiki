---
type: concept
title: "Information Ratio"
product: finfluencer-trade
project: gor_dagster
created: 2026-09-29
updated: 2026-12-06
tags: [performance, leaderboard, information-ratio, supabase, bigquery]
---

# Information Ratio

The risk-adjusted score on the leaderboard and on finfluencer and show profile cards. It replaced the return-based Sharpe column on 2026-09-29.

## Definition

Mean of each pick's annualized alpha versus the S&P 500, divided by the sample standard deviation of that alpha. Kept picks only (the same set as hit rate and alpha). Rounded to 2 decimals. NULL below 20 kept picks with an alpha, or when the deviation is 0.

It is a cross-section of individual picks, not a portfolio time series. The cumulative chart must not be used to derive it.

Below 0 lagged the market. 0–0.1 beat it inconsistently. 0.1–0.2 is good. Above 0.2 is excellent. The sign matches average alpha because the denominator is positive.

## Where it is computed

- BigQuery helper `information_ratio_sql` in `gor_dagster/utils/information_ratio_sql.py` (`IR_MIN_KEPT_PICKS = 20`).
- Postgres twin in `show_combined_performance`, literal 20, comment naming that constant.
- Frontend copy `IR_MIN_PICKS` in `finfluencer-tracker/src/lib/pickTerminology.ts`.

A parity test pins the two engines. A post-sync drift check reports a stored value that no longer matches the helper and does not block publishing.

The leaderboard header is **IR**. The profile card is **Info Ratio**. A NULL on an unlocked row is "—". A paid finfluencer's ratio stays masked for a spectator. Show ratios are not masked. `signal_count` still counts every pick.

As of **2026-11-21** ([shows-leaderboard-counts.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/shows-leaderboard-counts.md)), `/leaderboard` also enforces `MIN_COMPLETED_LEADERBOARD_PICKS = IR_MIN_PICKS = 20` on `finfluencer_combined_performance[_public].signal_count` at the selected holding period (and `/shows` enforces `MIN_COMPLETED_SHOW_PICKS = 100` on `show_combined_performance_public.signal_count`), so finfluencers with fewer than `20` total completed picks at a horizon are excluded on that horizon tab. On `/leaderboard`, `"—"` for `IR` on an unlocked row now occurs only when a finfluencer has `>= 20` total completed picks at that horizon (`signal_count`) but `< 20` kept (`is_kept = TRUE`) picks after daily/repeat deduplication (`1` row at `1Y` in production BigQuery on 2026-11-21).

## Portfolio alpha update (2026-12-03)

`leaderboard-portfolio-alpha` ([leaderboard-portfolio-alpha.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/leaderboard-portfolio-alpha.md), wrapped **2026-12-03**; migrations `20261126120000`–`20261203120000`) retired the per-pick horizon `information_ratio` column in favor of portfolio-level `pf_information_ratio` computed from the daily equal-weight portfolio measure across `3M`/`6M`/`1Y` (`avg_pick_edge` plus exact benchmarked `avg_selection_edge`/`avg_allocation_edge`), matching `backtest-calc` `method: 2` (`resilientStore.ts`) via a shared 43-case SHA-256 parity fixture and daily `0.1 pp` parity checks. Horizon views require minimum portfolio evidence (`>= 20` stocks, `>= 50%` invested, `U <= 7.5 pp`, or `12 pp` on feeds with `±` range), and `1W`/`1M` and filtered slices omit alpha, return, and IR.

## Relevance to Andres's work

This is the number the site sorts and explains as "how consistently the picks beat the market." Sharpe of raw return rewarded a rising market and is no longer stored.

## Projects using it

- [[projects/gor_dagster]] — computes and syncs it.
- [[projects/finfluencer-tracker]] — leaderboard, profile cards, Methodology, Trader upgrade email.

## Related pages

- [[concepts/signal-performance]]
- [[concepts/actionable-signal]]
- [[concepts/cumulative-performance-charts]]
- [[projects/gor_dagster]]
- [[projects/finfluencer-tracker]]
