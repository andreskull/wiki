---
type: concept
title: "Pick Verification"
product: finfluencer-trade
project: gor_dagster
created: 2026-12-19
updated: 2026-12-19
tags: [pick-verification, actionable-signal, gemini-decision-2, claude-haiku, bigquery, supabase, scoring]
---

# Pick Verification

Automated pre-publication and backfill verification system that checks extracted podcast/TV stock predictions against their episode transcripts before publishing them to `ActionableSignal` and Supabase. Wrapped **2026-12-19** (`gor_dagster` commit `75a6dd82`).

## Definition

Every candidate prediction extracted into `PotentialPrediction` is checked against its transcript (or covered by a manual YAML override) and receives an append-only verdict in `dagster_shared.PickVerdict`. Only picks that pass verification — or pre-cutover picks not yet checked — appear in `ActionableSignal` and `dagster_sync.mat_signals`.

## Relevance to Andres's work

Prevents non-picks (hypotheticals, questions, generic market commentary, misread mentions) from inflating finfluencer track records, distorting `blend_w50_v1` scoring features, or reaching user feeds and backtests. It also provides an auditable reversal path (`source = 'manual'`) whenever a real pick needs to be restored.

## How it works

- **Append-only BigQuery tables (`dagster_shared`, migrations `031` & `032`):**
  - `PickVerdict` (with `p_pick FLOAT64` added in migration `032`): append-only checker and manual verdicts. `manual` always overrides `checker`; newest `created_at` wins within the same source.
  - `PickVerificationSettings`: active config id (`pv-gemdec2`), fallback chain, and `cutover_at` (`2026-12-16T06:00:23.766008+00:00`).
  - `PickVerificationRun`: per-episode run counts, `answered_by`, and `task_execution_id`.
  - `PickVerificationEvent`: append-only audit trail (`tables_created`, `table_altered`, `view_deployed`, `promoted`, `manual_verdicts`, `dan_migration`, `job_run`, `performance_sweep`, `batch_*`, `backfill_*`, `scoring_retrained`, `scoring_rescored`).
- **Single shared publishing gate:** Both `ActionableSignal.sql` and `build_mat_signals_staging_sql` (`mat_signals`) splice the exact same SQL fragments from `gor_dagster/utils/pick_verdict_sql.py`, enforced by `tests/test_published_pick_readers.py` and live parity tests.
- **Checker chain & Decision 2 swap:** Primary `pv-gemdec2` (Google Gemini Decision 2 REST API `v1beta/decisions`, `cutoff=0.25`, `QUESTION_TOKENS_PER_PICK=1_100`) falls back to `pv-haiku55` (Claude Haiku 5.5) and `pv-gem35fl` on transient DNS/network errors, HTTP 400 content blocks, or invalid output. `verify_picks` reads the active chain from `PickVerificationSettings` each run (`chain_source: settings`).
- **Hourly sensor & sync guard:** `pick_verification_sensor` runs hourly (50-episode cap). Inline checks in `supabase_sync_pipeline` flag post-cutover candidates stalled >12h or episodes failing 3+ times in 24h.
- **Dashboard (`/pick-verification`):** Displays status and settings history, coverage buckets, backfill progress, removed picks, daily activity/cost split, event reconciliation, scoring refresh results, an orphan-check button (1-hour cache), and CSV export.
- **Delete-allowance-budgeted backfill:** `scripts/backfill_pick_verification.py` reads/flushes in chunked BigQuery batches, stops before exceeding Supabase `TABLE_THRESHOLDS` minus the largest recent sync deletion count, and locks each batch until `scripts/check_pick_verification_orphans.py` proves 0 orphans across 7 BigQuery + 4 Supabase tables.
- **Post-backfill scoring refresh:** `pick_verification_scoring_refresh_job` retrains drifted `blend_w50_v1` cutoffs allowing `train_row_count` shrink up to `removed_train_rows` (floor `1`), reissues unreplaced active versions under `<old>_refeat_<YYYYMMDD>`, supports optional alphanumeric `batch_tag` for same-day reruns, uses `wide_number_mode=>'round'` on BigQuery `PARSE_JSON`/`SAFE.PARSE_JSON`, and enforces `allow_nan=False` in Python JSON serializers.

## Production results (2026-12-19)

- **Labelled sets:** `229` confirmed picks (`154` `pick`, `75` `not_pick`; `60` holdout `30/30`, weighted published not-pick base rate `17.0%`) plus `5` confirmed full episodes (`56` picks).
- **Gate & compare:** `pv-gemdec2` achieved **`0.951`** expected precision and **`6.7%`** holdout `pick` removal (`76.7%` `not_pick` removed; full-episode `P 0.8125 → 1.0000`, `F1 0.7500 → 0.7692`), replacing `pv-haiku55` (`0.911` / `23.3%` pick removal).
- **Full backfill:** Completed `2026-12-19T04:10:24Z` — **`92,798 / 92,798`** picks checked (`100.0%`), `0` remaining, `0` could not check across **7 batches**, **`20,224`** backfill removals (`21.8%`), total LLM spend **`$36.8387 / $100.00`**.
- **Reversal & final orphan check:** Restored `12de8c86-2c3b-4799-946f-24c8e8d06edc` via `scripts/manifests/manual_pick_verdicts.yaml`; final check confirmed **`20,355` total removed picks**, **`0` orphans** across all 7 BigQuery + 4 Supabase tables, and **`1` restored pick** live end-to-end.
- **Scoring refresh (`r2`) & snapshot reset:** All **`13 / 13`** active `blend_w50_v1` cutoffs retrained and rescored (11 historical promoted, `2023-01-01` failed accuracy gate & reissued, latest `2026-12-01` passed as candidate and promoted by owner: `pvr_20261219_r2_cutoff_2026-12-01`; `4/4` live checks passed). `52` stale `backtest_user_runs` rows cleared at `base_version=143`.
- **Related transcript/speaker recovery:** Rehydrated `2,872` merged-block transcripts (`1,723` picks re-pointed); recovered plain-`Unknown` speaker names + add-only extraction across `1,721` transcripts (`10,299` lines renamed, `180` picks added).
- **Post-completion cleanup (`4e171dd9`, `f80c3ff6`):** Removed the retired `finfluencer_yearly_performance` pre-delete bridge from `supabase_upload.py`, hardened `pick_score_text_refresh.py` and JSON serializers, and registered `services/pick_verification.py` & `utils/pick_verification_monitor.py` in `tests/test_published_pick_readers.py`.

## Which projects use it

- [[projects/gor_dagster]] — tables, checker service, hourly sensor, backfill & orphan CLIs, `/pick-verification` dashboard, scoring refresh.
- [[projects/finfluencer-tracker]] — receives filtered `signals`, `signal_performance`, refreshed `pick_scores`, and cleared stale `backtest_user_runs` via sync (no Supabase schema change).

## Sources

- [pick-verification.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/pick-verification.md)

## Related pages

- [[projects/gor_dagster]]
- [[products/finfluencer-trade]]
- [[concepts/actionable-signal]]
- [[concepts/prediction-scores]]
- [[entities/bigquery]]
