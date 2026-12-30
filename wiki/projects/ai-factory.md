---
type: project
title: "ai-factory"
product: null
project: ai-factory
created: 2026-11-12
updated: 2026-12-30
tags: [methodology, ai-coding, claude-code, cursor, antigravity, spec, executor, multi-model]
---

# ai-factory

Not a product repo. The lean, multi-model AI coding workflow and shared rule/skill system at `/Users/andreskull/ai-factory` that governs development across Claude Code, Cursor, and Antigravity. Replaced [[projects/spec-driven-ai-coding]] and `~/.ai_global` on **2026-11-12** (Phases 0–5 complete), and self-switched on **2026-11-13** ([`WIKI.md`](file:///Users/andreskull/ai-factory/WIKI.md), [`REPO.md`](file:///Users/andreskull/ai-factory/REPO.md)).

## Purpose and role

Provides one shared working contract ([`AGENTS.md`](file:///Users/andreskull/ai-factory/AGENTS.md)), ten user-level `/` skills (also invocable with slashless `<skill>:` prefixes such as `spec:` or `humanizer:` when a chat composer blocks leading `/` commands with links or code blocks), two read-only cross-model/cross-vendor verification agents (`critic` and `reviewer`), deterministic Python helper scripts, and thin stack lessons (`rules/stacks/*.md`) linked into `~/.claude`, `~/.cursor`, and `~/.gemini/config` via `scripts/install.py`. Each switched product repo carries only its own project facts in a concise root `AGENTS.md` (`CLAUDE.md` = `@AGENTS.md`), while `ai-factory` itself keeps its own repo facts in [`REPO.md`](file:///Users/andreskull/ai-factory/REPO.md) (`CLAUDE.md` = `@REPO.md`) so product repos never load `ai-factory`'s test commands or `main` branch rule.

## Tech stack / tooling

- **Harnesses supported:** Claude Code (`claude` 2.1.323+), Cursor IDE + CLI (`cursor` / `agent`), Antigravity IDE + CLI (`antigravity` / `agy` 1.6.1)
- **Language & tests:** Python 3 standard-library scripts (`scripts/*.py`) + `unittest` suite (`267` unit tests in `tests/`, plus live CLI canary/scenario probes)
- **Global safety hook:** [`hooks/block_inline_python.sh`](file:///Users/andreskull/ai-factory/hooks/block_inline_python.sh) blocks `python -c`, heredocs fed to Python, and pipes into Python across all three tools

## Installed skills (`/` commands)

| Skill | Purpose |
|---|---|
| `/spec` | Two-tier feature spec: `brief.md` for small changes or `requirements.md` (+ static `prototype/index.html` for UI changes), reviewed by `critic` on another model |
| `/plan` | Writes `design.md` (reviewed by `critic`) and `tasks.md` leaf checklist (checked by `check_feature.py` + light `critic`) |
| `/executor` | Implements ready leaves in order (`next_leaf.py`), runs each leaf's verify command into `logs/`, commits per proven leaf (`stage_own_changes.py`) or writes `.patch` when `Agent branch: none`, runs cross-model `reviewer`, records `runs.md`, and pushes when `push_policy.py` allows |
| `/review` | Runs `reviewer` on a diff against its acceptance criteria and matching `~/ai-factory/rules/stacks/<stack>.md` rules on a model/vendor that did not write the change |
| `/audit` | Read-only gap check across feature docs, leaf ticks, and code |
| `/wrapup` | Runs `/audit`, extracts permanent `docs/architecture/features/<name>.md` with Evidence, updates `WIKI.md`, deletes `docs/features/<name>/` after owner confirmation, stages only its own edits (`stage_own_changes.py`), commits, and pushes if allowed (`push_policy.py`) |
| `/cleanup` | Lists scratch logs, debug artifacts, and finished one-time scripts; deletes only after second confirmation |
| `/improve` | Proposes one factory rule, script check, or hook from a repeated failure in `runs.md` / `docs/ledger.md` |
| `/factory` | Prints available factory commands, how to invoke them, and which model each tool resolves right now (`factory_help.py`) |
| `/humanizer` | Rewrites AI-drafted prose into natural human writing for blog posts, LinkedIn, X/Twitter, or Reddit |

## Key scripts and architecture

- **Cross-vendor model routing ([`scripts/resolve_model.py`](file:///Users/andreskull/ai-factory/scripts/resolve_model.py), [`config/models.json`](file:///Users/andreskull/ai-factory/config/models.json), [`scripts/launch_agent.py`](file:///Users/andreskull/ai-factory/scripts/launch_agent.py)):** Chooses a different vendor (or different model family within Claude Code) for `critic` and `reviewer` (e.g., Grok ↔ Opus 5.6 in Cursor with Neon, Astra and Sol as fallbacks, Opus 5.6 ↔ Sonnet 5.6 in Claude Code, standalone Gemini 4 Neon / Gemini 4 Carbon ↔ Opus 5.5 in Antigravity), picks only models that answered an exact-ID launch on Claude Code and Cursor (`require_verified`), supports `"no_review": true` (`gemini-pro-orchestrator-neon` *Orchestrator (Neon)* and `gemini-pro-orchestrator` *Orchestrator (Carbon)* as Antigravity `implement_standard` defaults while excluded from `critic`/`reviewer`), `"author_only"` entries (`true` for `claude-fable-5-2` and `gemini-pro-orchestrator-argon`, or a list of tools, as for Claude 5.5 on Claude Code and Cursor), and fallback effort-suffix lookup (`-low`, `-medium`, `-high`, `-xhigh`, `-max`, `-fast`), requires clean non-fork subagent contexts (never inheriting author chat history), tracks quota resets (`--mark-unavailable`), and spawns read-only CLI subprocesses with `--log <file>` when a harness's native subagent tool cannot target the resolved model; `launch_agent.py` (`4544991`) separates throwaway-copy mutations (hard exit `1`) from unrelated concurrent edits in the real checkout (non-fatal warning preserving the clean isolated report). All factory CLI scripts are executable (`chmod +x`), and [`AGENTS.md`](file:///Users/andreskull/ai-factory/AGENTS.md) (`## Permission-friendly commands`) enforces canonical workspace-root invocations without shell redirections, chaining, or `-C`/virtualenv wrappers so prefix allowlists reuse cleanly.
- **Install & health check ([`scripts/install.py`](file:///Users/andreskull/ai-factory/scripts/install.py), [`scripts/doctor.py`](file:///Users/andreskull/ai-factory/scripts/doctor.py)):** Dry-run by default; backs up replaced files to `~/.ai-factory-backup/<timestamp>/` before linking skills, agents, rules, and hooks. `doctor.py` validates global links/hooks (probing Antigravity on `gemini-4-hydrogen-medium` after retiring `gemini-3.8-flash`, and warning if `~/.claude/settings.json` sets `permissions.blockWritesOutsideWorkingDirectories: true`), while `doctor.py --repo <path>` audits switched repos (`AGENTS.md` in product repos, `REPO.md` + `CLAUDE.md` = `@REPO.md` in `ai-factory` itself).
- **Git & index safety ([`scripts/push_policy.py`](file:///Users/andreskull/ai-factory/scripts/push_policy.py), [`scripts/stage_own_changes.py`](file:///Users/andreskull/ai-factory/scripts/stage_own_changes.py)):** Reads `- Agent branch:` (`development`, `staging`, `main`, or `none`) and `- Remote:` from a switched repo's `AGENTS.md` (or `REPO.md` in `ai-factory`) to decide push eligibility deterministically; stages index-only diffs from pre-edit snapshots so unrelated unstaged work in shared files (`WIKI.md`, `AGENTS.md`, `botastico-api` working tree) is never swept into a commit.
- **Stack lessons (`rules/stacks/`):** Concise non-obvious failure lessons only (`bigquery.md`, `dagster.md`, `supabase.md`, `vercel.md`). Updated **2026-12-15** (`dff7ff8`) with BigQuery cost-optimization rules (batch reads/writes over per-item loops/DML, tight partition filters even without `require_partition_filter`, bare cluster/partition columns in `WHERE`, no `SELECT *`, `dry_run` × N byte-budget check) and **2026-12-06** (`5506453`) with Supabase CLI v3 `--yes` consent rules after owner approval. Project-specific Antigravity MCP servers (such as Firebase on Botastico repos) live in repo-scoped `.agents/plugins/<name>/` rather than globally.

## Switched repositories (7 total as of 2026-11-13)

| Repo | Agent branch | Notes |
|---|---|---|
| `finfluencer-tracker` | `development` | 87-line `AGENTS.md`; extracted `docs/ops/{deployment-previews,performance-budget}.md` & `docs/design-system/agent-conventions.md` |
| `gor-blog` | `development` | 48-line `AGENTS.md`; `mkdocs.yml` `exclude_docs: features/` verified by `npm test` and `doctor.py` |
| `gor_dagster` | `staging` | 80-line `AGENTS.md` + 10 extracted architecture/ops docs; safe `pytest` selection & 3-way BigQuery DDL rule |
| `botastico-portal` | `development` | 36-line `AGENTS.md`; `apps/client` (`:3000`) primary app, client/admin lint + `turbo` build checks |
| `botastico-api` | `none` | 36-line `AGENTS.md`; single-branch `main` unstaged-until-production workflow; `static.yml` & `gh-pages` retired |
| `wiki` | `main` | 248-line `AGENTS.md` operating manual; `draft-commands/` retired |
| `ai-factory` | `main` | Self-hosted via 29-line `REPO.md` + `CLAUDE.md` (`@REPO.md`) + `WIKI.md`, keeping `AGENTS.md` strictly global rules |

## Completed features

- `2026-12-30` — Claude Opus 5.6 & Sonnet 5.6 ([`claude-5-6-models.md`](file:///Users/andreskull/ai-factory/docs/architecture/features/claude-5-6-models.md)): replaced 5.5 in automatic picks on Claude Code and Cursor after each exact ID answered a read-only launch; 5.5 stays recognised as an author there. Antigravity `1.6.1` offers no 5.6 and keeps Opus 5.5. Added per-tool `author_only`, `require_verified` for Claude Code, and the `-max` effort ending (`267` unit tests OK).
- `2026-12-21` — Cursor / Grok Build models ([`cursor-grok-build-models.md`](file:///Users/andreskull/ai-factory/docs/architecture/features/cursor-grok-build-models.md), wrapped 2026-12-30): seven picker models recognised as authors and in usage limits, Neon, Astra and Sol added as fallback reviewers, and `require_verified` so only models proven by a command-line launch are picked automatically.
- `2026-12-04` — Antigravity `1.5.23` model roster (`9c827b1`): verified and added `gemini-4-neon` (`strong`) and `gemini-pro-orchestrator-neon` (`standard`, `no_review: true`), retired Antigravity `gemini-4-argon` (kept on Cursor) and `gpt-oss-120b`, fixed `test_phase.py` exact first-line launcher report matching + `no_review`/`author_only` filtering, added `--log <file>` to `launch_agent.py`, marked factory scripts executable, and added `## Permission-friendly commands` in `AGENTS.md` + `docs/user-guide.md` (`252` unit tests OK).
- `2026-11-17` — Antigravity Gemini 4 & Orchestrator modes ([`antigravity-gemini4-models.md`](file:///Users/andreskull/ai-factory/docs/architecture/features/antigravity-gemini4-models.md)): promoted `gemini-4-hydrogen-medium` (replacing `gemini-3.8-flash`) and `gemini-pro-orchestrator` (*Orchestrator (Carbon)* via `"no_review": true`), added *Orchestrator (Argon)* / `gpt-oss-120b` / Sonnet Antigravity IDs, fallback effort-suffix lookup, and Antigravity model/quota guidance.
- `2026-11-13` — Self-hosted factory switch for `ai-factory` (`REPO.md`, `CLAUDE.md`, `WIKI.md`, `.gitignore`, `doctor.py` and `push_policy.py` support).
- `2026-11-13` — Claude Code `2.1.323` & Fable 5.2 updates (`author_only` model flag, non-fork subagent review rule, reversible leaf choices in `/executor`, `blockWritesOutsideWorkingDirectories` check in `doctor.py`) and slashless `<skill>:` prefix support.
- `2026-11-12` — Phases 3–5 rollout: `install.py` and `doctor.py` applied on macOS, `/humanizer` skill added, all six inventory repos switched, and `~/.ai_global` retired.

## Current status

- **Claude 5.6 live on Claude Code and Cursor (2026-12-30):** Wrapped `claude-5-6-models` (`e249186`). Claude Code picks Haiku 5.5, Sonnet 5.6 and Opus 5.6; Opus 5.6 work is reviewed there by Sonnet 5.6. Antigravity moves once `agy models` lists 5.6.
- **Cursor review alternatives (2026-12-21):** Gemini 4 Neon, GPT-6.3 Astra and GPT-6.2 Sol passed Cursor CLI launches and back up Grok and Opus, in that order (`94964c4`–`5db2a3a`, wrapped `08f210a`). Unverified Cursor IDs are no longer picked automatically.
- **BigQuery cost rules, review enforcement & launcher resilience (2026-12-15):** Added five BigQuery query-cost/batching rules to [`rules/stacks/bigquery.md`](file:///Users/andreskull/ai-factory/rules/stacks/bigquery.md) and enforced matching `rules/stacks/<stack>.md` checks in `/review` (`dff7ff8`, after `gor_dagster` `pick-verification` local repair loops billed `7.24 TiB` across `105,470` jobs in 3 days), recorded in [`docs/ledger.md`](file:///Users/andreskull/ai-factory/docs/ledger.md) alongside `launch_agent.py` concurrent-edit handling (`4544991`) and Supabase CLI v3 `--yes` guidance (`5506453`).
- **Antigravity 1.5.23 models & permission-friendly commands integrated (2026-12-04):** Landed `9c827b1` (`252` unit tests OK), supporting all 20 active Antigravity IDs (*Orchestrator (Neon)*, *Orchestrator (Carbon)*, *Orchestrator (Argon)*, *Gemini 4 Neon*, *Gemini 4 Carbon*, *Gemini 4 Hydrogen*, *Claude Opus/Sonnet 5.5*), keeping reviews on standalone `claude-opus-5-5-medium` and `gemini-4-neon-medium` / `gemini-4-carbon-medium`, and adding `launch_agent.py --log` + `## Permission-friendly commands` so prefix allowlists reuse cleanly.
- **Antigravity 1.5.10 Gemini 4 & Orchestrator models integrated (2026-11-17):** Wrapped `antigravity-gemini4-models` (`8996720`, `247` unit tests OK), recognizing all 19 active Antigravity IDs plus Cursor effort variants and keeping reviews on standalone `claude-opus-5-5-medium` and `gemini-4-carbon-medium`.
- **Phases 0–5 complete + self-hosted switch (2026-11-13):** All six active product/knowledge repos plus `ai-factory` itself (`3115626`) switched and verified; slashless `<skill>:` prefix + two-step paste (`2610ecd`) and Claude Code `2.1.323` / Fable 5.2 `author_only` + clean-context review guardrails + reversible leaf rule (`b5e1614`) live.
- **Next (Phase 6):** Accumulate real feature `runs.md` records across switched repos to populate `docs/ledger.md` and run `/improve`.

## Key docs

- [`cursor-grok-build-models.md`](file:///Users/andreskull/ai-factory/docs/architecture/features/cursor-grok-build-models.md)
- [`claude-5-6-models.md`](file:///Users/andreskull/ai-factory/docs/architecture/features/claude-5-6-models.md)
- [`antigravity-gemini4-models.md`](file:///Users/andreskull/ai-factory/docs/architecture/features/antigravity-gemini4-models.md)
- [`WIKI.md`](file:///Users/andreskull/ai-factory/WIKI.md)
- [`REPO.md`](file:///Users/andreskull/ai-factory/REPO.md)
- [`AGENTS.md`](file:///Users/andreskull/ai-factory/AGENTS.md)
- [`docs/user-guide.md`](file:///Users/andreskull/ai-factory/docs/user-guide.md)
- [`docs/decisions.md`](file:///Users/andreskull/ai-factory/docs/decisions.md)
- [`docs/implementation-plan.md`](file:///Users/andreskull/ai-factory/docs/implementation-plan.md)
- [`docs/project-inventory.md`](file:///Users/andreskull/ai-factory/docs/project-inventory.md)
- [`docs/test-log.md`](file:///Users/andreskull/ai-factory/docs/test-log.md)

## Related pages

- [[concepts/spec-driven-development]]
- [[projects/spec-driven-ai-coding]]
- [[projects/gor_dagster]]
- [[projects/finfluencer-tracker]]
- [[projects/botastico-portal]]
