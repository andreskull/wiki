# Wiki Log

Append-only. Grep recent entries: `grep "^## \[" log.md | tail -10`

---

## [2026-04-06] bootstrap | Initial wiki created — foundation files, product/project pages for accessible repos (gor_dagster, gor-blog, finfluencer-tracker, rattaproff, spec-driven-ai-coding). Botastico repos pending.

## [2026-04-06] sync | gor_dagster — Full rewrite of project wiki page. Now covers: all 7 pipeline stages in detail, full data model (15 BigQuery entities + 6 operational tables), GCS storage structure, LLM config registry, dynamic token allocation, pipeline model priority/retries, golden reference system, Finfluencer pre-seeding, Supabase sync layer (planned), monitoring dashboard, full deployment/infrastructure setup, complete code structure, all architecture decisions table, operations reference table with 15 guides.

## [2026-04-06] lint | finfluencer-trade — Corrected [[entities/bigquery]] dataset name (`dagster_shared`). Added [[entities/gcs]]. Synthesis: [[wiki/synthesis/lint-finfluencer-trade-2026-04-06]].

## [2026-04-06] sync | finfluencer-trade — BigQuery datasets corrected against live `bq ls` on `gurus-on-record`: `dagster_prod` = ContentSource, ContentItem, ContentSourceTimingConfig only; `dagster_shared` = pipeline tables/views. Updated [[entities/bigquery]], [[projects/gor_dagster]], [[products/finfluencer-trade]].

## [2026-04-06] sync | finfluencer-trade — Clarified: all backend (BigQuery/GCS) uses production assets; [[projects/finfluencer-tracker]] uses two Supabase instances (prod + dev). Updated [[products/finfluencer-trade]], [[projects/finfluencer-tracker]], [[wiki/synthesis/lint-finfluencer-trade-2026-04-06]].

## [2026-04-06] sync | finfluencer-tracker — [[wiki/synthesis/lint-finfluencer-trade-2026-04-06]]: resolved WIKI.md entry point; remaining action = stub wiki page until repo `docs/architecture/`. Updated [[projects/finfluencer-tracker]], [[wiki/overview]], repo `WIKI.md`.

## [2026-04-06] sync | gor-blog — Hosting documented as **Vercel** on [[projects/gor-blog]], repo `WIKI.md`, and [[wiki/synthesis/lint-finfluencer-trade-2026-04-06]] (removed incorrect “inferred / Cloudflare / GitHub Pages” follow-up).

## [2026-04-06] sync | finfluencer-tracker — Added `docs/architecture/` (README, system-overview, data-layer); updated `WIKI.md`, [[projects/finfluencer-tracker]], [[wiki/synthesis/lint-finfluencer-trade-2026-04-06]].

## [2026-04-06] lint | gor-blog — Verified 14 posts, empty `docs/features/`, Vercel stack. Fixed `gor-blog/WIKI.md` (vault indexes `docs/blog/posts/` as content outputs). Updated [[index.md]], [[wiki/synthesis/lint-gor-blog-2026-04-06]].

## [2026-04-06] lint | finfluencer-tracker — Aligned repo `WIKI.md` + [[wiki/projects/finfluencer-tracker]] with vault index rule (`docs/` except `docs/features/`). [[wiki/synthesis/lint-finfluencer-tracker-2026-04-06]], [[wiki/overview]].

## [2026-04-07] ingest | gor-blog `_internal/papers` — Archived Cramer methodology to `wiki/raw/papers/`, source [[wiki/sources/2026-04-07-cramer-mad-money-performance-methodology]]. Updated [[projects/gor-blog]], `gor-blog/WIKI.md`, [[index.md]], [[wiki/synthesis/lint-gor-blog-internal-papers-2026-04-07]].

## [2026-04-07] sync | gor-blog — Cramer paper moved to `gor-blog/research/cramer/`. Refreshed `wiki/raw/papers/` copy; updated [[wiki/sources/2026-04-07-cramer-mad-money-performance-methodology]], [[projects/gor-blog]], `gor-blog/WIKI.md`, [[wiki/synthesis/lint-gor-blog-internal-papers-2026-04-07]], [[index.md]].

## [2026-04-08] sync | gor_dagster — Signal→performance: documented implicit position-flip truncation in `docs/architecture/performance-methodology.md` + `docs/architecture/README.md`; repo `WIKI.md` bullet. New wiki concept [[wiki/concepts/signal-performance]]; updated [[wiki/concepts/actionable-signal]], [[wiki/projects/gor_dagster]] (Stage 7, decisions, Supabase sync factual), [[wiki/overview]], [[index.md]].

## [2026-04-16] sync | cramer-mad-money-research — New wiki project [[wiki/projects/cramer-mad-money-research]]; updated [[wiki/products/finfluencer-trade]], [[wiki/projects/gor-blog]], [[wiki/sources/2026-04-07-cramer-mad-money-performance-methodology]], [[wiki/overview]], [[index.md]]. Public repo ignores `WIKI.md`, `wiki/`, `.obsidian/` for vault safety.

## [2026-04-17] sync | gor-blog + cramer research layout — Clarified split: public [[wiki/projects/cramer-mad-money-research]] (CSVs + analysis-only scripts) vs private `gor-blog/research/cramer/` (BigQuery export scripts, `research_plan.md`, `SPEC_sequence_model.md`). Updated [[wiki/projects/gor-blog]], [[wiki/projects/cramer-mad-money-research]], [[wiki/sources/2026-04-07-cramer-mad-money-performance-methodology]], [[wiki/products/finfluencer-trade]], [[wiki/overview]], [[index.md]], [[wiki/synthesis/lint-gor-blog-internal-papers-2026-04-07]]; `gor-blog/WIKI.md` research section.

## [2026-04-25] sync | gor_dagster — Removed `docs/features/dagster-cloud-credit-optimization/` after wrapup; repo links now target `docs/architecture/features/dagster-cloud-credit-optimization.md` (incl. bigquery-cost-optimization cross-refs). Updated [[wiki/projects/gor_dagster]] (hydration sensor reality, completed-features table, deployment bullets, ops links), [[wiki/overview]], [[index.md]].

## [2026-04-25] sync | cramer-mad-money-research + gor-blog/research/cramer — Working paper on **SSRN** [6643379](https://ssrn.com/abstract=6643379); public GitHub kit aligned. Updated [[wiki/projects/cramer-mad-money-research]] (title, SSRN, status, tech, split with private folder), [[wiki/projects/gor-blog]] (`research/cramer/` layout: scripts, specs, `SSRN_submission.md`), [[wiki/sources/2026-04-07-cramer-mad-money-performance-methodology]], [[wiki/products/finfluencer-trade]], [[wiki/overview]], [[index.md]].

## [2026-04-27] sync | gor-blog `research/` — Removed `cramer/extras/` (QQQ-era scripts; in git history). Added `research/README.md`. Git index aligned. Updated [[wiki/projects/gor-blog]], [[wiki/sources/2026-04-07-cramer-mad-money-performance-methodology]], [[wiki/projects/cramer-mad-money-research]] (table row), [[log.md]].

## [2026-04-27] sync | finfluencer-trade — Documented durable planning locations on [[wiki/products/finfluencer-trade]] (`growth_plan.md`, `MVP_MASTER_PLAN.md`, `INCR_01_MASTER_PLAN.md`, app runbook); explicit note to **not** use `gor_dagster/docs/features/<feature>/` for long-term planning. Cross-links on [[wiki/projects/gor-blog]], [[wiki/projects/gor_dagster]], [[wiki/projects/finfluencer-tracker]]; [[wiki/overview]], [[index.md]].

## [2026-04-29] sync | gor_dagster — Corrected BigQuery dataset ownership: `SignalPerformance`, `PriceHistory`, `TradingCalendar`, and performance aggregate views live in `dagster_prices`, not `dagster_shared`. Updated [[wiki/projects/gor_dagster]], [[wiki/entities/bigquery]], repo `WIKI.md`, `docs/architecture/core-data-model.md`, [[index.md]].

## [2026-04-29] sync | gor-blog — Newsletter: registered users → Kit import wrapped (`import_registered_users.py`, `registered-users-kit-import.md`); `docs/features/users-to-newsletter-subscribers/` removed; `convertkit_template_final.html` + logo/Gmail dark-mode work; `newsletter_preview.html` gitignored. Updated repo `WIKI.md`, `api/newsletter/README.md`, [[wiki/projects/gor-blog]], [[wiki/overview]] (date), [[index.md]].

## [2026-05-05] sync | gor-blog — Established blog post CTA pattern after Cramer launch funnel analysis (92% article-to-product abandonment, uniform across acquisition channels — Reddit 0/13, LinkedIn 0/2, Facebook 0/1; verified via GA4 Funnel exploration with Page referrer breakdown, May 4 2026). New concept page [[wiki/concepts/blog-post-cta-pattern]] codifies four required CTAs on every post (above-fold module, mid-article module, expanded end-of-post block, internal product links) plus two template-level optional elements. Updated [[wiki/projects/gor-blog]] (new "Required elements on every blog post" section), [[index.md]]. Source data in `gor-blog/research/cramer/promotion/linkedin_promotion_plan.md` § *Day 1 learnings + plan revision*.

## [2026-05-05] sync | gor-blog — Established gor-blog-specific feature folder convention: feature specs (requirements / design / tasks) live at `gor-blog/features/<feature-name>/`, NOT `gor-blog/docs/features/`. Reason: `gor-blog/docs/` is the published MkDocs site root, so anything under it is exposed on `finfluencers.trade`. This is a deviation from the `docs/features/` convention used in `gor_dagster`, `finfluencer-tracker`, and `rattaproff`. Updated [[wiki/projects/gor-blog]] § "Important structural note" with the new tree diagram and rationale. First feature using the new path: `gor-blog/features/cramer-post-cta-pattern/` (implements [[wiki/concepts/blog-post-cta-pattern]] on the existing Cramer post).

## [2026-05-05] sync | gor_dagster — `signal-pruning-performance` wrapup: removed `docs/features/signal-pruning-performance/` and temp parity scripts; `SignalPerformance_baseline.sql` retired from repo. Updated repo `WIKI.md`, `docs/schemas/README.md` (`dagster_prices` inventory). Wiki: [[wiki/projects/gor_dagster]] (Stage 7 pruning + hybrid serving, prices table incl. `_pruned` / baseline retired, completed-features row, active-features list aligned to repo `WIKI.md`), [[index.md]].

## [2026-05-05] sync | gor_dagster — housekeeping: removed `configs/prod_supabase_pruning_cutover_full_refresh.yaml` (cutover done), `scripts/drop_signal_performance_baseline.sql`, and ad-hoc pricing/Cramer diagnostic scripts from repo tree; docs describe prod full-refresh as ad hoc Launchpad config mirroring dev YAML. Wiki aligned (baseline row + Stage 7).

## [2026-05-06] sync | gor-blog — Renamed `research/cramer/promotion/linkedin_promotion_plan.md` → `cramer-study-launch-campaign.md` (cross-channel campaign log; old name implied LinkedIn-only). `growth_plan.md` § *Cramer Paper Promotion* links to the campaign file; `research/cramer/promotion/README.md` table updated. Updated [[wiki/projects/gor-blog]], [[wiki/concepts/blog-post-cta-pattern]], feature refs under `features/cramer-linkedin-promotion/`.

## [2026-05-12] sync | gor_dagster — Morning Filter wrapup: `docs/architecture/features/morning-filter-ingestion.md`, repo `WIKI.md` + README third source; `docs/features/morning-filter-ingestion/` removed. Wiki: [[projects/gor_dagster]], [[index.md]].

## [2026-05-06] sync | gor-blog — Removed redirect stub `linkedin_promotion_plan.md` (canonical campaign path: `cramer-study-launch-campaign.md`). Updated repo `WIKI.md` and [[wiki/projects/gor-blog]].

## [2026-05-13] sync | gor_dagster — Indexed [onboarding-new-podcast-source.md](file:///Users/andreskull/gor_dagster/docs/operations/onboarding-new-podcast-source.md): new wiki concept [[wiki/concepts/onboarding-new-podcast-source]], [[wiki/projects/gor_dagster]] (Stage 1 docs line, operations table, related pages), [[wiki/overview]], [[index.md]].

## [2026-05-14] sync | gor_dagster — Compound and Friends: `si_sensor` union now six shows (`MORNING_FILTER` + `COMPOUND_AND_FRIENDS` constants); README + repo `WIKI.md`; [[wiki/projects/gor_dagster]] Stage 1 catalogue + `PIPELINE_SI_MONITORED` link; feature `tasks.md` PR 5 monitoring removed per operator preference. Updated [[index.md]].

## [2026-05-14] sync | gor_dagster — DeepSeek-V4-Flash migration Task 15 closure: deleted `docs/features/deepseek-v4-flash-migration/`; removed temp scripts `diag_episode_hydration_si.py`, `find_low_coverage_episodes.py`, `find_task22_6_eligible_episodes.py`, Task 22 ID list files under `scripts/data/`; added `scripts/verify_dsv4fr_pp_actionable_signal.py`; **`docs/architecture/features/deepseek-v4-flash-migration.md`** now holds BQ counts + grok string-sweep acceptance; repo **`WIKI.md`**. Wiki: **`[[projects/gor_dagster]]`**, **`[[concepts/actionable-signal]]`**, **`[[index.md]]`**.

## [2026-05-14] wrapup | gor_dagster | Compound and Friends ingestion — added **`docs/architecture/features/compound-and-friends-ingestion.md`**, `docs/architecture/README.md` completed-feature link; updated **`onboarding-new-podcast-source.md`** + pytest green-track cross-link; **`docs/features/compound-and-friends-ingestion/`** removed. Repo **`WIKI.md`** (completed table + current status). Wiki: **`[[projects/gor_dagster]]`** (Stage 1 doc link, completed + active tables), **`[[index.md]]`**.

## [2026-05-15] wrapup | gor_dagster | compound-and-friends-ingestion — deleted residual **`docs/features/compound-and-friends-ingestion/`** (`requirements.md`, `design.md`, `tasks.md`); permanent record unchanged at **`docs/architecture/features/compound-and-friends-ingestion.md`**. Repo **`WIKI.md`** `Last updated`. Wiki **`[[projects/gor_dagster]]`** frontmatter `updated`.

## [2026-05-15] wrapup | gor_dagster | pytest-not-expensive-green — **`docs/architecture/features/pytest-not-expensive-green.md`** (DoD, env, landed fixes, **`pytest.ini`** ignore debt); **`docs/features/pytest-not-expensive-green/`** removed. Repo **`WIKI.md`** + **`docs/architecture/README.md`**. Wiki **`[[projects/gor_dagster]]`**, **`[[index.md]]`**.

## [2026-05-17] wrapup | gor_dagster | BigQuery cost optimization — **`docs/architecture/features/bigquery-cost-optimization.md`**; **`docs/operations/cost-snapshots/`** + **`docs/operations/bigquery-cost-findings/`** + **`docs/operations/PotentialPrediction-call-site-inventory.md`** relocated from removed **`docs/features/bigquery-cost-optimization/`**; **`scripts/bq_cost_report.py`** default out dir updated. Repo **`WIKI.md`**. Wiki **`[[projects/gor_dagster]]`**, **`[[index.md]]`**.

## [2026-05-18] sync | botastico-api — Repo **`WIKI.md`** + **`docs/architecture/features/botastico-chat-image-attachments.md`** (wrapped feature). New **`[[projects/botastico-api]]`**; **`[[products/botastico]]`** no longer pure stub (API indexed; `slack_chat_logs` path). **`[[wiki/entities/gcs]]`** + **`[[wiki/overview]]`**, **`[[index.md]]`**.

