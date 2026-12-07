---
tech: claude-code
tags: [base64, tool-calls, mcp, uploads, data-integrity, images, checksums]
severity: high
---
# A long base64 string the model writes into a tool call can arrive a few bytes off, and the upload still returns 200

## PROBLEM
When an agent passes file contents inline as base64 (an MCP tool's `imageBase64` argument, a JSON body it writes out), the model re-emits the whole string token by token. A long, high-entropy string can come out with a few characters dropped or changed. Nothing in the path notices: the tool decodes whatever arrived, stores it, and returns success.

Observed: two inline uploads of the same ~11 KB JPEG both landed a few bytes short (no `FF D9` end-of-image marker), while three shorter uploads in the same session were byte-exact. The only symptom came later and elsewhere: every image-generation job that used the reference failed with the model's `400 INVALID_ARGUMENT "Unable to process input image"`, and once a provider fallback also failed, the job showed `failed` with no reason in any tool.

## WRONG
```json
{ "imageBase64": "/9j/4AAQSkZJRgABAQ...<15,000 more characters typed out by the model>..." }
```

## RIGHT
```json
{ "url": "https://example.com/images/ref.jpg" }
```
```bash
# If inline base64 is unavoidable: keep it small, and compare hashes end to end
sha256sum ref.jpg                                      # local
ssh <host> 'sha256sum /srv/<app>/uploads/<file>'        # stored copy
```
```ts
// Server side: validate what you store instead of trusting the bytes that arrived
const img = Buffer.from(b64, "base64");
const isCompleteJpeg = img[0] === 0xff && img[1] === 0xd8 && img.at(-2) === 0xff && img.at(-1) === 0xd9;
if (!isCompleteJpeg) throw new Error("upload is not a complete JPEG");
```

## NOTES
- Prefer any path where the bytes never pass through the model: a URL the server fetches, a file path given to a binary-safe upload command, a multipart upload from the shell.
- A decode check on upload (an image library, or the format's end marker) turns a silent truncation into an immediate 400 at the call that caused it.
- Related: [A base64 payload passed as an argv element outgrows the command-line limit](../bash/argv-limit-base64-payload.md), a different limit on the same habit.
