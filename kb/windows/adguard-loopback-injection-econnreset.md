---
tech: windows
tags: [adguard, loopback, econnreset, nodejs, jest, supertest, tcp, http, testing]
severity: high
---
# AdGuard-class loopback filtering injects scripts into Node HTTP responses and randomizes ECONNRESET

## PROBLEM
Traffic-filtering software that proxies local connections (AdGuard for Windows here; EDR
and "web protection" suites can behave the same) sits inside EVERY TCP connection
node.exe makes to 127.0.0.1. Two symptoms, neither of which points at the filter:

1. **Injected markup.** HTML responses come back with `<script src="//local.adguard.org?...">`
   tags added to `<head>`, so an assertion like `expect(res.text).not.toMatch(/<script/)`
   fails deterministically against a route that renders no script at all.
2. **Random ECONNRESET.** Whenever a connection is torn down server-side right after a
   response (`connection: close` response header, a client sending `Connection: close`,
   `server.close()` destroying idle sockets on Node >= 19, `closeAllConnections()`), the
   filter's RST handling races the client's read and the already-delivered response is
   discarded. Measured on bare `node:http` with no app code: ~30% of plain requests fail,
   96-99% of requests carrying an unconsumed POST body; 0% with keep-alive. Both
   `fetch()`/undici and `node:http` clients are affected.

The blast radius in a test suite is huge and misattributed: supertest leaves superagent's
default `agent: false`, so its client sends `Connection: close` on every request, which put
317 of 1,145 jest suites (2,978 tests) into this failure class on one machine. Different
tests fail on every run, Linux CI stays green, and each error (`read ECONNRESET` at
`TCP.onStreamRead`) looks like a server bug. Node version is a red herring.

## WRONG
```js
// Chasing the symptom inside the suite: retries, timeouts, or "fixing" server
// close logic. The failures just move to other tests on the next run.
jest.retryTimes(3);

// Also wrong: concluding the route is broken because its rendered page
// "contains <script>" - the server never sent one.
expect(res.text).not.toMatch(/<script|onclick=/i); // fails only on this machine
```

## RIGHT
```js
// 1. Read the body a failing assertion actually received. An injected tag
//    names the culprit outright, including the intercepted app and port:
//    <script src="//local.adguard.org?...&app=node.exe&dmn=127.0.0.1:52781..."></script>

// 2. Prove it without your code (100 iterations each):
//    server responds with {connection:'close'}  -> ECONNRESET storm
//    server responds keep-alive (no header)     -> 0 failures
const srv = createServer((q, s) => s.writeHead(200, { connection: 'close' }).end('ok'));

// 3. Fix the machine: exclude node.exe from the filter (AdGuard: Settings ->
//    Network -> excluded apps, or disable localhost filtering), then re-run.

// 4. Harden code that must survive such filters in the field (an OAuth
//    loopback listener, a test harness): advertise keep-alive and defer every
//    server-side socket teardown until the response has long been drained:
setTimeout(() => { server.close(); server.closeAllConnections(); }, 1_000).unref();
```

## NOTES
- The tell to grep for in any mysterious ECONNRESET: print `res.text` / the raw body of a
  SUCCESSFUL request from the same environment and look for an injected script URL.
- `Connection: close` makes Node's server call the socket teardown immediately after the
  response flushes; a socket that just carried a response is already "idle" by the next
  microtask, so `server.close()` (Node >= 19) and `closeIdleConnections()` destroy it
  mid-read too. Keep-alive plus one delayed, unref'd `closeAllConnections()` sidesteps all
  of it and is correct even without a filter in the path.
- For supertest specifically: give it a keep-alive agent (`new Agent({ keepAlive: true,
  maxFreeSockets: 0 })`, win32-gated) - `maxFreeSockets: 0` so a socket a route destroyed
  server-side (an upload-cap 413) is never pooled and reused by the next test.
- Tests that NEED teardown-with-unread-data (body caps that refuse mid-upload, fake TCP
  daemons that close after writing) stay inherently flaky under the filter; only the
  exclusion fixes those.
