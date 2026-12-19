---
type: project
title: "gor_dagster"
product: finfluencer-trade
project: gor_dagster
created: 2026-04-06
updated: 2026-12-19
tags: [pick-verification, cramer-strategy, portfolio-alpha, dagster, pipeline, bigquery, gcs, python, stt, llm, speaker-attribution, facts-extraction, supabase, prediction-scores, ml, linkedin, gemini, claude-haiku, podcast-rss, outreach, source-quote, google-ads]
---

# gor_dagster

The core backend of [[products/finfluencer-trade]]. A Dagster-orchestrated data pipeline that ingests financial influencer content (podcasts), transcribes it, attributes speakers, extracts financial predictions, and tracks signal performance over time.

## Product

[[products/finfluencer-trade]]

## Purpose and role

The data engine. Everything from RSS feed polling through to `ActionableSignal` creation runs here. The other finfluencer.trade repos (`gor-blog`, `finfluencer-tracker`) consume the structured data this pipeline produces. BigQuery is the single source of truth; Supabase is a read-replica synced via Dagster (`sync/sync_to_supabase` and related `mat_*` assets) for the app layer.

### Product and app planning (durable)

| Doc | Purpose |
|---|---|
| [MVP_MASTER_PLAN.md](file:///Users/andreskull/gor_dagster/docs/MVP_MASTER_PLAN.md) | Shipped **finfluencer-tracker** MVP — achievement spec |
| [INCR_01_MASTER_PLAN.md](file:///Users/andreskull/gor_dagster/docs/INCR_01_MASTER_PLAN.md) | Deferred / follow-on product work after MVP |
| [finfluencers-app-runbook.md](file:///Users/andreskull/gor_dagster/docs/operations/finfluencers-app-runbook.md) | App operations, access rules, E2E, cutover checks |

Growth and GTM live in [[synthesis/gtm-growth]]. **Do not** use `docs/features/<feature>/` as the long-term home for planning — those folders are temporary until `/wrapup`; see **Active features in progress** below. Hub page: [[products/finfluencer-trade]] § Planning and strategy.

---

## Tech stack

| Layer | Technology |
|---|---|
| Orchestration | Dagster 1.10.19 — Cloud hybrid, GCE agent |
| Language | Python ≥ 3.10 |
| Dependency management | Poetry — all Dagster packages pinned to exact versions |
| Data warehouse | Google BigQuery — **`dagster_prod`** (RSS/content catalogue) + **`dagster_shared`** (pipeline warehouse) + **`dagster_prices`** (prices and signal performance); see [[entities/bigquery]] |
| App database | Supabase (PostgreSQL) — nightly read-replica of BigQuery |
| File storage | GCS: `gor-media-prod` (audio/images), `gor-stt-transcripts` (transcripts — hardcoded), `gor-ml-models` (serialized `blend_w50_v1` prediction scoring models) |
| STT providers | AssemblyAI, Deepgram Nova-2/Nova-3, ElevenLabs Scribe v3 (new transcriptions since 2026-11-14; v1 and v2 stay valid), Google STT, Speechmatics, Rev.AI |
| LLM providers | OpenAI (GPT-5, GPT-4o, O3-mini), Google Gemini (2.5-flash, 2.0-flash, 2.5-pro), Anthropic Claude, xAI Grok |
| Key libraries | pydantic, instructor, pandas, streamlit, plotly, tiktoken, tenacity, feedparser |
| CI/CD | GitHub Actions → Docker → GCE VM → Dagster Cloud |

Dagster packages must all be upgraded together — version mismatch between `dagster`, `dagster-cloud`, `dagster-gcp`, `dagster-postgres` causes runtime failures.

---

## Pipeline stages

The pipeline is a seven-stage sequence. Each stage consumes the output of the previous.

### Stage 1 — RSS Ingestion

Polls RSS feeds for all configured `ContentSource` records. For each new episode: creates a `ContentItem`, downloads audio to `gs://gor-media-prod/sources/podcasts/{show_id}/{episode_id}.mp3`. The `rss_episode_ingestion_sensor` runs on a configurable `RSS_POLL_INTERVAL_SEC` (default 300s). Download retries use exponential backoff; permanent failures (`download_error:unsupported_media_type`, `download_error:network`) stop retries and flag for manual review.

**Production RSS catalogue (eighteen `podcast_rss` ContentSources with a URL on 2026-11-11; SI via `get_podcast_rss_content_source_ids()`):** Fast Money (`49400b5b-6e3e-4c0d-be0b-8cd7ab18ba74`), Mad Money (`e6a22166-82ca-482d-b54b-4a1f016948c3`), Hedgeye (`8a61349e-9df2-4397-bc76-b4af8b0fb9d8`), Halftime Report (`c925324b-63e2-4f10-a074-6e4ed7da2d0b`), Morning Filter (`4f158ea6-c1c4-43f1-86e3-3d96fed6dd80` — [morning-filter-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/morning-filter-ingestion.md)), **Compound and Friends** (`0b75ea6c-20b2-4a7c-89db-b0899788a8cc` — [compound-and-friends-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/compound-and-friends-ingestion.md)), **7investing** (`c2658090-942b-4cbd-9552-f04995220873` — [7investing-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/7investing-ingestion.md), Anchor/Spotify feed `https://anchor.fm/s/1659b6fc/podcast/rss`, `external_id` `1659b6fc`, enclosure **Pattern 4** Megaphone `APO…` and **Pattern 5** Anchor `anchor.fm/s/...`), **The Acquirers Podcast** (`428270b1-e53b-494a-b1b5-4278756c6aa4` — [acquirers-podcast-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/acquirers-podcast-ingestion.md), Anchor/Spotify feed `https://anchor.fm/s/9603714/podcast/rss`, `external_id` `9603714`, Patterns 4+5, mid-catalog `.m4a` supported), **Motley Fool Hidden Gems Investing** (`22e0168c-ef5b-4864-a2ed-cbe8aff56d15` — [hidden-gems-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hidden-gems-ingestion.md), Megaphone direct RSS `feeds.megaphone.fm/ARML8165884693`, `external_id` `ARML8165884693`, enclosure **Pattern 6** Megaphone `ARML…`), **Investing Unscripted** (`ff6a3fbe-590d-4693-88f3-d8b17be98700` — [investing-unscripted-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/investing-unscripted-ingestion.md), Megaphone direct RSS `feeds.megaphone.fm/ARML8770731717`, `external_id` `ARML8770731717`, Pattern 6 twin, **272/272** downloaded **2026-07-27**; gor-blog directory Covered `investing-unscripted`), and **Chit Chat Stocks** (`ca015224-3d4c-44cf-9428-437a52516988` — [chit-chat-stocks-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/chit-chat-stocks-ingestion.md), Megaphone direct RSS `feeds.megaphone.fm/ARML5007448648`, `external_id` `ARML5007448648`, Pattern 6 twin via iTunes feed discovery, **801/802** downloaded **2026-08-02**; directory Covered mapping deferred), and **The Intrinsic Value Podcast** (`5fdb4382-43bb-414d-9378-11827090e223` — [intrinsic-value-podcast-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/intrinsic-value-podcast-ingestion.md), Megaphone direct RSS `feeds.megaphone.fm/PPLLC9062165992`, `external_id` `PPLLC9062165992`, enclosure **Pattern 7** Megaphone `PPLLC…`, **784/784** downloaded **2026-08-19**; gor-blog directory Covered `the-intrinsic-value-podcast`), and **Hedge Fund Tips with Tom Hayes** (`e707e222-d1e4-401b-bea3-4b489d835c27`, Anchor/Spotify feed `https://anchor.fm/s/12172a20/podcast/rss`, `external_id` `12172a20`, enclosure **Pattern 4** Megaphone `APO…` and **Pattern 5** Anchor, 359-episode preflight **2026-09-18**, **359/359** downloaded **2026-09-21**, newest-first, 0 duplicate groups), **Market Call** (`3cf82529-fea9-4ada-a3b1-88c624e697aa` — [bnn-market-call.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/bnn-market-call.md), Omny playlist RSS, `external_id` `4ecaf48c-23a4-4f5e-84b3-ae3201711923`, enclosure **Pattern 8** clip UUID, **1,006/1,006** downloaded **2026-10-12**; gor-blog directory Covered `market-call`), and **In the Money with Amber Kanwar** (`5a768ce1-3e15-4029-b66a-e7d520c6018f`, show id `ea9f47cd-f7c6-556f-a93d-59e8ec70a69f`, Transistor feed `https://feeds.transistor.fm/in-the-money`, enclosure **Pattern 9** Transistor share id, **180** episodes in the 2026-10-27 preflight, onboarded **2026-10-28**, wrapped **2026-11-05** — [in-the-money-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/in-the-money-ingestion.md)), **Market Hang** (`7bc1811a-6303-4562-8dca-fbba72080eef` — [market-hang-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/market-hang-ingestion.md), Simplecast `https://feeds.simplecast.com/ALG6KrMG`, `external_id` `8b59de31-5b58-4c66-a819-4bf78943fc07`, Pattern 1, **37/37** downloaded **2026-11-12**; show page live at `/show/market-hang` with 0 picks; gor-blog `development` directory card links to `/show/market-hang`), **Schwab Network** (`2692382b-dabf-452a-a69f-60196e00ff5e` — [schwab-network-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/schwab-network-ingestion.md), Anchor `https://anchor.fm/s/f589d064/podcast/rss`, `external_id` `f589d064`, Pattern 5, held until a 20-clip proof passed **17/17**, released **2026-11-06**, live feed **9,975/9,975** on **2026-11-12**; directory card has no profile link), and **Closing Bell** (`1b6e441a-367a-41e7-936f-766e9e9c38e4` — [closing-bell-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/closing-bell-ingestion.md), Simplecast `https://feeds.simplecast.com/Nh1wIaXT`, `external_id` `d13412e5-373f-49ef-b0d3-745a4f74427f`, Pattern 1, **2,500/2,500** downloaded **2026-11-13**; directory `closing-bell` links to `/show/closing-bell`). Episode ID extraction: Patterns 1–9 in [`rss_ingestion.py`](file:///Users/andreskull/gor_dagster/gor_dagster/assets/rss_ingestion.py). SI discovery: [`get_podcast_rss_content_source_ids`](file:///Users/andreskull/gor_dagster/gor_dagster/sensors/si_sensor.py) (all active `podcast_rss` sources — no hardcoded allowlist since **2026-07-01**).

Key assets: `rss_new_episodes_identified`, `rss_episode_ingestion_orchestrator`, `rss_episode_ingestion_sensor`

Docs: [RSS Ingestion Architecture](file:///Users/andreskull/gor_dagster/docs/architecture/rss-ingestion-architecture.md), [RSS Ingestion Guide](file:///Users/andreskull/gor_dagster/docs/operations/rss-ingestion-guide.md), [Onboarding a New Podcast Source — Playbook](file:///Users/andreskull/gor_dagster/docs/operations/onboarding-new-podcast-source.md) (wiki: [[concepts/onboarding-new-podcast-source]])

### Stage 2 — STT Transcription

Batch-processes audio against one or more STT providers. The `stt_batch_processor` asset handles large backlogs with quota management, provider-agnostic configuration, and sensor-based triggering. Raw outputs written to `gs://gor-stt-transcripts/raw/{episode_id}/{provider}_{model}.json`.

**Scribe v3 (2026-11-14):** New transcriptions use `elevenlabs_scribe_v3`. Discovery skips an episode that already has a successful v1 or v2 transcript unless `transcribe_v3_when_older_exists` is true. When several transcripts exist, later steps prefer v3, then v2, then v1. The speaker-identification sensor discovers v3 only. [elevenlabs-scribe-v3-evaluation.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/elevenlabs-scribe-v3-evaluation.md). Decision: [[decisions/scribe-v3-default]].

Six providers are supported. Provider registry pattern allows adding new providers without changing pipeline logic. Each provider has centralised pricing so cost estimation is automatic.

Key assets: `stt_batch_processor`, `stt_evaluation` assets, `targeted_transcription`

Docs: [STT Batch Processing Architecture](file:///Users/andreskull/gor_dagster/docs/architecture/stt-batch-processing-architecture.md), [STT Provider Configuration](file:///Users/andreskull/gor_dagster/docs/architecture/stt-provider-configuration.md)

### Stage 3 — Unified Transcript

The `stt_unified_converter` normalises provider-specific raw transcripts into a standard format. Written to `gs://gor-stt-transcripts/unified/{episode_id}/{provider}_{model}.json`. All downstream stages consume only unified format — they are provider-agnostic.

Coverage metrics are tracked: `stt_coverage_ratio` (target > 0.95) flags transcripts where the last utterance ends significantly before the expected audio duration. Diagnostics stored in `gs://gor-stt-transcripts/stt_diagnostics/{episode_id}/{stt_provider}.json`.

**ElevenLabs mono-speaker resplit (2026-07-01):** When ElevenLabs mono-diarization collapses an episode into mega-utterances, `unified_transcript_normalizers.py` splits utterances into **120s windows** (trigger: any utterance >480s or mono-speaker share ≥85%). **`elevenlabs_unified_heal.py`** can re-unify from the existing GCS raw blob at SI load (no STT re-call; max 2 attempts). Manual bulk re-unify: `scripts/rerun_unified_elevenlabs.py`. Permanent doc: [hidden-gems-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hidden-gems-ingestion.md) §ElevenLabs mono-speaker SI hardening.

Docs: [Unified Transcript Schema](file:///Users/andreskull/gor_dagster/docs/schemas/unified-transcript-schema.md)

### Stage 4 — Speaker Attribution

Two-stage pipeline: **LLM Identification** then **Transcript Hydration**.

**LLM Identification (Stage 4a):** Production uses **memory-centric recursive SI** via **`si-haiku55-recursive`** (@**450s** windows; model promote **2026-10-24** under Option 3 Hybrid Routing — [[decisions/claude-haiku-55-hybrid-routing]]; permanent doc [claude-haiku-55-evaluation.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/claude-haiku-55-evaluation.md)): three-wave algorithm (roster bootstrap → parallel window passes → optional resolution → deterministic fold). Claude Haiku 5.5 achieved **92.75%** speaker accuracy (+1.35 pp vs Gemini 3.5 Flash-Lite) at **-36.8% to -52.5% lower cost** and **-38.5% to -54.9% lower wallclock latency**. In-pass fallback: `si-haiku55-recursive` → `si-gem35fl-recursive` → `si-gem31fl-recursive` → `si-dsv4fr-recursive`. Prior **`si-gem35fl-recursive`** and **`si-gem31fl-recursive`** artefacts stay readable via source-priority. Legacy single-pass configs remain as compat tails (`si-dsv4fr-58k`, grok-era ids).

An LLM classifies each utterance's speaker at one of three confidence levels (`full_name`, `partial_name`, `unknown`). The output — a flat segment array with `source_utterance_start/end` references — is written to `gs://gor-stt-transcripts/identification/{episode_id}/{provider}_{llm_config_id}.json`. Eight+ LLM model families supported via config registry. Anchor enforcement ensures `full_name` attributions require explicit textual evidence (self-introduction, name mention, etc.); speakers without anchors are forced to `Unknown`. Window passes cannot answer questions for subjects outside their primary utterance boundary (preventing false host overrides).

**Episode-title speaker hint (2026-10-25):** Publisher episode titles provide authoritative guest names. Recursive SI roster bootstrap prompts incorporate publisher-cleaned title candidates (`registries/episode_title_guests.py`) as hypotheses; in-memory bootstrap canonicalization (`recursive_si_orchestrator.py`) seeds the guest list from title hints and merges phonetic/stt misspellings into the canonical title spelling before window passes execute. [[concepts/episode-title-speaker-hint]]

**Pending:** Vertex AI **batch delivery** for recursive SI backlog cohorts (~50% interactive cost) — active spec `gor_dagster/docs/features/batch-integration/` Phase 5; types stubbed in `EpisodeWaveState` / `WavePhase`.

**Transcript Hydration (Stage 4b):** Merges the identification file back into the unified transcript to produce a stitched transcript where every utterance has a named speaker. Written to `gs://gor-stt-transcripts/hydrated/{episode_id}/{provider}_{llm_config_id}.json`. The `hydration_sensor` builds batches of `(episode, llm_config_id)` pairs (**batch size 30**), emits **one** `hydration_job` run per sensor tick (fewer Dagster Cloud orchestration runs than the former dual parallel pattern), with round-robin fairness. Audit trail in the `hydration_runs` BigQuery table.

**In-memory algorithm (2026-06-15):** Canonical implementation in `gor_dagster/utils/transcript_hydration_utils.py` (asset re-exports). Hot path is **O(U log W + W)** via `WordIndex` + normalization cache (was O(U·W) full word scans — ~11 min → ~0.09s on large fixture). Production uses **FR-6** start-anchored word membership (`MEMBERSHIP_TOL=0.01`); recovers boundary/short utterances and speaker-disagreement words without changing golden speaker accuracy. Permanent doc: [hydration-performance-optimization.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hydration-performance-optimization.md); algorithm reference: [transcript-hydration-architecture.md](file:///Users/andreskull/gor_dagster/docs/architecture/transcript-hydration-architecture.md) §In-memory hydration algorithm.

Quality metrics tracked per run: `anchor_coverage_pct` (target ≥ 95%), `llm_coverage_ratio` (target > 0.95), `multi_speaker_utterances_count`, `auto_corrected_segments_count`, `quote_validation_failure_rate`.

**Duration coverage gate (70% minimum):** `llm_coverage_calculator.calculate_unique_time_covered()` uses `merge_metadata.merged_utterances` when segments were merged across STT utterances — without this, merged segments only expose the first utterance bounds and under-report coverage (2026-07-01 fix). See [core-data-model.md](file:///Users/andreskull/gor_dagster/docs/architecture/core-data-model.md) (LLM Coverage Metrics).

**ElevenLabs auto-heal at SI load (2026-07-01):** `speaker_attribution_llm` calls `heal_elevenlabs_unified_transcript_if_needed()` before recursive SI; `si_sensor` excludes healable mega-utterance failures from `si_stuck`. See [hidden-gems-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hidden-gems-ingestion.md) §ElevenLabs mono-speaker SI hardening.

Key assets: `speaker_attribution_llm`, `transcript_hydration`, `statistical_speaker_attribution`

Docs: [Speaker Attribution Architecture](file:///Users/andreskull/gor_dagster/docs/architecture/speaker-attribution-architecture.md), [Speaker Attribution Working Notes](file:///Users/andreskull/gor_dagster/docs/architecture/speaker-attribution-working-notes.md), [Recursive LLM extraction](file:///Users/andreskull/gor_dagster/docs/architecture/features/recursive-llm-extraction.md), [Anchor Enforcement](file:///Users/andreskull/gor_dagster/docs/architecture/speaker-attribution-anchor-enforcement.md), [Speaker Attribution Guide](file:///Users/andreskull/gor_dagster/docs/operations/speaker-attribution-guide.md), [Speaker Attribution Analysis Queries](file:///Users/andreskull/gor_dagster/docs/operations/speaker-attribution-analysis-queries.md), [Transcript Hydration Architecture](file:///Users/andreskull/gor_dagster/docs/architecture/transcript-hydration-architecture.md), [Hydration performance optimization](file:///Users/andreskull/gor_dagster/docs/architecture/features/hydration-performance-optimization.md), [Hydration sensor batching](file:///Users/andreskull/gor_dagster/docs/operations/hydration-sensor-batching.md)

### Stage 5 — Facts Extraction

An LLM reads the hydrated transcript and extracts financial predictions: stock picks, position disclosures (start/hold/close long/short), recommendations. Each extracted item becomes a `PotentialPrediction` row in BigQuery. Runs in parallel with `IndividualQuote` creation from the same hydrated transcript.

FE model selection: production **`fe-gem35fl-recursive`** (@**1800s** windows; promote **2026-07-27**; retained under Option 3 Hybrid Routing **2026-10-24** — [[decisions/claude-haiku-55-hybrid-routing]]). Evaluated Claude Haiku 5.5 for FE, but Haiku proved overly conservative on recall (0.2541 vs 0.4541 on Gemini, F1 0.3682 vs 0.5629, cutting signal volume by 44%), so Gemini 3.5 Flash-Lite was retained for FE while Haiku was promoted for SI. Job-level retry second slot remains **`fe-dsv4fr-58k`**. Chooses the best available hydration (per `Pipeline Model Priority and Retries` policy, with `si-haiku55-recursive` at Rank #1). Retries upward only — if a lower-priority hydration succeeds first, FE runs on it, then automatically re-runs on a better hydration when available.

`PotentialPrediction` is the raw store. It holds everything including duplicates (from running with different FE configs). `ActionableSignal` is a VIEW over it with deduplication logic.

Ticker is optional (**2026-09-28** wrap of post-cutoff IPO resolution). The model emits the spoken name even when it believes the company is private. `mention_type` (`single_name | sector_theme | crypto | index`) and `ticker_source` (`spoken | inferred`) classify the mention. An inferred ticker is a non-binding hint (name bar 0.95, no alias write).

Key assets: `facts_extraction`, `individual_quote_creation`

Docs: [Facts Extraction Architecture](file:///Users/andreskull/gor_dagster/docs/architecture/facts-extraction-architecture.md)

### Stage 6 — Instrument + Speaker Resolution

**Job:** `potential_prediction_resolution_job` → asset `resolve_pending_predictions` (speakers first, then instruments; `in_process_executor`). Sensor: `potential_prediction_resolution_sensor` (4h cadence). A manual run needs the sensor's `run_config`; the asset's defaults have every resolver flag off.

**Instrument Resolution:** Maps raw ticker/company mentions to canonical `FinancialInstrument` entities via layered matching:

- **Sector calls (`mention_type = 'sector_theme'`, ticker not spoken) — on since 2026-09-30:** dismissed hash → `SectorEtfRegistry` (concept ETF; GICS = benchmark ETFs) → curator alias on a registry miss → Human queue `REGISTRY_NO_MATCH`. No other layer. [[concepts/sector-etf-registry]]
- **Foreign listings (TSX / TSXV) — on since 2026-10-25:** Spoken Canadian names and tickers resolve directly using cached EODHD symbol lists (`ExchangeSymbolIndex`), OpenFIGI composite FIGIs, and listing evidence. Listing policy (`choose_listing`) keeps single-listed profile rows, redirects liquid dual-listed lines to `.US`, and bypasses OTC mirror lines and CDRs. Contained-name rule (`is_contained_name_only`) prevents single-token brand names (e.g. `Magna`) from auto-accepting against longer unrelated candidate names (`Magna Mining`) without agreeing tickers. Vacated FIGI-less US OTC placeholder rows purged. [[concepts/foreign-listing-resolution]].
- Step 0: `DismissedInstrumentHash` auto-dismiss
- Layer 0.5: `InstrumentAlias` instant lookup
- **Layer 0.75: promoted-ticker lookup** (≥2 consistent manual curations, no conflicting aliases — **2026-07-07**)
- Layers 1/2: internal JW fuzzy match (`compute_instrument_name_similarity`); **unique-ticker bar 0.85** when ticker maps to exactly one FI (not inferred)
- Layer 1.5: historical ticker lookup
- Layer 3: OpenFIGI batch lookup
- **First-tradable gate + ticker tenancy (wrapped 2026-09-28):** every accept path checks `first_tradable_date` against the episode date (`PRE_LISTING`). When a ticker has more than one owner, `v_ticker_tenancy` picks the owner whose interval contains that date. A NULL date on a shared ticker means earliest owner and must not be filled from the live `{TICKER}.US` series. Name-only mentions go through EODHD search. Permanent doc: [post-cutoff-ipo-resolution.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/post-cutoff-ipo-resolution.md). Wiki: [[concepts/post-cutoff-ipo-resolution]].

**Curation learning (2026-07-07):** P3 fund-noise second pass in name similarity (always on). P1+P2 flag-gated in production via `potential_prediction_resolution_sensor`. Poison-alias cleanup manifest + gap-fix scripts applied in prod BQ. Permanent doc: [curation-learning.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/curation-learning.md). Wiki: [[concepts/curation-learning]].

Unresolvable instruments queue in `PendingInstrumentResolution`. **Re-attempt machinery (2026-06):** frozen rows re-enter when `reattempt_eligible=TRUE` (sibling ticker mark or backlog sweep). Resolver version `instr-2026.07-tr`. Alias written on every successful auto-resolve (`created_by='auto_resolution'`).

**Dashboard enrichment (2026-06-30):** Instrument curation matches existing `FinancialInstrument` rows **FIGI-first**, with unambiguous `(ticker, exchange)` fallback when OpenFIGI returns a different FIGI than stored — prevents false **"Create & link"** for well-known names like SPY. Ambiguous recycled tickers are never auto-linked.

**SPY canonical identity (2026-06-30):** Benchmark ETF SPY/US uses single Bloomberg FIGI **`BBG000BDTBL9`** (`gor_dagster/configs/benchmark_figi.py`). Row UUID **`8dbef73e-8ec3-4b18-b530-b045316467f1`** unchanged; daily price sync and benchmark SQL follow the FI row's FIGI. Daily **`spy_single_identity`** asset check on `resolve_instruments` + `scripts/verify_spy_single_identity.py`; schedule STOPPED by default. Permanent doc: [spy-canonical-figi-consolidation.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/spy-canonical-figi-consolidation.md); runbook: [spy-figi-consolidation-runbook.md](file:///Users/andreskull/gor_dagster/docs/operations/spy-figi-consolidation-runbook.md).

**Speaker Resolution:** Maps named speakers to `Finfluencer` via `SpeakerMatchScorer` (Jaro-Winkler + org context). Production thresholds: fuzzy auto-resolve **0.935**; org-conflict override **disabled** (1.00). Unresolved speakers queue in `PendingSpeakerResolution`.

**Episode-title speaker guard & resolution (2026-10-25):** `decide_title_guard` (`gor_dagster/services/episode_title_guard.py`) inspects pending speaker attributions against publisher episode titles. When a spoken speaker name is a phonetic/orthographic misspelling of a known guest in the episode title, `AUTO_CREATE` is prevented: the existing canonical `Finfluencer` is matched and an alias written with `is_misspelling = TRUE`. If the spoken name and title guest conflict without a clear match, the item routes to `TITLE_GUEST_MISMATCH` in the curation queue. Batch backfill cleaned 23 historical finfluencer records. Permanent doc: [episode-title-speaker-hint.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/episode-title-speaker-hint.md). Wiki: [[concepts/episode-title-speaker-hint]].

**Near-duplicate finfluencers (2026-10-22):** Curation dashboard **Duplicates** tab (`NEAR_NAME` filter/cards), `scripts/find_duplicate_finfluencers.py --signal near_name`, and the **Create New Finfluencer** dialog warning share one normalizer (`normalize_person_name` + BigQuery SQL mirror `person_name_parts_sql`) and one measured Levenshtein rule (`duplicate_pair_match` in `gor_dagster/utils/person_name_match.py`: `strict` tier for surname distance ≤ 2 and ratio ≤ 0.30, `shared` tier with shared show/firm for surname distance ≤ 3 and ratio ≤ 0.50, plus a first-name guard rejecting 3-letter substitutions). Curators merge toward `KEEP` with `merge_finfluencers(..., near_name_spelling="keep_target" | "use_source")` (keeping the retired spelling as an `is_misspelling = TRUE` alias) or dismiss false pairs into `dagster_shared.FinfluencerPairDismissal` (migration `027`). Proof-segment updates in manual speaker resolution are batched into a single `MERGE` (`_batch_update_proof_segments`). Permanent doc: [near-duplicate-finfluencers.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/near-duplicate-finfluencers.md).

**LinkedIn enrichment (2026-07-23):** On auto-create (when `SPEAKER_ENABLE_LINKEDIN_DISCOVERY` is on), resolution may run Gemini+search discovery (`linkedin-gemini-flash`) and queue corroborated candidates — **never** auto-write profiles. Trusted LinkedIn URLs (Notion seed, curator Accept/Set URL, speaker-create XOR URL/unavailable) sync to Supabase `finfluencers.linkedin_url`. Published cohort **100% trusted-or-none**. No third-party LinkedIn API. Permanent doc: [linkedin-enrichment.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/linkedin-enrichment.md). Wiki: [[concepts/linkedin-enrichment]].

**Proof-segment speaker resolution (2026-07-01):** After prediction-level resolution, `_resolve_proof_segment_speakers` resolves each distinct speaker in `proof_segments[]`. Multi-token unresolved secondaries appear in the **unified dashboard queue** (ranked by `predictions_blocked`); `resolve_proof_segment_speaker()` writes `finfluencer_id` back to all affected predictions. `content_quality.proof_segment_speaker_backfill` propagates manual resolutions historically. `display_name` for quotes is enriched at `mat_signals` build (`actionable_signal_sql`), not stored in BQ. Permanent doc: [proof-segment-speaker-resolution.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/proof-segment-speaker-resolution.md). Wiki: [[concepts/proof-segment-speaker-resolution]].

**Backlog sweep asset:** `resolution_backlog_sweep` — dry-run preview then mark eligible; drain with resolution job. One-time sweeps unlocked **237** instrument + **18** speaker hashes (2026-06-09).

**Ops monitoring:** `scripts/analyze_resolution_backlog.py`, `scripts/analyze_resolution_drill.py`.

Permanent reference: [resolution-pipeline-efficiency.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/resolution-pipeline-efficiency.md). Wiki: [[concepts/resolution-pipeline-efficiency]].

Docs: [Instrument Resolution Cascade](file:///Users/andreskull/gor_dagster/docs/architecture/instrument-resolution-cascade.md), [Instrument Resolution Reference](file:///Users/andreskull/gor_dagster/docs/architecture/instrument-resolution-reference.md), [Speaker Resolution Workflow](file:///Users/andreskull/gor_dagster/docs/operations/speaker-resolution-workflow.md), [Speaker Resolution Human Priors](file:///Users/andreskull/gor_dagster/docs/architecture/speaker-resolution-human-priors.md), [Instrument resolution bulk curation](file:///Users/andreskull/gor_dagster/docs/architecture/features/instrument-resolution-bulk-manual-curation.md)

### Stage 7 — Signal Generation and Performance Tracking

`ActionableSignal` (a BigQuery VIEW) surfaces only the `PotentialPrediction` rows that meet all gates:
- `speaker_resolution_status = 'resolved'`
- `resolution_status = 'resolved'` (instrument resolved)
- `extraction_confidence >= 0.7`
- `finfluencer.status = 'active'`
- `proof_segments_speaker_status = 'resolved'`
- **Pick verification gate (wrapped 2026-12-19):** `PickVerdict` + `PickVerificationSettings` applied identically in `ActionableSignal.sql` and `build_mat_signals_staging_sql` (`gor_dagster/utils/pick_verdict_sql.py`; `manual` overrides `checker`, cutover `2026-12-16T06:00:23.766008+00:00`, active checker `pv-gemdec2` → `pv-haiku55`). See [[concepts/pick-verification]].
- FE config priority deduplication (highest-priority FE config per episode wins — DeepSeek `fe-dsv4fr-*` above retained grok tiers when both exist; see `ActionableSignal.sql`)

`SignalPerformance` tracks each signal across standard horizons (1w, 1m, 3m, 6m, 1y). Price data ingested via EODHD API. **S&P 500 benchmark** uses SPY at **`BBG000BDTBL9`** (see SPY consolidation above). **Exit pricing (2026-06-30):** horizon-end prices use **as-of** join — latest `PriceHistory` bar on or before the calendar end date when exact-day bars are missing (avoids NULL benchmark rows on sparse trading days). **Truncated horizons** (position ends before the horizon completes) are **not** stored. A position ends on an explicit `close_long` / `close_short`, or **implicitly** when the same finfluencer issues an opposite-direction `start_*` / `hold_*` on the **same instrument** (boundary = `first_tradeable_session_date` of the flip). **Signal pruning (2026-05):** within-sequence redundant mentions are pruned in `SignalSequence`; Supabase **`mat_signal_performance`** merges un-pruned **`SignalPerformance`** with `mat_signals`, while finfluencer aggregate mats filter with **`mat_signals.is_kept`** so leaderboards reflect kept calls. **`SignalPerformance_pruned`** is the kept-only calculator table for QA. The cutover snapshot **`SignalPerformance_baseline`** is retired — Dagster does not write it; the physical BigQuery table was dropped after cutover ([feature doc](file:///Users/andreskull/gor_dagster/docs/architecture/features/signal-pruning-performance.md)). See [[concepts/signal-performance]] and [Performance Methodology](file:///Users/andreskull/gor_dagster/docs/architecture/performance-methodology.md).

`SignalCurrentPerformance` (BigQuery VIEW) and the `calculate_signal_performance` asset share the same truncation logic (`implicit_close_signals` ∪ `close_signals` in SQL).

Signal date uses `ContentSourceTimingConfig` per show — `pubDate` from RSS is not reliable for air date, especially for shows like Mad Money that publish after market close. Since **2026-11-21** (`show-entry-timing`), all 18 configured shows (including *CNBC Halftime Report* and *The Morning Filter*, `09:00:00`–`09:45:00` ET) use `next_market_open` (`adj_open` entry on the next US trading session; [show-entry-timing.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/show-entry-timing.md)).

Docs: [ActionableSignal Schema](file:///Users/andreskull/gor_dagster/docs/schemas/actionable-signal-schema.md), [Performance Methodology](file:///Users/andreskull/gor_dagster/docs/architecture/performance-methodology.md), [Prices and Performance Invariants](file:///Users/andreskull/gor_dagster/docs/architecture/prices-and-performance-invariants.md), [Signal Date vs Publication Date](file:///Users/andreskull/gor_dagster/docs/operations/signal-date-vs-publication-date.md), [Signal Timing and Source Config](file:///Users/andreskull/gor_dagster/docs/operations/signal-timing-and-source-config.md), [Prediction Scores Architecture](file:///Users/andreskull/gor_dagster/docs/architecture/features/prediction-scores.md)

**Ex-ante 6-Month Prediction Scores (`blend_w50_v1`, wrapped 2026-10-30; post-backfill refresh 2026-12-19):** Step 14c of `supabase_sync_pipeline` (`score_recent_signals` in `gor_dagster/assets/prediction_scores.py`, guarded by `check_active_scoring_model_preflight` and post-sync `pick_scores_coverage`) scores unscored directional picks (`start_long`, `hold_long`, `start_short`, `hold_short`) in `dagster_shared.pick_scores` using the active `blend_w50_v1` model for each pick's `[T_k, T_{k+1})` cutoff window (`dagster_shared.scoring_model_versions`, artifacts in `gs://gor-ml-models/prediction_scores/blend_w50_v1/`). On **2026-12-19**, `pick_verification_scoring_refresh_job` (`r2`) retrained and rescored all **13** active cutoffs (`2019-01-01` .. `2026-12-01`) on the pick-verification-cleaned history (`11` historical promoted, `2023-01-01` failed accuracy gate & reissued, latest `2026-12-01` candidate `pvr_20261219_r2_cutoff_2026-12-01` passed & promoted by owner). `evaluate_candidate_vs_active` now accepts removal-explained `train_row_count` shrink (`allow_train_row_shrink_up_to`, floor `1`), `PARSE_JSON` uses `wide_number_mode=>'round'`, and JSON serializers enforce `allow_nan=False`. Generates `1★–5★` stars, `score_pct`, evidence-backed `"Why N stars?"` explanations (`dagster_shared.scoring_driver_evidence`, enforcing the `7 of 9` years stability rule and `"heavily traded stocks"` wording), and sample-size-gated `context_line`, then merges `dagster_sync.mat_pick_scores` to Supabase `public.pick_scores`. Monthly schedule `monthly_prediction_score_training_schedule` (`0 5 1 * *` UTC) trains new monthly candidate models (`evaluate_candidate_vs_active`) and automatically retrains/rescores drifted historical cutoffs (`retrain_drifted_cutoff_models`, threshold `>= 500` new rows and `>= 5%` growth). See [[concepts/prediction-scores]], [[concepts/pick-verification]], [prediction-scores.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/prediction-scores.md), and [prediction-scores-model-training.md](file:///Users/andreskull/gor_dagster/docs/runbooks/prediction-scores-model-training.md).

---

## Data model

### BigQuery datasets (`gurus-on-record`)

Production uses **three** datasets for the core pipeline. Default `bigquery_resource` targets `BIGQUERY_DATASET_ID` (typically `dagster_prod` per `env.example`); `app_bq_resource` is fixed to `dagster_shared` in `definitions.py`; price/performance objects live in `dagster_prices`.

#### Content catalogue — `dagster_prod`

| Entity | What it is |
|---|---|
| `ContentSource` | A podcast feed (RSS URL, metadata, image) |
| `ContentItem` | One episode from a source |
| `ContentSourceTimingConfig` | Per-show rules for signal date vs publication date |

#### Pipeline warehouse — `dagster_shared`

| Entity | What it is |
|---|---|
| `ContentSegment` | A time-bounded chunk of an episode (ad, main content) — in repo schemas; confirm table exists in your project before querying |
| `ContentMedia` | GCS path to audio/image/video associated with an item or segment — in repo schemas; confirm deployment |
| `Finfluencer` | A canonical financial influencer entity |
| `FinfluencerNameVariant` | All known name variants for a Finfluencer (used for resolution; `is_misspelling` labels merged/misheard spellings without excluding them from `SpeakerMatchScorer`) |
| `FinfluencerPairDismissal` | Pairs of finfluencers marked as "different people" (`finfluencer_id_low`, `finfluencer_id_high`), excluded from near-name duplicate suggestions |
| `FinfluencerBioHistory` | Historical bios with effective dates |
| `FinfluencerAffiliation` | Organisation + role, used for resolution boosting |
| `FinfluencerPlatformProfile` | Social/platform profiles per Finfluencer (`provenance_json` for LinkedIn trust tiers) |
| `PendingLinkedInResolution` | Uncertain LinkedIn candidates for curator review |
| `LinkedInLookupAttempt` | Append-only LinkedIn discovery cost/outcome log |
| `LinkedInCoverage` | **VIEW** — coverage KPIs by segment (signal-bearing / long-tail) |
| `ContentItemContributor` | Links an episode to a Finfluencer (host, guest, author) — schema may exist; LinkedIn show names use PP→ContentItem→ContentSource |
| `IndividualQuote` | One utterance from the hydrated transcript, attributed to a speaker |
| `FinancialInstrument` | Canonical stock/instrument (FIGI, ticker, exchange, sector). `first_tradable_date` is the cached first EOD bar; NULL on a reused ticker means earliest owner |
| `PotentialPrediction` | Raw LLM extraction — all hypotheses including duplicates across FE configs. `ticker` may be empty; `mention_type` and `ticker_source` record what was spoken vs inferred |
| `v_ticker_tenancy` | **VIEW** — per-ticker ownership intervals from `first_tradable_date` |
| `v_ticker_reuse_audit` | **VIEW** — contaminated resolutions and poisoned aliases (read-only) |
| `ActionableSignal` | **VIEW** over `PotentialPrediction` — deduped, gated, production-ready |
| `PredictionContext` | Audio/video clip context for a signal |
| `PendingSpeakerResolution` | Speaker names that need human review to map to a Finfluencer |
| `scoring_methods` | Registered prediction scoring methodologies (`blend_w50_v1`, `horizon = '6m'`) |
| `scoring_model_versions` | Walk-forward scoring model registry (`train_cutoff_date`, `gcs_artifact_uri`, `status IN ('candidate', 'active', 'retired')`, validation metrics, feature/quintile JSON) |
| `pick_scores` | Immutable per-signal ex-ante prediction scores (`stars` `1–5`, `score_pct`, `raw_score`, `prob_eb`, `prob_gbt`, `explanation_text`, `context_line`, `window_end_session`) |
| `scoring_driver_evidence` | Validated historical effect sizes and yearly sign consistency (`7 of 9` years stability rule) backing `"Why N stars?"` explanations |
| `PickVerdict` | Append-only checker (`pv-gemdec2`/`pv-haiku55`) and `manual` pick verification verdicts, including `p_pick FLOAT64` (migrations `031`/`032`) |
| `PickVerificationSettings` | Active pick-verification config id, fallback chain, and `cutover_at` timestamp (migration `031`) |
| `PickVerificationRun` | Per-episode pick-verification execution metrics, `answered_by`, and `task_execution_id` (migration `031`) |
| `PickVerificationEvent` | Append-only operational audit log for pick verification, backfills, promotions, reversals, and scoring refreshes (migration `031`) |

#### Price and performance warehouse — `dagster_prices`

| Entity | What it is |
|---|---|
| `PriceHistory` | Daily OHLCV and adjusted prices used for returns |
| `TradingCalendar` | Trading-session calendar and sequential day numbers |
| `SignalPerformance` | Measured performance per signal per time horizon (full calculator output; source for `mat_signal_performance`) |
| `SignalPerformance_pruned` | Kept-only performance rows (`calculate_pruned_signal_performance`) for pruning QA |
| `SignalPerformance_baseline` | **Removed** — cutover-only snapshot; not recreated by Dagster; physical table dropped **2026-05** |

**Operational tables (`dagster_shared`):**

| Table | What it tracks |
|---|---|
| `stt_operations` | All STT operations: provider, cost, duration, coverage ratio |
| `stt_speaker_attributions` | Speaker identification runs — quality metrics per episode × provider × LLM |
| `hydration_runs` | Transcript hydration audit trail |
| `facts_extraction_runs` | FE asset telemetry |
| `llm_weights` | F1 scores and composite weights per episode × LLM config |
| `stt_keyword_evaluations` | Provider keyword capture quality metrics |

### The ActionableSignal VIEW — critical rules

- **Never DELETE from `ActionableSignal`** — it's a VIEW. Delete from `PotentialPrediction` instead.
- **FE config priority deduplication** — only the highest-priority `fe_config_id` per episode appears. Priority order (**`gor_dagster/sql/views/ActionableSignal.sql` `fe_priority`**, promote **2026-07-27**): **`fe-gem35fl-recursive`** (1) → **`fe-gem31fl-recursive`** (2) → **`fe-gpt-5.2`** → **`fe-gpt-5`** → **`fe-dsv4fr-*`** → **`fe-grok-4-fast-reasoning*`** → other / unknown. **`scripts/update_actionable_signal_view.py`** deploys edits to `fe_priority`.
- **Proof-segment speaker gate** — every row requires `proof_segments_speaker_status = 'resolved'`. No created_at cutoff. `display_name` on proof segments resolves at `mat_signals` build from `FinfluencerNameVariant`, not stored in `PotentialPrediction`. **73,261** resolved / **42** long-tail partial-pending as of **2026-07-01**. [[concepts/proof-segment-speaker-resolution]]
- **`raw_source_quote`** — finfluencer's own words from attributed `proof_segments`; blank beats approximate. Forward FE write + coverage check + historical backfill wrapped **2026-08-11**. [[concepts/signal-source-quote]]

### GCS storage structure

```
gs://gor-stt-transcripts/           ← hardcoded in definitions.py (line 206)
├── raw/{episode_id}/{provider}.json
├── unified/{episode_id}/{provider}.json
├── identification/{episode_id}/{provider}_{llm_config_id}.json
├── hydrated/{episode_id}/{provider}_{llm_config_id}.json
├── statistical_attribution/{episode_id}_...
├── stt_diagnostics/{episode_id}/{provider}.json
└── speaker_attribution_diagnostics/{episode_id}/{provider}/{llm_config_id}.json

gs://gor-media-prod/                ← from GCS_BUCKET_NAME env var
├── sources/podcasts/{show_id}/{episode_id}.mp3
├── images/{entity_id}/{filename}
├── outreach/charts/{finfluencer_id}/   ← LinkedIn outreach MP4s (signed URL → Notion)
└── marketing/google-ads/               ← PMax creative archive (write-once + live.json)

gs://gor-ml-models/                 ← from PREDICTION_SCORES_GCS_BUCKET env var
└── prediction_scores/blend_w50_v1/     ← serialized walk-forward scoring models (<version>.joblib + .meta.json)
```

---

## Key subsystems

### LLM configuration registry

A code-based registry (`gor_dagster/resources/llm_provider_registry.py`, `llm_resource_factory.py`) that manages all LLM experimentation. Config IDs like `gemini`, `gpt5`, `gpt4o`, `claude4_sonnet` reference specific model + parameters + prompt template combinations. Every LLM result file in GCS is named with its `llm_config_id` — results are never overwritten across configs. Tracks cost (USD), token usage, and latency per run.

The registry is general-purpose — used for speaker attribution (SI), transcript hydration (HY), facts extraction (FE), and any future LLM task. Each use case (SI / HY / FE) has its own config prefix and GCS path convention.

Docs: [LLM Configuration Architecture](file:///Users/andreskull/gor_dagster/docs/architecture/llm-configuration-architecture.md), [LLM Developer Guide](file:///Users/andreskull/gor_dagster/docs/architecture/llm-developer-guide.md)

### Dynamic token allocation

Token limits per LLM call are set dynamically based on episode length, segment count, and a configurable `token_ceiling`. The `DynamicTokenAllocator` computes per-call limits to avoid both truncation (too low) and wasted cost (too high). Token ceiling experiments in the analytics docs validated optimal settings.

Docs: [Dynamic Allocation API](file:///Users/andreskull/gor_dagster/docs/api/dynamic-allocation.md)

### Pipeline model priority and retries

Central policy in **`gor_dagster/configs/pipeline_eligibility.py`**. Production SI/FE (**2026-10-24** Option 3 Hybrid Routing): **`si-haiku55-recursive`** (@450s) / **`fe-gem35fl-recursive`** (@1800s); SI in-pass fallback haiku55 → gem35fl → gem31fl → dsv4fr-recursive; gem31fl + dsv4fr/grok/gpt remain source-priority / ActionableSignal-readable. Keep **four ladder surfaces distinct** (in-pass ≠ SI/FE job retry ≠ source-priority). Narrative: **[gemini-35-flash-lite-migration.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/gemini-35-flash-lite-migration.md)**, **[recursive-llm-extraction.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/recursive-llm-extraction.md)**, **[pipeline-model-priority-and-retries.md](file:///Users/andreskull/gor_dagster/docs/architecture/pipeline-model-priority-and-retries.md)**. Governs:
- Which LLM configs are eligible for SI (Speaker Identification), HY (Hydration), FE (Facts Extraction)
- Duration-based SI starting config (short episodes vs long)
- Upward-only retries — FE always picks the best available hydration, re-runs automatically on improvement
- Dashboard alignment — same configs shown in monitoring as are used in production

Docs: [Pipeline Model Priority and Retries](file:///Users/andreskull/gor_dagster/docs/architecture/pipeline-model-priority-and-retries.md)

### Golden reference system

Creates verified ground truth transcripts for evaluating STT + LLM combinations. Human reviewers correct only the flagged deviations (statistical consensus reduces review burden ~90%). Golden references are versioned: `golden_v1.json` → `golden_v2.json` etc. Latest version is always the source of truth. Used for benchmarking which STT + LLM config combination gives the best results.

Docs: [Golden Reference Architecture](file:///Users/andreskull/gor_dagster/docs/architecture/golden-reference-architecture.md), [Golden Reference Workflow](file:///Users/andreskull/gor_dagster/docs/operations/golden-reference-workflow.md)

### Finfluencer pre-seeding (master data)

A clustering engine that resolves the "cold start" problem — populating the `Finfluencer` table before manual curation. Uses name clustering, affiliation context, and platform profile data to create provisional Finfluencer records (`status = 'pending_confirmation'`). Human curation promotes them to `active` or marks as `merged`/`rejected`.

Docs: [Finfluencer Master Data](file:///Users/andreskull/gor_dagster/docs/architecture/finfluencer-master-data.md)

### Supabase sync layer

BigQuery is the system of record. Supabase mirrors selected tables for the app (`finfluencer-tracker`). Dagster asset `sync/sync_to_supabase` (and `mat_*` materialisation assets) materialise compatible tables, upsert deltas, and **delete stale rows** when BigQuery no longer has a matching key (e.g. after performance row corrections).

**CNBC IPO scoreboard (2026-07-11):** Dedicated snapshot path for post-IPO CNBC cohort picks — `mat_ipo_scoreboard_{signals,leaderboard,summary}` in `dagster_shared` → Supabase `ipo_scoreboard_*` tables → RPC `get_ipo_scoreboard_page`. Since-call performance via `IpoScoreboardSinceCallPerformance` (not fixed horizons). Public app route **`/cnbc-ipo`** on [[projects/finfluencer-tracker]]; v1 ticker **SPCX** only. UI shows **kept picks only** (`is_kept`); repeat mentions hidden from feed. Social honeypot + gor-blog launch **deferred** (sparse post-IPO pick frequency). Permanent doc: [cnbc-ipo-scoreboard.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/cnbc-ipo-scoreboard.md). Ops: `scripts/verify_ipo_scoreboard_rpc_prod.py`, `scripts/analyze_hot_ipo_scoreboard_candidates.py`.

**LinkedIn URL sync (2026-07-23):** `finfluencers.linkedin_url` receives only **trusted** provenance (Notion seed + curator / speaker-create writes). Provisional discovery rows stay in BQ. Ops: `scripts/verify_linkedin_supabase_sync.py`. [[concepts/linkedin-enrichment]]

**SPY daily prices for cumulative charts (2026-07-30):** `TABLE_MAPPINGS` syncs BigQuery `PriceHistory` (SPY FIGI) → Supabase `benchmark_daily_prices` for [[projects/finfluencer-tracker]] RPC `get_cumulative_performance_series`. Missing table → `SKIPPED_MISSING_TABLE`. [[concepts/cumulative-performance-charts]]

**Mainstream ticker snapshot retired (2026-09-05):** `sync_mainstream_tickers_to_supabase`, `mainstream_tickers_snapshot_job`, and its schedule are gone. The app dropped `mainstream_tickers_snapshot` and the broken-records / mainstream-vs-rest RPCs after the widget-removal frontend was live. `apply_profile_supabase_migrations.py` must not re-apply `0020` / `0029` / `0039`. [[concepts/finfluencer-ticker-pick-lookup]]

**Prediction Scores sync (2026-10-30):** Step 14c of `supabase_sync_pipeline` (`score_recent_signals` → `dagster_sync.mat_pick_scores`) syncs `public.pick_scores` (`stars`, `score_pct`, `explanation_text`, `context_line`, `window_end_session`) to Supabase (`merge` strategy keyed on `signal_id`). Guarded by pre-flight `check_active_scoring_model_preflight` and post-sync `pick_scores_coverage` check. [[concepts/prediction-scores]]

**Backtest price sync, US-session projection & `10x` spike holdback (2026-11-21):** `build_mat_instrument_daily_prices_sql` (`gor_dagster/assets/backtest_price_sync.py`) projects deduplicated `PriceHistory` onto settled US `TradingCalendar` sessions (`cal_history` from `2017-12-20`, `projection_cal` bounded `2018-01-01`..`MAX(SPY.trade_date)` while keeping `cal` future-capable for 126-session open holds) before `LAG(adj_close)`, setting `adj_open = adj_close` and `open_ret = 0.0` on off-calendar carry-forwards so weekend `.CC` crypto moves and US-holiday foreign moves compound properly and non-calendar rows are pruned. `check_backtest_price_spikes` (`>= 10x` guard via `scripts/manifests/backtest_price_spikes.yaml`) holds back only step-16 `sync_backtest_prices` (`SupabaseSyncConfig.backtest_prices_ok = False`, `SKIPPED_SPIKE_GUARD`) while publishing other tables and failing at run end; `scripts/clear_stale_backtest_snapshots.py` treats unmigrated production `backtest_user_runs` (`404`) safely as `0` stale rows. [backtest-price-fixes.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/backtest-price-fixes.md)

**Leaderboard portfolio alpha (2026-12-03):** Pure-NumPy portfolio builder and BigQuery consolidator (`gor_dagster/utils/portfolio_alpha.py`, `gor_dagster/assets/portfolio_performance.py` step `13c`, `daily_returns_sql()`, `under_radar_pick_flags()`, halving guard, shared byte-copied 43-case SHA-256 fixture `tests/fixtures/portfolio-alpha.json` matching `finfluencer-tracker` `backtest-calc` `method: 2`). Incremental Supabase sync populates `portfolio_performance`, `portfolio_yearly`, `mat_finfluencer_combined_performance` `pf_*` columns, and `mat_finfluencer_under_radar_portfolio`, retiring legacy per-pick annualised tables/columns (`finfluencer_yearly_performance`, `finfluencer_under_radar_ranking`, `ann_alpha`, `avg_ann_ret`, `information_ratio`). Includes `backtest_alarm.py` `alpha_mismatch` ERROR escalation (`0.1 pp` daily parity threshold), BigQuery `AAOX.US` split adjustment repair (`175` bars), and outreach/ads migration (`services/outreach_eligibility.py`, `scripts/draft_linkedin_outreach_intros.py`, `scripts/build_google_ads_variants.py`, `scripts/portfolio_alpha_counts.py`) to `pf_alpha` in `pp`. Live in production on `c4a596c2` (verified Dagster sync run `3591cdb2-90ae-48c5-8b51-29dd4442f84a`: `27` portfolio rows & `30` under-the-radar rows synced cleanly). See [leaderboard-portfolio-alpha.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/leaderboard-portfolio-alpha.md).

**Landing backtest showcase sync (2026-12-07):** Pure `build_backtest_showcase()` in `gor_dagster/utils/portfolio_alpha.py` (`START_INDEX = 10000`, `YEAR_FLOOR = 10`, wipeout clamping, `max_drawdown <= 0`, ISO-week points + bands `0..6`) feeds `dagster_sync.mat_landing_backtest_showcase` inside `gor_dagster/assets/portfolio_performance.py` step `13c` (`CREATE TABLE IF NOT EXISTS`, `MERGE` on `subject_slug`, inline retention guard preserving prior row on `None`). `gor_dagster/assets/supabase_upload.py` syncs it in step `16` with `json_columns=("portfolio", "spy", "weeks")` and `TABLE_THRESHOLDS["landing_backtest_showcase"] = 0` to `public.landing_backtest_showcase` (`method: 2`, zero individual picks/tickers). Live in production on `68e21953` (`supabase_sync_pipeline_job` synced `jim-cramer` `as_of=2026-12-04`, `414` weeks). See [landing-feeds-backtest-update.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/landing-feeds-backtest-update.md).

The app does not write to synced analytical tables — signal and performance data flow BigQuery → Supabase.

Docs: [Supabase Schema Spec](file:///Users/andreskull/gor_dagster/docs/architecture/supabase-schema-spec.md), [Supabase Sync Architecture](file:///Users/andreskull/gor_dagster/docs/architecture/supabase-sync-architecture.md)

### Pipeline monitoring dashboard

A Dash/Plotly **pipeline dashboard** (`pipeline_dashboard/`) with real-time metrics. Sections: STT/SI/FE process monitoring, recursive SI monitoring, **Model Quality Comparison** (SI/FE proxies by `llm_config_id` + model family — **2026-07-27**), LinkedIn/instrument curation, costs, errors, **Scoring Models** (`/scoring-models` — **2026-10-30**), and a local **Users** page (`/users`). Family map: `pipeline_dashboard/config_registry.py` `config_id_to_family`.

**Scoring Models page (`/scoring-models`, 2026-10-30):** Tracks `blend_w50_v1` walk-forward model versions (`pipeline_dashboard/scoring_models_*.py`), realized 6M/1Y out-of-sample star-bucket performance (`5★` vs `1★` spread, hit rates, monotonicity), feature importances, and historical cutoff training drift (`current_eligible_train_rows`, `unaccounted_train_rows`, `unaccounted_train_pct`, `retrain_status`). Surfaces a red badge on `⭐ Models` in the global header whenever a `status = 'candidate'` model awaits review, and renders a **Candidate Model Notification Banner** with one-click **🚀 Promote to Active** (`promote_model_version`) and **✕ Dismiss / Retire** (`retire_model_version`) actions. Permanent doc: [prediction-scores.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/prediction-scores.md). Runbook: [prediction-scores-model-training.md](file:///Users/andreskull/gor_dagster/docs/runbooks/prediction-scores-model-training.md).

**Users page (2026-09-24; test list moved 2026-09-25):** Lists Finfluencer Tracker auth users for production and development. The Test checkbox writes `internal_accounts` in that environment's Supabase project. Marked users stay in the table and drop out of the production count and chart. The local id file and the hardcoded delete-email list are gone. Delete re-reads the list and requires an email row with `can_delete`. Table is last-sign-in order, 20 per page, email filter. Onboarding columns come from `user_onboarding_preferences` (`motivation`, `followed_shows`). Production chart: cumulative spectator/trader lines plus daily new-signup bars; window 1Y (default), 6M, 3M, 1M. Permanent docs: [pipeline-dashboard-users.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/pipeline-dashboard-users.md), [landing-tour-improvements.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/landing-tour-improvements.md).

Docs: [Pipeline Dashboard Architecture](file:///Users/andreskull/gor_dagster/docs/architecture/pipeline-dashboard-architecture.md), [pipeline-dashboard-users.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/pipeline-dashboard-users.md), [gemini-35-flash-lite-migration.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/gemini-35-flash-lite-migration.md)

---

## Deployment and infrastructure

- **Hybrid Dagster Cloud** — Dagster Cloud manages orchestration; a GCE VM (`AGENT_VM_MACHINE_TYPE_PROD`, e.g. `e2-standard-4`) runs the agent in Docker
- **Separate staging VM** — `AGENT_VM_MACHINE_TYPE_STAGING` (e.g. `e2-medium: 2 vCPU, 4GB`) for branch deployments; resource constrained, avoid heavy parallelism
- **Default executor: `max_concurrent: 2`** — prevents GCE VM contention. Jobs that need different behaviour override explicitly (e.g. `instrument_resolution_job` uses `in_process_executor`)
- **Dagster Cloud orchestration credits** — hybrid deployment bills credits for orchestrated runs; cadence and run fan-out are tuned per [Dagster Cloud credit optimization](file:///Users/andreskull/gor_dagster/docs/architecture/features/dagster-cloud-credit-optimization.md) (e.g. Supabase sync **N=8** in production via `SUPABASE_SYNC_INTERVAL_HOURS_PROD`, PP resolution sensor **2h** minimum interval)
- **`in_process_executor` for DNS-sensitive jobs** — multiprocess child workers can't resolve `gor.agent.dagster.cloud`; use `in_process_executor` as workaround
- **Deploy flow**: Agents commit and push `staging` (`Agent branch: staging`); pushing `staging` does not auto-deploy (`.github/workflows/docker-deploy-branch.yml` is `workflow_dispatch`). Promoting to `main` (`git push origin main`, owner-only) triggers GitHub Actions → Docker image → GCR → GCE agent.
- **Environments**: `local` (filesystem I/O), `staging` (branch deploys), `production` (main branch). BigQuery uses the production datasets (`dagster_prod` in `europe-north1`; `dagster_shared` and `dagster_prices` in `US`) across environments — see [[entities/bigquery]].

Docs: [Pipeline Overview and Components](file:///Users/andreskull/gor_dagster/docs/architecture/pipeline-overview-and-components.md), [Environment, Deployment and Monitoring](file:///Users/andreskull/gor_dagster/docs/operations/environment-deployment-and-monitoring.md), [Sensor Deployment Limitations](file:///Users/andreskull/gor_dagster/docs/operations/sensor-deployment-limitations.md), [Deployment Strategy](file:///Users/andreskull/gor_dagster/docs/architecture/deployment-strategy.md), [Infrastructure](file:///Users/andreskull/gor_dagster/docs/architecture/infrastructure.md), [Agent VM Machine Type Split](file:///Users/andreskull/gor_dagster/docs/operations/agent-vm-machine-type-split.md)

---

## Code structure

```
gor_dagster/
├── gor_dagster/
│   ├── assets/           ← @asset definitions (14 files, flat — NO subfolders)
│   ├── services/         ← standalone business logic (BigQueryLLMWriter)
│   ├── integrations/     ← adapters between systems (TokenMetrics ↔ BigQuery)
│   ├── models/           ← Pydantic models (13 files: token, speaker, STT, transcript)
│   ├── resources/        ← Dagster resource definitions (GCP, LLM, STT)
│   ├── configs/          ← pipeline_eligibility.py, inline_f1_config.py
│   ├── jobs/             ← job definitions
│   ├── prompts/          ← LLM prompt templates
│   ├── sql/              ← schemas/ and views/
│   └── utils/            ← 25+ utility modules
├── configs/              ← version-controlled YAML configs loaded at runtime
├── sql/schemas/          ← table CREATE scripts
├── sql/views/            ← ActionableSignal.sql and other views
├── scripts/              ← analysis, comparison, and batch scripts
└── tests/
```

Key rule: `assets/` must stay flat — Dagster breaks if assets live in subdirectories.

Key rule: all Python code must be written to `.py` files before execution — never `python -c "..."` inline (breaks approval flow in Cursor/Antigravity).

---

## Architecture decisions (permanent record)

| Decision | Rule |
|---|---|
| Cramer strategy simulator (read-only BigQuery, `5★`-latest clock, `logs/`-only) | Exits (`close_long` and opposite-direction shorts) fill at next trading session `adj_open`; under `clock = 'extended'`, held positions extend at `S + 126` to `latest_long_call_session + 126` iff no open exit applies and the latest scored long call strictly before `planned_last_session` scored `stars == 5` (any intervening `1★–4★` overwrites earlier `5★` and prevents extension; a `5★` on `planned_last_session` sells at close and queues next-session `re_entry`); 20 canonical-ticker slots via `mat_share_class_tickers` with opening `figi_id` pinning; missing `adj_open`/`adj_close` logs `skipped` (`$0` commission) while sells/halves/top-ups retry until 5 consecutive missing sessions trigger a `delisted` sell at `last_known_close` and new entries/resizes drop immediately; `scripts/run_cramer_strategy.py` enforces read-only `SELECT`/`WITH` BigQuery queries and `logs/`-only CSV/HTML output, leaving `portfolio_alpha.py`, `backtest_price_sync.py`, and Supabase untouched (2026-12-06). [cramer-strategy.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/cramer-strategy.md) |
| Portfolio alpha (NumPy consolidator + shared 43-case SHA-256 parity) | Compute `3M`/`6M`/`1Y` group portfolios in `gor_dagster` (`portfolio_alpha.py`, step `13c`) matching Cloud Run `backtest-calc` `method: 2` TS via the shared 43-case SHA-256 fixture (`1e-9` internal / `0.0005` cross-language tolerance), using whole-history closes/cancels with group-filtered opens, evidence thresholds (`>= 20` stocks, `>= 50%` invested, `U <= 7.5 pp`), daily `0.1 pp` `alpha_mismatch` ERROR escalation (`backtest_alarm.py`), and retiring legacy per-pick annualised tables/columns (`finfluencer_yearly_performance`, `finfluencer_under_radar_ranking`, `ann_alpha`, `avg_ann_ret`, `information_ratio`) (2026-12-03). [leaderboard-portfolio-alpha.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/leaderboard-portfolio-alpha.md) |
| Backtest price US-session projection & `10x` spike holdback | Keep `cal` future-capable for 126-session open holds while bounding `projection_cal` to `2018-01-01`..`MAX(SPY.trade_date)` and computing `LAG(adj_close)` across projected US sessions (`adj_open = adj_close`, `open_ret = 0.0` on off-calendar carry-forwards). On un-allowlisted `ret`/`open_ret` `>= 9.0` or `<= -0.90`, hold back only step-16 `sync_backtest_prices` (`SupabaseSyncConfig.backtest_prices_ok = False`, `SKIPPED_SPIKE_GUARD`) so clean Supabase `instrument_daily_prices` remain untouched while leaderboards and morning feed emails still publish. Delete stale unhidden `backtest_user_runs` rows instead of nulling `snapshot_payload` in place (2026-11-21). [backtest-price-fixes.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/backtest-price-fixes.md) |
| Instrument identity, ticker tenancy & price integrity guards | Temporal ticker tenancy (`v_ticker_tenancy`, migrations `022`–`026`) bounds every `(ticker_symbol, namespace)` interval to `[start_date, end_date)` across `US`, `exchange:<CODE>`, and `crypto:<SYMBOL>`; `market_sync` isolates US bulk ingestion from per-symbol benchmark/VIX/crypto/foreign refreshes with `on_stored_basis` anchoring, drops `gap_fill_price_history`, filters `PriceQuarantine`, and tracks corporate spin-offs via `scripts/manifests/spinoff_events.yaml`; `choose_listing` selects the highest 180-day USD traded-value line (keeping US within 2x near ties), enforced by blocking pre-sync checks on `consolidate_sync_tables` (2026-11-13). [instrument-identity-and-price-integrity.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/instrument-identity-and-price-integrity.md) |
| Agent rules in `AGENTS.md` & safe `pytest` track | `AGENTS.md` (80 lines, `Agent branch: staging`, `CLAUDE.md` = `@AGENTS.md`) replaces the 1,150-line `CLAUDE.md`, `.cursor/rules/`, and `.agent/` (2026-11-12). Never run a bare `poetry run pytest` (rewrote production transcripts on 2026-11-06); safe local command is `poetry run pytest -m "not expensive and not integration" --ignore=tests/test_speaker_attribution_regression.py` ([development-commands.md](file:///Users/andreskull/gor_dagster/docs/operations/development-commands.md)). Production write/migration scripts run `--dry-run` autonomously and `--execute` after owner consent. |
| Three-way BigQuery DDL rule | (a) Core pipeline tables (`dagster_prod`, `dagster_shared`, `dagster_prices`) change via numbered `gor_dagster/sql/migrations/NNN_<name>.sql` + idempotent `scripts/apply_NNN_<name>.py` (`--dry-run` + `INFORMATION_SCHEMA` check, applied before dependent code deploys); (b) views in `gor_dagster/sql/views/` deploy via `scripts/deploy_*_view.py` / `scripts/update_*_view.py` (`ActionableSignal.sql` is also deployed by `admin_actionable_signal_view_applied`); (c) single-asset-owned tables (`mat_*` sync tables, `SyncRunLog`, `scoring_methods` / `scoring_model_versions` / `pick_scores` / text history) create/extend inline with `IF NOT EXISTS` (2026-11-12). [schema-and-migration-rules.md](file:///Users/andreskull/gor_dagster/docs/architecture/schema-and-migration-rules.md) |
| Prediction scores (`blend_w50_v1`) registry, write-once scoring & cutoff drift retraining | Strictly train on completed `is_kept = TRUE` 6M picks (`evaluation_end_date < train_cutoff_date`). Keep at most one `status = 'active'` model per `train_cutoff_date` ($T_k$) in `dagster_shared.scoring_model_versions` so `score_recent_signals` routes each pick to its matching $[T_k, T_{k+1})$ cutoff model without overwriting existing `dagster_shared.pick_scores` rows. Monthly schedule (`0 5 1 * *` UTC) registers new monthly models as `status = 'candidate'` for human promotion via the `/scoring-models` Candidate Banner, and automatically retrains + rescores any closed historical cutoff exceeding both `>= 500` new rows and `>= 5%` growth (`retrain_drifted_cutoff_models` + `rescore_cutoff_window`) (2026-10-30). [[concepts/prediction-scores]] |
| Transistor share ID (Pattern 9) | Pattern 9 matches the first 8-hex segment of `media.transistor.fm/{id}/{hash}.mp3` for *In the Money with Amber Kanwar* (`content_source_id` `5a768ce1-3e15-4029-b66a-e7d520c6018f`, 15th `podcast_rss` source). The post-redirect `audio.transistor.fm` URL is not an id. Show id is the channel podcast GUID. Wrapped 2026-11-05. [in-the-money-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/in-the-money-ingestion.md) |
| Omny clip UUID; pagination is the job | Pattern 8 matches `omny.fm/d/clips/{org}/{program}/{clip}/audio.mp3` on the raw enclosure, including a Podtrac prefix. The unbounded fetch follows `atom:link rel="next"`; the sensor head probe stays on page 1. A crashed catalog resumes when the next new episode launches the job (2026-10-14). |
| Episode-title speaker hint & title guard | Publisher episode titles provide authoritative guest spellings. Spoken transcripts frequently misspell guest names phonetically (e.g., "Maren" vs "Mohnish Pabrai", "Bill Miller" variants). Title hints seed recursive SI bootstrap canonicalization to fix attributions before window passes. `decide_title_guard` overrides `AUTO_CREATE` in speaker resolution, matching the canonical finfluencer with an `is_misspelling = TRUE` alias or queueing `TITLE_GUEST_MISMATCH` (2026-10-25). [[concepts/episode-title-speaker-hint]] |
| ActionableSignal is a VIEW | Never delete from the VIEW. Delete from `PotentialPrediction` directly. The VIEW reflects automatically. |
| STT transcript bucket hardcoded | `gor-stt-transcripts` is hardcoded in `definitions.py` line 206. Different from `GCS_BUCKET_NAME` (which is `gor-media-prod`). |
| Load jobs only, no streaming inserts | Streaming inserts trigger a buffer that prevents row deletion. Always use BigQuery load jobs. |
| `in_process_executor` for DNS-sensitive jobs | Multiprocess child workers fail to resolve Dagster Cloud hostname. Use `in_process_executor` for affected jobs. |
| All Dagster packages pinned, upgraded together | `dagster`, `dagster-cloud`, `dagster-gcp`, `dagster-postgres` all at 1.10.19. Never upgrade one without the others. |
| `max_concurrent: 2` default | Prevents GCE VM resource contention. Override explicitly per job when needed. |
| BigQuery as system of record, Supabase as read-replica | All writes go to BigQuery. Supabase is synced nightly. App reads Supabase, never writes to synced tables. |
| UTC timestamps everywhere | All timestamps must use UTC. `+00:00` timezone indicator is mandatory. |
| Signal date uses `ContentSourceTimingConfig` | `pubDate` from RSS is not air date. Each content source has a timing strategy: `scheduled_title_date`, `publication_driven`, etc. |
| Performance truncation includes implicit flip | Same finfluencer + instrument: opposite-direction `start_*`/`hold_*` truncates prior position; see [[concepts/signal-performance]]. |
| No mocks in tests | All tests must use real APIs, real BigQuery, real GCS. No mocks, stubs, or test doubles for external services. |
| Dagster Cloud credit hygiene | Tune sensors/schedules and `RunRequest` fan-out for hybrid orchestration credits; permanent write-up: [dagster-cloud-credit-optimization.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/dagster-cloud-credit-optimization.md). |
| BigQuery bytes + PotentialPrediction guardrail | Partition predicates on hot reads; **`require_partition_filter`** on production `PotentialPrediction`; local lint `check_no_select_star.py`; checklist [bigquery-cost-checklist.md](file:///Users/andreskull/gor_dagster/docs/operations/bigquery-cost-checklist.md); program summary [bigquery-cost-optimization.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/bigquery-cost-optimization.md). |
| Resolution re-attempt + JW matcher | Frozen PIR/PSR re-enter only when `reattempt_eligible=TRUE`. JW instrument matcher; speaker fuzzy **0.935**; org-conflict override off. Alias on every auto-resolve. [[concepts/resolution-pipeline-efficiency]] |
| Curation learning (P1/P2/P3) | Fund-noise similarity always on; unique-ticker bar **0.85**; Stage **0.75** promotion (≥2 manual curations). Sensor flags on **2026-07-07**. [[concepts/curation-learning]] |
| Post-cutoff IPO + ticker tenancy | FE emits a spoken name without a required ticker. Tradability is the first EOD bar, captured reactively. A reused symbol resolves to the owner on the episode date via `v_ticker_tenancy`. Delisted former owners stay performance-NULL. Wrapped **2026-09-28**. [[concepts/post-cutoff-ipo-resolution]] |
| Transcript hydration canonical utils + FR-6 | Hot path in `transcript_hydration_utils.py`; O(U log W + W) index; `MEMBERSHIP_TOL=0.01`; asset re-exports only. Golden speaker accuracy unchanged (scorer bypasses hydration artifact). [hydration-performance-optimization.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hydration-performance-optimization.md) |
| SPY single benchmark FIGI | SPY/US canonical FIGI **`BBG000BDTBL9`**; FI UUID unchanged; dashboard FIGI-first + ticker/exchange fallback; daily `spy_single_identity` asset check; performance exit uses as-of price join. [spy-canonical-figi-consolidation.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/spy-canonical-figi-consolidation.md) |
| Podcast RSS SI discovery | `si_sensor` queries all active `podcast_rss` ContentSources via `get_podcast_rss_content_source_ids()` — no per-onboarding allowlist (2026-07-01). [hidden-gems-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hidden-gems-ingestion.md) |
| Pattern 6 Megaphone ARML | `extract_episode_id_from_enclosure_url()` branch for `feeds.megaphone.fm/{slug}` shows with `ARML{digits}.mp3`; Megaphone slug valid as `ContentSource.external_id`. [hidden-gems-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hidden-gems-ingestion.md). Reused without code change for Investing Unscripted (**2026-07-27**) and Chit Chat Stocks (**2026-08-02**). |
| Pattern 7 Megaphone PPLLC | Last enclosure branch for `PPLLC{digits}.mp3`; Megaphone slug `PPLLC…` as `external_id`. Shared TCP/APO/ARML/PPLLC matcher anchors prefix to the **final path segment**; `.mp3` only. [intrinsic-value-podcast-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/intrinsic-value-podcast-ingestion.md). |
| Show name vs slug freeze | Trim iTunes network suffixes on `ContentSource.name` **before** first `mat_shows` sync; slugs do not follow a later rename. `details_bq` overwrites name from RSS title. [intrinsic-value-podcast-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/intrinsic-value-podcast-ingestion.md). |
| Finfluencers Directory on every podcast onboarding | Playbook Requirement 12 / PR 5: revise gor-blog `docs/directory/index.md` (+ `_profiles.json` for Covered). [onboarding-new-podcast-source.md](file:///Users/andreskull/gor_dagster/docs/operations/onboarding-new-podcast-source.md); example [investing-unscripted-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/investing-unscripted-ingestion.md) |
| No onboarding idempotency requirement | Former playbook Requirement 9 (safe re-runs) retired **2026-08-19**. Proven across prior shows; do not include in new specs. Manual `add_new_rss_source_job` re-launch was already dropped **2026-08-01**. |
| Apple ID → RSS via iTunes lookup | When only an Apple Podcasts ID is known, preflight may call `itunes.apple.com/lookup?id=…` for `feedUrl`, then derive `external_id` from the host feed slug. [chit-chat-stocks-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/chit-chat-stocks-ingestion.md) |
| ElevenLabs mono-speaker SI hardening | Resplit at unify (120s windows); auto-heal at SI load from GCS raw (`elevenlabs_unified_heal.py`); healable stuck exclusion; merged-segment coverage via `merge_metadata.merged_utterances`. [hidden-gems-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hidden-gems-ingestion.md) |
| Long-episode catalog hold | Hide a new `podcast_rss` source with `ContentSource.url` NULL until one proof episode passes STT, SI, and FE. ElevenLabs waits: signed URL 14400s, POST 3600s, poll 7200s (credit pacing unchanged). A merged monologue’s real end is `utterance_end`; an FE window can end after the last prediction. Directory card only after `/show/{slug}` returns 200. [hedge-fund-tips-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hedge-fund-tips-ingestion.md) |
| Clip-per-segment proof before release | Schwab Network clips are one guest segment each (median 7.2 min). Hold with `ContentSource.url` NULL until 20 hand-labelled clips pass: at least 8 of 13 guest clips produce predictions and at least 80% credit the labelled guest. The hold does not stop speech-to-text. Description hints rename a misheard guest and do not seed a speaker. A later draw of 20 was 7 of 8, so the source stayed released (2026-11-12). [schwab-network-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/schwab-network-ingestion.md) |
| Recursive LLM extraction (memory-centric SI/FE) | Algorithm wrapped **2026-07-01**; production model **`si-gem35fl-recursive`** (@450s) / **`fe-gem35fl-recursive`** (@1800s) since **2026-07-27**. Batch backlog delivery: `docs/features/batch-integration/` Phase 5. [recursive-llm-extraction.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/recursive-llm-extraction.md) |
| Gemini 3.5 Flash-Lite migration | Dual cost/quality gate; SI cost waiver @450; four ladder surfaces distinct; ActionableSignal `fe-gem35fl-recursive` priority 1; dashboard quality-by-family. Wrapped **2026-07-27**. [gemini-35-flash-lite-migration.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/gemini-35-flash-lite-migration.md) |
| ContentItem load-job idempotency | RSS batch dedupe + `content_item_insert_already_present` guard prevents duplicate physical rows on load-job retry (2026-06-30). Extends [contentitem-dedupe-and-cleanup.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/contentitem-dedupe-and-cleanup.md) |
| CNBC IPO scoreboard (SPCX v1) | BQ snapshot mats → Supabase RPC `get_ipo_scoreboard_page`; since-call perf SQL; public `/cnbc-ipo`; **kept picks only** in UI; social + blog deferred. [cnbc-ipo-scoreboard.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/cnbc-ipo-scoreboard.md) |
| LinkedIn enrichment (trust-tiered) | Discovery never auto-writes profiles; trusted-only Supabase sync; published audit 100% trusted-or-none; no third-party LinkedIn API (2026-07-23). [[concepts/linkedin-enrichment]] |
| Foreign listing resolution & listing policy | TSX (`TO`) and TSXV (`V`) listing profiles; `choose_listing` keeps profile rows, redirects liquid dual-listed lines to `.US`, and rejects OTC mirrors; EODHD symbol list caching; contained-name rule blocks false subsets (`Magna` vs `Magna Mining`); 465 prediction rows and 185 aliases repointed, 104 vacated FIGI-less rows deleted (2026-10-25). [[concepts/foreign-listing-resolution]] |
| Near-duplicate finfluencer detection & merge spelling | `duplicate_pair_match` (`gor_dagster/utils/person_name_match.py`) + BigQuery SQL mirror `person_name_parts_sql` power the Duplicates tab (`NEAR_NAME`), CLI script, and create-dialog warning. Merges always target `KEEP` (`near_name_spelling="keep_target" \| "use_source"`); `is_misspelling` is a descriptive label that `SpeakerMatchScorer` does not filter out; dismissals in `FinfluencerPairDismissal` are keyed by UUID so merging does not carry over dismissals (2026-10-22). [near-duplicate-finfluencers.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/near-duplicate-finfluencers.md) |
| Ads review is shared files, not a Dagster job | Claude (manual) and Grok (08:10 Europe/Tallinn routine `Ads morning review`) follow `scripts/marketing_daily/ads_review/REVIEW.md`. STATE updates without approval; the procedure changes only on an approved task-change. Review bots stay read-only; ank applies approved Google and Reddit changes. Runs commit and push `staging`. Do not follow `GROK_REVIEW.md` (stale after a merge). [ads-review-human-in-the-loop.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/ads-review-human-in-the-loop.md) |
| Google Ads creatives (manual PMax) | Resolve in Python, render in tracker Chromium, write-once GCS. Rank featured subject on scored picks, not alpha. Subject period moved from `1y` to `6m` on **2026-09-27** (`HOLDING_PERIOD` in `build_google_ads_variants.py` — working tree only at wrapup). Live run **`2026-09-04T0804Z`** (V1 + V4) was still `1y`. No Dagster schedule, no Google Ads API. [[concepts/google-ads-creative-assets]] |
| Profile pages: show open, ticker masked | Show profiles and the show leaderboard are open to **everyone** including paid panelists' show-scoped performance — the paywall lives on the finfluencer's own profile, not a show's view of that panelist; show-scoped reads use `SECURITY DEFINER` RPCs so tier-RLS on `signals` can't make a paid panelist vanish. Ticker pages are login-gated as a whole; within them, a paid finfluencer's per-finfluencer alpha and pick cards are masked for free users via per-row `CASE WHEN f.is_free_tier OR get_user_tier() IN (...)`. **2026-05-25**. [finfluencer-and-show-profiles.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/finfluencer-and-show-profiles.md) |
| Retiring LLM models — refuse, do not substitute | Eleven eval configs (`si-claude-sonnet-4.5`, `tk_c45_*`, `tk_gpt51_*`) refuse new runs at `create_from_config` and batch submit; Sonnet 4.5 snapshot and `gpt-5.1` refused on the model send path without remapping. Registry + pricing rows stay for historical cost; production SI/FE unchanged (2026-10-07). [retiring-llm-models.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/retiring-llm-models.md) |
| Sector calls resolve through the registry first | A known sector label resolves to its concept's ETF (GICS = the benchmark ETF) even when a curator alias exists; a dismissed hash stays dismissed; an unknown label uses its alias, else the Human queue. The seed never deletes and refuses to write when an ETF ticker is not exactly one `FinancialInstrument` row. No remap of earlier sector links (2026-09-30). [[concepts/sector-etf-registry]] |
| Information Ratio, not a return Sharpe | Leaderboard and profile cards use mean annualized alpha over its sample standard deviation, kept picks only, NULL below 20. One BigQuery helper, a Postgres twin, and `IR_MIN_PICKS`. Sharpe columns are gone. Wrapped **2026-09-29**. [[concepts/information-ratio]] |
| Widget added ≠ widget shipped | A render gate should be checked against a random baseline (exact binomial, not eyeballed) before trusting "clearly away from random" copy; a metric resting on ~10% of a person's data points is noise next to a full-sample average (hit rate, alpha, Sharpe) that already answers the same question. FR-1.11 (top/bottom decile capture, "Needle finder"/"Value trap") cancelled **2026-09-28** on both grounds before T-M15.1 was built. [finfluencer-and-show-profiles.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/finfluencer-and-show-profiles.md) |

---

## Completed architecture features

Permanent docs under `docs/architecture/features/` (post-`/wrapup`).

| Completed | Topic | Doc |
|---|---|---|
| 2026-12-07 | Landing backtest showcase sync (cross-repo) — pure `build_backtest_showcase()` (`utils/portfolio_alpha.py`), `dagster_sync.mat_landing_backtest_showcase` inside step `13c` (`portfolio_performance.py`, inline retention guard), `json_columns` + `TABLE_THRESHOLDS = 0` upload (`supabase_upload.py`), live in production `68e21953` (`jim-cramer`, `method: 2`, `as_of=2026-12-04`, `414` weeks) | [landing-feeds-backtest-update.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/landing-feeds-backtest-update.md) |
| 2026-12-06 | Cramer strategy — read-only 20-slot portfolio simulator (`gor_dagster/utils/cramer_strategy.py`), interactive HTML diary generator (`gor_dagster/utils/cramer_strategy_report.py`), BigQuery CLI sweep runner (`scripts/run_cramer_strategy.py`), and `48` deterministic offline unit tests (`tests/test_cramer_strategy.py`) for Jim Cramer's 6M `5★` calls; selected live candidate **Information Technology + Communication Services, `hold / quarterly / extended`** (`2019-01-02` → `2026-12-04`, 1,993 sessions: `$66,961.58` ending value, `27.18%` CAGR vs SPY `16.14%` & QQQ `20.74%`, `18/20` names held, `197/197` extensions `5★`, Max DD `-50.17%`, Sharpe `0.766`); live fact sheet & frozen score snapshots follow under `cramer-live-strategy` in `finfluencer-tracker` | [cramer-strategy.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/cramer-strategy.md) |
| 2026-12-03 | Leaderboard portfolio alpha (cross-repo) — pure-NumPy portfolio builder (`utils/portfolio_alpha.py`, `portfolio_performance.py` step `13c`, `daily_returns_sql()`, `under_radar_pick_flags()`, halving guard), shared 43-case SHA-256 fixture (`tests/fixtures/portfolio-alpha.json`), `portfolio_performance` / `portfolio_yearly` / `mat_finfluencer_combined_performance` (`pf_*`) / `mat_finfluencer_under_radar_portfolio` sync, `backtest_alarm.py` `alpha_mismatch` ERROR escalation (`0.1 pp`), `AAOX.US` split repair (`175` bars), outreach/ads migration to `pf_alpha` in `pp`, legacy per-pick table/column retirement, live prod `c4a596c2` (run `3591cdb2-90ae-48c5-8b51-29dd4442f84a`) | [leaderboard-portfolio-alpha.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/leaderboard-portfolio-alpha.md) |
| 2026-12-01 | Closing Bell RSS onboarding (18th `podcast_rss` source, `content_source_id` `1b6e441a-367a-41e7-936f-766e9e9c38e4`; Pattern 1; 2,500/2,500 downloaded; directory `closing-bell`; America's Deficit Reckoning did not duplicate Fast Money's Daniel Ivascyn / TLT) | [closing-bell-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/closing-bell-ingestion.md) |
| 2026-11-21 | Show entry timing — switched *CNBC Halftime Report* and *The Morning Filter* (`09:00:00`–`09:45:00` ET) from `same_day_close` to `next_market_open` across `source_timing_config.py`, `ContentSourceTimingConfig`, `ActionableSignal`, `SignalPerformance`/`_pruned` (`111,679`/`71,835` rows replaced by `111,383`/`71,801`), `SignalSequence`, and 17 `mat_*` tables; synced dev (`base_version = 12`) & prod (`base_version = 21`) Supabase; hardened `seed_content_source_timing_config.py` (DML) & `repair_signal_performance.py` (`--reason`), added `reset_timing_backtest_snapshots.py` & `verify_show_entry_timing.py`; Joe Terranova prod `backtest_compute` `+235.1%` → `+192.52%` vs S&P 500 `+209.31%` | [show-entry-timing.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/show-entry-timing.md) |
| 2026-11-21 | Backtest price fixes — `build_mat_instrument_daily_prices_sql` settled US-session projection capped at `SPY`'s max bar before `LAG(adj_close)` (`open_ret = 0.0` on off-calendar carry-forwards), purged 3 OTC spike bars (`SICPQ`, `HRBR`) and fixed 2 `HRBR` `0.0101` stub opens (*The Compound and Friends* max drawdown `-79.7%` → `-28.7%` on prod `base_version = 17`), `10x` spike guard + `SKIPPED_SPIKE_GUARD` step-16 holdback, snapshot cleaner + parity verifier (`404`-safe for unmigrated prod) | [backtest-price-fixes.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/backtest-price-fixes.md) |
| 2026-11-14 | ElevenLabs Scribe v3 — new transcriptions use `elevenlabs_scribe_v3` (v1 and v2 stay valid, order v3 → v2 → v1); SI sensor discovers v3 only; `transcribe_v3_when_older_exists` defaults false | [elevenlabs-scribe-v3-evaluation.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/elevenlabs-scribe-v3-evaluation.md) · [[decisions/scribe-v3-default]] |
| 2026-11-13 | Instrument identity and price integrity — `v_ticker_tenancy` (migrations `022`–`026`), `DelistedSecurityIndex`, SEC EDGAR ISIN fallback, isolated bulk vs per-symbol price sync without `gap_fill_price_history`, `spinoff_events.yaml`, point-in-time `vix_at_signal` (0 NULLs), `choose_listing` policy, and blocking `consolidate_sync_tables` integrity checks | [instrument-identity-and-price-integrity.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/instrument-identity-and-price-integrity.md) |
| 2026-11-19 | Under-the-radar pickers — step 14b writes `dagster_sync.mat_finfluencer_under_radar_ranking` from less-popular stock picks (100 most-mentioned, 12 months, judged at the pick). The daily sync upserts `public.finfluencer_under_radar_ranking`. Share classes come from `SHARE_CLASS_MAP`. Live since 2026-10-13 | [under-the-radar-pickers.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/under-the-radar-pickers.md) · [[concepts/under-the-radar-pickers]] |
| 2026-11-12 | Schwab Network RSS onboarding (17th `podcast_rss` source, `content_source_id` `2692382b-dabf-452a-a69f-60196e00ff5e`; Pattern 5; proof gate 17/17; live feed 9,975/9,975; directory card without a profile link) | [schwab-network-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/schwab-network-ingestion.md) |
| 2026-11-12 | Market Hang RSS onboarding (16th `podcast_rss` source, `content_source_id` `7bc1811a-6303-4562-8dca-fbba72080eef`; Pattern 1; 37/37 downloaded; show page live and shows 0 picks; gor-blog `development` directory card links to `/show/market-hang`) | [market-hang-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/market-hang-ingestion.md) |
| 2026-11-10 | Share-class identity — `utils/share_classes.py` is the one map (seven companies, 14 tickers). `mat_share_class_tickers` syncs it incrementally to `public.share_class_tickers` (threshold 20, never a full refresh). Ticker history and `context_line` use the canonical ticker and the company name; model inputs stay on the raw ticker. Backfill `backfill_share_class_ticker_history` wrote 2,301 production rows on 2026-11-09 | [share-class-identity.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/share-class-identity.md) · [[concepts/share-class-identity]] |
| 2026-10-30 | Prediction scores pipeline, model registry & dashboard — `blend_w50_v1` 6M outperformance scorer, per-cutoff `status = 'active'` registry (`[T_k, T_{k+1})`), `score_recent_signals` + `mat_pick_scores` sync, evidence-backed `"Why N stars?"` explanations, monthly validation gate, automatic cutoff drift retraining (`>= 500` rows & `>= 5%`), `/scoring-models` dashboard with Candidate Banner | [prediction-scores.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/prediction-scores.md) |
| 2026-11-05 | In the Money with Amber Kanwar RSS onboarding (15th `podcast_rss` source, `content_source_id` `5a768ce1-3e15-4029-b66a-e7d520c6018f`; Transistor Pattern 9; 175 downloaded of 182 on 2026-11-05; directory Covered `in-the-money-with-amber-kanwar`) | [in-the-money-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/in-the-money-ingestion.md) |
| 2026-10-25 | Episode-title speaker hint — publisher title spellings guide recursive SI bootstrap canonicalization, decide_title_guard prevents misspelled auto-creates, curation notes, 23 finfluencers corrected | [episode-title-speaker-hint.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/episode-title-speaker-hint.md) |
| 2026-10-25 | Foreign listing resolution — native TSX (`.TO`) and TSXV (`.V`) support, cached `ExchangeSymbolIndex`, `choose_listing` policy, hardened contained-name matching, Market Call show filter & queue tiles, 465 rows & 185 aliases repointed, 104 vacated FIGI-less OTC rows deleted | [foreign-listing-resolution.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/foreign-listing-resolution.md) |
| 2026-10-24 | Claude Haiku 5.5 evaluation & Option 3 Hybrid Routing — promoted si-haiku55-recursive for SI (+1.35 pp speaker accuracy, -52.5% cost, -54.9% latency); retained fe-gem35fl-recursive for FE; 4-tier fallback; memory fold boundary hardening | [claude-haiku-55-evaluation.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/claude-haiku-55-evaluation.md) |
| 2026-10-22 | Near-duplicate finfluencers — `NEAR_NAME` cards, `duplicate_pair_match` + SQL parity, `near_name_spelling` merge options, `FinfluencerPairDismissal` (migration 027), create-dialog warning, batched proof-segment `MERGE` | [near-duplicate-finfluencers.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/near-duplicate-finfluencers.md) |
| 2026-10-20 | Ads review — shared Claude/Grok machinery (Grok 08:10 routine; ank applies approved ad changes; runs push `staging`) | [ads-review-human-in-the-loop.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/ads-review-human-in-the-loop.md) |
| 2026-10-14 | Market Call RSS onboarding (Omny Pattern 8; job-only `rel="next"`; 1,006/1,006 downloaded; directory Covered `market-call`) | [bnn-market-call.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/bnn-market-call.md) |
| 2026-10-07 | Retiring LLM models — closed Sonnet 4.5 / GPT-5.1 eval configs; config-id + model-level refusal; historical artefacts readable | [retiring-llm-models.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/retiring-llm-models.md) |
| 2026-10-01 | Sector ETF registry switched on (sector calls → concept ETF; dismissed → registry → alias → human; Map to sector concept in the curation queue; merging seed) | [sector-etf-registry.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/sector-etf-registry.md) |
| 2026-09-29 | Information Ratio replaces Sharpe (kept-pick alpha / sample stddev, NULL below 20; Sharpe columns dropped) | [information-ratio.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/information-ratio.md) |
| 2026-05-17 | BigQuery cost optimization (partition guardrails, `SELECT *` lint, cost snapshots under `docs/operations/`) | [bigquery-cost-optimization.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/bigquery-cost-optimization.md) |
| 2026-05-30 | 7investing RSS onboarding (Anchor/Spotify; Patterns 4+5; SI monitored set) | [7investing-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/7investing-ingestion.md) |
| 2026-06-10 | Resolution pipeline efficiency (JW matcher, re-attempt, sweeps, alias-on-resolve) | [resolution-pipeline-efficiency.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/resolution-pipeline-efficiency.md) |
| 2026-06-15 | Transcript hydration performance optimization (O(U·W)→O(U log W + W), FR-6 membership, canonical utils) | [hydration-performance-optimization.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hydration-performance-optimization.md) |
| 2026-06-15 | The Acquirers Podcast RSS onboarding (Anchor/Spotify; Patterns 4+5; 8th SI source; 436 episodes) | [acquirers-podcast-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/acquirers-podcast-ingestion.md) |
| 2026-06-30 | SPY canonical FIGI consolidation (BL9 identity, dashboard fallback, guardrail, as-of performance exit) | [spy-canonical-figi-consolidation.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/spy-canonical-figi-consolidation.md) |
| 2026-07-07 | Curation learning — fund-noise similarity, unique-ticker bar, Stage 0.75 promotion | [curation-learning.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/curation-learning.md) |
| 2026-07-01 | Proof-segment speaker resolution (gate live, curation + backfill + sync verified) | [proof-segment-speaker-resolution.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/proof-segment-speaker-resolution.md) |
| 2026-07-01 | Recursive LLM extraction — memory-centric SI/FE (wrapped) | [recursive-llm-extraction.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/recursive-llm-extraction.md) |
| 2026-07-01 | Motley Fool Hidden Gems RSS onboarding (Pattern 6 ARML, Megaphone slug, STT pacing, source-agnostic SI; 2247 episodes) | [hidden-gems-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hidden-gems-ingestion.md) |
| 2026-07-11 | CNBC IPO scoreboard — SPCX public page, BQ→Supabase sync, OG/SEO; social + blog deferred | [cnbc-ipo-scoreboard.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/cnbc-ipo-scoreboard.md) |
| 2026-07-23 | LinkedIn enrichment — discovery + curation + published audit; trusted-only frontend sync; no third-party API | [linkedin-enrichment.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/linkedin-enrichment.md) |
| 2026-07-27 | Gemini 3.5 Flash-Lite migration — SI @450 / FE @1800; LinkedIn + tk slice; dashboard quality-by-family | [gemini-35-flash-lite-migration.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/gemini-35-flash-lite-migration.md) |
| 2026-07-27 | Investing Unscripted RSS onboarding (Pattern 6 twin; directory Covered; 272/272 downloaded) | [investing-unscripted-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/investing-unscripted-ingestion.md) |
| 2026-08-02 | Chit Chat Stocks RSS onboarding (Pattern 6 twin; iTunes feed discovery; 801/802 downloaded; Covered mapping deferred) | [chit-chat-stocks-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/chit-chat-stocks-ingestion.md) |
| 2026-08-11 | Signal source-quote restoration (forward fix, trim, backfill → Supabase) | [signal-source-quote-restoration.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/signal-source-quote-restoration.md) |
| 2026-08-11 | LinkedIn outreach intro personalization (match + Notion draft comments) | [linkedin-outreach-intro-personalization.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/linkedin-outreach-intro-personalization.md) |
| 2026-08-11 | LinkedIn outreach performance content (chart video + unpublished best-pick; manual LinkedIn send) | [linkedin-outreach-performance-content.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/linkedin-outreach-performance-content.md) |
| 2026-08-22 | The Intrinsic Value Podcast RSS onboarding (Pattern 7 PPLLC; 784/784 downloaded; directory Covered) | [intrinsic-value-podcast-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/intrinsic-value-podcast-ingestion.md) |
| 2026-09-04 | Google Ads creative assets (PMax images + video; V1/V4 live; write-once GCS) | [google-ads-creative-assets.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/google-ads-creative-assets.md) |
| 2026-09-20 | Sector-relative alpha (Vanguard ETFs/BTC, BQ performance, Supabase RPC, live leaderboards & widgets) | [sector-relative-alpha.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/sector-relative-alpha.md) |
| 2026-09-22 | Hedge Fund Tips with Tom Hayes RSS onboarding (Anchor Patterns 4+5; 359/359 downloaded; long-episode proof; directory deferred) | [hedge-fund-tips-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hedge-fund-tips-ingestion.md) |
| 2026-09-24 | Pipeline dashboard users screen (test-user exclusion, paging, onboarding columns, signup bars) | [pipeline-dashboard-users.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/pipeline-dashboard-users.md) |
| 2026-09-28 | Post-cutoff IPO resolution — optional ticker, first-tradable gate, `v_ticker_tenancy`; SpaceX recovered; BEAT split; returns for delisted former owners left NULL | [post-cutoff-ipo-resolution.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/post-cutoff-ipo-resolution.md) |
| 2026-09-28 | Social share previews (crawler unfurls for home, leaderboard, shows, profiles, CNBC IPO scoreboard) | [social-share-previews.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/social-share-previews.md) |
| 2026-09-28 | Finfluencer, show, and ticker profile pages (show pages + leaderboard open to everyone; ticker pages tier-masked; FR-1.11 top/bottom decile capture cancelled before build) | [finfluencer-and-show-profiles.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/finfluencer-and-show-profiles.md) |
| 2026-05-15 | Pytest `not expensive` green track (permanent reference; suite alignment) | [pytest-not-expensive-green.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/pytest-not-expensive-green.md) |
| 2026-05-14 | ContentItem deduplication, ingest guard, BQ apply pipeline | [contentitem-dedupe-and-cleanup.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/contentitem-dedupe-and-cleanup.md) — runbook [contentitem-dedupe-runbook.md](file:///Users/andreskull/gor_dagster/docs/operations/contentitem-dedupe-runbook.md) |
| 2026-05-14 | Compound and Friends (Pippa) RSS onboarding + SI allowlist extension | [compound-and-friends-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/compound-and-friends-ingestion.md) |
| 2026-05-12 | Morning Filter RSS onboarding (third podcast source) | [morning-filter-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/morning-filter-ingestion.md) |
| 2026-04-25 | Dagster Cloud credit optimization | [dagster-cloud-credit-optimization.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/dagster-cloud-credit-optimization.md) |
| 2026-05-04 | Signal pruning & hybrid performance serving | [signal-pruning-performance.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/signal-pruning-performance.md) |
| 2026-05-14 | DeepSeek-V4-Flash SI/FE production migration | [deepseek-v4-flash-migration.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/deepseek-v4-flash-migration.md) |

---

## Active features in progress

These live in **`gor_dagster/docs/features/`** — temporary until `/wrapup`; not indexed verbatim by wiki.

**Wrapped 2026-12-19:** `pick-verification/` → [pick-verification.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/pick-verification.md) (append-only `PickVerdict`/`PickVerificationSettings`/`PickVerificationRun`/`PickVerificationEvent` migrations `031`/`032`, shared `pick_verdict_sql.py` across `ActionableSignal` & `mat_signals`, `pv-gemdec2` → `pv-haiku55` chain with `0.951` expected precision & `6.7%` holdout `pick` removal, hourly sensor, `/pick-verification` dashboard, full backfill `92,798/92,798` / `20,224` removals / `$36.8387`, reversal verified at `20,355` total removed / `0` orphans / `1` restored, `r2` scoring refresh `13/13` cutoffs with `pvr_20261219_r2_cutoff_2026-12-01` promoted, `52` stale `backtest_user_runs` cleared at `base_version=143`, retired `finfluencer_yearly_performance` bridge removed, `PARSE_JSON` & `allow_nan=False` hardened. [[concepts/pick-verification]]. Temp folder removed.)

**Wrapped 2026-12-06:** `cramer-strategy/` → [cramer-strategy.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/cramer-strategy.md) (read-only 20-slot simulator + HTML diary for Jim Cramer's 6M `5★` calls; selected **IT + Communication Services, `hold / quarterly / extended`** — `$66,961.58`, `27.18%` CAGR vs SPY `16.14%` & QQQ `20.74%`, `197/197` extensions `5★`, 48 offline unit tests; live tracking follows under `cramer-live-strategy` in `finfluencer-tracker`. Temp folder removed.)

**Wrapped 2026-12-01:** `closing-bell-ingestion/` → [closing-bell-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/closing-bell-ingestion.md) (Pattern 1; 2,500/2,500 downloaded; directory links to `/show/closing-bell`. Temp folder removed in the wrap-up commit.)

**In progress:** none.

**Wrapped 2026-11-21:** `show-entry-timing/` → [show-entry-timing.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/show-entry-timing.md) (all 18 shows on `next_market_open`; `111,383` full / `71,801` pruned performance rows recomputed, dev `base_version = 12`, prod `base_version = 21`; Joe Terranova prod `backtest_compute` `+235.1%` → `+192.52%` vs S&P 500 `+209.31%`. Temp folder removed.)

**Wrapped 2026-11-21:** `backtest-price-fixes/` → [backtest-price-fixes.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/backtest-price-fixes.md) (`build_mat_instrument_daily_prices_sql` US-session projection capped at `SPY`'s max bar before `LAG(adj_close)`, `SICPQ`/`HRBR` OTC spike & stub-open repairs cutting *The Compound and Friends* max drawdown `-79.7%` → `-28.7%` on prod `base_version = 17`, `10x` spike holdback `SKIPPED_SPIKE_GUARD`, snapshot cleaner & parity verifier. Temp folder removed.)

**Wrapped 2026-11-14:** `elevenlabs-scribe-v3-evaluation/` → [elevenlabs-scribe-v3-evaluation.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/elevenlabs-scribe-v3-evaluation.md) (`elevenlabs_scribe_v3` default; v1 and v2 stay valid. Temp folder removed.)

**Wrapped 2026-11-13:** `instrument-identity-and-price-integrity/` → [instrument-identity-and-price-integrity.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/instrument-identity-and-price-integrity.md) (`v_ticker_tenancy` migrations `022`–`026`, isolated `market_sync` without `gap_fill_price_history`, `spinoff_events.yaml`, point-in-time `vix_at_signal`, `choose_listing`, blocking `consolidate_sync_tables` checks. Temp folder removed.)

**Wrapped 2026-11-12:** `schwab-network-ingestion/` → [schwab-network-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/schwab-network-ingestion.md) (17th `podcast_rss` source, `content_source_id` `2692382b-dabf-452a-a69f-60196e00ff5e`; Pattern 5; gate 17/17; live feed 9,975/9,975. Temp folder removed.)

**Wrapped 2026-11-12:** `market-hang-ingestion/` → [market-hang-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/market-hang-ingestion.md) (16th `podcast_rss` source, `content_source_id` `7bc1811a-6303-4562-8dca-fbba72080eef`; Pattern 1; 37/37 downloaded; gor-blog `development` directory card links to `/show/market-hang`. Temp folder removed.)

**Wrapped 2026-11-05:** `in-the-money-ingestion/` → [in-the-money-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/in-the-money-ingestion.md) (15th `podcast_rss` source, `content_source_id` `5a768ce1-3e15-4029-b66a-e7d520c6018f`; Pattern 9; 175 downloaded of 182; directory Covered `in-the-money-with-amber-kanwar`. Temp folder removed.)

**Wrapped 2026-10-30:** `prediction-scores` → [prediction-scores.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/prediction-scores.md) (`blend_w50_v1` 6M outperformance scorer, `dagster_shared.{scoring_methods,scoring_model_versions,pick_scores,scoring_driver_evidence}`, `dagster_sync.mat_pick_scores`, `gs://gor-ml-models`, monthly training schedule + automatic cutoff drift retraining, `/scoring-models` dashboard with Candidate Model Notification Banner. Runbook: [prediction-scores-model-training.md](file:///Users/andreskull/gor_dagster/docs/runbooks/prediction-scores-model-training.md). [[concepts/prediction-scores]])

**Wrapped 2026-10-22:** `near-duplicate-finfluencers/` → [near-duplicate-finfluencers.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/near-duplicate-finfluencers.md) (shared `normalize_person_name` + `person_name_parts_sql` + `duplicate_pair_match`; Duplicates tab `NEAR_NAME` cards, `merge_finfluencers(..., near_name_spelling)`, `FinfluencerPairDismissal` migration 027, create-dialog near-match warning, and single-DML batched proof-segment updates. Temp folder removed.)

**Wrapped 2026-10-20:** `ads-review-human-in-the-loop/` → [ads-review-human-in-the-loop.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/ads-review-human-in-the-loop.md) (shared review files; Grok 08:10 Europe/Tallinn; ank applies approved ad changes; commissioning checklists skipped. Temp folder removed.)

**Wrapped 2026-10-18:** `instrument-creation-dedup/` → [instrument-creation-dedup.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/instrument-creation-dedup.md) (All creation paths guarded via `services/instrument_identity_guard.py`; OpenFIGI adopts same-company FIGI-less rows or defers on twins; EODHD name-search confirms composite FIGI via ISIN or defers without FIGI-less insert; daily check `instrument_twins_flagged` warns on twin pairs. Temp folder removed.)

**Wrapped 2026-10-14:** `bnn-market-call/` → [bnn-market-call.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/bnn-market-call.md) (14th `podcast_rss` source; Pattern 8; 1,006/1,006 downloaded; weekday episode inserted three minutes after the sensor tick that launched the job; directory Covered `market-call`. Temp folder removed.)

**Wrapped 2026-10-07:** `retiring-llm-models/` → [retiring-llm-models.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/retiring-llm-models.md) (eleven closed eval ids; refuse not remap; production Gemini SI/FE unchanged; `pipeline_eligibility.py` untouched. Temp folder removed.)

**Wrapped 2026-10-01:** `data-driven-sector-etf-registry/` → [sector-etf-registry.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/sector-etf-registry.md) (flag on in production 2026-09-30; first day "energy" → VDE, "utilities" → VPU; pending sector backlog was empty — the old 601-label list was resolved/dismissed history; crypto registry still off. [[concepts/sector-etf-registry]]. Temp folder removed.)

**Wrapped 2026-09-29:** `information-ratio/` → [information-ratio.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/information-ratio.md) (IR = kept-pick annualized alpha / sample stddev, NULL below 20; Sharpe columns dropped in BigQuery and Supabase; leaderboard **IR**, profile **Info Ratio**; Trader email says Information Ratios. [[concepts/information-ratio]]. Temp folder removed.)

| Feature | Folder / notes |
|---|---|
| Batch LLM integration | `batch-integration/` — dormant completion sensor retired **2026-11-11** (temp folder removed; Phase 1 `LLMBatchProcessor` / `BatchJobManager` stays; recursive SI wave batching deferred per `llm-batch-processing-architecture.md`) |

**Wrapped 2026-09-28:** `post-cutoff-ipo-resolution/` → [post-cutoff-ipo-resolution.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/post-cutoff-ipo-resolution.md) (optional ticker; reactive `first_tradable_date`; `v_ticker_tenancy`; SpaceX and notable IPOs recovered; 32 historical identities; BEAT 2017 → BioTelemetry. Sector-ETF / crypto activation stayed in `data-driven-sector-etf-registry/`)

**Wrapped 2026-09-28:** `social-share-previews/` → [social-share-previews.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/social-share-previews.md) (crawler unfurls on finfluencer-tracker; generated PNGs for profiles and `/cnbc-ipo`; static `og-image.png` for home, leaderboard, and shows)

**Wrapped 2026-09-28:** `finfluencer-and-show-profiles/` → [finfluencer-and-show-profiles.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/finfluencer-and-show-profiles.md) (finfluencer-tracker profile/show/ticker pages, M1–M14; show profiles + show leaderboard deliberately open to everyone, paywall stays on the finfluencer's own profile; ticker pages tier-mask paid finfluencers' per-finfluencer data via `SECURITY DEFINER` RPCs; **FR-1.11 top/bottom decile capture cancelled before build** — UX review found its render gate fired for a random picker most of the time and that hit rate + alpha + Sharpe already answered the question)

**Wrapped 2026-09-22:** `hedge-fund-tips-ingestion/` → [hedge-fund-tips-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hedge-fund-tips-ingestion.md) (13th `podcast_rss` source; Anchor `12172a20`; 359/359 downloaded; proof `APO2815113219` through FE; directory waits for a live `/show/` page; STT/SI/FE of the rest still draining)

**Wrapped 2026-09-20:** `sector-relative-alpha/` → [sector-relative-alpha.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/sector-relative-alpha.md) (Second benchmark leg across 11 GICS sectors + BTC + SPY; Vanguard ETFs; BigQuery vectorized compute; Supabase get_sector_leaderboard RPC; /leaderboard/sectors live in tracker; profile SectorCompositionWidget; 3 gor-blog research posts; LinkedIn & social launch complete)

**Wrapped 2026-09-04:** `google-ads-creative-assets/` → [google-ads-creative-assets.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/google-ads-creative-assets.md) (PMax V1 + V4 live; run `2026-09-04T0804Z`; [[concepts/google-ads-creative-assets]]; Google policy review + ad-strength check still open)

**Wrapped 2026-08-22:** `intrinsic-value-podcast-ingestion/` → [intrinsic-value-podcast-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/intrinsic-value-podcast-ingestion.md) (784/784 downloaded; Pattern 7 PPLLC; gor-blog Covered `the-intrinsic-value-podcast`; app `/show/the-intrinsic-value-podcast`; STT/SI/FE draining)

**Wrapped 2026-08-11:** `signal-source-quote-restoration/` → [signal-source-quote-restoration.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/signal-source-quote-restoration.md) (~35.8k quotes restored; attributable **99.967%**; [[concepts/signal-source-quote]])

**Wrapped 2026-08-11:** `linkedin-outreach-intro-personalization/` + `linkedin-outreach-performance-content/` → [intro-personalization.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/linkedin-outreach-intro-personalization.md) + [performance-content.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/linkedin-outreach-performance-content.md) ([[concepts/linkedin-outreach]]; no LinkedIn send automation)

**Wrapped 2026-07-27:** `investing-unscripted-ingestion/` → [investing-unscripted-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/investing-unscripted-ingestion.md) (272/272 downloaded; Pattern 6 twin; gor-blog Covered `investing-unscripted`; STT draining; app `/show/` awaits `mat_shows`)

**Wrapped 2026-07-27:** `gemini-35-flash-lite-migration/` → [gemini-35-flash-lite-migration.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/gemini-35-flash-lite-migration.md) (SI @450 / FE @1800; ActionableSignal priority 1; dashboard Model Quality Comparison)

**Wrapped 2026-07-23:** `linkedin-enrichment/` → [linkedin-enrichment.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/linkedin-enrichment.md) (trust-tiered discovery; published 100% trusted-or-none; no third-party API)

**Wrapped 2026-07-11:** `cnbc-ipo-scoreboard-social/` → [cnbc-ipo-scoreboard.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/cnbc-ipo-scoreboard.md) (live **`https://finfluencers.trade/cnbc-ipo`**; SPCX v1; increments 7–8 social/blog deferred; monitor pick frequency before expansion)

**Wrapped 2026-07-01:** `recursive-llm-extraction/` → [recursive-llm-extraction.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/recursive-llm-extraction.md) (interactive **`si-gem31fl-recursive`** / **`fe-gem31fl-recursive`** in prod; 60-episode Compound list-2 rescue complete). Unimplemented Vertex AI batch delivery moved to **`batch-integration/`** Phase 5.

**Wrapped 2026-07-01:** `proof-segment-speaker-resolution/` → [proof-segment-speaker-resolution.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/proof-segment-speaker-resolution.md) (gate live; 73,261 resolved; mat_signals + Supabase verified; ops scripts retained)

**Wrapped 2026-07-01:** `motley-fool-hidden-gems-ingestion/` → [hidden-gems-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hidden-gems-ingestion.md) (2247/2247 downloaded; STT backfill ongoing; Pattern 6; `si_sensor` now source-agnostic; ElevenLabs mono-speaker resplit + auto-heal + merged-segment coverage fix documented in permanent doc)

**Wrapped 2026-06-30:** `spy-canonical-figi-consolidation/` → [spy-canonical-figi-consolidation.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/spy-canonical-figi-consolidation.md)

**Wrapped 2026-06-15:** `hydration-performance-optimization/` → [hydration-performance-optimization.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/hydration-performance-optimization.md)

**Wrapped 2026-06-15:** `acquirers-podcast-ingestion/` → [acquirers-podcast-ingestion.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/acquirers-podcast-ingestion.md)

**Wrapped 2026-06-10:** `resolution-pipeline-efficiency/` → [resolution-pipeline-efficiency.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/resolution-pipeline-efficiency.md)

---

## Operations reference

| Topic | Guide |
|---|---|
| Pick verification (checker, backfill, reversals, orphan check, scoring refresh) | [pick-verification.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/pick-verification.md) — [[concepts/pick-verification]] |
| Prediction scores model training, promotion & drift rescoring | [prediction-scores-model-training.md](file:///Users/andreskull/gor_dagster/docs/runbooks/prediction-scores-model-training.md) — [[concepts/prediction-scores]] |
| BigQuery cost snapshots + checklist | [cost-snapshots README](file:///Users/andreskull/gor_dagster/docs/operations/cost-snapshots/README.md), [bigquery-cost-checklist.md](file:///Users/andreskull/gor_dagster/docs/operations/bigquery-cost-checklist.md) |
| RSS ingestion | [RSS Ingestion Guide](file:///Users/andreskull/gor_dagster/docs/operations/rss-ingestion-guide.md) |
| ContentItem duplicate remediation | [ContentItem dedupe runbook](file:///Users/andreskull/gor_dagster/docs/operations/contentitem-dedupe-runbook.md) |
| New podcast source onboarding | [Onboarding a New Podcast Source — Playbook](file:///Users/andreskull/gor_dagster/docs/operations/onboarding-new-podcast-source.md) — [[concepts/onboarding-new-podcast-source]] |
| STT batch processing | [STT Batch Processing Guide](file:///Users/andreskull/gor_dagster/docs/operations/stt-batch-processing-guide.md) |
| STT provider selection | [STT Providers Guide](file:///Users/andreskull/gor_dagster/docs/operations/stt-providers-guide.md) |
| STT monitoring | [STT Monitoring](file:///Users/andreskull/gor_dagster/docs/operations/stt-monitoring.md) |
| Speaker attribution | [Speaker Attribution Guide](file:///Users/andreskull/gor_dagster/docs/operations/speaker-attribution-guide.md) |
| Speaker resolution | [Speaker Resolution Workflow](file:///Users/andreskull/gor_dagster/docs/operations/speaker-resolution-workflow.md) |
| Proof-segment speaker resolution | [proof-segment-speaker-resolution.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/proof-segment-speaker-resolution.md); verify: `proof_segment_integration_checks.py`, `verify_mat_signals_proof_segments.py`, `verify_supabase_proof_segments.py` |
| Golden reference creation | [Golden Reference Workflow](file:///Users/andreskull/gor_dagster/docs/operations/golden-reference-workflow.md) |
| Facts extraction | [Facts Extraction Guide](file:///Users/andreskull/gor_dagster/docs/operations/facts-extraction-guide.md) |
| Instrument resolution | [FIGI Instrument Cleanup Guide](file:///Users/andreskull/gor_dagster/docs/operations/figi-instrument-cleanup-guide.md) |
| Resolution backlog monitoring | `scripts/analyze_resolution_backlog.py`, `scripts/analyze_resolution_drill.py` — see [resolution-pipeline-efficiency.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/resolution-pipeline-efficiency.md) |
| CNBC IPO scoreboard (SPCX) | [cnbc-ipo-scoreboard.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/cnbc-ipo-scoreboard.md); verify: `scripts/verify_ipo_scoreboard_rpc_prod.py`, `scripts/analyze_hot_ipo_scoreboard_candidates.py` |
| LinkedIn enrichment / audit CSV | [linkedin-enrichment.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/linkedin-enrichment.md); [linkedin-audit-csv-agent-instructions.md](file:///Users/andreskull/gor_dagster/docs/operations/linkedin-audit-csv-agent-instructions.md); `scripts/linkedin_coverage_cost_report.py`, `scripts/verify_linkedin_supabase_sync.py` |
| LinkedIn outreach (Notion drafts + charts) | [[concepts/linkedin-outreach]]; runbook [linkedin-outreach-intro-agent-runbook.md](file:///Users/andreskull/gor_dagster/docs/operations/linkedin-outreach-intro-agent-runbook.md); runner `scripts/run_linkedin_outreach_pipeline.sh` |
| Ads review (daily) | [ads-review-human-in-the-loop.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/ads-review-human-in-the-loop.md); `scripts/marketing_daily/ads_review/README.md`; skills `ads-review` |
| Google Ads PMax creatives (monthly refresh) | [[concepts/google-ads-creative-assets]]; runbook [google-ads-asset-refresh.md](file:///Users/andreskull/gor_dagster/docs/runbooks/google-ads-asset-refresh.md); `scripts/build_google_ads_variants.py`, `scripts/archive_google_ads_run.py` |
| Signal source-quote backfill (periodic top-up) | [[concepts/signal-source-quote]]; [signal-source-quote-backfill.md](file:///Users/andreskull/gor_dagster/docs/operations/signal-source-quote-backfill.md); `scripts/backfill_signal_source_quotes.py` |
| Gemini 3.5 Flash-Lite promote / rollback | [gemini-35-flash-lite-migration.md](file:///Users/andreskull/gor_dagster/docs/architecture/features/gemini-35-flash-lite-migration.md); decision [promotion_decision.md](file:///Users/andreskull/gor_dagster/docs/analytics/gemini-35-flash-lite-migration/promotion_decision.md); [rollback_checklist.md](file:///Users/andreskull/gor_dagster/docs/analytics/gemini-35-flash-lite-migration/rollback_checklist.md) |
| SPY benchmark identity verification | [spy-figi-consolidation-runbook.md](file:///Users/andreskull/gor_dagster/docs/operations/spy-figi-consolidation-runbook.md), `scripts/verify_spy_single_identity.py` |
| Instrument resolution rollout (partial) | [inc3-instrument-resolution-rollout.md](file:///Users/andreskull/gor_dagster/docs/operations/inc3-instrument-resolution-rollout.md) — stops at the 2026-06-19 inferred-ticker flag; tenancy is in [[concepts/post-cutoff-ipo-resolution]] |
| Development commands & safe `pytest` | [Development Commands](file:///Users/andreskull/gor_dagster/docs/operations/development-commands.md) |
| Environment, deployment & monitoring | [Environment, Deployment and Monitoring](file:///Users/andreskull/gor_dagster/docs/operations/environment-deployment-and-monitoring.md), [Sensor Deployment Limitations](file:///Users/andreskull/gor_dagster/docs/operations/sensor-deployment-limitations.md) |
| BigQuery dataset & credential conventions | [BigQuery Dataset and Credential Conventions](file:///Users/andreskull/gor_dagster/docs/operations/bigquery-dataset-and-credential-conventions.md) |
| Speaker attribution SQL analysis | [Speaker Attribution Analysis Queries](file:///Users/andreskull/gor_dagster/docs/operations/speaker-attribution-analysis-queries.md) |
| Schema & migration rules | [Schema and Migration Rules](file:///Users/andreskull/gor_dagster/docs/architecture/schema-and-migration-rules.md), [Schema Management](file:///Users/andreskull/gor_dagster/docs/operations/schema-management.md) |
| Configuration reference | [Configuration Reference](file:///Users/andreskull/gor_dagster/docs/operations/configuration-reference.md) |
| Price ingestion | [Price Ingestion Guide](file:///Users/andreskull/gor_dagster/docs/operations/price-ingestion-guide.md) |
| Dagster schedules (prod vs code defaults) | [Dagster schedules — production](file:///Users/andreskull/gor_dagster/docs/operations/dagster-schedules-production.md) |
| SI job reliability / credits | [SI job reliability](file:///Users/andreskull/gor_dagster/docs/operations/si-job-reliability.md) |

---

## WIKI.md

[WIKI.md](file:///Users/andreskull/gor_dagster/WIKI.md) — project entry point for wiki syncs. Update it when architecture changes.

## Related pages

- [[products/finfluencer-trade]]
- [[projects/gor-blog]]
- [[concepts/under-the-radar-pickers]]
- [[concepts/share-class-identity]]
- [[concepts/pick-verification]]
- [[concepts/prediction-scores]]
- [[concepts/proof-segment-speaker-resolution]]
- [[concepts/speaker-attribution]]
- [[concepts/actionable-signal]]
- [[concepts/signal-performance]]
- [[concepts/information-ratio]]
- [[concepts/llm-config-registry]]
- [[concepts/onboarding-new-podcast-source]]
- [[concepts/resolution-pipeline-efficiency]]
- [[concepts/curation-learning]]
- [[concepts/post-cutoff-ipo-resolution]]
- [[concepts/linkedin-enrichment]]
- [[concepts/linkedin-outreach]]
- [[concepts/google-ads-creative-assets]]
- [[concepts/finfluencer-ticker-pick-lookup]]
- [[concepts/signal-source-quote]]
- [[entities/dagster]]
- [[entities/bigquery]]
