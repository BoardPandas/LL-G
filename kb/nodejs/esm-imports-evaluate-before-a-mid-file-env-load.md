---
tech: nodejs
tags: [esm, import-hoisting, dotenv, env, module-load, configuration]
severity: high
---
# ESM evaluates every import before a mid-file `loadEnv()`, so module-level env reads see it unset

## PROBLEM
A server entry file that loads `.env` with a statement in its body, such as `if (process.env.NODE_ENV !== "production") loadEnv();`, placed between two groups of `import` lines, does not run before those imports. In ES modules every static `import` is linked and evaluated before any statement of the importing module, wherever it sits in the file. So every imported module that reads `process.env.X` at load time (a top-level `const`, a middleware or client built once at import) sees the variable unset and silently falls back to its default.

Production usually hides it: the orchestrator injects the variables before Node starts. The only environment where the code runs wrong is local development, and the environment that would catch it never does.

Reproduced on Node 26, with the env assignment textually above the import that reads it:

```text
module-level const: <unset> | read at call time: set-in-body
```

## WRONG
```js
// server.mjs
import { serve } from "./http.mjs";
if (process.env.NODE_ENV !== "production") loadEnv();   // runs AFTER every import in this file
import { ALLOWED_ORIGINS } from "./config.mjs";          // export const ALLOWED_ORIGINS = process.env.ORIGINS?.split(",") ?? [];
```

## RIGHT
```js
// Option 1: load the file before any module evaluates
//   node --env-file-if-exists=.env server.mjs

// Option 2: a side-effect import as the very FIRST import (imports evaluate in order)
import "./load-env.mjs";
import { ALLOWED_ORIGINS } from "./config.mjs";

// Option 3: read env when it is needed, not at module load
export const allowedOrigins = () => process.env.ORIGINS?.split(",") ?? [];
```

## NOTES
- When a helper takes a config list, build it per call (`(c, next) => middleware(buildList())(c, next)`) rather than once at import.
- Existing module-load readers that are correct only because production sets env before start are a trap for the next person who copies them; leave a comment saying why they work.
- Related: [A smoke-test script that requires a module which imports the server boots the whole server](smoke-script-import-boots-the-server.md).