## [2026-05-31] wrapup | gor_dagster | 7investing Ingestion — added **`docs/architecture/features/7investing-ingestion.md`** and updated **`WIKI.md`**; registered UUID `c2658090-942b-4cbd-9552-f04995220873` in **`si_sensor.py`**; updated config validator to allow single-job execution (`total_jobs=1`); verified E2E and idempotency on production; deleted **`docs/features/7investing-ingestion/`** specs. Wiki project page `[[projects/gor_dagster]]` updated.

## [2026-06-02] wrapup | finfluencer-tracker | Custom Feedback & Roadmap — Created in-repo architectural spec docs/architecture/feedback-system.md; configured database triggers for atomic upvotes and creator vote auto-seeding; automated Resend email moderation alerts and creator receipts via notify-moderators Deno Edge Function. Integrated URL tab deep-linking, Radix UI responsive widgets, and refined mobile views. Seeded 7investing and pick-ranking/top-ranked alert models directly into the Production database. Removed temporary feature development folder. Wiki project page [[projects/finfluencer-tracker]] updated.

## [2026-06-10] wrapup | gor_dagster | Resolution pipeline efficiency — permanent doc `docs/architecture/features/resolution-pipeline-efficiency.md`; JW matcher, re-attempt union, backlog sweeps, alias-on-resolve; 237 instrument + 18 speaker hashes unlocked; deleted `docs/features/resolution-pipeline-efficiency/` and gate/diagnostic scripts.

## [2026-06-10] sync | gor_dagster — Updated [[projects/gor_dagster]] Stage 6 resolution section, completed-features table, architecture decisions. New concept [[concepts/resolution-pipeline-efficiency]]. Linked from [[concepts/actionable-signal]]. Updated [[overview]] and [[index]].

## [2026-06-15] wrapup | gor_dagster | Hydration performance optimization — permanent doc `docs/architecture/features/hydration-performance-optimization.md`; canonical utils in `transcript_hydration_utils.py`; O(U·W)→O(U log W + W); FR-6 membership `MEMBERSHIP_TOL=0.01`; deleted `docs/features/hydration-performance-optimization/`.

## [2026-06-15] sync | gor_dagster — Updated [[projects/gor_dagster]] Stage 4b hydration section, completed-features table, architecture decisions. Expanded [[concepts/speaker-attribution]] Stage 2. Updated [[overview]] and [[index]].

## [2026-06-15] wrapup | gor_dagster | The Acquirers Podcast ingestion — permanent doc `docs/architecture/features/acquirers-podcast-ingestion.md`; 436/436 downloaded; PR #134 SI sensor; Patterns 4+5; deleted `docs/features/acquirers-podcast-ingestion/`.

## [2026-06-15] sync | gor_dagster — Updated [[projects/gor_dagster]] RSS catalogue (eight SI sources), completed-features table. Updated [[index]].

## [2026-06-28] wrapup | rattaproff | Permalink redirect resolution + gsheet disaster recovery — updated `docs/architecture/features/permalink-redirect-resolution.md`; gsheet restored to 42,221 rows; hardened `storage.df_to_storage` CSV quoting; removed investigation scripts/artifacts.

## [2026-06-28] sync | rattaproff — Updated [[projects/rattaproff]] (20 sites, permalink module, recovery ops). Updated [[index]].

## [2026-06-30] wrapup | gor_dagster | SPY canonical FIGI consolidation — permanent doc `docs/architecture/features/spy-canonical-figi-consolidation.md`; ops runbook `docs/operations/spy-figi-consolidation-runbook.md`; prod flip to `BBG000BDTBL9`; migration scripts removed; `spy_single_identity` asset check + verify script retained; deleted `docs/features/spy-canonical-figi-consolidation/`. Repo `WIKI.md` updated.

## [2026-06-30] sync | gor_dagster — Updated [[projects/gor_dagster]] (Stage 6 dashboard/SPY identity, Stage 7 as-of exit + benchmark, completed-features table, architecture decisions, active features, ops reference). Updated [[concepts/signal-performance]] (as-of exit, SPY FIGI). Updated [[overview]], [[index]].

## [2026-07-01] wrapup | gor_dagster | Motley Fool Hidden Gems Investing — permanent doc `docs/architecture/features/hidden-gems-ingestion.md`; Pattern 6 ARML; Megaphone slug validator; RSS dedupe + load-job idempotency; source-agnostic `si_sensor`; 2247/2247 downloaded; deleted `docs/features/motley-fool-hidden-gems-ingestion/`. Repo `WIKI.md` updated.

## [2026-07-01] sync | gor_dagster — Updated [[projects/gor_dagster]] (nine-source RSS catalogue, Pattern 6, source-agnostic SI, completed-features table, architecture decisions, wrapped feature note). Updated [[concepts/onboarding-new-podcast-source]] (Gate 2 resolved for podcast_rss). Updated [[overview]], [[index]].

## [2026-07-01] sync | gor_dagster — ElevenLabs mono-speaker SI hardening: resplit-at-unify, auto-heal at SI load (`elevenlabs_unified_heal.py`), healable stuck exclusion, merged-segment coverage fix. Updated repo `WIKI.md`, `docs/architecture/features/hidden-gems-ingestion.md`, `docs/architecture/core-data-model.md`. Wiki: [[projects/gor_dagster]] (Stage 3–4, architecture decisions), [[concepts/speaker-attribution]], [[overview]], [[index]].

## [2026-07-01] wrapup | gor_dagster | Proof-segment speaker resolution — permanent doc `docs/architecture/features/proof-segment-speaker-resolution.md` updated (2026-07-01 operational verification); deleted `docs/features/proof-segment-speaker-resolution/`; ops scripts retained. Repo `WIKI.md` updated.

## [2026-07-01] sync | gor_dagster — Proof-segment speaker resolution wrapup: new [[concepts/proof-segment-speaker-resolution]]; updated [[projects/gor_dagster]] (Stage 6, ActionableSignal gate, completed features, ops), [[concepts/actionable-signal]], [[concepts/speaker-attribution]], [[overview]], [[index]].

## [2026-07-01] wrapup | gor_dagster | Recursive LLM extraction — permanent doc `docs/architecture/features/recursive-llm-extraction.md` (interactive `si-gem31fl-recursive` / `fe-gem31fl-recursive`); deleted `docs/features/recursive-llm-extraction/`; Vertex AI batch delivery moved to `docs/features/batch-integration/` Phase 5; eval outputs → `docs/analytics/recursive-llm-extraction/`. Repo `WIKI.md` updated.

## [2026-07-01] sync | gor_dagster — Recursive LLM extraction wrapup: updated [[projects/gor_dagster]] (Stage 4 recursive SI, pipeline model priority, architecture decisions, active features, wrapped note), [[concepts/speaker-attribution]], [[concepts/llm-config-registry]], [[overview]], [[index]].

## [2026-07-07] wrapup | gor_dagster | Curation learning — permanent doc `docs/architecture/features/curation-learning.md`; P3 fund-noise, P2 unique-ticker bar 0.85, P1 Stage 0.75 promotion; sensor flags on; deleted `docs/features/curation-learning/`; `CLAUDE.md` + `WIKI.md` updated.

## [2026-07-07] sync | gor_dagster — Curation learning wrapup: new [[concepts/curation-learning]]; updated [[projects/gor_dagster]] Stage 6 cascade, architecture decisions, completed features; linked from [[concepts/resolution-pipeline-efficiency]]; [[index]] updated.

## [2026-07-10] wrapup | finfluencer-tracker | Landing page & conversion funnel improvements — permanent doc `docs/architecture/features/landing-conversion-improvements.md`; public `/leaderboard` + `/shows`; profile-depth free-account gate; unified landing teasers; SEO bot split; anon RPCs (`landing_stats`, show summary indexes); deleted `docs/features/landing-conversion-improvements/`. Repo `WIKI.md` updated.

## [2026-07-10] sync | finfluencer-tracker — Updated [[projects/finfluencer-tracker]] (access model, completed features, Supabase RPC notes, architecture decisions). Updated [[products/finfluencer-trade]] (component role, current status, cross-repo decision). Updated [[overview]], [[index]].

## [2026-07-11] wrapup | gor_dagster | CNBC IPO Scoreboard — permanent doc `docs/architecture/features/cnbc-ipo-scoreboard.md`; live `https://finfluencers.trade/cnbc-ipo` (SPCX v1); increments 7–8 social/blog deferred; deleted `docs/features/cnbc-ipo-scoreboard-social/`; removed throwaway diagnostic scripts. Repo `WIKI.md` updated.

## [2026-07-11] sync | gor_dagster — Updated [[projects/gor_dagster]] (Supabase IPO snapshot path, architecture decision, completed features, ops reference). Updated [[projects/finfluencer-tracker]] (`/cnbc-ipo` public route, RPC, decisions). Updated [[products/finfluencer-trade]], [[overview]], [[index]].

## [2026-07-13] sync | rattaproff — GSheet ground-truth sync safety: new repo doc `docs/architecture/features/gsheet-ground-truth-sync.md`; new [[concepts/gsheet-ground-truth-sync]]; updated [[projects/rattaproff]] (architecture decisions, completed features, current status), [[products/rattaproff]], [[overview]], repo `WIKI.md`, [[index]].

## [2026-07-15] sync | botastico — July SSL cert incident + monitoring: new [[projects/botastico]] (GCP LB certs, `ssl_cert_monitor`, uptime checks); new [[concepts/botastico-ssl-certificates]]; new [[decisions/botastico-gcp-managed-ssl-2026-07]]; updated [[products/botastico]], [[overview]], repo `WIKI.md`, [[index]].

## [2026-07-23] wrapup | gor_dagster | LinkedIn enrichment — permanent doc `docs/architecture/features/linkedin-enrichment.md`; trust-tiered discovery; published 100% trusted-or-none; no third-party API; deleted `docs/features/linkedin-enrichment/`; temp smoke/threshold scripts removed. Repo `WIKI.md` updated.

## [2026-07-23] sync | gor_dagster — LinkedIn enrichment wrapup: new [[concepts/linkedin-enrichment]]; updated [[projects/gor_dagster]] (Stage 6, Supabase sync, architecture decisions, completed features, ops); updated [[projects/finfluencer-tracker]] (profile LinkedIn, decisions); updated [[products/finfluencer-trade]], [[overview]], [[index]].

## [2026-07-27] sync | finfluencer-tracker — Subscription entitlement SSOT wrapup: new [[concepts/subscription-entitlement-ssot]]; updated [[projects/finfluencer-tracker]] (status, decisions, completed features, Supabase notes); updated [[products/finfluencer-trade]], [[overview]], [[index]].

## [2026-07-27] wrapup | gor_dagster | Gemini 3.5 Flash-Lite migration — permanent doc `docs/architecture/features/gemini-35-flash-lite-migration.md`; production SI `si-gem35fl-recursive` @450s / FE `fe-gem35fl-recursive` @1800s; ActionableSignal priority 1; dashboard Model Quality Comparison; deleted `docs/features/gemini-35-flash-lite-migration/`. Analytics promotion/rollback docs retained. Repo `WIKI.md` updated.

## [2026-07-27] sync | gor_dagster — Gemini 3.5 Flash-Lite wrapup: updated [[projects/gor_dagster]] (Stages 4a/5, ActionableSignal fe_priority, pipeline eligibility, dashboard, completed features); [[concepts/speaker-attribution]], [[concepts/actionable-signal]], [[concepts/llm-config-registry]]; [[products/finfluencer-trade]], [[overview]], [[index]].

## [2026-07-27] wrapup | gor_dagster | Investing Unscripted ingestion — permanent doc `docs/architecture/features/investing-unscripted-ingestion.md`; Pattern 6 twin; 272/272 downloaded; gor-blog Covered mapping; deleted `docs/features/investing-unscripted-ingestion/`. Repo `WIKI.md` updated.
## [2026-07-27] sync | gor_dagster — Investing Unscripted wrapup: updated [[projects/gor_dagster]] (10th RSS source, completed features, directory onboarding decision); [[concepts/onboarding-new-podcast-source]] (Req 13 / PR 5); [[projects/gor-blog]] directory status; [[overview]], [[index]].

## [2026-08-02] sync | gor_dagster — Chit Chat Stocks wrapup: updated [[projects/gor_dagster]] (11th RSS source, completed features, iTunes discovery + no mandatory idempotent re-launch); [[concepts/onboarding-new-podcast-source]]; [[projects/gor-blog]] directory deferred note; [[overview]], [[index]].

## [2026-08-04] ingest | Google Ads / GA4 conversion tracking topology (finfluencers.trade) — new [[concepts/google-ads-conversion-tracking]]. Verified end-to-end: ONE Google tag (`G-BLE3H05Q5T`, `GT-TWMLQVCG`, `AW-18322362149`, `GT-K8HQDHPS`) → destinations GA4 property `485294334` + Google Ads `AW-18322362149`; GA4 stream `10516700775` measurement ID **is** `G-BLE3H05Q5T`. Legacy tag display name "Finfluencers.Bet" (old domain) **renamed to "Finfluencers.Trade"** — root cause of repeated "two systems / missing tag" confusion. Corrected a false standing claim that the site had no `AW-` tag. GA4 property enabled as an Ads conversion data source (was never selected — the real reason no GA4 key event reached Ads); `view_page` imported as a conversion action. Morning-review scheduled task prompt rewritten with the ID-level topology. Updated [[index]].

## [2026-08-04] sync | finfluencer-tracker — Cumulative performance charts wrapup: new [[concepts/cumulative-performance-charts]]; updated [[projects/finfluencer-tracker]] (status, `/compare`, decisions, completed features, Supabase RPCs); updated [[products/finfluencer-trade]], [[projects/gor_dagster]] (SPY `benchmark_daily_prices` sync), [[concepts/signal-performance]], [[overview]], [[index]].

## [2026-08-04] ingest | Conversion signal correction (finfluencers.trade) — updated [[concepts/google-ads-conversion-tracking]]. Found the Google Ads PRIMARY conversion was "Registreerumine (Lehe laadimine finfluencers.trade/signup)", rule *"someone visits a page starting with finfluencers.trade/signup"* — it counted signup-FORM ARRIVALS, not registrations, so Smart Bidding optimised the wrong outcome and all historical cost/conv was measured against the wrong denominator. Swapped: native code-fired `sign_up` (AW-18322362149/6l99CO…, from `AuthCallback.tsx`) → **Esmane**; page-load action → **Teisene**. Also retired `view_page` the same day it was imported — a site-wide pageview key event collapsed GA4's key-events metric and created a primary-within-goal Ads action; un-keying it in GA4 broke the import as intended (confirmed mechanism). Audit of `finfluencer-tracker` showed the app already fires 11 GA4 events that were never marked key events — instrumentation was not the gap, wiring was. New spec `docs/features/conversion-measurement-plan/requirements.md`. Morning-review task prompt rewritten. Updated [[index]].

## [2026-08-11] sync | gor_dagster — Wrapups: signal source-quote restoration, LinkedIn outreach intro personalization, LinkedIn outreach performance content. New [[concepts/signal-source-quote]], [[concepts/linkedin-outreach]]; updated [[projects/gor_dagster]] (completed features, active folders, ops, GCS outreach path), [[projects/finfluencer-tracker]] (outreach render note), [[products/finfluencer-trade]], [[overview]], [[concepts/cumulative-performance-charts]], [[concepts/linkedin-enrichment]], [[index]].

## [2026-08-14] wrapup | gor-blog | Platform update blog + newsletter — post `cumulative-performance-and-show-leaderboards`; Kit broadcast 25439881; wrap-up `api/newsletter/cumulative-compare-launch.md`; deleted `features/platform-update-blog-newsletter/`.

## [2026-08-14] sync | gor-blog — Platform-update wrapup: updated [[projects/gor-blog]], [[concepts/blog-post-cta-pattern]], [[overview]], [[index]].

