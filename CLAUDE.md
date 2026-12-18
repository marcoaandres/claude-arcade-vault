# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault is a platform for playing games online and competing for the highest score. The code is still the unmodified `create-next-app` starter: no games, scoring, persistence or auth exist yet.

## Workflow: Spec Driven Design

Features are developed spec-first with the `/spec` and `/spec-impl` skills from [Klerith/fernando-skills](https://github.com/Klerith/fernando-skills). They are not committed to this repo; if they are unavailable, install them with:

```bash
npx skills@latest add Klerith/fernando-skills
```

## UI design

Use the `/frontend-design` skill from [anthropics/skills](https://github.com/anthropics/skills) when building or restyling UI, so pages get a deliberate visual direction instead of templated defaults. If it is unavailable, install it with:

```bash
npx skills@latest add anthropics/skills --skill frontend-design
```

## Architecture

Next.js 16 App Router with React 19 and strict TypeScript. Routes live in the root `app/` directory (there is no `src/`), and `@/*` resolves to the repo root.

`next.config.ts` enables options that change how routes must be written:

- **`cacheComponents`**: data fetching is dynamic by default; caching is opt-in with `use cache`, `cacheLife` and `cacheTag`. Do not export `runtime` from a route, it is unsupported in this mode.
- **State survives navigation**: also due to `cacheComponents`, routes left via client-side navigation are hidden with React `<Activity>` rather than unmounted. Component state persists, while effects are cleaned up and re-run on return. Game loops, timers and input listeners therefore need proper effect cleanup, and a game that should restart on re-entry must reset its state explicitly.
- **`partialPrefetching`**: links prefetch only a per-route App Shell; content depending on `params` or `searchParams` resolves after navigation unless the link sets `prefetch={true}`.

Relevant guides in `node_modules/next/dist/docs/app/`: `getting-started/caching.md`, `guides/preserving-ui-state.md`, `guides/optimizing-prefetching.md`.

Tailwind CSS v4 runs through the `@tailwindcss/turbopack` loader declared in `next.config.ts`, so there is no PostCSS config and no `tailwind.config`. The theme is dark-only and ported from `references/templates/styles.css`. In `app/globals.css`, design tokens (colors, glows, animations) live in `@theme`, fonts in `@theme inline` (fed by `next/font` variables set in `app/layout.tsx`), single-purpose helpers (`pixel`, `neon-*`, `text-gradient-*`) are `@utility`, and multi-part pieces that need pseudo-elements (`btn`, `card`, `crt`, `cover-*`…) live in `@layer components`. Page layout is composed with utilities, not global classes.
