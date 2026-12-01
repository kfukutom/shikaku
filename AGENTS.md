# AGENTS.md — Rules for AI agents working in this repo

These rules are binding. Context and rationale live in [`CLAUDE.md`](./CLAUDE.md).

## Repository facts

- **Type:** pnpm workspace monorepo (`pnpm-workspace.yaml`). Node + TypeScript.
- **Packages:** `packages/core` (`@tiles/core`, shared game logic),
  `client` (React/Tailwind/Vite frontend), `server` (Express/ws duel backend).
- **Package manager:** pnpm ONLY. `npm install` or `yarn` are forbidden.
- **Internal deps:** always `"@tiles/core": "workspace:*"`.

## Placement rules

1. Frontend code (components, screens, hooks, styles, client assets) goes in
   `client/` — nowhere else.
2. Shared game/board/puzzle logic goes in `packages/core`. If client and server
   both need it, it belongs in core.
3. Networking, sessions, and move validation go in `server/src/`.
4. Tests go in `test/` (or colocated per package if that becomes the pattern).
5. Do not create new top-level directories or new workspace packages without
   explicit approval.

## Dependency rules (supply-chain safety)

1. NEVER install a new npm package without explicit user approval — no
   exceptions for dev tooling or "tiny" utilities.
2. When approved, add via `pnpm add <pkg>` inside the target workspace package.
   Never hand-edit dependency blocks or `pnpm-lock.yaml`.
3. Pin or caret-range only to versions published at least 7 days ago. No
   `latest`, `*`, or unbounded `>=` ranges.
4. Check for typosquats and ghost packages before any install: confirm the exact
   name, weekly downloads, and linked GitHub repo on npmjs.com. Known attack
   patterns: `axios` lookalikes, compromised `colors`/`chalk`/`debug` releases,
   postinstall-script malware.
5. Never weaken `allowBuilds` / `onlyBuiltDependencies` in
   `pnpm-workspace.yaml`, and never add `--ignore-scripts=false` style flags to
   make an install pass. If an install fails for script/build reasons, stop and
   ask the user.
6. If `pnpm install` reports unexpected lockfile changes you didn't initiate,
   stop and report — do not commit them.

## Coding rules

1. Match existing style: 4-space indentation in TS/TSX, functional React
   components, hooks in `client/hooks/`, Tailwind utility classes with the
   design tokens in `client/index.css` (`.btn`, `.btn-tinted`, `.capsule`, …).
2. All board mutations in the client must go through the `useBoard` API
   (`place` / `evict` / `reset`) so the `BoardObserver` relays events in duel
   mode. Never mutate placed-tile state without the corresponding board call.
3. Do not duplicate validation logic across client/server — delegate to
   `@tiles/core`.
4. Desktop-only scope: no responsive/mobile work unless requested.
5. No new comments/docs files describing your changes; keep diffs minimal.

## Verification rules

Before declaring any task done:

- `pnpm run build` (root) must pass.
- `pnpm --filter client lint` must pass for client changes.
- Changes to `packages/core` require rebuilding it
  (`pnpm --filter @tiles/core build`) before testing client/server.

## Git rules

- Never commit `node_modules`, `dist/`, `tsconfig.tsbuildinfo`, or secrets.
- Do not push, force-push, or rewrite history without being asked.
- Keep commits scoped to the task; no drive-by refactors.
