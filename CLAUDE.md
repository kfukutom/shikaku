# CLAUDE.md — Agentic Development Guide for `tiles`

This file is the entry point for any AI coding agent (Claude, Devin, Cursor, etc.)
working in this repository. Read it fully before making changes.
Binding rules live in [`AGENTS.md`](./AGENTS.md) — this file explains the *why*
and the *layout*; `AGENTS.md` is the *contract*.

## What this project is

A Shikaku-inspired puzzle game (drag rectangles to cover numbered clues) with a
solo mode and a real-time WebSocket duel mode. Built as a **pnpm workspace
monorepo** to practice software design patterns (see `README.md` for history).
Desktop-only by design — do not add mobile-specific layouts unless asked.

## Monorepo layout

| Path | What lives here | Notes |
|------|-----------------|-------|
| `packages/core` | `@tiles/core` — board representation, tile shapes (subtype polymorphism), puzzle generation via backtracking. | Shared by client **and** server. Pure TypeScript, zero runtime deps. Keep it that way. Built to `dist/` with `tsc`; client/server import the built output. |
| `client/` | **Everything frontend.** React 19 + TailwindCSS 4 + Vite SPA. Components in `components/`, screens in `screens/`, hooks in `hooks/`, shared constants in `utils/`. | UI changes, styling, game interaction logic all go here — never in `server/` or `packages/core`. |
| `server/` | Express 5 + `ws` WebSocket server for duel mode: session creation, move validation (zod schemas), opponent broadcasting. | Entry: `src/index.ts`. Validation in `validation.ts`/`schemas.ts`, session state in `sessions.ts`. |
| `test/` | Placeholder for future tests. | If you add tests, put them here or colocate per-package and update this table. |
| `public/` | Repo-level static assets (demo GIFs etc.). | Client-served assets go in `client/public/` instead. |

Workspace packages are declared in `pnpm-workspace.yaml`. Internal deps use
`workspace:*` protocol (e.g. `"@tiles/core": "workspace:*"`) — never a version
range, and never a relative `file:` path.

## Commands

```bash
pnpm install          # from repo root, always (never npm/yarn)
pnpm run dev          # client + server in parallel (recommended)
pnpm run dev:client   # solo play only
pnpm run dev:server   # duel server only
pnpm run build        # builds all packages in dependency order (-r --sort)
pnpm --filter client lint   # eslint for the client
```

If you change `packages/core`, run `pnpm --filter @tiles/core build` before
expecting client/server to pick up the change — they consume `dist/`, not `src/`.

## Architecture conventions

- **Core is the source of truth** for board rules. The client's `useBoard` hook
  and the server's validation both delegate to `@tiles/core`. Never duplicate
  placement/overlap logic in client or server code.
- **Observer pattern** bridges board events to multiplayer: `GameBoard` registers
  a `BoardObserver` so every `place`/`evict` relays to the opponent automatically.
  When adding board actions (undo, clear, skip, …), mutate through
  `place`/`evict`/`reset` so the observer fires — don't bypass it.
- Client/server tile IDs must match (see the 04/24 log in `README.md` for the bug
  this caused). The client generates IDs; the server echoes them.
- UI follows an Apple-like design system defined in `client/index.css`
  (`.btn`, `.btn-filled`, `.btn-tinted`, `.btn-plain`, capsules, `ease-apple`
  timing). Reuse these classes instead of inventing one-off styles.

## Dependency & supply-chain policy (strict)

This repo has been bitten-adjacent to real npm supply-chain incidents
(`colors` sabotage, the 2025 compromised-maintainer attacks on `chalk`/`debug`,
typosquats of `axios` like `axios-proxy`/`ajios`). Therefore:

1. **Do not add, upgrade, or remove any dependency without explicit human
   approval.** This includes devDependencies and "harmless" utilities.
2. If approved, use `pnpm add` in the correct workspace package — never edit
   `package.json` dependency blocks by hand, and never touch `pnpm-lock.yaml`
   manually.
3. Prefer versions published **≥ 7 days ago**; freshly published versions are
   where compromised releases live before they get yanked.
4. Verify the exact package name on npmjs.com before installing. Watch for
   typosquats/ghost packages (one-letter swaps, added hyphens, packages with
   near-zero downloads or no repository link).
5. Never run `npm install` / `yarn` here — only `pnpm`. The workspace config
   (`pnpm-workspace.yaml`) deliberately restricts build scripts
   (`allowBuilds` / `onlyBuiltDependencies`): do **not** loosen it to make an
   install succeed. Escalate instead.
6. Prefer zero new dependencies: this codebase intentionally keeps `@tiles/core`
   dependency-free and the client lean. Write the 20 lines yourself.

## Verification checklist before finishing a task

1. `pnpm run build` passes from the repo root.
2. `pnpm --filter client lint` passes if you touched `client/`.
3. For UI changes: run `pnpm run dev:client` and sanity-check the interaction.
4. For board-logic changes: confirm both solo mode and duel relay still work
   (the observer must fire for every board mutation).
5. `git diff` contains no stray files, no lockfile churn you didn't intend,
   and no secrets.
