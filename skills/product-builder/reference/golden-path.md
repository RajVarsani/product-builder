# Golden-path template reference

The fixed starter the builder clones. Repo: **`RajVarsani/fafo-starter`** (private, RajVarsani account).

## Stack (do not deviate without the "stack deviation" escalation)

| Layer    | Choice                                                       |
| -------- | ------------------------------------------------------------ |
| Runtime  | Bun                                                          |
| Backend  | Hono + Mongoose (8.x)                                        |
| Database | MongoDB via Docker                                           |
| Queue    | Mongo-backed job queue (`packages/jobs`) + a worker         |
| Frontend | React 19 + Vite + TypeScript                                |
| UI       | coss.com/ui (Base UI primitives + Tailwind v4 token theme)   |
| Data     | SWR + axios (shared generic fetchers)                       |
| Layout   | Bun workspaces monorepo: `apps/*` + `packages/*`           |

## Monorepo layout

```
apps/
  api/      Hono HTTP API — CRUD + enqueues background jobs
  worker/   poll-claim-process loop; src/handlers/ (one file per job type)
  web/       React + Vite + SWR
packages/
  db/        Mongoose connection singleton + models   (shared by api & worker)
  jobs/      Mongo-backed queue: typed JobMap + enqueue/claim/retry → DLQ
tsconfig.base.json   every package extends this
CLAUDE.md, docs/     conventions + architecture + frontend-conventions
```

Read `CLAUDE.md` and `docs/` in the cloned repo — they are the source of truth for conventions; this file is the summary.

## Conventions to follow when generating (this is the "coding style" the user wants)

### Backend
- **Models live in `packages/db`** and are imported by both api and worker (`import { XModel } from "@fafo/db"`). Never redefine a schema inside an app.
- Each app has `src/env.ts` that loads the root `.env` and exports a typed `env`; import it first.
- API: one Hono resource file per entity in `apps/api/src/routes/`, mounted under `/api` in `index.ts`. Health at `/api/health`.
- **Slow/heavy/async work → the queue.** The API `enqueue("type", payload)`s; the worker handles it. Don't block a request on it (image processing, AI calls, emails, third-party fan-out, etc.).

### Worker / processor (`apps/worker` + `packages/jobs`)
- Add a job type: one line in `packages/jobs/src/types.ts` `JobMap` (typed payload). The handler registry in `apps/worker/src/handlers/index.ts` then won't compile until you add the handler — producer & consumer can't drift.
- Handlers are **idempotent** (delivery is at-least-once), one file each in `handlers/`.
- The queue already does atomic claim, retries with backoff, dead-letter (`status: "failed"`), stale-job reclaim, and graceful shutdown. Reuse it; don't reinvent.

### Frontend (`apps/web`)
- Code under `src/modules/<feature>/`, **kebab-case dirs**. **Every component is its own directory with `index.tsx`** (never `Component.tsx`); sub-components nest inside the parent.
- Each level may add `types.ts`, `utils.ts`, `queries.ts`, `hooks/`, `constants/`. **Files ≤ 100–200 LOC** — split big components by extracting visual regions into nested child dirs; parent `index.tsx` wires children + state.
- Components: `export default function` with inline prop types. Hooks/types/utils: named exports.
- **Data fetching = useSWR + axios** via `genericAPIFetcher` / `genericMutationFetcher` in `src/lib/fetchers.ts`; per-module `queries.ts` holds the hooks. **No service files.** Poll worker-driven state with SWR `refreshInterval`.
- Styling: Tailwind v4 + `cn()`; tokens in `src/index.css` `@theme` (translate the approved Paper design into these). `sonner` toasts. Never hardcode hex in components, never ship stock zinc defaults.

## Scaffold commands

```bash
# 1. Clone the golden path into a NEW project dir (never into an existing repo)
gh repo clone RajVarsani/fafo-starter <project-dir>
cd <project-dir>
rm -rf .git && git init -q          # fresh history for the new product

# 2. Pick free non-default ports (the user runs many stacks — never assume free)
pick() { p=$1; while lsof -nP -iTCP:$p -sTCP:LISTEN >/dev/null 2>&1; do p=$((p+1)); done; echo $p; }
WEB=$(pick 5390); API=$(pick $((WEB+1))); MONGO=$(pick 27090)
cat > .env <<EOF
WEB_PORT=$WEB
API_PORT=$API
MONGO_PORT=$MONGO
MONGO_URI=mongodb://localhost:$MONGO/<project>
WORKER_POLL_MS=800
WORKER_CONCURRENCY=4
COMPOSE_PROJECT=<project>
EOF

# 3. Install + run (one command: Mongo + api + worker + web)
bun install
bun dev
```

`bun dev` = `docker compose up -d mongo && bun --filter './apps/*' dev`. The isolated `COMPOSE_PROJECT` namespaces the Docker container + volume so it never collides with other local stacks. Verify with `bun --filter '*' typecheck` before declaring done.

## Known gotchas (already solved — keep them solved)

- **Mongoose must stay on 8.x, not 9.x.** Mongoose 9 → bson 7 calls `node:v8 isBuildingSnapshot`, unimplemented in Bun ≤1.3 — api/worker crash on first DB op. Mongoose 8 → bson 6 works under Bun.
- **Heavy native addons (some ML/image libs) can break under Bun.** If a job handler needs one (e.g. `sharp`, `face-api`, `tfjs-node`), that's a real constraint — flag it as a stack-deviation decision (run that worker on Node instead of Bun).
- **Vite dev proxy, not CORS** — web calls relative `/api/*`; `vite.config.ts` proxies to the API. No hardcoded API host in the client.
- **Tailwind v4** — tokens in `@theme`; no `tailwind.config.js`.
- **Each package needs `@types/bun`** (base tsconfig sets `types: ["bun"]`) for `bun --filter '*' typecheck` to pass.

## The queue's deliberate ceiling

The job queue is Mongo-only on purpose (zero extra infra = fastest local boot). For high throughput, multi-consumer fan-out, or event replay, the upgrade is **BullMQ (Redis)** or **Kafka** — a deliberate stack deviation (escalate it). The `enqueue` / handler API can stay the same; only `packages/jobs` internals change.

## Adding coss.com/ui components

The template ships button/input/card/checkbox/badge/spinner. For more (dialog, select, tabs, dropdown, toast, table, date-picker, etc.), pull from **coss.com/ui** (docs: https://coss.com/ui/docs) — copy-paste, built on Base UI (`@base-ui-components/react`, installed). Style with the existing `@theme` tokens; keep accessible and on-brand, never stock zinc.
