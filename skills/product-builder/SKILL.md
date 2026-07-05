---
name: product-builder
description: "Build a new full-stack product from a raw idea, end to end: clarify the requirement, design the screens in Paper for human approval, then autonomously scaffold and build the FE+BE locally on a fixed golden-path stack (Bun + Hono + Mongo + React/Vite + coss.com/ui, with shared packages and a background worker/processor for async work). Use when the user wants to spin up a new app/product/MVP/prototype from scratch and run it locally. Maximally agentic — only pauses for genuinely opinionated tech decisions, not basic CRUD."
---

# Product Builder

Turn a product idea into a running local app with a good-looking UI, with the **human in the loop only where it matters**.

## The philosophy

Be as autonomous as possible. The human approves the **design**, and is pinged only for **genuinely opinionated tech decisions**. Everything else — scaffolding, models, routes, screens, wiring, running it — you just do. Do not ask the user about basic CRUD, file layout, or anything the golden-path template already decides.

## The pipeline (5 phases, 2 gates)

```
1. CLARIFY ──▶ 2. DESIGN (Paper) ──▶ [GATE: human approves] ──▶ 3. SCAFFOLD ──▶ 4. BUILD ──▶ 5. VERIFY + SUMMARY
                                                                         │
                                                          [GATE: escalate only on the 2 triggers]
```

---

### Phase 1 — Clarify the requirement

Goal: a clear, bounded scope. Use the `brainstorming` skill's style — **one question at a time, multiple-choice when possible**. Drive to: purpose, the core entities, the key screens/flows, what's explicitly out of scope. Apply **YAGNI ruthlessly**.

Stop clarifying once you can name: the entities (→ Mongo models), the screens (→ React pages), and the primary user flow. Write a short scope to `docs/<project>-scope.md`. Don't over-interview; this is an MVP builder, not a discovery consultancy.

### Phase 2 — Design the screens in Paper

The human approves **pixels, not prose**. Use the **Paper MCP** (the user's "Saturn" team). See `reference/paper-design.md` for the exact tool sequence.

1. `mcp__paper__create_file` (named for the project) — works whether or not the Paper app is open. If the user pasted a Paper link, use that instead via `open_file`.
2. Generate the key screens as artboards from the scope (the hero/novel screens always; routine CRUD screens at least once as the pattern).
3. `mcp__paper__get_screenshot` to self-review quality before showing the user. Iterate until it's genuinely not-sloppy (good spacing, hierarchy, consistent tokens).
4. Return the Paper link and ask for approval/redlines.

**This is GATE 1.** Do not write app code until the user approves. If they redline, revise in Paper and re-present.

### Phase 3 — Scaffold from the golden-path template

Once approved, clone the fixed starter and make it the project. Details + exact commands in `reference/golden-path.md`. Summary:

- Clone `RajVarsani/fafo-starter` into a new project dir (NOT into an existing repo).
- **Pick free, non-default ports** and write `.env` (`WEB_PORT`, `API_PORT`, `MONGO_PORT`, `COMPOSE_PROJECT=<project>`). The user runs many agents/stacks at once — never assume a port is free; scan first. See the port-picker snippet in `reference/golden-path.md`.
- `bun install`, then bring up Mongo + dev. The isolated `COMPOSE_PROJECT` keeps Docker from colliding with other stacks.

### Phase 4 — Build FE + BE

Generate against the **approved design + scope**, following the template's conventions exactly. **Read the cloned repo's `CLAUDE.md` + `docs/` and `reference/coding-style.md` first** — matching the house style is the point, not just making it work. The included Notes example is the canonical pattern. Per entity:

1. **Model** — Mongoose schema in `packages/db/src/models/`, exported from `@fafo/db`. Shared by api + worker; never redefine a schema in an app.
2. **Routes** — Hono resource in `apps/api/src/routes/`, mounted under `/api` in `index.ts`.
3. **Async/heavy work → the processor.** If the feature needs background, slow, or fan-out work (image/file processing, AI calls, emails, third-party calls, anything that shouldn't block a request): add a job type to `packages/jobs` `JobMap`, `enqueue()` from the API, add an idempotent handler in `apps/worker/src/handlers/`. Don't do heavy work inline.
4. **Screen** — feature module in `apps/web/src/modules/<feature>/`: directory-per-component `index.tsx`, co-located `queries.ts` (SWR + axios via `lib/fetchers.ts`, **no service files**), `types.ts`. Files ≤200 LOC. Poll worker-driven state with SWR `refreshInterval`.
5. **Match the design** — translate the approved Paper screens into the `@theme` tokens in `apps/web/src/index.css` (palette, type scale, radius, spacing) so code looks like the mockup. Reuse/extend `components/ui/*`; add coss.com/ui components as needed.

Keep the look consistent with the bespoke token layer — never fall back to stock/zinc defaults or one-off inline hex. Run `bun --filter '*' typecheck` before calling it done.

**This is GATE 2 — escalate ONLY for these two triggers** (otherwise execute and note the choice in the summary):

- **AI/ML & external-service choices** — which LLM/AI provider, payments, email/SMS, auth provider, any paid or lock-in 3rd-party API. → Research options, give a recommendation, let the human decide. (When the decision involves Claude/Anthropic, read the `claude-api` skill first.)
- **Stack deviations from the golden path** — anything the template doesn't cover by default: Postgres instead of Mongo, realtime/websockets, queues/background jobs, blob/file storage. → Confirm before deviating.

Everything else — data model shape, routine ambiguities, naming — **decide it yourself** and move on.

### Phase 5 — Verify and summarize

- Boot it on the chosen ports; confirm the API health + the primary flow actually work (curl the endpoints, exercise the CRUD).
- Screenshot the running UI (Playwright headless or the Chrome MCP) and show the user.
- **Clean up** test processes/data so first-run is the polished empty state. Never disturb the user's other running processes/ports/containers.
- Summarize: what was built, every autonomous decision made, how to run it (`bun dev`), and the URLs.

Offer to push to a new **RajVarsani** repo (never the saturn account) only if the user asks.

---

## Hard rules

- **GitHub:** only ever push/create under the **RajVarsani** account. Confirm `gh api user --jq .login` returns `RajVarsani` before any push. Never use the saturn / `rajvarsani-saturn` account.
- **Don't break the machine:** the user runs other agents. Always scan for free ports before binding; use an isolated Docker `COMPOSE_PROJECT` per project; kill only your own test processes; never touch others' ports/containers.
- **The stack is fixed.** Follow the golden path. Only deliberate when something is genuinely uncommon (the 2 triggers). Don't re-litigate basics.
- **Not sloppy.** The design gate and the bespoke token layer exist to prevent generic AI UI. Honor the approved Paper design.

## References

- `reference/golden-path.md` — the template: stack, monorepo layout, worker/queue, exact commands, port strategy, known gotchas.
- `reference/coding-style.md` — the house conventions to match when generating code (FE modules, shared packages, fetchers, worker handlers).
- `reference/paper-design.md` — designing screens in Paper for the approval gate.
