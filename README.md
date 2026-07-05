# product-builder

An agent skill that turns a raw product idea into a running local full-stack app, with the human in the loop only where it matters: the user approves the **design** (real mockups, not prose), and gets pinged only for genuinely opinionated tech decisions. Everything else — scaffolding, models, routes, screens, wiring, running, verifying — the agent just does.

## Install

```sh
npx skills add RajVarsani/product-builder
```

Then invoke it as `/product-builder <your idea>` (Claude Code) or let the agent pick it up when you ask for a new app/MVP/prototype.

## The pipeline

```
1. CLARIFY ──▶ 2. DESIGN (Paper) ──▶ [GATE: human approves] ──▶ 3. SCAFFOLD ──▶ 4. BUILD ──▶ 5. VERIFY + SUMMARY
                                                                         │
                                                          [GATE: escalate only on the 2 triggers]
```

- **Clarify** — one question at a time, multiple choice where possible, YAGNI ruthlessly. Stops as soon as entities, screens, and the primary flow are nameable.
- **Design gate** — screens are mocked in [Paper](https://paper.design) via its MCP server and self-reviewed for quality before the user ever sees them. No app code is written until the user approves pixels.
- **Scaffold** — clones a fixed golden-path starter (Bun + Hono + Mongo + React/Vite monorepo with shared packages and a background worker), on ports scanned as free, with an isolated Docker compose project.
- **Build** — model → routes → worker jobs → feature-module screens, translating the approved design into the app's `@theme` tokens. The only mid-build escalations are AI/external-service choices and stack deviations; everything else is decided autonomously and reported at the end.
- **Verify** — boots the app, exercises the API and primary flow, screenshots the running UI, cleans up test data, and summarizes every autonomous decision.

## Adapting it to your setup

This skill encodes **my** golden path, and you'll want to fork and edit three things:

1. **The starter template** — `reference/golden-path.md` clones `RajVarsani/fafo-starter` (a Bun + Hono + MongoDB + React/Vite + coss.com/ui monorepo). Point it at your own starter repo and update the layout/commands sections to match.
2. **The design tool** — Phase 2 uses the [Paper MCP](https://paper.design) for the mockup gate (`reference/paper-design.md`). Swap for your design tool of choice, or drop the gate to text-based briefs if you must (you shouldn't; approving pixels is the point).
3. **Hard rules** — `SKILL.md` pins my GitHub account and machine etiquette (port scanning, isolated compose projects). Replace with yours.

The pipeline, the two escalation triggers, and the "approve pixels, not prose" gate are the transferable parts.

## Layout

```
skills/product-builder/
  SKILL.md                     the pipeline, gates, and hard rules
  reference/golden-path.md     the starter template: stack, layout, commands, port strategy
  reference/coding-style.md    house conventions the generated code must match
  reference/paper-design.md    the design-gate workflow in Paper
```
