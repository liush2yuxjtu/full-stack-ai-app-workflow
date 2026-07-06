# full-stack-ai-app — Claude Code Workflow

A Claude Code [`Workflow`](https://docs.claude.com/en/docs/claude-code/workflows) script that scaffolds an end-to-end AI-powered full-stack app in **one fan-out, 4 mock-tracking waves**, instead of the classic serial top-down build.

> Drop this file under `~/.claude/workflows/full-stack-ai-app.js` (or any dir on the
> workflows `Workflow({ name })` resolver path). Invoke with `Workflow({ name: 'full-stack-ai-app' })`
> and pass `args = { goal, stack }` (or the keyed inputs this workflow asks for).

---

## What it does

Builds a vertical-slice demo through five independent tracks — **DB Explore / Frontend / Backend / DB Schema / Deploy** — by leaning hard on `mock:` upstream contracts so the slowest track and the fastest track start at the same wall-clock second. Then 3 follow-up waves swap each mock for its real implementation, finishing with a residual-mock audit.

```
Wave 1 ─ 五轨同发 (parallel, T+0s)
  track-A  real:   DB Explore (Supabase mcp)
  track-B  mock:A → real: Frontend Design
  track-C  mock:A → real: Backend (Claude Agent SDK + SSE chat)
  track-D  mock:A+B+C → real: DB Schema (migrations + RLS + types)
  track-E  mock:A+B+C+D → real: Deploy smoke (Vercel preview)

Wave 2 ─ mock:A → real:A (B + C rerun, parallel)
  → Frontend + Backend now consume the real dbContext from track-A.

Wave 3 ─ mock:B+C → real:B+C (D rerun)
  → DB Schema now sees the real frontend component tree + real backend routes.

Wave 4 ─ mock:D → real:D (E rerun) + Audit
  → Production deploy with real inputs.
  → Final sweep: rg 'mock:|FIXME.*replace|hardcoded' for residual stubs.
```

The result is the same end-to-end shape in 1 wave instead of N, with a single
explicit `mock→real` audit at the end.

---

## Mock contracts (the typed stubs every Wave 1 track consumes)

Defined in `full-stack-ai-app.js`:

| Mock constant         | Shape                                                                       | Consumed by                             |
| --------------------- | --------------------------------------------------------------------------- | --------------------------------------- |
| `MOCK_DB_CONTEXT`     | `{ tables[], views[], policies[], indexes[], advisories[], recommendations[] }` | tracks B, C, D                            |
| `MOCK_FRONTEND_RESULT`| `{ componentTree, designTokens, wireframeDesc, critiqueFindings[], uxPolishNotes }` | tracks D, E                              |
| `MOCK_BACKEND_RESULT` | `{ fileTree, agentConfig, apiRoutes[] }`                                    | tracks D, E                              |
| `MOCK_DB_SCHEMA`      | `{ migrationsApplied[], tablesNow[], rlsPoliciesAdded[], indexesAdded[], typeFilePath }` | track E                                  |

Each follow-up wave replaces one mock with the real output of its upstream track.

---

## Invoking

```js
Workflow({
  name: 'full-stack-ai-app',
  args: {
    goal: 'A CRM dashboard with sidebar AI bot for lead triage',
    stack: { frontend: 'next-app-router', backend: 'agent-sdk-ts', db: 'supabase', deploy: 'vercel' },
    scope: ['users', 'leads', 'notes'],
  },
});
```

The workflow calls 4 `phase(...)` blocks matching the meta `phases`. Each fan-out step uses `parallel([...])` or `pipeline(items, ...)` — see the script source for the exact call shape.

---

## Required plugins / MCP servers

This workflow expects the following to be available in the running session:

- **data** plugin — `https://github.com/anthropics/knowledge-work-plugins/tree/main/data` (for track-A)
- **design** plugin — `https://github.com/anthropics/knowledge-work-plugins/tree/main/design` (for track-B)
- **engineering** plugin — `https://github.com/anthropics/knowledge-work-plugins/tree/main/engineering` (for track-C)
- **supabase** plugin (community) — `https://github.com/supabase-community/supabase-plugin` (for tracks A, D)
- **vercel** plugin — `https://github.com/vercel/vercel-plugin` (for track-E)

Each plugin supplies an MCP server that the corresponding agent uses (e.g. Supabase MCP exposes `apply_migration`, `execute_sql`, `get_advisors`, `generate_typescript_types`; Vercel MCP exposes `deploy_to_vercel`, `list_deployments`, `get_runtime_errors`).

---

## License

MIT — see [LICENSE](./LICENSE).

Original author: Liu Shiyu. Released under the standing rule that Claude Code
plugins / workflows authored under this account are public-pack-friendly.
