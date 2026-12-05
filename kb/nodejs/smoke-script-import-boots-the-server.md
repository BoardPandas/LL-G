---
tech: nodejs
tags: [scripts, imports, side-effects, secrets, smoke-test, doppler]
severity: high
---
# A smoke-test script that requires a module which imports the server boots the whole server

## PROBLEM
Operator scripts such as `scripts/test-ai.js` often `require('../dist/services/ai')` for one helper. If that module (or anything it imports) imports `server.ts` to reach a shared instance, requiring it starts the HTTP server, workers, schedulers and migrations. Run under a production secrets wrapper (`doppler run --config prd -- node scripts/test-ai.js`), the "smoke test" becomes a second production instance: it can run jobs, send mail or apply migrations against production. Nothing in the script looks dangerous.

## WRONG
```js
// services/ai imports ../server for the socket instance
const { generate } = require('../dist/services/ai');
```

## RIGHT
```js
// Load only the leaf client module, which imports no server code
const { probe, chat } = require('../dist/services/llm-client');
```
Check before running under production secrets: `node -e "require('./dist/services/llm-client')"` must exit at once and print no startup logs.

## NOTES
Better still, break the import from the service to the server (pass the instance in, or move it to its own module).
