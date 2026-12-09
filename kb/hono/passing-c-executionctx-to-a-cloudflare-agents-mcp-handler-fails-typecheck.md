---
tech: hono
tags: [cloudflare, agents, mcp, executionctx, workers-types, typescript, hono-agents]
severity: medium
---
# Passing c.executionCtx to a Cloudflare agents MCP handler fails typecheck

## PROBLEM
Mounting an MCP handler from Cloudflare's `agents` package (`createMcpHandler` from `agents/mcp`) inside a Hono app by forwarding Hono's context fails `tsc` with `Argument of type 'ExecutionContext' is not assignable to parameter of type 'ExecutionContext'`. Hono declares its own `ExecutionContext` interface, while `agents` is typed against the newer `@cloudflare/workers-types` one (which has extra members such as `props`). The two names look identical, so the error reads like a duplicate-package problem. Seen on Hono 4.x and 5.0 with `agents` current as of 2026-12.

The tempting fix, `hono-agents`, declares a peer of `hono ^4`, so it produces peer warnings (or install failures under strict peers) on Hono 5.

## WRONG
```ts
import { Hono } from "hono";
import { createMcpHandler } from "agents/mcp";

const mcpHandler = createMcpHandler(serverFactory, { route: "/mcp" });
const app = new Hono<{ Bindings: Env }>();

// TS2345: Hono's ExecutionContext is not the workers-types ExecutionContext
app.all("/mcp", (c) => mcpHandler.fetch(c.req.raw, c.env, c.executionCtx));
```

## RIGHT
```ts
import { Hono } from "hono";

const app = new Hono<{ Bindings: Env }>();

// The handler needs only the Request; do not forward Hono's ctx.
app.all("/mcp", (c) => mcpHandler.fetch(c.req.raw));
```

If the handler needs `env` and `ctx`, route `/mcp` in the Worker's `fetch(request, env, ctx)` before delegating everything else to `app.fetch(request, env, ctx)`, so the real workers-types `ctx` is passed through without a cast.

## NOTES
- Avoid `c.executionCtx as unknown as ExecutionContext`: it hides a real type difference (`props` and future members) behind a cast.
- Do not add `hono-agents` on Hono 5 until its peer range includes `^5`.
- Related: `kb/cloudflare/compat-date-2026-08-04-enables-nodejs-compat.md` (the `agents/mcp` import also needs `node:async_hooks`).
