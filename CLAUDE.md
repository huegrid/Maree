# Maree

Browser-only SVG pattern generator — React 18 + TypeScript + Tailwind CSS 4 + Vite 6. No backend. Syncs its entire UI component layer from the [Tessor](../Tessor/) design system workbench.

## AI Coding Workflow

**Cursor Agentic Desktop is the primary harness.** Opus 4.8 *in Cursor* is the planning/thinking/orchestration brain; Composer 2.5 *in Cursor* executes (single sessions, multi-sessions, sub-agents). For small-to-medium, high-clarity tasks, Composer plans *and* executes directly. See the full spec: https://github.com/arjunphlox/arjun-ai-gems/blob/main/workflows/ai-workflow-orchestration.md

**Claude Code is occasional** — only fan-out Dynamic Workflows (Agent Spawns) and mobile capture (iOS / Remote Control). NOT the default tool or brain.

**Model routing (3-tier):**
- **Composer 2.5** (Cursor) — default coding executor: features, UI, fixes, refactors.
- **Opus 4.8** (Cursor) — hard/risky work + all non-coding latent work (planning, architecture, research, synthesis).
- **GPT-5.5** — gated: reasoning over a single ~1M-token document, or native Codex/ChatGPT computer-use.

**Branch prefixes** (app-based): `cursor/*` Cursor sessions · `claude/*` Claude Code sessions · `feature/*`, `fix/*` human-authored or mixed.

**BACKLOG schema:** `| Task | Tool | Platform | Model | Status |` — every task gets tool / platform / reasoning-tier classified at capture time. Use `/to-do` to add tasks; it auto-classifies.

## Memory

- **Project-scoped, committed:** [`docs/memory/MEMORY.md`](docs/memory/MEMORY.md) — the portable, version-controlled contract any agent (Claude Code or Cursor) reads at session start and appends to. Project-scoped lessons only (`type: project`). `AGENTS.md` points here.
- **Account-level, not committed:** `~/.claude/projects/-Users-arjunphlox-Documents-HueGrid-Maree/memory/` — cross-project / personal / workflow prefs (`type: feedback | user | reference`). Auto-loaded by Claude Code; stays out of the repo. Backfill project-scoped entries with `arjun-ai-gems/scripts/sync-project-memory.sh`.

## Dev commands

```bash
npm install          # install dependencies
npm run dev          # Vite dev server on :5002
npm run build        # production build → dist/
```

## Tessor sync

Maree syncs 26 files (UI components, tokens, utilities, contexts, hooks) from Tessor via its `/api/sync.json` endpoint. Tessor must be running locally for sync to work.

First run `cd ../Tessor && npm run dev` in another terminal (Vite :5000 + Express API :3001), then `node scripts/sync-from-workbench.mjs http://localhost:3001` here. It compares MD5 hashes and writes only changed files.

**Synced files** (managed by Tessor: modify there, then sync; never edit locally):
- `src/app/components/ui/*` — all 16 Tessor UI components
- `src/app/components/RenderShape.tsx`, `ElementComboGrid.tsx`, `ClipShapeGrid.tsx`, `PhosphorIconPicker.tsx`
- `src/app/context/ThemeContext.tsx`, `PreviewCardContext.tsx`
- `src/app/hooks/useTokenSync.ts`
- `src/app/utils/haptics.ts`, `token-sync.ts`
- `src/styles/tokens.css`

**NOT synced** (Maree-specific): `src/app/config/brand.ts` (Maree identity: name, storage keys, theme key; sync deliberately skips it, do not change), `src/app/config/sync.ts` (WORKBENCH_URL pointing to local Tessor; change only if Tessor's URL changes), `src/app/App.tsx` (all app state and panel UI).

## Where things live

- **Architecture** (project structure, shape types, panel tabs, data flow, export formats): [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md). Read it before changing structure, shapes, tabs or exports.
- **Decisions log** (dated, newest first): [`docs/decisions-log.md`](docs/decisions-log.md). Add new decisions there, not here.

## Deployment

**Cloudflare Workers** (static assets), `huegrid` account, live at **https://maree.huegrid.workers.dev** (no custom domain yet). Workers Builds deploys `main` (`npm run build` → `npx wrangler deploy`). Config, env vars and the Vercel history: `docs/ARCHITECTURE.md` § Deployment.

## Active Work
- [ ] (no active tasks — check BACKLOG.md for priorities)

## Documentation policy

| Change category | Update |
|-----------------|--------|
| Add/remove shape type | `docs/ARCHITECTURE.md` Shape types + `guidelines/AGENT_ITERATION.md` |
| Add/rename Tessor control | `guidelines/TESSOR_COMPONENTS.md` |
| Move/rename/restructure files | `docs/ARCHITECTURE.md` Project structure |
| Change PatternConfig schema or tabs | `docs/ARCHITECTURE.md` Panel tabs |
| New architectural subsystem | `docs/ARCHITECTURE.md` + `guidelines/AGENT_ITERATION.md` |
| Bug fixes, style tweaks | No doc update required |

Run `bash scripts/check-docs.sh` to check for stale docs.