## [2026-08-14] sync | rattaproff — Category URL export from Woo REST slugs (not sheet-name transliteration). New repo doc `docs/architecture/category-url-export.md`; gitignored `category_urls_*.csv` in repo root. Updated [[projects/rattaproff]], [[products/rattaproff]] (20 storefronts, was stale 7), repo `WIKI.md`, [[overview]], [[index]].

## [2026-08-17] sync | finfluencer-tracker — Reddit pixel wrapup: new [[concepts/reddit-ads-conversion-tracking]]; updated [[projects/finfluencer-tracker]] (status, completed features, consent/SignUp decisions, CAPI deferred); [[products/finfluencer-trade]], [[concepts/google-ads-conversion-tracking]] (parallel channel), [[overview]], [[index]]. Permanent doc `docs/architecture/features/reddit-pixel-tracking.md`; `docs/features/reddit-pixel-tracking/` removed.

## [2026-08-17] sync | finfluencer-tracker — Public navigation discoverability wrapup: marketing Explore menu (Leaderboard / Compare / Shows) on header, hamburger, and footer; `EXPLORE_LINKS` SSOT; no `forceMount` on Radix panel. Updated [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[overview]], [[index]]. Permanent doc `docs/architecture/features/public-navigation-discoverability.md`; `docs/features/public-navigation-discoverability/` removed.

## [2026-08-18] sync | finfluencer-tracker — Session replay wrapup: new [[concepts/session-replay-analytics]]; updated [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[concepts/google-ads-conversion-tracking]], [[concepts/reddit-ads-conversion-tracking]], [[overview]], [[index]]. Permanent doc `docs/architecture/features/session-replay-analytics.md`; `docs/features/session-replay-analytics/` removed. Clarity live on Production; weekly review until 2026-09-17.

## [2026-08-19] sync | gor_dagster — Retired podcast-onboarding Requirement 9 (idempotency / safe re-runs). Playbook template is now Requirements 1–12 (directory = 12). Updated [[concepts/onboarding-new-podcast-source]], [[projects/gor_dagster]], [[projects/gor-blog]], [[index]].

## [2026-08-22] sync | finfluencer-tracker — Feedback decline with admin note wrapup: new [[concepts/feedback-roadmap]]; updated [[projects/finfluencer-tracker]] (status, completed features, notify-marker / vote-allowlist / orphaned-notify decisions), [[products/finfluencer-trade]], [[overview]], [[index]]. Permanent doc `docs/architecture/features/feedback-decline-with-note.md`; `docs/features/feedback-decline-with-note/` removed.

## [2026-08-22] wrapup | gor_dagster | The Intrinsic Value Podcast ingestion
## [2026-08-22] sync | gor_dagster — Intrinsic Value wrapup: Pattern 7 PPLLC, 12th podcast_rss source, 784/784 downloaded; updated [[projects/gor_dagster]], [[concepts/onboarding-new-podcast-source]], [[products/finfluencer-trade]], [[overview]], [[index]]. Permanent doc `docs/architecture/features/intrinsic-value-podcast-ingestion.md`; `docs/features/intrinsic-value-podcast-ingestion/` removed.

## [2026-08-31] decision-filed | Exclude employees of registered financial entities from finfluencers.trade outreach — MoneyShow SF follow-up: a Nasdaq speaker declined on compliance grounds; finding generalises (6 of 12 personalised-sheet speakers sat in registered firms; live LinkedIn cohort included Kevin Davitt of Nasdaq). New [[decisions/exclude-regulated-finance-employees-from-outreach-2026-08]]; updated [[index]]. Enforced in `gor_dagster` via a fail-closed Notion `Affiliation` gate in the outreach scripts + runbook; new `docs/operations/conference-outreach-playbook.md`; `gor-blog/growth_plan.md` gained *Who cannot be an early design partner*.

## [2026-09-02] sync | finfluencer-tracker — GA4 read-only health check found the Web Vitals instrumentation pipe healthy but zero custom dimensions/metrics registered (T0.3/T0.5 gap); event parameters arrived and were populated but unqueryable in Explore/Reports since Aug 31. Registered 10 event-scoped custom dimensions + the `metric_value` custom metric; linked BigQuery export to GCP `gurus-on-record` (Daily, US multi-region — kept, closed same day). `T1.0b` measurement window restarted; `T1.1a` earliest ~2026-09-05/06. Updated [[projects/finfluencer-tracker]], [[concepts/core-web-vitals-mobile]], [[entities/bigquery]], [[overview]], [[index]]; added [[decisions/ga4-instrumentation-registration-2026-09]]. Project-side docs (`docs/ops/core-web-vitals.md`, `docs/features/core-web-vitals/tasks.md`) were already written and committed separately (`5c9666f`, `4815013`, `8cd603d`).

## [2026-09-04] wrapup | gor_dagster | Google Ads creative assets
## [2026-09-04] sync | gor_dagster — Google Ads PMax creatives wrapup: resolve + write-once GCS archive; featured subject ranked on scored picks at `1y` (not alpha); live run `2026-09-04T0804Z` (V1 + V4). New [[concepts/google-ads-creative-assets]]; updated [[projects/gor_dagster]] (decisions, completed features, ops, GCS `marketing/google-ads/`), [[entities/gcs]], [[products/finfluencer-trade]], [[overview]], [[index]]. Permanent doc `docs/architecture/features/google-ads-creative-assets.md`; `docs/features/google-ads-creative-assets/` removed. Open: Google policy review + ad-strength check ~2–3 weeks.

## [2026-09-04] sync | finfluencer-tracker — Google Ads PMax harness wrapup: Playwright over shipped encoder; ads-only layout; additive banner/outro (invariance-guarded). Updated [[projects/finfluencer-tracker]] (status, completed features, decisions), [[concepts/cumulative-performance-charts]], [[concepts/linkedin-outreach]], [[concepts/google-ads-conversion-tracking]], [[index]]. Permanent doc `docs/architecture/features/google-ads-creative-assets.md`.

## [2026-09-06] wrapup | finfluencer-tracker | Finfluencer × ticker pick lookup
## [2026-09-06] sync | finfluencer-tracker — Ticker lookup wrapup: server-side `finfluencer_ticker_list` (ranked lists + any-ticker lookup); PostgREST 1000-row cap fixed; two box-plot charts retired; `mainstream_tickers_snapshot` pipeline dropped. New [[concepts/finfluencer-ticker-pick-lookup]]; updated [[projects/finfluencer-tracker]], [[projects/gor_dagster]] (supabase sync note), [[products/finfluencer-trade]], [[concepts/subscription-entitlement-ssot]], [[concepts/signal-performance]], [[overview]], [[index]]. Permanent doc `docs/architecture/features/finfluencer-ticker-pick-lookup.md`; `docs/features/finfluencer-ticker-pick-lookup/` removed.

## [2026-09-08] wrapup | finfluencer-tracker | Field Core Web Vitals and data-ready
## [2026-09-08] sync | finfluencer-tracker — Field CWV wrapup: first-party `web_vitals` + `DATA_READY`; field decides done / lab decides whether a change helped; `/` teaser DATA_READY still ~4 s; freeze lifted. New [[concepts/core-web-vitals-field]], [[decisions/field-authoritative-cwv-2026-09]]; amended [[concepts/core-web-vitals-mobile]]; updated [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[overview]], [[index]]. Permanent doc `docs/architecture/features/core-web-vitals-field.md`; August mobile doc amended; `docs/features/core-web-vitals/` removed.

## [2026-09-09] wrapup | finfluencer-tracker | Post-signup onboarding
## [2026-09-09] sync | finfluencer-tracker — Post-signup onboarding wrapup: auth-callback detour; 24-hour route gate removed; skippable wizard; pending dest survives magic-link new tab; funnel counts in GA4 not Clarity. Deployed 2026-08-31 (PR #71); first clean window 1–8 Sep 29/30/6/17. New [[concepts/post-signup-onboarding]]; updated [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[concepts/session-replay-analytics]], [[overview]], [[index]]. Permanent doc `docs/architecture/features/post-signup-onboarding.md`; `docs/features/post-signup-onboarding/` removed.

## [2026-09-16] wrapup | finfluencer-tracker | User-default holding period
## [2026-09-16] sync | finfluencer-tracker — Holding-period wrapup: system start 6 months; Settings pin; named `?horizon=` wins; URL omit uses system default. New [[concepts/user-default-holding-period]]; updated [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[concepts/cumulative-performance-charts]], [[concepts/signal-performance]], [[overview]], [[index]]. Permanent doc `docs/architecture/features/user-default-holding-period.md`; `docs/features/user-default-holding-period/` removed.

## [2026-09-18] query-filed | Finfluencers.trade GTM / growth hub

