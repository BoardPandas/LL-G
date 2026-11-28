---
tech: gitleaks
tags: [gitleaks, secret-scanning, private-key, regex, test-fixtures, false-positive]
severity: high
---
# Gitleaks private-key rule spans from one fixture's BEGIN to a later fixture's END

## PROBLEM
Gitleaks' default `private-key` rule is
`(?i)-----BEGIN[ A-Z0-9_-]{0,100}PRIVATE KEY(?: BLOCK)?-----[\s\S-]{64,}?KEY(?: BLOCK)?-----`.
The body class `[\s\S-]` matches newlines and the lazy `{64,}?` only sets a minimum, so when the
first END marker is too close, the match keeps running to the next `KEY-----` anywhere later in
the file.

A test fixture with a short body (53 characters between the markers) is therefore not flagged on
its own, but is flagged as soon as a second fixture with BEGIN/END markers appears further down
the same file. The report names the first fixture's line, so it looks like a real key there.
Removing or shortening the reported fixture does not help if the later markers remain, and
moving tests around can make the finding appear or vanish for no visible reason.

## WRONG
```ts
const PRIVATE_KEY = '-----BEGIN PRIVATE KEY-----\nMIIEvQIBADANBgkqhkiG9w0BAQEFAASC\n-----END PRIVATE KEY-----';
// ... 25 lines later, another fixture:
const body = { a: '-----BEGIN PRIVATE KEY-----', b: 'keep me', c: '-----END PRIVATE KEY-----' };
// Gitleaks reports private-key at the first line: the match runs from its BEGIN to the
// second fixture's "KEY-----", well past 64 characters.
```

## RIGHT
```ts
// Assembled at runtime: a whole PEM literal trips the Gitleaks private-key rule on this fixture.
const pemLine = (marker: string) => `-----${marker} PRIVATE KEY-----`;
const PRIVATE_KEY = [pemLine('BEGIN'), 'MIIEvQIBADANBgkqhkiG9w0BAQEFAASC', pemLine('END')].join('\n');
```
With no literal `-----BEGIN` before it, the second fixture's own BEGIN/END pair (under 64
characters apart, with no later `KEY-----`) no longer matches either.

## NOTES
- Verify without installing Gitleaks by running the rule's regex over the file in Node:
  `[...src.matchAll(re)]` and map each match's start and end offsets to line numbers. A match
  whose end line is far past its start line is this case.
- The same "assemble at runtime" fix works for the `jwt` rule: join the three segments with `.`.
- Opengrep/Semgrep suppression placement is a separate gotcha: see `../semgrep/llms.txt`.
