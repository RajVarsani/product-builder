# Coding style (enforce when generating)

These are the house conventions the template ships with. Match them — consistency
is the deliverable. The cloned repo's `CLAUDE.md` + `docs/` are the source of
truth; this is the quick reference.

## Monorepo

- `apps/*` (api, worker, web) + `packages/*` (shared). Every package extends root `tsconfig.base.json`.
- Shared code goes in a package, never copy-pasted across apps:
  - `@fafo/db` — Mongoose connection singleton + models.
  - `@fafo/jobs` — the job queue + its typed contract.
- Add a new shared concern as a new `packages/<name>` with `exports: { ".": "./src/index.ts" }` and `@types/bun` in devDeps (so `typecheck` passes).

## Backend

- Per-app `src/env.ts` loads the root `.env` and exports a typed `env`; import it first in the entry file.
- One Hono resource file per entity in `routes/`, mounted under `/api`. Validate input, return proper status codes (400/404), keep handlers thin.
- A shared **typed contract** between producers/consumers (like `@fafo/jobs` `JobMap`) so the two sides can't drift — adding a case without its handler is a compile error.
- Worker handlers: **idempotent**, one file each, registered in a `handlers/index.ts` map.

## Frontend

- `src/modules/<feature>/`, **kebab-case dirs**. **Every component = a directory with `index.tsx`** (never `Foo.tsx`); sub-components nest inside the parent that uses them.
- Co-locate `types.ts`, `utils.ts`, `queries.ts`, `hooks/`, `constants/` per level.
- **Files ≤ 100–200 LOC.** Over that, extract each visual region into a nested child dir; the parent `index.tsx` only wires children + state.
- Components: `export default function Name({ ... }: { ... })` with **inline prop types**. Hooks / types / utils: **named** exports.
- Data: **useSWR + axios** through the shared `genericAPIFetcher` / `genericMutationFetcher` (`src/lib/fetchers.ts`). Per-module `queries.ts` holds the hooks. **No `service.ts`.** Poll async state with SWR `refreshInterval`.
- Styling: Tailwind v4 utilities + `cn()`. Tokens in `src/index.css` `@theme` (from the approved Paper design). `sonner` toasts. No hardcoded hex in components, no stock zinc.

## Quality bar

- Small, single-purpose files. Clear names. Comments explain *why*, not *what*.
- `bun --filter '*' typecheck` must pass before done.
- Mirror the existing example (Notes) when in doubt — same structure, same idioms.
