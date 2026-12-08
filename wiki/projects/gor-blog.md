---
type: project
title: "gor-blog"
product: finfluencer-trade
project: gor-blog
created: 2026-04-06
updated: 2026-12-08
tags: [blog, mkdocs, content, finfluencer, research, articles, newsletter, convertkit]
---

# gor-blog

The public-facing site and content layer of [[products/finfluencer-trade]]. An MkDocs-based blog and finfluencer directory where research, analysis, and platform updates are published.

## Product

[[products/finfluencer-trade]]

## Purpose and role

The public voice of the platform. Publishes research on finfluencer prediction quality, platform development updates, methodology pieces, and maintains a browsable directory of tracked influencers. This is where research work products (articles, analyses) live — not in the wiki.

## Tech stack

- **Site generator:** MkDocs with Material theme
- **Content format:** Markdown (blog posts, directory)
- **Hosting:** [Vercel](https://vercel.com/) — static build (`mkdocs build` / `vercel-build`); env and domains documented in the repo `README.md`
- **Assets:** Fonts, logos, images in `docs/assets/`
- **Newsletter / Kit:** `api/newsletter/` — `send.py` (sitemap digest), ConvertKit client, `import_registered_users.py` (Supabase → `GOR_NEWSLETTER_SUBS`), custom one-off uploaders (`send_may_announcement.py`, `send_august_announcement.py`). Wrap-ups: [`registered-users-kit-import.md`](file:///Users/andreskull/gor-blog/api/newsletter/registered-users-kit-import.md), [`cumulative-compare-launch.md`](file:///Users/andreskull/gor-blog/api/newsletter/cumulative-compare-launch.md); full ops in [`README.md`](file:///Users/andreskull/gor-blog/api/newsletter/README.md).

## Important structural note

`docs/` in this repo IS the MkDocs site source, not project documentation. There is no separate `docs/architecture/` — the published content is the output.

**Feature work is never served (aligned 2026-11-12 during the `AGENTS.md` switch).** `mkdocs.yml` has `exclude_docs: features/`, which keeps both `docs/features/<name>/` (requirements, design, tasks, prototype) and `docs/architecture/features/<name>.md` out of the public MkDocs build (`npm test` and `~/ai-factory/scripts/doctor.py --repo` both fail if that line is missing). Put **nothing else** under `docs/architecture/` or anywhere under `docs/` unless it is meant to be published. Private internal notes and local tools live in `_internal/` (`_internal/future-plans.md`, `_internal/f5bot/`, also excluded by `.vercelignore`), `research/`, `papers/`, and `pragmatiq/`. Agent instructions live in [`AGENTS.md`](file:///Users/andreskull/gor-blog/AGENTS.md) (`Agent branch: development`, `CLAUDE.md` = `@AGENTS.md`; the nine Cursor-only rules and `.cursor/settings.json` were removed on 2026-11-12).

```
gor-blog/
├── docs/                    ← MkDocs site source (PUBLIC, except exclude_docs: features/)
│   ├── blog/posts/          ← published articles
│   ├── assets/              ← images, fonts, logos
│   ├── directory/           ← finfluencer directory content
│   ├── stylesheets/         ← theme overrides
│   ├── features/            ← PRIVATE (excluded by mkdocs.yml exclude_docs: features/)
│   └── architecture/features/ ← PRIVATE permanent feature records (excluded by features/)
├── _internal/               ← PRIVATE internal plans & local automations (_internal/f5bot/, future-plans.md)
├── research/                ← long-form research drafts (PRIVATE)
└── api/                     ← newsletter / Kit integration code
```

Internal implementation notes tightly coupled to code modules may also sit next to that code (`api/newsletter/registered-users-kit-import.md`, `api/newsletter/cumulative-compare-launch.md`, `_internal/f5bot/f5bot-automation.md`).

## Published content (as of 2026-04-06)

14 blog posts covering:
- Finfluencer research and accountability (`the-finfluencer-mirage.md`, `understanding-finfluencer-impact-on-investors.md`)
- Content picks and academic paper reviews (`content-pick-finfluencers-academic-paper.md`, `critique-of-wallstreetbets-predictive-power-paper.md`)
- Platform/tech posts (`dagster-hybrid-gcp-deep-dive.md`, `how-i-apply-spec-driven-ai-coding.md`, `finding-optimal-quality-vs-cost-in-large-context-llm-tasks.md`)
- Product updates (`introducing-finfluencers-directory.md`)

## Research (`research/`)

Long-form research that is **not** part of the public MkDocs tree may live under **`gor-blog/research/`** until ingested to the vault.

**Cramer / *Mad Money* v1 (2018–2024) is closed** (2026-09-24). Catalog: [`research/cramer/CONSERVATION.md`](file:///Users/andreskull/gor-blog/research/cramer/CONSERVATION.md). A data-quality re-run is not started. Do not overwrite the public kit or the live blog post with new numbers.

- **Public** — [[projects/cramer-mad-money-research]]: frozen CSV/Parquet, analysis-only scripts, figures, working paper (Markdown + PDF). **SSRN** [6643379](https://ssrn.com/abstract=6643379). [GitHub](https://github.com/andreskull/cramer-mad-money-research). Tag the repo (for example `v1-2018-2024`) before any later export replaces `data/`.
- **Private** — **`gor-blog/research/cramer/`**: export **`scripts/`**, `SSRN_submission.md`, `SPEC_*.md`, superseded `research_plan.md`. **`promotion/`** (campaign log, findings inventory, owned-assets checklist) is a frozen May 2026 record, not a posting queue. `features/cramer-linkedin-promotion/` was deleted 2026-09-24. The next analysis, when it starts, belongs in `research/cramer/v2/`.

Vault methodology archive: [[sources/2026-04-07-cramer-mad-money-performance-methodology]] (`wiki/raw/papers/…`). For new long-form that should live in the vault, still **ingest** per [[synthesis/lint-gor-blog-internal-papers-2026-04-07]].

## Where research work lands

New articles about finfluencers or the platform are written directly as posts in `docs/blog/posts/`. Working drafts may live under **`research/`** or the wiki **`raw/`** folder; published posts are content outputs in `docs/blog/posts/`.

## Growth and product strategy

**F5Bot (live 2026-10-07, wrapped 2026-10-13).** Olli scores Reddit alerts from the `info@` mailbox every hour and drafts `engage` / `both`. `research` is logged and not packeted. Code and the wrap-up note: [`_internal/f5bot/`](file:///Users/andreskull/gor-blog/_internal/f5bot/f5bot-automation.md). Secrets stay in `~/gor_dagster/.env`. The Apps Script, keyword Sheet, and old classification labels are gone. Priority 8 on [[synthesis/gtm-growth]] is closed.

**[[synthesis/gtm-growth]]** — living GTM / growth hub (priorities and live channels). Product planning index: [[products/finfluencer-trade]] § Planning and strategy. **Cramer v1 is closed.** Catalog: [`research/cramer/CONSERVATION.md`](file:///Users/andreskull/gor-blog/research/cramer/CONSERVATION.md). The May 2026 campaign log ([`cramer-study-launch-campaign.md`](file:///Users/andreskull/gor-blog/research/cramer/promotion/cramer-study-launch-campaign.md)) is a frozen record.

## Required elements on every blog post

Every blog post in `docs/blog/posts/` must include the CTAs codified in [[concepts/blog-post-cta-pattern]] before publishing — above-the-fold module, inline mid-article module, expanded end-of-post block (newsletter + product CTA), and internal product links throughout the body. The pattern was established 2026-05-05 after the Cramer launch revealed 92% article-to-product abandonment uniform across acquisition channels (GA4 Funnel exploration, May 4 2026). See `research/cramer/promotion/cramer-study-launch-campaign.md` § *Day 1 learnings + plan revision* for the source data.

## Current status

**Leaderboard portfolio alpha copy & snapshot updates (promoted to `main` 2026-12-07):** Commits `8fa2154` and `4ad9207` updated 7 live guide posts under `docs/blog/posts/` to portfolio alpha / `pp` / average pick edge copy and date-stamped 3 snapshot posts (SSRN posts unchanged). Merged `origin/main` into `development` (`ad86147`, `npm test` `8/8` & `npm run build` exit `0`) to clear duplicate-commit conflicts from PRs `#60`, `#61`, and `#67`, then promoted `development -> main` (`2026-12-07`, verified HTTP `200` at `https://finfluencers.trade/blog/`). See [leaderboard-portfolio-alpha.md](file:///Users/andreskull/finfluencer-tracker/docs/architecture/features/leaderboard-portfolio-alpha.md).

**Factory `AGENTS.md` switch & directory cards (2026-11-12):** Switched to [`AGENTS.md`](file:///Users/andreskull/gor-blog/AGENTS.md) (`Agent branch: development`; `build.js` hardened so local failed builds exit non-zero instead of reusing stale `site/`). Directory updates on `development`: **In the Money with Amber Kanwar** (`in-the-money-with-amber-kanwar`, live on `main` 2026-11-02), **Market Hang** (`data-key="market-hang"` → `/show/market-hang` on `development`), **Schwab Network** (card on `development` without `data-key` until a show page exists), and **Closing Bell** (`data-key="closing-bell"` → `/show/closing-bell`, commit `3564436`).

**Sector Alpha research series published (2026-09-15 / 2026-09-16)**: Three research and methodology articles shipped: *Introducing Sector Alpha & Sector Leaderboards* (2026-09-15), *Do Financial Shows Pick Winning Stocks or Winning Sectors?* (2026-09-15, auditing 37,000+ public recommendations), and *Why 6 Months is Our Starting Holding Period* (2026-09-16). Embedded high-res visual assets and companion newsletter draft `emails/newsletters/2026-09-sector-alpha-launch.md`.

**Search Console mobile CWV (2026-08-22):** four of the eight Poor-LCP URLs are MkDocs (`/blog/`, two posts, `/blog/about/`). The Vite SPA fix in [[projects/finfluencer-tracker]] cannot move them; a correct SPA-only fix can still leave the *group* Poor. See [[concepts/core-web-vitals-mobile]].

**F5Bot automation live (2026-10-13).** Hourly local scoring of the F5Bot mailbox. See the growth section above and [[synthesis/gtm-growth]].

**Cramer v1 closed (2026-09-24).** Blog post, SSRN 6643379, and the public kit stay as published. May promotion files are frozen. LinkedIn feature spec removed. Re-analysis not started. See [`CONSERVATION.md`](file:///Users/andreskull/gor-blog/research/cramer/CONSERVATION.md).

Live site with active publication. Platform-update post **2026-08-14**: *Cumulative Curves, Head-to-Head Compare, and Every Show We Track* (`https://finfluencers.trade/blog/2026/08/14/cumulative-performance-and-show-leaderboards/`). Kit broadcast `25439881` the same day; `last_newsletter_date` **2026-08-14**. Custom one-off senders live next to `send.py` — wrap-up [`cumulative-compare-launch.md`](file:///Users/andreskull/gor-blog/api/newsletter/cumulative-compare-launch.md). Directory operational — **Investing Unscripted** under Covered (`investing-unscripted`, **2026-07-27**). **Chit Chat Stocks** already has a directory entry (`data-key=chit-chat-stocks`); Covered `_profiles.json` mapping still **deferred** after pipeline onboarding **2026-08-02** ([[projects/gor_dagster]]). Every new pipeline show must revise the directory (playbook Requirement 12 — [[concepts/onboarding-new-podcast-source]]). **Newsletter:** footer form POSTs to **`/api/subscribe`** on gor-blog (Vercel serverless). When the blog is viewed via **`finfluencers.trade/blog/...`**, the landing app (**[[projects/finfluencer-tracker]]**) rewrites **`/api/subscribe`** to **`blog.finfluencers.trade`** so subscriptions work at apex. Registered app users can still be merged into Kit tag **`GOR_NEWSLETTER_SUBS`** via CLI import (see repo `api/newsletter/`). **CTA pattern** (hero + inline + end-of-post dual card + internal links): Cramer study plus the 2026-08-14 platform post. End cards are an equal-width green-border grid (`.ft-cta-endpost`). Raw HTML asset paths in posts must be root-absolute (`/assets/...`). CSS in `docs/stylesheets/extra.css` — see [`WIKI.md`](file:///Users/andreskull/gor-blog/WIKI.md) § *Blog post CTA pattern*. Cramer v1 stays public on **SSRN** and **GitHub** (see [[projects/cramer-mad-money-research]]); private files are catalogued in [`CONSERVATION.md`](file:///Users/andreskull/gor-blog/research/cramer/CONSERVATION.md).

## Related pages

- [[products/finfluencer-trade]]
- [[projects/gor_dagster]]
- [[projects/cramer-mad-money-research]]
- [[projects/finfluencer-tracker]]
- [[concepts/blog-post-cta-pattern]]
- [[concepts/core-web-vitals-mobile]]
