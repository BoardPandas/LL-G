---
tech: nodejs
tags: [fetch, undici, timeout, body-timeout, streaming, download, stall]
severity: medium
---
# fetch() already errors a stalled response body after 300 s, so a hand-rolled idle timer only shortens that window

## PROBLEM
Reading a streaming download, it is easy to conclude that a peer which sends headers and then goes silent will hang the job forever, and to add an idle-timeout wrapper. Node's global `fetch` (undici) already bounds it: its dispatcher defaults are `headersTimeout` 300 000 ms and `bodyTimeout` 300 000 ms, the latter measured between body chunks.

Measured on Node 26 (undici 8) against a local HTTP/2 server that sent headers and 1000 bytes, then went silent: the body read rejected after 300 033 ms with `TypeError: terminated`, `cause.code === "UND_ERR_BODY_TIMEOUT"` (`stream timeout after 300000`). undici clears the body timer while the stream is paused for backpressure and re-arms it on resume, so a slow consumer (a database write per row) does not trip it.

The real risks run the other way: a custom idle timer tighter than the source's slow periods causes false aborts and restarts, and code that does not recognise `terminated` as a retryable transport error turns the timeout into a partial dataset.

## WRONG
```js
// "Without this, a stalled download hangs forever"
const ac = new AbortController();
let idle = setTimeout(() => ac.abort(), 10_000);       // trips while the source is merely slow
const res = await fetch(url, { signal: ac.signal });
for await (const chunk of res.body) {
  clearTimeout(idle);
  idle = setTimeout(() => ac.abort(), 10_000);
  handle(chunk);
}
```

## RIGHT
```js
// Rely on undici's body timeout, and handle the error it produces
try {
  for await (const chunk of res.body) handle(chunk);
} catch (err) {
  if (err?.cause?.code === "UND_ERR_BODY_TIMEOUT") return resumeFrom(bytesSoFar);   // stalled peer
  throw err;
}
```
```js
// Need a different bound? Set it on the dispatcher instead of racing a timer
import { Agent, fetch } from "undici";
const res = await fetch(url, { dispatcher: new Agent({ bodyTimeout: 120_000 }) });
```

## NOTES
- Check the library's defaults before claiming a hang; this claim came from reading only the application's code.
- `AbortSignal.timeout()` is a different thing: it bounds the whole request including the body. See [AbortSignal.timeout() on fetch() covers body streaming, not just the response](abortsignal-timeout-covers-body-streaming.md); its idle-timer pattern is needed only when 300 s is too long.
