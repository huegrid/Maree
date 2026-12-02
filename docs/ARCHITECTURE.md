# Maree architecture

Moved out of `CLAUDE.md` on 2026-12-02 so it loads only when needed. Update this file per the documentation policy in `CLAUDE.md`.

## Styling and project structure

CSS custom properties (`--t-*` tokens) in `src/styles/tokens.css`, light/dark/system theme via `ThemeContext`

### Project structure

```
src/
├── main.tsx                           Entry point (wraps App in ThemeProvider)
├── app/
│   ├── App.tsx                        Main component — all state and panel UI
│   ├── constants.ts                   SHAPES enum, CUSTOM_SVG_PREFIX, RESOLUTIONS
│   ├── types.ts                       TypeScript interfaces
│   ├── config/
│   │   ├── brand.ts                   SYSTEM_NAME, STORAGE_KEY_PREFIX, THEME_STORAGE_KEY
│   │   ├── default-config.ts          DEFAULT_CONFIG object
│   │   └── sync.ts                    WORKBENCH_URL (http://localhost:5000)
│   ├── components/
│   │   ├── RenderShape.tsx            SVG shape renderer (all types + animation)
│   │   ├── ElementComboGrid.tsx       Element type picker + custom SVG upload
│   │   ├── ClipShapeGrid.tsx          Clip mask preset grid + custom upload
│   │   ├── PhosphorIconPicker.tsx     Icon picker component
│   │   └── ui/                        16 Tessor UI components (synced from Tessor)
│   ├── context/                       ThemeContext, PreviewCardContext
│   ├── hooks/                         useAnimationTime, useTokenSync
│   └── utils/                         export, shapes, math, grid-generator, canvas, clips, haptics, svg-parser, token-sync
├── styles/
│   ├── tokens.css                     Design tokens (--t-* CSS custom properties, light/dark)
│   ├── theme.css                      Tailwind theme config
│   ├── fonts.css                      IBM Plex Sans font imports
│   ├── tailwind.css                   Tailwind CSS base import
│   └── index.css                      CSS imports
clip_svgs/                             SVG clip mask presets (27 sets)
scripts/
│   ├── sync-from-workbench.mjs        Tessor sync script
│   ├── check-docs.sh                  Doc freshness warning
│   └── post-merge.sh                  Post-merge npm install + doc reminder
guidelines/
│   ├── AGENT_ITERATION.md             Agent task workflow + recipes
│   ├── TESSOR_COMPONENTS.md           Component API reference
│   └── DYNAMIC_CONTROLS_RULES.md      DynamicControl system rules
```

## Shape types

| Shape | Config | Renderer |
|-------|--------|----------|
| Rectangle | `rectConfig` | `shapePaths.rectangle()` |
| Dot | `dotConfig` | circle element |
| Line | `lineConfig` | stroke with length/angle |
| Star | `starConfig` | `shapePaths.star()` |
| Square | `squareConfig` | equal-sided rect |
| Triangle | `triangleConfig` | `shapePaths.triangle()` |
| Cross | `crossConfig` | `shapePaths.cross()` |
| Diamond | `diamondConfig` | `shapePaths.diamond()` |
| CustomSVG | `customSVGItems` | dynamic `custom_svg_<id>` keys |

## Panel tabs

1. **Canvas** — aspect ratio, resolution, background color, export format
2. **Pattern** — grid config, element combo, sequence mode, transforms
3. **Elements** — per-shape styling (sliders, color pickers, selects)
4. **Clip/Mask** — clip preset grid, scale, fit
5. **Motion** — animation toggle, duration, easing, stagger, per-property ranges

## Data flow

1. User adjusts control → updates state slice in `App.tsx`
2. `shapes` memo recomputes → passed to every `RenderShape`
3. `elements` memo recomputes on grid/pattern changes → re-renders SVG
4. `RenderShape` reads `el.shapeType`, looks up config, applies transforms and animation

## Export formats

SVG, WEBP, JSON (config), WEBM, MP4 — all handled in `src/app/utils/export.ts`

## Deployment

Deployed on **Cloudflare Workers** (static assets) to the `huegrid` account. Live at **https://maree.huegrid.workers.dev**. Config lives in `wrangler.jsonc` (`assets.directory: ./dist`, `not_found_handling: single-page-application` for the SPA fallback). Deploys from `main` via Workers Builds (`npm run build` → `npx wrangler deploy`); no custom domain yet. *(Migrated off Vercel 2026-06-06 — see `docs/decisions-log.md`. The old `huegrid`/`maree` Vercel project is being decommissioned.)*

**Environment variables (Cloudflare → Worker → Settings → Variables and secrets):**
- `VITE_WORKBENCH_URL` — optional. Set to a deployed Tessor URL to enable runtime token sync in production. Leave unset to disable runtime sync (tokens baked in at build time still work fine).

Locally, `WORKBENCH_URL` defaults to `http://localhost:3001` in dev mode — no env var needed.