Created living GTM SSOT [[wiki/synthesis/gtm-growth]]. Pointed [[wiki/products/finfluencer-trade]] planning table at the hub; marked [`gor-blog/growth_plan.md`](file:///Users/andreskull/gor-blog/growth_plan.md) archive/reference. Updated [[wiki/index]].

## [2026-09-18] sync | finfluencer-trade GTM — removed stale growth_plan.md

Deleted `gor-blog/growth_plan.md` (stale; not archived). Living SSOT remains [[wiki/synthesis/gtm-growth]] — activities and priorities only (no timeline plans). Updated product + project pages, `gor-blog/WIKI.md`, and Cramer promotion pointers.

## [2026-09-18] sync | finfluencer-trade GTM — absorbed July marketing checklist

Merged still-open items from `gor-blog/finfluencers-marketing-next-steps-2026-07.md` into [[wiki/synthesis/gtm-growth]] (audiences, nurture, Meta Pixel, lead magnet, LinkedIn posts, X/Reddit reply loops, low-ticket SKU). Deleted the July checklist file. Priorities remain activities-only (no timelines).

## [2026-09-20] wrapup | gor_dagster | Sector-relative alpha

Wrapped `sector-relative-alpha/`. Permanent architecture record at `gor_dagster/docs/architecture/features/sector-relative-alpha.md`. Dual-benchmark model live across 11 GICS sectors + BTC + SPY: Vanguard benchmark registry, BigQuery vectorized compute, Supabase `get_sector_leaderboard` RPC, `/leaderboard/sectors` tracker view, profile `SectorCompositionWidget`, 3 gor-blog research posts, social launch, and Google Ads updates complete. `docs/features/sector-relative-alpha/` removed. Updated `WIKI.md` and [[projects/gor_dagster]].

## [2026-09-21] sync | gor_dagster — Hedge Fund Tips with Tom Hayes

Named Hedge Fund Tips with Tom Hayes as a live `podcast_rss` source (`e707e222-d1e4-401b-bea3-4b489d835c27`, `external_id` `12172a20`). Catalogue count 12 → 13. Catalog finished **359/359** downloaded the same day, newest-first, 0 duplicate groups. Updated `WIKI.md`, [[projects/gor_dagster]], [[index]].

## [2026-09-22] wrapup | gor_dagster | Hedge Fund Tips with Tom Hayes

Wrapped `hedge-fund-tips-ingestion/`. Permanent record at `gor_dagster/docs/architecture/features/hedge-fund-tips-ingestion.md`. Thirteenth `podcast_rss` source. Catalog held with a null URL until proof episode `APO2815113219` passed ElevenLabs, speaker identification, and facts extraction. **359/359** downloaded. Directory card waits for a live `/show/` page. Feature folder removed.

## [2026-09-22] sync | gor_dagster — Hedge Fund Tips with Tom Hayes wrap-up

Moved the show from active features to the completed list. Recorded the long-episode catalog hold on [[projects/gor_dagster]] and [[concepts/onboarding-new-podcast-source]]. Updated [[overview]] and [[index]].

## [2026-09-24] wrapup | finfluencer-tracker | Sector leaderboard wide-screen name filter

Wrapped `sector-leaderboard-wide-name-filter/`. Permanent record at `finfluencer-tracker/docs/architecture/features/sector-leaderboard-wide-name-filter.md`. The name column header on `/leaderboard/sectors` shows the `?q=` filter at every width. The top bar still opens `/leaderboard`. Feature folder removed.

## [2026-09-24] sync | finfluencer-tracker — sector leaderboard wide-screen name filter

Recorded the header filter and the decision to leave `NameFilterInput` shared (phone-only on `/leaderboard` and `/shows`) on [[projects/finfluencer-tracker]], [[overview]], and [[index]].

## [2026-09-24] sync | gor-blog — Cramer v1 conservation

Closed the May 2026 Cramer promotion as a frozen record. Catalog: `gor-blog/research/cramer/CONSERVATION.md`. Pointed [[projects/gor-blog]], [[synthesis/gtm-growth]], and `gor-blog/WIKI.md` at it. v2 re-analysis not started.

## [2026-09-24] sync | gor-blog — Cramer v1 cleanup

Deleted `gor-blog/features/cramer-linkedin-promotion/`. Findings inventory, owned-assets checklist, and campaign log labeled frozen. Catalog remains `research/cramer/CONSERVATION.md`.

## [2026-09-24] sync | gor_dagster — Pipeline dashboard users screen

Recorded the local Users page on [[projects/gor_dagster]]: production test-user ids in a gitignored JSON file, onboarding columns from `user_onboarding_preferences`, daily signup bars with a 1Y/6M/3M/1M window. Updated [[overview]] and [[index]]. Permanent doc `docs/architecture/features/pipeline-dashboard-users.md`. Temp `docs/features/pipeline-dashboard-users/` removed. No new concept page.

## [2026-09-24] sync | gor-blog + cramer-mad-money-research — Cramer v1 closed

Recorded the conservation catalog (`gor-blog/research/cramer/CONSERVATION.md`) on [[projects/gor-blog]], [[projects/cramer-mad-money-research]], [[products/finfluencer-trade]], [[sources/2026-04-07-cramer-mad-money-performance-methodology]], [[concepts/blog-post-cta-pattern]], [[synthesis/gtm-growth]], [[overview]], and [[index]]. v1 blog, SSRN 6643379, and the public kit stay published. Promotion files are frozen. `features/cramer-linkedin-promotion/` is deleted. A data-quality re-run is not started; tag the public repo before replacing `data/`.

## [2026-09-25] wrapup | finfluencer-tracker | UI accessibility and test reliability

Wrapped `ui-accessibility-and-test-reliability/`. Permanent record at `finfluencer-tracker/docs/architecture/features/ui-accessibility-and-test-reliability.md`. Button fill `#1f812d`; alpha `#51ad57` / `#e36b65`. `text-primary` uses the alpha green. Contrast is enforced. Feature folder removed. Promoted to production the same day.

## [2026-09-25] sync | finfluencer-tracker — performance palette

Recorded the two colour tokens and the waived local-matrix gate on [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[overview]], and [[index]]. No new concept page.

## [2026-09-27] wrapup | finfluencer-tracker | ads-improvements

Wrapped `ads-improvements/`. Permanent record at `finfluencer-tracker/docs/architecture/features/ads-improvements.md`. Search RSA studio stills (five Eligible, one Pending). Durable JPEGs in `docs/ops/google-ads-search-images/`. Feature folder removed. No app code.

## [2026-09-27] sync | finfluencer-tracker

Recorded Search RSA stills vs PMax overlay carve-out on [[projects/finfluencer-tracker]], [[concepts/google-ads-creative-assets]], [[products/finfluencer-trade]], [[synthesis/gtm-growth]], [[overview]], and [[index]]. No new concept page.

## [2026-09-27] wrapup | finfluencer-tracker | investor positioning

Wrapped `investor-positioning-landing-ads/`. Permanent record at `finfluencer-tracker/docs/architecture/features/investor-positioning-landing-ads.md`. Homepage and ads at a 1-week to 1-year hold; teasers and the ads subject at 6 months. Feature folder removed. Ops checklist stays at `docs/ops/investor-positioning-ads-checklist.md`. `gor_dagster` `HOLDING_PERIOD = "6m"` was still uncommitted at wrapup.

## [2026-09-27] sync | finfluencer-tracker

Recorded investor positioning on [[projects/finfluencer-tracker]], [[concepts/google-ads-creative-assets]], [[projects/gor_dagster]], [[products/finfluencer-trade]], [[synthesis/gtm-growth]], [[overview]], and [[index]]. No new concept page.

## [2026-09-28] sync | finfluencer-tracker — feedback e2e on demand

`e2e/feedback-smoke.spec.ts` is out of `npm run test:e2e`. Fixture inserts email moderators through Resend; a multi-browser run was spending the daily quota. On demand: `npm run test:e2e:feedback` (Chromium, once). Updated [[projects/finfluencer-tracker]], [[concepts/feedback-roadmap]], [[products/finfluencer-trade]], [[overview]], [[index]], and repo `WIKI.md`. Living detail in `docs/architecture/feedback-system.md` §6.

## [2026-09-28] wrapup | finfluencer-tracker | Onboarding questionnaire v2

Permanent record at `finfluencer-tracker/docs/architecture/features/onboarding-questionnaire-v2.md`. One research question per screen; four nullable columns; promoted 2026-09-25. Feature folder removed.

## [2026-09-28] sync | finfluencer-tracker

Recorded the questionnaire on [[projects/finfluencer-tracker]], [[concepts/post-signup-onboarding]], [[products/finfluencer-trade]], [[overview]], and [[index]]. No new concept page.

## [2026-09-28] wrapup | gor_dagster | Social share previews

Permanent record at `gor_dagster/docs/architecture/features/social-share-previews.md`. Crawler unfurls already live in finfluencer-tracker. Temp `docs/features/social-share-previews/` removed. N2 in `INCR_01_MASTER_PLAN.md` marked shipped.

## [2026-09-28] wrapup | gor_dagster | Finfluencer, show, and ticker profile pages
## [2026-09-28] sync | gor_dagster + finfluencer-tracker — finfluencer/show/ticker profile pages wrapped; FR-1.11 cancelled

## [2026-09-28] wrapup | gor_dagster | Post-cutoff IPO resolution

Permanent record at `gor_dagster/docs/architecture/features/post-cutoff-ipo-resolution.md`. Optional ticker, reactive first-tradable date, `v_ticker_tenancy`. Temp `docs/features/post-cutoff-ipo-resolution/` removed. Sector-ETF and crypto activation stayed in `data-driven-sector-etf-registry/`.

## [2026-09-28] sync | gor_dagster

Recorded post-cutoff IPO resolution on [[projects/gor_dagster]] (Stage 5–6, data model, decisions, completed features; removed from active). New concept [[concepts/post-cutoff-ipo-resolution]]. Updated [[concepts/actionable-signal]], [[concepts/signal-performance]], [[concepts/curation-learning]], [[overview]], [[index]].

## [2026-09-28] sync | finfluencer-tracker

Recorded the profile and leaderboard script split on [[projects/finfluencer-tracker]], [[concepts/core-web-vitals-mobile]], [[concepts/core-web-vitals-field]], [[products/finfluencer-trade]], [[overview]], and [[index]]. Show profile reports data-ready and is data late. Supabase stand-ins are on `development`. The profile body split was not shipped. No new concept page.

## [2026-09-29] wrapup | gor_dagster | Information Ratio replaces Sharpe

Permanent record at `gor_dagster/docs/architecture/features/information-ratio.md`. Kept-pick annualized alpha / sample stddev, NULL below 20. Sharpe columns already dropped. Temp `docs/features/information-ratio/` deleted after confirmation.

## [2026-09-29] sync | gor_dagster

Recorded Information Ratio on [[projects/gor_dagster]] (decision, completed features, wrapped note), [[projects/finfluencer-tracker]], [[concepts/signal-performance]], [[overview]], and [[index]]. New concept [[concepts/information-ratio]].

## [2026-09-30] decision-updated | Regulated LinkedIn contacts get an existence notice, not silence — [[decisions/exclude-regulated-finance-employees-from-outreach-2026-08]] refined. Scorecard, chart, and "would love your take" stay withheld. Unset Affiliation still drafts nothing.

## [2026-09-30] wrapup | finfluencer-tracker | Supabase ledger baseline

Permanent record at `finfluencer-tracker/docs/architecture/features/supabase-ledger-baseline.md`. Migrations replay from empty to production's schema; 73 old files archived; both live histories repaired with schema byte-identical before and after. Temp `docs/features/supabase-ledger-baseline/` deletion awaits confirmation.

## [2026-09-30] sync | finfluencer-tracker

Recorded the Supabase ledger baseline on [[projects/finfluencer-tracker]] (current status, completed features, four decisions) and [[index]]. No new concept page.

## [2026-10-01] wrapup | gor_dagster | Sector ETF registry

Permanent record at `gor_dagster/docs/architecture/features/sector-etf-registry.md`. Registry flag on in production since 2026-09-30; check order dismissed → registry → curator alias → Human queue; GICS concepts use the benchmark ETFs; seed merges, never deletes, and refuses ambiguous ETF tickers (AGG, MCHI, VWO dropped). First day: "energy" → VDE, "utilities" → VPU. Pending sector backlog was empty. `WIKI.md` and `CLAUDE.md` resolver section updated. Temp `docs/features/data-driven-sector-etf-registry/` deleted.

## [2026-10-01] sync | gor_dagster

Recorded the sector ETF registry on [[projects/gor_dagster]] (Stage 6, decision, completed features, wrapped note; removed from active features; sensor cadence corrected to 4h), [[overview]], and [[index]]. New concept [[concepts/sector-etf-registry]].

## [2026-10-06] wrapup | finfluencer-tracker | Onboarding skip improvements

Permanent record at `finfluencer-tracker/docs/architecture/features/onboarding-skip-improvements.md`. Skip stays. Inline validation kept. Loading masks are not hit targets. Completion gate not met (6 of 14, 29 Sep–5 Oct). Dead-click gate not passed (no matched skip-session rate). Temp `docs/features/onboarding-skip-improvements/` deleted.

## [2026-10-06] sync | finfluencer-tracker

Recorded onboarding skip improvements on [[projects/finfluencer-tracker]], [[concepts/post-signup-onboarding]], [[products/finfluencer-trade]], [[overview]], and [[index]]. No new concept page.

## [2026-10-07] wrapup | gor_dagster | Retiring LLM models

Permanent record at `gor_dagster/docs/architecture/features/retiring-llm-models.md`. Eleven eval configs refuse new runs; Sonnet 4.5 and GPT-5.1 refused on send path without model substitution; production Gemini SI/FE unchanged. Temp `docs/features/retiring-llm-models/` deleted.

## [2026-10-07] sync | gor_dagster

Recorded retiring LLM models on [[projects/gor_dagster]] (decision, completed features, wrapped note), [[concepts/llm-config-registry]], and [[index]].

## [2026-10-09] sync | finfluencer-tracker

Reddit Conversions API is live in the pixel doc. Server `SIGN_UP` since 2026-09-24; click id rides the magic link; two-week read kept the €10/day test budget. Updated [[projects/finfluencer-tracker]], [[concepts/reddit-ads-conversion-tracking]], [[products/finfluencer-trade]], [[overview]], [[index]].

## [2026-10-09] wrapup | finfluencer-tracker | Ad landing time to content

## [2026-10-09] sync | finfluencer-tracker

Ad landing time to content wrapped. The shell starts the guest request on the four ad routes. `nav_kind` splits a cold visit. Server HTML stayed closed. Updated [[projects/finfluencer-tracker]], [[concepts/core-web-vitals-field]], [[concepts/core-web-vitals-mobile]], [[overview]], [[index]].

## [2026-10-13] sync | finfluencer-trade

F5Bot mention monitoring is Olli's hourly flow in `gor-blog/_internal/f5bot/`. Priority 8 on [[synthesis/gtm-growth]] is closed. The Apps Script, the keyword Sheet, and the old classification labels are gone.

## [2026-10-13] wrapup | gor-blog | F5Bot automation rebuild

Permanent note is `_internal/f5bot/f5bot-automation.md` (not under `docs/`, which is the public site). Updated [[projects/gor-blog]], [[synthesis/gtm-growth]], [[index]].

## [2026-10-14] wrapup | gor_dagster | Market Call

Fourteenth `podcast_rss` source. Pattern 8 is the Omny clip UUID. The ingestion job follows `rel="next"`; the sensor stays on page 1. Permanent doc `docs/architecture/features/bnn-market-call.md`.

## [2026-10-14] sync | gor_dagster

Market Call onboarding. Updated [[projects/gor_dagster]], [[concepts/onboarding-new-podcast-source]], [[overview]], [[index]].

## [2026-10-14] wrapup | finfluencer-tracker | Search QS landing page

`/leaderboard` heading and supporting line are live. The 14-day Quality Score read is recorded. Leftovers in Reklaamirühm 1 were closed outside this feature. Permanent doc `docs/architecture/features/search-qs-landing-page.md`.

## [2026-10-14] sync | finfluencer-tracker

Search QS landing page. Updated [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[overview]], [[index]].

## [2026-10-16] wrapup | finfluencer-tracker | Mobile sign-up drop

Mobile new users fell 3.5 to 1.1 a day after `29b315f`. The cause was Search traffic mix (non-US cut on 2026-09-28, Search Partners), not the deploy; the rollback was not built. Window 0 read 2026-10-07..13: 16 mobile new users. Original 3/day outcome check not met (2.3), Search mobile 15% met (20%). Permanent doc `docs/architecture/features/mobile-signup-drop.md`.

## [2026-10-16] sync | finfluencer-tracker

Mobile sign-up drop. Updated [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[overview]], [[index]].

## [2026-10-18] wrapup | gor_dagster | Instrument creation deduplication

Permanent record at `gor_dagster/docs/architecture/features/instrument-creation-dedup.md`. All creation paths guarded via `services/instrument_identity_guard.py`; OpenFIGI adopts same-company FIGI-less rows or defers on twins; EODHD name-search confirms composite FIGI via ISIN or defers without FIGI-less insert; daily check `instrument_twins_flagged` warns on twin pairs. Temp folder removed.

## [2026-10-18] sync | gor_dagster

Recorded instrument creation deduplication on [[projects/gor_dagster]].

## [2026-10-19] wrapup | finfluencer-tracker | Signed-out QA findings and data integrity (fix-findings-0810)

Permanent record at `finfluencer-tracker/docs/architecture/features/signed-out-qa-findings-fix.md`. Resolved 38 QA findings across 8 batches: fixed signed-out home chart default (A/B pre-selection + 1Y fallback) and signed-in prefill, added visual comparison mode toggles (Relative % vs Normalized Index), fixed profile show counts using `guest_signals_summary` RPC, preserved single-panelist shows in `v_shows_ranking` via fallback join, resolved market sync banner false positives (EST close window check + fallback date handling), added show hosts deduplication and disambiguation in database views (`v_podcasts_with_hosts`), and hardened error handling across landing pages. Deleted temporary `docs/features/fix-findings-0810/`.

## [2026-10-19] sync | finfluencer-tracker

Recorded signed-out QA findings and data integrity resolution on [[projects/finfluencer-tracker]] (current status, completed features table, key architecture decisions: guest summary show counts, single-panelist show fallback, market sync banner schedule), [[overview]], and [[index]].

## [2026-10-20] wrapup | gor_dagster | Ads review — human-in-the-loop

Permanent record at `gor_dagster/docs/architecture/features/ads-review-human-in-the-loop.md`. Shared review files for Claude (manual) and Grok (08:10 Europe/Tallinn). Ank applies approved ad changes. Runs push `staging`. Tasks 6, 10, 11 and 12 skipped. `GROK_REVIEW.md` is stale after a merge. Temp folder removed.

## [2026-10-20] sync | gor_dagster

Ads review. Updated [[projects/gor_dagster]], [[overview]], [[index]], [[synthesis/gtm-growth]], [[concepts/google-ads-conversion-tracking]].

## [2026-10-20] sync | finfluencer-tracker

Landing tour improvements. 50/50 arm stays; first read 6/103 vs 7/112; Thursday review keeps the funnel. Listed accounts skip Reddit SignUp. Also recorded RUM off GA4 and mobile experience uplift, which were already in the repo `WIKI.md` and missing here. Updated [[projects/finfluencer-tracker]], [[projects/gor_dagster]] (Users page now writes `internal_accounts`), [[concepts/reddit-ads-conversion-tracking]], [[products/finfluencer-trade]], [[overview]], [[index]].

## [2026-10-20] wrapup | finfluencer-tracker | Conversion measurement plan

Permanent record at `finfluencer-tracker/docs/architecture/features/conversion-measurement-plan.md`. Consent, `purchase`, and engagement events live since 2026-08-11. `sign_up` (€20) stays the only Google Ads primary. `comparison_created` and `purchase` were not promoted (99 / 5 / 0 in the last 30 days). Temporary `docs/features/conversion-measurement-plan/` removed.

## [2026-10-20] sync | finfluencer-tracker

Conversion measurement. Updated [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[concepts/google-ads-conversion-tracking]], [[concepts/reddit-ads-conversion-tracking]], [[overview]], and [[index]].

## [2026-10-21] sync | finfluencer-tracker

RUM off GA4 and mobile experience uplift, second pass. Both were already summarised on the project page; this adds what that pass left out: the seven architecture decisions from the repo `WIKI.md`, the final RUM outcome (one late `view_page` session in 202 paid, accepted; the ads review's "(not set)" cohort not reproduced in the export), the `api/rum` sink in the tech stack, and the Vercel recovery note. The field-RUM concept page and the GA4 registration decision no longer say RUM goes to GA4. Updated [[projects/finfluencer-tracker]], [[concepts/core-web-vitals-field]], [[decisions/ga4-instrumentation-registration-2026-09]], [[index]].

## [2026-10-21] sync | finfluencer-tracker (correction)

The Oct 12 "(not set)" cohort was GA4 API lag, closed by the ads review, so it is no longer "unresolved" on [[projects/finfluencer-tracker]]. The ads review's `STATE.md` was already rewritten and P-20261011-C2 now carries the 2026-10-21 outcome check.

## [2026-10-22] wrapup | gor_dagster | Near-duplicate finfluencers

Permanent record at `gor_dagster/docs/architecture/features/near-duplicate-finfluencers.md`. Shared normalizer (`normalize_person_name` + BigQuery SQL mirror `person_name_parts_sql`) and measured Levenshtein rule (`duplicate_pair_match`) power the Duplicates tab (`NEAR_NAME` cards), `scripts/find_duplicate_finfluencers.py --signal near_name`, and the create-finfluencer dialog warning. Curators merge toward `KEEP` with `merge_finfluencers(..., near_name_spelling="keep_target" | "use_source")` or dismiss pairs into `dagster_shared.FinfluencerPairDismissal` (migration 027). Also batched proof-segment updates (`_batch_update_proof_segments`) into a single `MERGE` and added instant modal open + `Merging...` spinner UX. Temp `docs/features/near-duplicate-finfluencers/` removed.

## [2026-10-22] sync | gor_dagster

Recorded near-duplicate finfluencers on [[projects/gor_dagster]] (Stage 6 speaker resolution, `dagster_shared` data model, architecture decisions, completed features, wrapped note), [[overview]], and [[index]].

## [2026-10-24] wrapup | gor_dagster | Claude Haiku 5.5 evaluation & Option 3 Hybrid Routing

Permanent record at `gor_dagster/docs/architecture/features/claude-haiku-55-evaluation.md`. Promoted `si-haiku55-recursive` (3 waves, 450s window) to primary Rank #1 for Speaker Identification (+1.35 pp attribution accuracy to 96.67%, -52.5% cost to \$0.0045/run, -54.9% latency to 16.7s). Retained `fe-gem35fl-recursive` (1800s window) for Facts Extraction after Haiku 5.5 evaluation revealed a -44% drop in signal recall (0.2541 vs 0.4541) and high rejection rates (17.65%). Implemented Option 3 Hybrid Routing bridge `PIPELINE_FE_CONFIG_BY_SI_CONFIG_ID`, established 4-tier SI fallback chain (`si-haiku55-recursive` -> `si-gem35fl-recursive` -> `si-gem31fl-recursive` -> `si-dsv4fr-recursive`), and hardened recursive memory fold QA boundaries to prevent spurious out-of-window speaker answers. Verified through production smoke runs across SI, hydration, and FE. PR #230 merged to main (`d6a9f06e`).

## [2026-10-24] sync | gor_dagster

Option 3 Hybrid Routing & Claude Haiku 5.5 SI promotion. New decision page [[decisions/claude-haiku-55-hybrid-routing]]. Updated [[concepts/speaker-attribution]], [[concepts/llm-config-registry]], [[concepts/actionable-signal]], [[projects/gor_dagster]] (Stage 4 SI, Stage 5 FE, completed architecture features), [[products/finfluencer-trade]], [[overview]], and [[index]].

## [2026-10-25] wrapup | gor_dagster | Foreign listing resolution

Permanent record at `gor_dagster/docs/architecture/features/foreign-listing-resolution.md`. The resolver, price pipeline, and curation dashboard natively support foreign listings starting with Canada (TSX `.TO` and TSXV `.V`). Spoken Canadian names and tickers resolve directly using cached EODHD symbol lists (`ExchangeSymbolIndex`), OpenFIGI composite FIGIs, and listing evidence. Single listing policy (`choose_listing`) keeps single-listed profile rows, redirects dual-listed names with liquid US primary lines to their US ticker (`.US`), and filters out OTC wrapper lines (`BEP.UN`, `BIP.UN`) and CDRs. Hardened contained-name matching (`is_contained_name_only`) prevents single-token brand names (e.g. `Magna`) from auto-accepting against longer unrelated candidate names (`Magna Mining`) without agreeing tickers. Dashboard includes Show filter (Market Call), profile badges, and dedicated queue tiles (**Pending mentions**, **Pending Curation**, **Not attempted yet**). Repointed 465 historical prediction rows, repaired 185 aliases, and purged 104 vacated FIGI-less US OTC rows from BigQuery. Temp `docs/features/foreign-listing-resolution/` removed.

## [2026-10-25] sync | gor_dagster

Foreign listing resolution. New concept page [[concepts/foreign-listing-resolution]]. Updated [[projects/gor_dagster]] (Stage 6 instrument resolution, architecture decisions, completed architecture features), [[overview]], and [[index]].

## [2026-10-25] wrapup | gor_dagster | Episode-title speaker hint

Permanent record at `gor_dagster/docs/architecture/features/episode-title-speaker-hint.md`. Authoritative publisher spellings from episode titles (Market Call, The Compound and Friends, The Acquirers Podcast) guide recursive Speaker Identification (SI) via bootstrap prompt hypotheses, canonicalization renames, and single-guest seeding. Downstream in speaker resolution, `decide_title_guard` prevents auto-creating misspelled finfluencers under speech-to-text drift (`USE_TITLE_NAME` creates under title spelling with `is_misspelling = TRUE` aliases, while non-matching pickers on single-guest shows queue with `TITLE_GUEST_MISMATCH`). The curation dashboard renders title notes directly in pending table cells. Corrected 23 historical finfluencers via `scripts/correct_finfluencer_name_spellings.py` and `scripts/manifests/finfluencer_name_spellings.yaml`. Verified in production across 300+ episodes (2,734 resolved predictions, 7 new Market Call finfluencers created under exact title spellings, 0 wrong). Temp `docs/features/episode-title-speaker-hint/` removed.

## [2026-10-25] sync | gor_dagster

Episode-title speaker hint. New concept page [[concepts/episode-title-speaker-hint]]. Updated [[projects/gor_dagster]] (Stage 4 SI, Stage 6 speaker resolution, architecture decisions, completed architecture features), [[overview]], and [[index]].

## [2026-10-30] wrapup | finfluencer-tracker | Prediction Scores for Fresh Stock Picks & Option 2 3-tier gating

Permanent record at `finfluencer-tracker/docs/architecture/features/prediction-scores.md`. Ex-ante `1★–5★` 6-Month Prediction Scores (`blend_w50_v1`), evidence-backed `"Why N stars?"` explanations (`7 of 9` years stability rule, `"heavily traded stocks"` wording), and sample-size-gated `context_line` (`>= 3` count + avg, `1–2` count only, `0` empty) live across `/signals` and finfluencer profile `<FreshScoredPicksSection />` strictly for the first 10 US trading sessions after entry (`get_fresh_scored_picks`). Direct client `SELECT` revoked on `signals`, `signal_performance`, `signal_current_performance`, and `pick_scores`. Shipped Option 2 3-tier gating (`20261023120000`–`20261030120000`): Guest (`anon`) sees 3 `is_free_tier` finfluencers unmasked on aggregate views (with locked rows nulled before `ORDER BY`/`ROW_NUMBER()` in `leaderboard` and `get_sector_leaderboard`) plus public `/signals` showing the 3 featured finfluencers' fresh picks with `stars`/`explanation_text`/`context_line` masked to `NULL`; Spectator (free signed-in) unlocks 100% of aggregate track records across all 84 finfluencers and 14 shows (`1W`–`1Y`) plus `1★–5★` scores for the 3 featured finfluencers; Trader (€19/mo) unlocks all fresh `1★–5★` scored picks and exits across all 84 finfluencers. Deleted temporary `docs/features/prediction-scores/{requirements,design,tasks,scoring-model-proposal}.md` and ~9.10 GB of transient research outputs (`research/out/`, `research/.venv/`); preserved 64 git-tracked research files (`keep-research`).

## [2026-10-30] wrapup | gor_dagster | Prediction scores pipeline, model registry & dashboard

Permanent record at `gor_dagster/docs/architecture/features/prediction-scores.md` and runbook `gor_dagster/docs/runbooks/prediction-scores-model-training.md`. Ex-ante `blend_w50_v1` 6M outperformance scorer (`gor_dagster/services/prediction_scorer.py`, `gor_dagster/assets/prediction_scores.py`), BigQuery tables (`dagster_shared.{scoring_methods,scoring_model_versions,pick_scores,scoring_driver_evidence}`, `dagster_sync.mat_pick_scores`), and GCS bucket `gs://gor-ml-models/prediction_scores/blend_w50_v1/`. Per-cutoff `status = 'active'` model registry (`[T_k, T_{k+1})` routing in `score_recent_signals`), pre-flight `check_active_scoring_model_preflight`, and post-sync `pick_scores_coverage` check. Monthly schedule `monthly_prediction_score_training_schedule` (`0 5 1 * *` UTC) runs `evaluate_candidate_vs_active` (registering `status = 'candidate'`) and automatically retrains + rescores drifted historical cutoffs exceeding `>= 500` new training rows and `>= 5%` growth (`retrain_drifted_cutoff_models` + `rescore_cutoff_window`). Pipeline dashboard `/scoring-models` (`pipeline_dashboard/scoring_models_*.py`) adds a global `⭐ Models` header badge and Candidate Model Notification Banner (**🚀 Promote to Active** / **✕ Dismiss / Retire**). Also recorded *In the Money with Amber Kanwar* (15th `podcast_rss` source, Transistor Pattern 9, onboarded 2026-10-28).

## [2026-10-30] sync | finfluencer-tracker, gor_dagster

Prediction Scores (`1★–5★`) & Option 2 3-tier gating (`prediction-scores`) plus *In the Money with Amber Kanwar* RSS onboarding. New concept page [[concepts/prediction-scores]]. Updated [[concepts/subscription-entitlement-ssot]], [[projects/finfluencer-tracker]], [[projects/gor_dagster]], [[products/finfluencer-trade]], [[overview]], and [[index]].



## [2026-11-02] sync | finfluencer-tracker

Growth/marketing: indexed `docs/ops/growth-loop/{requirements,design}.md` + `docs/ops/marketing-playbook.md`. Updated project page (new Growth loop section), gtm-growth pointer, index row.

## [2026-11-05] wrapup | gor_dagster | In the Money with Amber Kanwar

Permanent doc `docs/architecture/features/in-the-money-ingestion.md`. `content_source_id` `5a768ce1-3e15-4029-b66a-e7d520c6018f`. Pattern 9. Directory Covered `in-the-money-with-amber-kanwar`. Temp `docs/features/in-the-money-ingestion/` removed 2026-11-06. Updated [[projects/gor_dagster]], [[products/finfluencer-trade]], [[overview]], and [[index]].

## [2026-11-10] wrapup | finfluencer-tracker | Share-class identity

Permanent doc `docs/architecture/features/share-class-identity.md`. Map in `gor_dagster/utils/share_classes.py`. Production `share_class_tickers` holds 14 rows after the manual sync. New concept [[concepts/share-class-identity]]. Updated [[projects/finfluencer-tracker]], [[projects/gor_dagster]], [[products/finfluencer-trade]], [[overview]], [[index]], [[concepts/prediction-scores]], and [[concepts/finfluencer-ticker-pick-lookup]]. Temp `docs/features/share-class-identity/` removed 2026-11-10 after confirmation.

## [2026-11-10] sync | finfluencer-tracker, gor_dagster

Share-class identity. Same pages as the wrapup entry above.

## [2026-11-10] sync | finfluencer-tracker, gor_dagster

Re-read after `docs/features/share-class-identity/` was removed. [[concepts/share-class-identity]], [[projects/finfluencer-tracker]], [[projects/gor_dagster]], [[concepts/prediction-scores]], [[concepts/finfluencer-ticker-pick-lookup]], [[products/finfluencer-trade]], [[overview]], and [[index]] already match `docs/architecture/features/share-class-identity.md` and finfluencer-tracker `WIKI.md`. No page rewrite. `docs/architecture/README.md` still does not list the feature page.

## [2026-11-12] sync | gor_dagster

Schwab Network wrapped. Permanent doc `docs/architecture/features/schwab-network-ingestion.md`. 17th `podcast_rss` source. Pattern 5. Proof gate 17/17. Temp `docs/features/schwab-network-ingestion/` removed. Market Hang recorded from the same `WIKI.md` (16th source, Pattern 1, 37/37). Catalogue count is 18, including Closing Bell, whose notes are still in `docs/features/closing-bell-ingestion/`. Updated [[projects/gor_dagster]], [[products/finfluencer-trade]], [[overview]], [[index]], [[concepts/onboarding-new-podcast-source]], and [[concepts/episode-title-speaker-hint]].

## [2026-11-12] sync | gor_dagster, finfluencer-tracker, gor-blog

Phase 4 `ai-factory` switches and extracted reference docs across all three `finfluencer.trade` repos, plus Market Hang directory cross-link:
- `gor_dagster` (`bafb2bda`, `1357723e` on `staging`): `AGENTS.md` (80 lines, `Agent branch: staging`, `CLAUDE.md` = `@AGENTS.md`) + 10 extracted domain/ops docs under `docs/architecture/` (`pipeline-overview-and-components`, `instrument-resolution-cascade`, `prices-and-performance-invariants`, `schema-and-migration-rules`, `speaker-attribution-working-notes`) and `docs/operations/` (`development-commands`, `environment-deployment-and-monitoring`, `bigquery-dataset-and-credential-conventions`, `speaker-attribution-analysis-queries`, `sensor-deployment-limitations`). Recorded the 3-way BigQuery DDL rule, safe `pytest` command, and Market Hang directory cross-link (`data-key="market-hang"` → `/show/market-hang` on `gor-blog` `development` from `5567dc01`).
- `finfluencer-tracker` (`67776c7`, `ff75f70`, `685d3d1` on `development`): `AGENTS.md` + extracted `docs/ops/deployment-previews.md`, `docs/ops/performance-budget.md`, and `docs/design-system/agent-conventions.md`.
- `gor-blog` (`0db768c`, `9d050c7`, `3d0882a` on `development`): `AGENTS.md` + aligned feature-folder note (`docs/features/<name>/` and `docs/architecture/features/` kept private via `mkdocs.yml` `exclude_docs: features/`, enforced by `npm test` and `doctor.py`; internal plans moved to `_internal/future-plans.md`).
Updated [[projects/gor_dagster]], [[projects/finfluencer-tracker]], [[projects/gor-blog]], [[entities/bigquery]], and [[index]].

## [2026-11-12] sync | ai-factory, botastico-portal, botastico-api, spec-driven-ai-coding

Completed Phase 4 switches (`botastico-portal`, `botastico-api`, `wiki`) and Phase 5 retirement (`~/.ai_global`, `spec-driven-ai-coding`) in `ai-factory`:
- **New [[projects/ai-factory]]:** Phases 0–5 complete (`88f9e9a` on `main`). Shared `AGENTS.md`, 10 `/` skills (including `/humanizer` moved from `~/.cursor/commands/humanizer.md`), cross-vendor `critic`/`reviewer` routing (`resolve_model.py`, `launch_agent.py`), `install.py` + `doctor.py`, `push_policy.py` (with `Agent branch: none`), and `stage_own_changes.py`.
- **New [[projects/botastico-portal]]:** Turborepo Next.js monorepo (`apps/client` `:3000` on Vercel `https://botasti.co`, `apps/admin` `:3001`, `apps/playground` `:3002`, `apps/functions/slack-events` Cloud Function Gen2) switched to `ai-factory` (`905514b` on `development`, `Agent branch: development`).
- **Updated [[projects/botastico-api]] & [[products/botastico]]:** Switched to `ai-factory` (`1ec0a9f` on `main`, `Agent branch: none` preserving the single-branch `main` unstaged-until-production workflow) and removed `.github/workflows/static.yml` + `gh-pages` (`f48bbc3`) so private `./docs` pages are no longer served on GitHub Pages.
- **Retired [[projects/spec-driven-ai-coding]]:** `~/.ai_global`, `~/.gemini/agent/workflows`, and pre-factory `~/.cursor/commands/*` backed up to `~/.ai-factory-backup/20261112T162709Z-phase5` and removed; `README.md` banner and early-exit guards added to sync scripts (`e0a88ce`); `wiki/draft-commands/` removed (`b73f8df`).
Updated [[concepts/spec-driven-development]], [[overview]], `AGENTS.md`, and [[index]].

## [2026-11-13] sync | ai-factory

Synced `ai-factory` (`2610ecd`, `b5e1614`, `3115626` on `main`):
- **Self-hosted switch (`3115626`):** Added root `WIKI.md`, `REPO.md` (`Agent branch: main`), `CLAUDE.md` (`@REPO.md`), and `.gitignore` (`logs/`, `docs/features/*/logs/`), keeping `AGENTS.md` strictly global rules so product repos do not load `ai-factory`'s test commands or branch rule; taught `doctor.py --repo` and `push_policy.py` to read `REPO.md` when targeting `~/ai-factory` (`241` unit tests passing).
- **Composer-safe `<skill>:` prefix (`2610ecd`):** Added `<skill>:` prefixes (`spec:`, `humanizer:`, etc.) and two-step empty `/spec` and `/humanizer` prompt handling for chat composers (such as Claude Desktop's Code tab) that block leading `/` commands containing links, code blocks, or inline formatting.
- **Claude Code `2.1.323` & Fable 5.2 updates (`b5e1614`):** Added `"author_only": true` roster support (`claude-fable-5-2`), clean non-fork subagent guardrails for `critic`/`reviewer`, reversible leaf implementation rule in `/executor`, and `permissions.blockWritesOutsideWorkingDirectories` warning in `doctor.py`.
Updated [[projects/ai-factory]], [[concepts/spec-driven-development]], [[overview]], and [[index]].

## [2026-11-14] wrapup | gor_dagster | ElevenLabs Scribe v3

New transcriptions use Scribe v3. v1 and v2 transcripts stay valid. Permanent page `docs/architecture/features/elevenlabs-scribe-v3-evaluation.md`. Updated [[projects/gor_dagster]], [[decisions/scribe-v3-default]], [[concepts/speaker-attribution]], [[overview]], and [[index]]. The temporary feature folder is still in the repo until the delete is confirmed.

## [2026-11-14] wrapup | gor_dagster | ElevenLabs Scribe v3 folder removed

Deleted `docs/features/elevenlabs-scribe-v3-evaluation/` and the local `logs/scribe_v3/` copies after confirmation. The five comparison scripts under `scripts/` stay.


## [2026-11-15] wrapup | botastico-api | Deprecated OpenAI models removal

Removed `gpt-3.5-turbo*`, `gpt-4-turbo*` / preview variants, and `o3-mini` from `SUPPORTED_MODELS`, `MAX_TOKENS`, and `IA_CREDITS` (0 active agents/plans remaining in staging and production), mapped `o3-mini` to `gpt-5.4-mini` (3 IA credits), added `claude-haiku-4-5-20251001` and `claude-sonnet-4-6`, shipped `api/openai_deprecations_check.py` + `scripts/migrate_deprecated_openai_models.py` (`botastico-api-production-west1-00087`), updated `botastico-portal` chat widget fallback to `gpt-4o-mini` and isolated standalone `/chatapps` + `/iframe` embeds with local Cypress widget harness (`920477a`, `cab0e26` on `main`), and verified 24/24 live Blurby + Opiq public chat URLs. Permanent page `docs/architecture/features/deprecated-openai-models-removal.md`; deleted `docs/features/deprecated-openai-models-removal/` and 43 scratch/one-time files after confirmation. Updated [[projects/botastico-api]], [[projects/botastico-portal]], [[products/botastico]], [[overview]], and [[index]].

## [2026-11-17] sync | finfluencer-tracker

Recorded **Feed email glimpse & self-contained `/api/feed-email`** (`feed-email-glimpse`, permanent doc at [feed-email-glimpse.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/feed-email-glimpse.md)) and the three 2026-11-14 features (**Guest leaderboard table**, **No auto tour on a first mobile visit**, and **Magic-link resend message**) on [[projects/finfluencer-tracker]], [[overview]], and [[index]].
- Feed digest emails deduplicate visible new picks across subscribed feeds, group and rank stocks by voice count → max effective stars → newest `signal_date`, cap at 5 stock cards without thesis blurbs while keeping all `N` picks in `plan.picks` / `feed_email_send_picks`, render `logo-email-2x.png` + `#FF5252` dot, list every active email-enabled feed with `matched_count` including quiet `0 stock-picks` feeds and distinct multi-feed overlap notes, and route visible footer settings links to `/settings#feeds` while preserving RFC 8058 `List-Unsubscribe`.
- `/api/feed-email.ts` is self-contained inside `api/`'s CommonJS boundary (`api/package.json` `"type": "commonjs"`) with `l=ticker&sym=<SYM>` redirects to `/signals?ticker=<SYM>`, eliminating cross-boundary ESM bundling failures on Vercel while locking Web Crypto HMAC parity with `shared/feedEmailToken.ts` via `api/feed-email.test.ts`.
- Deployed on `development` `wijbxckoiuzxjjxcgjbr` + Vercel preview; production promotion pending owner deployment checklist.


## [2026-11-17] wrapup | ai-factory | Antigravity Gemini 4 & Orchestrator models

Wrapped `antigravity-gemini4-models` (`80274fe`, `c2aa0bd`, `00c093d`, `b1bde2f`, `b732268`, `8996720` on `main`):
- Added `"no_review": true` (`gemini-pro-orchestrator` *Orchestrator (Carbon)* as Antigravity `implement_standard` while excluded from `critic`/`reviewer`), fallback effort-suffix lookup (`-low`, `-medium`, `-high`, `-xhigh`, `-fast`) in `scripts/resolve_model.py`, and retired `gemini-3.8-flash` in favor of `gemini-4-hydrogen-medium` (including `scripts/doctor.py --probe antigravity`).
- Registered *Orchestrator (Argon)* and `gpt-oss-120b` (`author_only: true`) plus `claude-sonnet-5-5-medium` on `antigravity`, recognizing all 19 active Antigravity IDs (`agy -p` live probe passed for Hydrogen and Orchestrator (Carbon); `247` unit tests OK) and documenting Antigravity model choice and shared quota pools in `docs/user-guide.md`.
- Permanent page `docs/architecture/features/antigravity-gemini4-models.md` added, `WIKI.md` updated, and temporary `docs/features/antigravity-gemini4-models/` folder deleted after confirmation.
Updated [[projects/ai-factory]], [[concepts/spec-driven-development]], [[overview]], and [[index]].

## [2026-11-17] sync | finfluencer-tracker

Recorded **Feeds management** (`feeds-management`, permanent doc at [feeds-management.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/feeds-management.md)) across [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[overview]], and [[index]]:
- Settings → Feeds (`/settings#feeds`) adds `+ New feed` (free-limit `feeds:limit` paywall redirect + helper line on Spectator, 10-feed disable on Trader) and `View in Picks` (`/signals?feed=<id>&stars=any`, `state: { fromFeedNavigation: true }`) on active feeds only.
- `FeedEditor` upgrades Who and What inputs into inline browsable pickers backed by `public.feed_picker_counts()` (`20261116120000_feeds_management_rpcs.sql`, 51.5 ms warm / 132.9 ms cold on development; visible + locked Spectator counts and caller-visible `latest_visible_date` with `All`/`Shows`/`People` filters and fresh-first grouping), expands `public.preview_feed` to a 50-row scrollable preview with context-aware overflow copy and an exit-aware star-filter widening hint, and adds `Create and view picks` / `Save and view picks` outside `/signals` with GA4 parameter `then: 'stay' | 'view_picks'`.
- Arriving on `/signals` with `state.fromFeedNavigation` suppresses the initial `"Save as my default"` prompt without mutating `user_profiles.default_star_filter`.
- Deployed on `development` (`wijbxckoiuzxjjxcgjbr` + Vercel preview); migration `20261116120000` applied and verified read-only on production `pyeoksniycdtmjvokaqp` (`2026-11-17`), with GA4 `then` dimension registration and `development` → `main` promotion remaining.

## [2026-11-18] sync | finfluencer-tracker

Synced production promotions (`PR #136` `083fa36`, `PR #137` `2170062`, `PR #140` `f734941`, `PR #141` `d3556f9` recorded in `docs/ops/production-deploys.md`) and post-wrapup updates on [[projects/finfluencer-tracker]], [[overview]], and [[index]]:
- Marked **Feeds management** and **Feed email glimpse** live on production (`https://finfluencers.trade`, `PR #137` `2170062` + `send-feed-email` v3), updated `FeedsSettings` free-limit behavior (`1a65f38`: `+ New feed` locked in place at 1 feed on Spectator with `Upgrade to Trader` link firing `paywall_cta_click` `feeds:limit`), and noted `20261118090000_tighten_email_health_and_sync_alarms` applied on both ledgers (`click_rate_28d` gated on `>= 50` non-internal sends; `pre_digest_sync_late` cleared by same-date or newer clean `sync_runs`).


## [2026-11-18] sync | finfluencer-tracker

Updated [[projects/finfluencer-tracker]] for GA4 custom dimension **Feed save next step** (`Event` scope, parameter `then`, registered 2026-11-17) and the `send-feed-email` production template update (`741180e`, deployed 2026-11-18 to `pyeoksniycdtmjvokaqp`: adds the `1★–5★ Prediction Score` explanation above stock cards and removes the multi-feed overlap footer note).

## [2026-11-19] sync | finfluencer-tracker

Synced `finfluencer-tracker` `development` at `bd3ce6e` (changes since `e92a2eb`) into [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[overview]] and [[index]]:
- New wrapup **Add to feed from leaderboard rows** (`docs/architecture/features/leaderboard-add-to-feed.md`): signed-in row button after the name on `/leaderboard`, `/shows`, under-the-radar open rows and `/leaderboard/sectors` (both views); static `LeaderboardFeedSlot` + lazy `LeaderboardFeedLayer` after real rows; one modal popover per page outside the table; guests load no feed code and make no `get_my_feeds` call; GA4 `entry_point` `E9`–`E12`. On `development`, not yet on production.
- Two decisions added: row control reverses the feeds v1 "no row control" rule (lazy, guests load nothing; modal popover cost accepted for keyboard Undo); feeds use `ListPlus` / `ListChecks`, never a star.
- Noted the docs correction that Karen Finerman, not Tom Lee, is the third free featured finfluencer (no vault page named either).

## [2026-11-19] sync | finfluencer-tracker

Synced the under-the-radar pickers wrap-up (`cd1d654` on `development`, live since 2026-10-13) into [[concepts/under-the-radar-pickers]], [[projects/finfluencer-tracker]], [[projects/gor_dagster]], [[products/finfluencer-trade]], [[overview]] and [[index]]. Guests see rank 1. Any signed-in account sees the full list. The 30-day read measured badge click-through at 1 of 202 profile views and row opens at 4.0% of page views against 12.4% on `/leaderboard`.

## [2026-11-19] wrapup | botastico-api | GPT-5.1 retirement and gpt-6-luna rollout

Wrapped `gpt-5-1-retirement` (`20f09d1` on `main`, live on Cloud Run `botastico-api-production-west1-00089-tbp` and `botastico-api-staging-west1-00101-ztv`):
- Added `gpt-6-luna` (`MAX_TOKENS: 16384`, `IA_CREDITS: 1` from \$0.10 input / \$0.50 output per 1M tokens, OpenAI vision capability matching `gpt-5.4-mini`) with `_build_openai_streaming_params` / `_build_openai_non_streaming_params` sending `max_completion_tokens` and `reasoning_effort='none'` without `verbosity` (`tools` + `tool_choice='auto'` on non-streaming only) plus `_LazyTokenHelper`.
- Deleted 18 churned DAO (`17JMLFaZfInEkuz0clD5`) agents, migrated all live customer agents (`19` staging, `49` production) and Firestore subscription plans (`4` staging, `7` production) to `gpt-6-luna` (`0` live agents off `gpt-6-luna`, `0` plans pending), and verified live chats on Botastico (`qvoGbMp5esOw4fF7qMGs`), Opiq (`kK458rkp8gIdEGli7o3a`), and Blurby (`5WshrgGYUWp6fCkxoXtP`).
- Removed `gpt-5.1`, `gpt-5.4-nano`, `gpt-5-nano`, `gpt-5-mini`, `claude-3-haiku-20240307`, `claude-3-5-haiku-20241022`, and `claude-3-7-sonnet-20250219` from `SUPPORTED_MODELS`, `MAX_TOKENS`, and `IA_CREDITS` (and `gpt-5-mini` from `IMAGE_MODEL_CAPABILITIES` and portal vision lists); updated `botastico-portal` to treat `gpt-6-luna` as temperature-free (`isGpt5Model`) and require `chat_image_attachments_enabled === true` in `/api/chatapps/[chatAppId]/attachments`.
- Permanent page `docs/architecture/features/gpt-5-1-retirement.md` added, `WIKI.md` updated, and `docs/features/gpt-5-1-retirement/` plus five completed one-time migration scripts (`migrate_gpt51_agents.py`, `migrate_deprecated_openai_models.py`, `migrate_deprecated_claude_models.py`, `migrate_gpt5_nano_mini_agents.py`, `audit_retired_claude_agents.py`) deleted via `/cleanup`.
Updated [[projects/botastico-api]], [[projects/botastico-portal]], [[products/botastico]], [[overview]], and [[index]].


## [2026-11-21] sync | finfluencer-tracker

Synced `finfluencer-tracker` `development` (`181948a` vs `bd3ce6e`) from `WIKI.md` and `docs/architecture/features/{shows-leaderboard-counts,search-console-pull,backtest-signup-source}.md` into [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[concepts/information-ratio]], [[overview]], and [[index]]:
- **Shows and finfluencer leaderboard completed-picks horizon counts and floors (`shows-leaderboard-counts`, wrapped 2026-11-21):** `/shows` and the landing `ShowsTeaserSection` now filter and display `show_combined_performance_public.signal_count >= 100` (`MIN_COMPLETED_SHOW_PICKS = 100` via dependency-free `src/config/showLeaderboard.ts`, keeping `showLeaderboardFromShell.ts` free of runtime imports from `useShowLeaderboard.ts` so closed `vi.mock` test factories stay intact, and retaining masked single-paid-panelist show rows with `ann_alpha: null`). `/leaderboard` (`fetchLeaderboardData`) now enforces `MIN_COMPLETED_LEADERBOARD_PICKS = IR_MIN_PICKS = 20` on `finfluencer_combined_performance[_public].signal_count`, excluding sub-20 horizon samples (such as *Ivana Delevska* `14` and *John Stephenson* `8` at `6M` with `—` Information Ratio). Inline shell prefetch URLs stay unchanged (`2,998 / 3,072` bytes). Added architecture decision row and updated [[concepts/information-ratio]] (unlocked `—` on `/leaderboard` now only occurs when `>= 20` total completed picks have `< 20` kept picks after deduplication).
- **Search Console pull (`search-console-pull`, added 2026-11-20):** Monday `01:00` UTC workflow (`.github/workflows/pull-search-console.yml`, `scripts/pull-search-console.mjs`) writes `marketing/growth-loop/search-console/{latest.csv,latest.json,snapshots/<endDate>.json}` on `development` (`totals` quoted directly; awaits `GSC_SERVICE_ACCOUNT_JSON` secret).
- **Backtest sign-up source (`backtest-signup-source`, wrapped 2026-11-19):** guest `/backtest` explainer carries `signup_source: '/backtest'` and `page_location` through `ml_ssrc`/OAuth into `sign_up`, `feed_created`, and `backtest_run` for 28 days (`BACKTEST_ROLLOUT` stays `'internal'`).

## [2026-11-21] sync | gor_dagster

Synced `gor_dagster` `staging` (`d0d3c8b3` wrapup) from [WIKI.md](file:///Users/andreskull/gor_dagster/WIKI.md) and [backtest-price-fixes.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/backtest-price-fixes.md) (plus prior `instrument-identity-and-price-integrity` and `elevenlabs-scribe-v3-evaluation` / `batch-integration` retirement entries from `WIKI.md`) into [[projects/gor_dagster]], [[products/finfluencer-trade]], [[wiki/overview]], and [[index]]:
- **Backtest price fixes (`backtest-price-fixes`, wrapped 2026-11-21):** `build_mat_instrument_daily_prices_sql` (`gor_dagster/assets/backtest_price_sync.py`) keeps `cal` (`>= 2018-12-01`) future-capable for 126-session open holds while bounding `projection_cal` (`2018-01-01`..`MAX(SPY.trade_date)`) before `LAG(adj_close)` (`adj_open = adj_close`, `open_ret = 0.0` on off-calendar carry-forwards) so weekend `.CC` crypto moves and US-holiday foreign moves compound properly and non-calendar rows are pruned. Purged 3 OTC single-day spike bars (`SICPQ` `2023-05-05`, `HRBR` `2025-01-10` & `2025-01-17` via `scripts/manifests/foreign_bar_ranges.yaml`, `executed: '2026-11-21'`) and fixed 2 `HRBR` `0.0101` stub opens (`2025-04-09` -> `0.35`, `2025-04-23` -> `0.40`), cutting *The Compound and Friends*' max drawdown from `-79.7%` to `-28.7%` on production (`base_version = 17`; `49,127` upserted, `4,565` pruned; `check-backtest-prices.ts prod` `PASSED` across `42,354` picks and `1,564,190` pairs). Added `check_backtest_price_spikes` (`>= 10x` guard) with Option A step-16 holdback (`SupabaseSyncConfig.backtest_prices_ok = False`, `SKIPPED_SPIKE_GUARD`), `scripts/clear_stale_backtest_snapshots.py`, and `scripts/verify_backtest_price_fixes.py` (with `_is_missing_table_on_target` HTTP `404` handling while `backtest_user_runs` is pending on production).
- **Instrument identity and price integrity (wrapped 2026-11-13) & active-folder cleanup:** Recorded `v_ticker_tenancy` (migrations `022`–`026`), isolated `market_sync` without `gap_fill_price_history`, `spinoff_events.yaml`, point-in-time `vix_at_signal`, `choose_listing`, and blocking `consolidate_sync_tables` integrity checks; moved `backtest-price-fixes/`, `instrument-identity-and-price-integrity/`, and `elevenlabs-scribe-v3-evaluation/` to wrapped, marked `batch-integration/` sensor retired, and listed `closing-bell-ingestion/` and `show-entry-timing/` as in progress.


## [2026-11-21] sync | rattaproff

Synced `rattaproff` (`e11ad8f` on `main`, wrapup `00de043` on `feat/woo-sync-comparison-and-draft-indexing`) from [WIKI.md](file:///Users/andreskull/rattaproff/WIKI.md), [gsheet-slim-migration.md](file:///Users/andreskull/rattaproff/docs/architecture/features/gsheet-slim-migration.md), and [woo-sync-comparison-and-draft-indexing.md](file:///Users/andreskull/rattaproff/docs/architecture/features/woo-sync-comparison-and-draft-indexing.md) into [[projects/rattaproff]], [[products/rattaproff]], [[concepts/gsheet-ground-truth-sync]], [[overview]], and [[index]]:
- **Slim Google Sheet migration (wrapped 2026-11-21):** Moved off the locked 118-column `Rattaproff Products` spreadsheet (`1AGIUKToNIKJqIyQ5mUh-0bP3oKg1_Wlmqfnwmr-Kkiw`, `97,375,487` bytes, renamed `Rattaproff Products -- Old (do not use anymore)`) onto a 65-column `Sheet1` (`SHEET1_COLUMNS`, `1tWrtr3hSpwW-jgf-KBVm8oaWMF0ax9-FfC2uJrwXNHU` via `RATTAPROFF_GSHEET_ID`, `RAW` values-only chunked writes, `SHEET1_TEXT_DTYPES` for GCS backups, rebuilt `et_de_fixed_categories`, `category_helper(dont change)` and `categories` pivot/19-`VLOOKUP` tabs, `78 MiB` / `81,788,928`-byte size cap, `custom_packageunit` numeric sanitization in `suppliers.py`). Permalinks moved strictly to Cloud SQL, and unused automated-translation code was purged (`tests/test_legacy_purge.py`).
- **Woo sync comparison and draft indexing (wrapped 2026-11-21):** Added canonical HTML/entity/typography/apostrophe normalization across `sheet_utils.py`, `process.py`, and `Woo.get_category_id_by_name` (`normalize_name`, `normalize_description`, `normalize_category_hierarchy`, `normalize_category_segment`), immediate Cloud SQL & category-cache write-through on `POST`/`PUT`/`create_category` (`Woo._record_add_product_success`, `Woo.update_product`, gallery-safe `upsert_product`), draft redirect probe suppression (`Woo._effective_is_draft`, `resolve_draft=False`) paired with post-`PUT` `last_updated_permalink` indexing capture, bounded Cyrillic slug retries on `400 db_insert_error` (`_build_bounded_category_slug` <= 160 encoded chars + `-{parent_id}`), non-JSON HTML `404` retries in `Woo._make_request`, and the read-only `scripts/verify_woo_text_comparison.py` diagnostic.
- **2026-11-21 live verification:** Nightly robot run on `rattaproff-robot-vm` (`2097226301687258450`, deployed from `e11ad8f`) completed in `26,649 s` (`444.2 m`, down from `154,296 s` / ~43h) with `New: 2,596, Updated: 5,022, Deleted: 260` (Grand Total `7,878`), `40,986` rows written to `Sheet1`, all 4 `velosklad_bg` duplicate Cyrillic categories retried cleanly (`201`), `cykelpoint_dk` transient HTML `404` recovered on attempt 3 (`200`), `992` `URL_UPDATED` events & `0` draft warnings (`8` live `bicinegozio.it` URLs skipped on `Exceeded 30 redirects`), and `7/7` post-run stores converging to `db_after=(0,0,0)` / `live_after=(0,0,0)` in `scripts/verify_woo_text_comparison.py` (`total_eliminated=66`).

## [2026-11-23] sync | gor_dagster

Synced `gor_dagster` `staging` (`157915c4` wrapup + `f7b797da` script cleanup) from [WIKI.md](file:///Users/andreskull/gor_dagster/WIKI.md) and [show-entry-timing.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/show-entry-timing.md) into [[projects/gor_dagster]], [[products/finfluencer-trade]], [[concepts/signal-performance]], [[wiki/overview]], and [[index]]:
- **Show entry timing (`show-entry-timing`, wrapped 2026-11-21):** Switched *CNBC Halftime Report* and *The Morning Filter* (`09:00:00`–`09:45:00` ET) from `same_day_close` to `next_market_open` across `gor_dagster/configs/source_timing_config.py`, `docs/operations/signal-timing-and-source-config.md`, and `dagster_prod.ContentSourceTimingConfig`, aligning all 18 shows on next-trading-day open (`adj_open`) entry. Hardened `scripts/seed_content_source_timing_config.py` (`--dry-run`/`--execute` + parameterized BigQuery DML) and `scripts/repair_signal_performance.py` (`--reason` filtering validated by `VALID_REASONS`); deleted `111,679` `SignalPerformance` / `71,835` `SignalPerformance_pruned` rows (`--reason entry_date_moved`), recomputed `111,383` full / `71,801` pruned rows, rebuilt `SignalSequence` (`prune_signals`) and all 17 `mat_*` tables, and synced development (`base_version = 12`) and production (`base_version = 21`) Supabase. Added `scripts/reset_timing_backtest_snapshots.py` and `scripts/verify_show_entry_timing.py` (`check-backtest-prices.ts prod` `PASSED` across `42,320` picks / `1,564,151` pairs; Joe Terranova prod `backtest_compute` `+235.1%` -> `+192.52%` vs S&P 500 `+209.31%`, unblocking `feed-backtest` `L24` and `feeds-backtest-launch` `1.17`). Moved `show-entry-timing/` from active to wrapped (leaving `closing-bell-ingestion/` as the remaining active `docs/features/` folder) and noted `f7b797da` one-off script cleanup (`42` tracked script deletions).

## [2026-11-23] sync | finfluencer-tracker

Synced `finfluencer-tracker` `development` (`6f0aa7a` vs `181948a`) from [signed-out-qa-findings-fix.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/signed-out-qa-findings-fix.md), [showcase-snapshot.md](file:///Users/andreskull/finfluencer-tracker/docs/ops/showcase-snapshot.md), and [customer-list-ad-audiences.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/customer-list-ad-audiences.md) into [[projects/finfluencer-tracker]] and [[index]]:
- **Showcase snapshot guard update (`fa9c004`, `6f0aa7a` on `development`):** Replaced the flat 5 percentage-point S&P 500 cumulative-endpoint limit in `scripts/build-landing-showcase.ts` (which equalled ~1.48% weekly index movement on the `2017-10-31` 3.37x base and refused the real Nov 13–20, 2026 `-8.56%` selloff) with a two-part relative guard while `startDate` is unchanged: `<= 2%` relative history drift on the prior `asOf` date and `<= 20%` relative index move over the new period. Updated `docs/ops/showcase-snapshot.md` and `docs/architecture/features/signed-out-qa-findings-fix.md`, and refreshed `landingShowcase.json` and `compareShowcase.json` to `asOf: 2026-11-20` via `refresh-showcase-snapshots.yml`.
- **Customer list weekly refresh (`e86148d`):** Recorded 2026-11-23 Monday Customer Match export (`572` rows exported, Google upload `ok`, Reddit `skipped-parked`).

## [2026-11-24] sync | finfluencer-tracker

Synced `finfluencer-tracker` after PR `#148` (`65fe4af`, merged `2026-11-24 11:51` Europe/Tallinn onto `main` and verified live on `https://finfluencers.trade`) from [WIKI.md](file:///Users/andreskull/finfluencer-tracker/WIKI.md), [production-deploys.md](file:///Users/andreskull/finfluencer-tracker/docs/ops/production-deploys.md), [guest-leaderboard-table.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/guest-leaderboard-table.md), and [README.md](file:///Users/andreskull/finfluencer-tracker/supabase/migrations/README.md) into [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[wiki/overview]], and [[index]]:
- **PR `#148` (`65fe4af`) production promotion:** Marked `shows-leaderboard-counts` (`100+` shows, `20+` finfluencers) and `leaderboard-add-to-feed` (`ListPlus`/`ListChecks` row controls, `E9`–`E12`) as live on production (`https://finfluencers.trade`), alongside `2026-11-20` showcase snapshots (`6f0aa7a`), Monday Search Console pull workflow (`01d1346`), `ProfileSummaryJsonLd` (`82f7b0a`), consent-gated Meta pixel (`d740d13`), and Stage-1 internal Backtests browser & curve parity (`ca492cd`, Cloud Run `backtest-calc-prod` `:ca492cd`, `stripe-webhook` v24, `send-feed-email` v5; `BACKTEST_ROLLOUT` and `FEED_EMAIL_ROLLOUT` stay `'internal'`).
- **Guest leaderboard `<Lock />` popovers (`76f3e87`):** Updated `guest-leaderboard-table` summary to note clickable `<Lock />` signup popovers (`paywall_cta_click` `leaderboard:main`) replacing `—` on guest-masked non-free `/leaderboard` cells once auth settles, while Spectator leaderboard rows keep `ListPlus` add-to-feed icons.
- **Supabase ledgers level (`53/53`):** Recorded `20261119120000_backtest_and_feed_ux` and `20261123200000_backtest_curve_empty_weeks` applied across both development (`wijbxckoiuzxjjxcgjbr`) and production (`pyeoksniycdtmjvokaqp`).

## [2026-11-27] sync | botastico-portal

Synced `botastico-portal` (`c3be4d1` wrapup on `development`, features promoted to `main` on `https://www.botasti.co`) from [WIKI.md](file:///Users/andreskull/botastico-portal/WIKI.md), [public-processing-disclosure.md](file:///Users/andreskull/botastico-portal/docs/architecture/features/public-processing-disclosure.md), and [2026-11-justdigi-reply.pdf](file:///Users/andreskull/botastico-portal/docs/compliance/2026-11-justdigi-reply.pdf) into [[projects/botastico-portal]], [[projects/botastico-api]], [[products/botastico]], [[wiki/overview]], and [[index]]:
- **Public processing disclosure (wrapped 2026-11-27):** Updated `Hero.jsx`, `Features.jsx`, `FilesForm.jsx`, `/privacy-policy`, `/security`, `/data-processing-agreement` (including Annex A 10 providers with OpenAI, Anthropic, LlamaIndex, Firebase, Stripe, Google email, Slack; EU storage + US SCC/DPF safeguards), and `/terms-of-service` under unified `LegalPageLayout`; archived the 7-page Estonian authority reply PDF (`docs/compliance/2026-11-justdigi-reply.pdf`, disclosing the July 2026 SSL outage separately from `/security`); added `cypress/e2e/public_disclosures.cy.js`; verified live production Opiq chatapps (`fM325pvNJkWuZvyHsOwZ` & `QcqgS69lpYZUJE4mRYRV`) and updated all 8 sources on the live `botasti.co` chat agent (`qvoGbMp5esOw4fF7qMGs`).
- **Cross-project (`botastico-api`):** Recorded `roles/storage.objectUser` granted on `gs://botastico-customers-data` (project `botastico`) to `serviceAccount:261922508509-compute@developer.gserviceaccount.com` (production `file-processor` in `botastico-eu-west3`), resolving HTTP `403` async KB file-ingestion failures.

## [2026-12-01] wrapup | gor_dagster | Closing Bell ingestion

Closing Bell wrapped. Permanent doc `docs/architecture/features/closing-bell-ingestion.md`. 18th `podcast_rss` source. Pattern 1. 2,500/2,500 downloaded on 2026-11-13. Directory `closing-bell` links to `/show/closing-bell`. America's Deficit Reckoning did not repeat Fast Money's Daniel Ivascyn / TLT. No dedupe follow-up. The 60-minute ingest target was missed on the second weekday. Temp `docs/features/closing-bell-ingestion/` is removed in the gor_dagster wrap-up commit. Updated [[projects/gor_dagster]], [[projects/gor-blog]], [[products/finfluencer-trade]], [[overview]], [[index]], and [[concepts/onboarding-new-podcast-source]].

## [2026-12-03] sync | finfluencer-tracker

Synced `finfluencer-tracker` `development` (`30fe757`) from [WIKI.md](file:///Users/andreskull/finfluencer-tracker/WIKI.md) and [meta-pixel.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/meta-pixel.md) into [[projects/finfluencer-tracker]], [[concepts/meta-pixel]], [[products/finfluencer-trade]], [[synthesis/gtm-growth]], [[wiki/overview]], and [[index]]:
- **Meta pixel wrapped 2026-12-03:** `CompleteRegistration` on `https://finfluencers.trade`, pixel `1560676719158810`, same advertising gate as Reddit and X, no Conversions API, no ad account or spend. A preview host does not load the pixel. The check did not observe `CompleteRegistration`, and Meta Events Manager was not opened. The temporary feature folder is gone.
- **GTM queue:** engaged-user nurture is dropped (Andres, 2026-12-03). Meta ads still need an account, a budget, and Andres's OK before any spend.

## [2026-12-04] sync | ai-factory

Synced `ai-factory` `main` (`9c827b1`) from [WIKI.md](file:///Users/andreskull/ai-factory/WIKI.md), [models.json](file:///Users/andreskull/ai-factory/config/models.json), [decisions.md](file:///Users/andreskull/ai-factory/docs/decisions.md), [user-guide.md](file:///Users/andreskull/ai-factory/docs/user-guide.md), and [AGENTS.md](file:///Users/andreskull/ai-factory/AGENTS.md) into [[projects/ai-factory]], [[concepts/spec-driven-development]], [[wiki/overview]], and [[index]]:
- **Antigravity `1.5.23` model roster:** Verified and added `gemini-4-neon` (`strong`, `gemini-4-neon-medium`) ahead of `gemini-4-carbon` and `gemini-pro-orchestrator-neon` (`standard`, `no_review: true`) ahead of `gemini-pro-orchestrator`, retired Antigravity `gemini-4-argon` (kept on `cursor`) and `gpt-oss-120b`, and fixed `test_phase.py` exact first-line launcher report matching + `no_review`/`author_only` filtering (`252` unit tests OK).
- **Permission-friendly commands & launcher `--log`:** Added `--log <file>` to `scripts/launch_agent.py`, marked factory CLI scripts executable (`chmod +x`), added `## Permission-friendly commands` to `AGENTS.md` (canonical workspace-root commands without chaining, redirections, or `-C`/virtualenv wrappers), and documented Antigravity Global Permissions cleanup in `docs/user-guide.md`.

## [2026-12-06] sync | finfluencer-tracker

Synced `finfluencer-tracker` `development` (`b16a94b` wrapup for `feed-activation`; `9caae26` wrapup for `leaderboard-portfolio-alpha`) from [WIKI.md](file:///Users/andreskull/finfluencer-tracker/WIKI.md), [feed-activation.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/feed-activation.md), and [leaderboard-portfolio-alpha.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/leaderboard-portfolio-alpha.md) into [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[concepts/under-the-radar-pickers]], [[concepts/information-ratio]], [[wiki/overview]], and [[index]]:
- **Feed activation (wrapped 2026-12-06):** PR `#151` (`22bbd92`) + post-merge `send-feed-email` / `APP_BASE_URL=https://finfluencers.trade` fixes (`59e43d0`, `c630b8b`, production edge function deployed): 3-step `FeedSetupTour` (`FeedDialogHost`), guest `FeedTourSignInPrompt`, `FeedStarterCard` on `/signals` and lazy `/leaderboard`, 6-arg `save_feed(..., p_clear_user_pause)`, and paced one-time `mode=sample` weekly digest (`feed_sample_email_sends`, `feed_sample_email_plan`, `14:30 UTC` `pg_cron`, `LEAST(cap, 65 - used_today, allowed_today)`, reserve subtraction in `feed_email_budget` and `email_alarm_events`) explaining `1–5★` Prediction Scores and free custom feeds.
- **Leaderboard portfolio alpha (wrapped 2026-12-03):** PR `#149` (`4319275`), cross-repo `gor_dagster` `c4a596c2`, `backtest-calc-prod` `b3e2482`, and `gor-blog` `8fa2154`/`4ad9207` on `development`: daily equal-weight portfolio measure across `3M`/`6M`/`1Y` (`avg_pick_edge` + exact benchmarked `avg_selection_edge`/`avg_allocation_edge`, `fmtGapPp` in `pp`), evidence thresholds (`>= 20` stocks, `>= 50%` invested, `U <= 7.5 pp`, or `12 pp` on feeds with `±` range), `1W`/`1M` and filtered slices omitting alpha/return/IR, shared 43-case SHA-256 fixture across `gor_dagster` NumPy and `backtest-calc` `method: 2` TS (`resilientStore.ts`) with daily `0.1 pp` parity (`alpha_mismatch` ERROR), and migrations `20261126120000`–`20261203120000` retiring per-pick `mat_finfluencer_under_radar_ranking` and per-pick `information_ratio` in favor of `mat_finfluencer_under_radar_portfolio` / `pf_information_ratio`.

## [2026-12-06] sync | gor_dagster, gor-blog

Synced cross-repo `leaderboard-portfolio-alpha` updates from [leaderboard-portfolio-alpha.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/leaderboard-portfolio-alpha.md) into [[projects/gor_dagster]], [[projects/gor-blog]], and [[index]]:
- **`gor_dagster` (`c4a596c2` live in prod):** Added step `13c` pure-NumPy portfolio consolidator (`utils/portfolio_alpha.py`, `assets/portfolio_performance.py`, `daily_returns_sql()`, `under_radar_pick_flags()`, halving guard, shared 43-case SHA-256 fixture `tests/fixtures/portfolio-alpha.json`), Supabase sync mappings (`portfolio_performance`, `portfolio_yearly`, `mat_finfluencer_combined_performance` `pf_*`, `mat_finfluencer_under_radar_portfolio`), `backtest_alarm.py` `alpha_mismatch` ERROR escalation (`0.1 pp`), `AAOX.US` split repair (`175` bars), outreach/ads migration to `pf_alpha` in `pp`, and retirement of legacy annualised per-pick tables/columns (verified Dagster sync run `3591cdb2-90ae-48c5-8b51-29dd4442f84a`).
- **`gor-blog` (`development` `8fa2154`, `4ad9207`):** Updated 7 live guide posts under `docs/blog/posts/` to portfolio alpha / `pp` / average pick edge copy and date-stamped 3 snapshot posts (SSRN posts unchanged; `npm test && npm run build` exit `0`), awaiting owner promotion to `main`.

## [2026-12-06] sync | gor_dagster

Synced `gor_dagster` `staging` (`cramer-strategy`, wrapped `2026-12-06`) from [WIKI.md](file:///Users/andreskull/gor_dagster/WIKI.md) and [cramer-strategy.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/cramer-strategy.md) into [[projects/gor_dagster]], [[products/finfluencer-trade]], [[wiki/overview]], and [[index]]:
- **Cramer strategy (wrapped 2026-12-06):** Read-only 20-slot portfolio simulator (`gor_dagster/utils/cramer_strategy.py`), interactive HTML backtest diary generator (`gor_dagster/utils/cramer_strategy_report.py`), `SELECT`/`WITH` + `logs/`-only CLI runner (`scripts/run_cramer_strategy.py`), and `48` offline unit tests (`tests/test_cramer_strategy.py`) for Jim Cramer's 6-month `5★`-scored long calls (`adj_open` broadcast exits, `5★`-latest extension rule, opening `figi_id` pinning, 5-session missing-price `delisted` fallback). Selected live strategy candidate: **Information Technology + Communication Services, `hold / quarterly / extended`** (`2019-01-02` → `2026-12-04`, 1,993 settled sessions: `$66,961.58` ending value, `27.18%` CAGR vs SPY `16.14%` & QQQ `20.74%`, `18/20` names held, `197/197` extensions `5★`, Max DD `-50.17%`, Sharpe `0.766`); live fact sheet & frozen score snapshots follow under `cramer-live-strategy` in `finfluencer-tracker`.


## [2026-12-06] sync | finfluencer-tracker

Synced `finfluencer-tracker` `development` (`e18d077` wrapup for `feeds`, `14d8119` wrapup for `feed-backtest`, and `backtest-and-feed-ux` `65fe4af`) from [WIKI.md](file:///Users/andreskull/finfluencer-tracker/WIKI.md), [feeds.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/feeds.md), [feed-backtest.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/feed-backtest.md), and [backtest-and-feed-ux.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/backtest-and-feed-ux.md) into [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[wiki/overview]], and [[index]]:
- **Feeds and feed digest emails (`feeds`, wrapped & fully live 2026-12-06):** `e18d077` on `development`; Stage 2 UI/SQL live `2026-12-03` (`b07f7bf` + `20261203140000`), `FEED_EMAIL_AUDIENCE` cut over from `cohort:25` to `all` on production `pyeoksniycdtmjvokaqp` (`2026-12-06T07:19:44Z`). Indexed relational rule matching (`pick_feed_conditions` / `feed_rule_matches`), tier entitlements & transition trigger guards (`feeds.tier_transition`), Resend batching (`422`/`409` guards), 14-day `feed_email_send_picks` dedupe, signed HMAC `/api/feed-email` & `/email/feeds` actions, engagement cadence step-down/recovery, Svix webhook pauses, and `gor_dagster` cross-project hooks (`pre_digest_supabase_sync_schedule` `10 6 * * *` ET, `sync_runs`, `trading_calendar`, Pipeline Dashboard `/email`, and `email_alarm_sensor`).
- **Feed backtest (`feed-backtest`, wrapped 2026-12-06):** `14d8119` on `development`; historical equal-weight portfolio backtests from `2019-01-01` via async Cloud Run `services/backtest-calc` (`pg_net`/Vault dispatch, `151–224 ms`), hand-written SVG chart keeping Recharts lazy, `BacktestWatcher`, rolling 24h `40`-run quota + `backtest_flag_accounts()`, and `gor_dagster` cross-project hooks (step `15c` per-`(figi, month)` incremental `mat_instrument_daily_prices` upload & `backtest_alarm_sensor`). Stage 1 live since `2026-11-18`; Stage 2 (`5741e81`) and Stage 3 rollout cleanup (`7f2d297`..`8c854ae`, migration `20261206120000_feed_backtest_stage3_drop_audience.sql` applied on production `2026-12-06` with `8/9` `check-backtest-production.ts prod` checks passing and `backtest_price_coverage` timing out on slice `0/16`) awaiting `development` → `main` promotion.
- **Backtests browser, feed UX, Spectator entity gating, and 7-band curve parity (`backtest-and-feed-ux`, wrapped & live 2026-11-24):** PR `#148` (`65fe4af`), migrations `20261119120000` & `20261123200000`, `backtest-calc-prod` `:ca492cd`, `stripe-webhook` v24, and `send-feed-email` v5 — persistent `/backtest` `backtest_user_runs` browser with zero-quota `STABLE` `backtest_open_run`, 1-click `My feed`, inline `rename_feed`, up-front Spectator `Trader` locks + `is_saved` migration (`downgrade_notice_seen_at`), `postgres@3.4.5` OID `700`/`701` `NULL`/finite parser, and 7-band `300+` / `1+`-held equity curves.


## [2026-12-06] sync | finfluencer-tracker

Synced live `feed-backtest` Stage 2+3 rollout and production deploy log from [WIKI.md](file:///Users/andreskull/finfluencer-tracker/WIKI.md), [feed-backtest.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/feed-backtest.md), and [production-deploys.md](file:///Users/andreskull/finfluencer-tracker/docs/ops/production-deploys.md) into [[projects/finfluencer-tracker]], [[products/finfluencer-trade]], [[wiki/overview]], and [[index]]:
- **Feed backtest Stage 2 + Stage 3 live (`2026-12-06`):** Migration `20261206120000_feed_backtest_stage3_drop_audience.sql` applied on development (`wijbxckoiuzxjjxcgjbr`, `e2e/backtest.spec.ts` `9/9` Chromium with `74d347e`) and production (`pyeoksniycdtmjvokaqp`); `scripts/check-backtest-production.ts prod` passed `9/9` (`0.193%` missing held sessions); `development` promoted to `main` via PR `#153` (`cb9fe80`) and PR `#154` (`1fe0411`), serving `Backtest-CPbcSE3C.js` (`"See how a feed would have done"` / `"Create a free account"`, no Stage 1/2 gate).

## [2026-12-07] sync | rattaproff

Synced `rattaproff` `feat/woo-sync-comparison-and-draft-indexing` (`ecbbf0b`) from [WIKI.md](file:///Users/andreskull/rattaproff/WIKI.md) and [wheel-margin-and-image-refresh.md](file:///Users/andreskull/rattaproff/docs/architecture/features/wheel-margin-and-image-refresh.md) into [[projects/rattaproff]], [[products/rattaproff]], [[concepts/huf-eur-pipeline-pricing]], [[wiki/overview]], and [[index]]:
- **Wheel margin and supplier image refresh (wrapped 2026-12-07):**
  - Doubled `our_margin` (`2.0x`) for `Category Level 2` `Jooksud`/`Veljed` (fallback to 2nd `categories` segment only when `Category Level 2` is absent) in `suppliers.calculate_prices` (`DOUBLE_MARGIN_CATEGORY_LEVEL_2`, `get_category_margin_multipliers`) and shared `process._recompute_eur_with_category_margins` across ground-truth sheet recompute (`DEFAULT_HUF_EUR_RATE`) and per-site `_gsheet_for_domain`.
  - Added Velostar `merge_velostar_name2row` appending non-duplicate tokens (such as `NZR`) to Hungarian `description` without touching translated columns.
  - Added Cloud SQL `supplier_image_fingerprints` store (`SupplierImageFingerprint`, partial dialect-aware PostgreSQL/SQLite upsert, `get_product_image_presence` filtering empty galleries), direct `url_checker.py` response mode, `image_refresh.py` capped HEAD/GET (`50`) + Pillow 8x8 dhash (`<= 4`) photo replacement with BMP conversion (`convert_to_jpeg` + `publish_converted_jpeg` + `woo_sideload_url`), `2..N` gallery preservation, `global: True` secondary fan-out & pending retries, translation-review CSV/GCS output, `ENABLE_SUPPLIER_IMAGE_REFRESH` robot gating (default off while HU text tracking stays active via `process_data.last_hu_text_changes` → `batch_script.py` → `sync_sites_parallel`), `Dockerfile-robot` packaging (`COPY image_refresh.py .`), and manual CLI `scripts/baseline_supplier_images.py`.
  - Offline verification: `377 passed, 2 deselected` (`pytest`); live read-only 50-SKU Velostar dry run (`7,212` eligible / `262` Velostar) visually verified `12/12` true positives (`16000160` hub-motor → Bafang mid-drive, `20171052` Warrior → NZR at `dhash_dist=5`, `114370062` updated e-bike, 9 white-background scooter upgrades) and `0` false positives.

## [2026-12-08] sync | finfluencer-tracker, gor_dagster, gor-blog

- Synced `finfluencer-tracker` `landing-feeds-backtest-update` (wrapped & live `2026-12-07`, `d71ca1d` / `ac18420`, migration `20261207120000_landing_backtest_showcase.sql`), `gor_dagster` `mat_landing_backtest_showcase` sync (`68e21953`, live on `main`), and `gor-blog` portfolio-alpha promotion to `main` (`ad86147`, `2026-12-07`).
- Updated `wiki/projects/finfluencer-tracker.md`, `wiki/projects/gor_dagster.md`, `wiki/projects/gor-blog.md`, `wiki/products/finfluencer-trade.md`, `wiki/overview.md`, and `index.md`.

## [2026-12-08] sync | rattaproff

- Synced PR `#18` (`eb51670` merged to `main`, live-verified across 2 zero-error production runs on `rattaproff-robot-vm` with `ENABLE_SUPPLIER_IMAGE_REFRESH=true`: `1,101` 2x-margin products, `19,950` -> `732` Woo updates, `12 + 2 = 14` refreshed SKUs, `40,326` sheet rows) and follow-up `d6d8287` (`feat/woo-sync-comparison-and-draft-indexing`, awaiting merge & VM redeploy) fixing `get_product_image_presence` filtering of `wid`-bearing empty-`image_json` rows + primary cache backfill (`379 passed, 2 deselected`, `--cap 5` dry run `would_retry_pending=86`) from [wheel-margin-and-image-refresh.md](file:///Users/andreskull/rattaproff/docs/architecture/features/wheel-margin-and-image-refresh.md).
- Updated `wiki/projects/rattaproff.md`, `wiki/products/rattaproff.md`, `wiki/overview.md`, and `index.md`.

## [2026-12-15] sync | ai-factory

- Synced `ai-factory` commits since `2026-12-04`: `5506453` (Supabase CLI v3 `--yes` rule in `rules/stacks/supabase.md`), `4544991` (`launch_agent.py` warns instead of discarding isolated report on concurrent repo edits), and `dff7ff8` (five BigQuery query-cost/batching rules in `rules/stacks/bigquery.md`, `/review` stack-rule enforcement in `skills/review/SKILL.md`, and accepted ledger entry in `docs/ledger.md`).
- Updated `wiki/projects/ai-factory.md`, `wiki/overview.md`, and `index.md`.

## [2026-12-19] sync | gor_dagster

- Synced `pick-verification` wrapup (`75a6dd82`) and post-completion cleanups (`4e171dd9`, `f80c3ff6`) from [WIKI.md](file:///Users/andreskull/gor_dagster/WIKI.md) and [pick-verification.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/pick-verification.md).
- Created `wiki/concepts/pick-verification.md`; updated `wiki/projects/gor_dagster.md`, `wiki/concepts/actionable-signal.md`, `wiki/concepts/prediction-scores.md`, `wiki/products/finfluencer-trade.md`, `wiki/overview.md`, and `index.md`.

## [2026-12-30] sync | ai-factory

- Synced `ai-factory` commits since `2026-12-15`: the Claude Opus 5.6 and Sonnet 5.6 wrapup (`c207026`–`e249186`, [`claude-5-6-models.md`](file:///Users/andreskull/ai-factory/docs/architecture/features/claude-5-6-models.md)) and the Cursor review alternatives with verified-only automatic picks (`94964c4`–`5db2a3a`, 2026-12-21, from `docs/decisions.md` and `docs/user-guide.md`; that feature is not wrapped up yet).
- Updated `wiki/projects/ai-factory.md`, `wiki/concepts/spec-driven-development.md`, `wiki/overview.md`, and `index.md`.

## [2026-12-30] sync | ai-factory

- Synced the wrapup of the 2026-12-21 Cursor / Grok Build models feature (`08f210a`, [`cursor-grok-build-models.md`](file:///Users/andreskull/ai-factory/docs/architecture/features/cursor-grok-build-models.md)).
- Updated `wiki/projects/ai-factory.md` and `index.md`.
