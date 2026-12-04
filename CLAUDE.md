# TravelPlanInfo (TPI) — Claude Code Project Instructions

travelplaninfo.com: an English-first travel site where Atlas and the trip planner are the product and destination guides are the way in. Global rules (Ralph pipeline, model routing, cost, session start and end) live in `~/CLAUDE.md` and apply here unchanged. This file adds only what is specific to TPI.

**Tracker:** `NEXT_SPRINT.md` (this repo). **Product direction:** `docs/product/NORTH_STAR.md` (canonical) and `docs/DECISIONS.md` (D1–D13). `REBUILD_SPEC.md` is the May 2026 prototype brief and is **historical**: do not build from it.

---

## 🛑 NON-NEGOTIABLE: Never commit on local `main`

`~/.openclaw/workspace/jarvis-project/command-post/deploy_tpi.sh` (not `~/.openclaw/workspace/command-post`, a different repo) exits **17** if local `main` has any unpushed commit it did not make. One commit there blocks every TPI publish and deploy. Every write goes on a branch or a worktree under `~/worktrees/tpi-*`, **docs included**.

- Don't leave untracked files in the main checkout either. If the same path later lands on `origin/main`, the deploy's fast-forward fails with exit 11.
- Before ending: `git -C ~/.openclaw/workspace/jarvis-project/travelplaninfo status -sb` must show no "ahead" count.
- Fix if it happens: `git branch <rescue> <sha>` then `git reset --keep origin/main`.

## 🛑 NON-NEGOTIABLE: Deploy

- **VPS only, never Vercel.** Apache → PM2 `tpi` on the VPS. Runbook (host, app path, TLS): memory `project_tpi_not_on_vercel.md`.
- **Deploy = `deploy_tpi.sh`** in that same jarvis-project `command-post/` (git push → ssh pull/build/pm2). It makes its own publish commits on `main`, and that is the only sanctioned way commits land there.
- **Purge Cloudflare after every deploy** (memory `feedback_cloudflare_purge_after_deploy.md`).
- **No deploy without Jose's visual review and explicit go-ahead.** Prod SSH work is written as a `.sh` that Jose runs with `! bash <path>`.

## Stack

Next.js 16 (App Router, `src/app/[locale]/…`) · React 19 · TypeScript 5.7 · next-intl 4 (locales in `messages/`: en, es, fr, de, it, pt) · next-auth v5 beta · Tailwind 3 · Vitest · Playwright.

| Command | What |
|---|---|
| `npm run dev` | Dev server |
| `npm run build` | Production build |
| `npm run lint` | ESLint |
| `npm run test:unit` | Vitest |
| `npm run test:e2e` | Playwright |
| `npm test` | Unit + e2e |

- **Worktree preview:** run on port **3210**, and copy `.env.local` in first, or Auth.js throws `MissingSecret`.
- **Known e2e baseline:** 3 groups fail and are already root-caused (guest-flow, planner-trust, visual-baseline); whether to fix them is Jose's call. See `docs/superpowers/reviews/2026-11-30-tpi-A-baseline-judgment.md` on branch `chore/tpi-deps` before treating them as your regression.
- Dependency upgrades run through the `stack-dependency-remediation` skill (branch `chore/tpi-deps`).

## Content

- Articles are JSON: `content/articles/{slug}.json`, rendered by `src/lib/articles.ts` and `src/app/[locale]/[slug]/page.tsx`. Scheduled articles stage in `content/queued/`.
- Articles come from the Jarvis content pipeline (`~/.openclaw/workspace/jarvis-project/`): brief → `sonnet_writer.py` → `image_pipeline.py` → `content_assembler.py` → `content_reviewer.py` → Jose preview → `command-post/tpi_publisher.py`. Never hand-place an article that skipped the humanizer or the reviewer.
- 🛑 **`tpi_publisher.py --approve` is a production deploy**: it builds and then calls `deploy_tpi.sh` at once (push + VPS). Run `--dry-run` first; run `--approve` only after Jose's visual go-ahead, then purge Cloudflare. The `~/.claude/hooks/guard_tpi_publish.py` hook (2026-12-04) denies Claude's `--approve`, `deploy_tpi.sh`, `tpi_schedule_runner.py` and `batch_regenerate.py` runs unless `JOSE_APPROVED_TPI=1` is a leading assignment on that plain command, and it always denies starting or enabling the schedule timer. Any command that names these scripts must be plain (no `$ ( ) < > | ; # ~`, globs or newlines); to read them, use the Read/Grep tools.
- **Slugs are evergreen, with no year.** `command-post/slug_guard.py` enforces the mechanical rules; the `slug-naming` skill covers judgment. A rename after publish ships with redirects for all 6 locales.
- **Imagery: no chauffeur, black-fleet, limo or name-sign scenes.** Ordinary travel scenes only, enforced by `command-post/lib/tpi_image_policy.py`.
- **Schedule runner:** `tpi-schedule-runner.timer` has been **disabled since 2026-09-13**. Re-enable it only through the slice-4 script, because the catch-up tick fires immediately.
- Affiliates: one partner set everywhere per D7, governed by `src/config/affiliates.ts`. Hotels.com (CJ) is the main hotel CTA; flights via Travelpayouts/Aviasales; activities via Klook. Detail: memory `tpi-affiliate-cta-architecture.md`.

## Atlas (the planner assistant)

- Atlas runs **inside this Next.js app on the VPS**, never in `command-post` and never as a workstation dependency (D2).
- ⚠ As of 2026-11-29 prod chat is **dead while `/api/assistant/health` says healthy**. Don't trust the health endpoint alone; test a real chat round trip.
- Active roadmap: branch `docs/atlas-alignment-roadmap` (worktree `~/worktrees/tpi-atlas-roadmap`), memory `project_atlas_roadmap_2026-11.md`.

## Memory pointers

Memory dir: `/home/jarvis/.claude/projects/-home-jarvis/memory/`.
`feedback_never_commit_tpi_local_main.md` · `project_tpi_not_on_vercel.md` · `feedback_tpi_no_chauffeur_imagery.md` · `feedback_tpi_design.md` (Design A final) · `feedback_tpi_planner_section_design.md` · `project_tpi_atlas_d1_d10_decisions.md` · `project_atlas_roadmap_2026-11.md` · `feedback_evergreen_slugs_no_year.md`.
