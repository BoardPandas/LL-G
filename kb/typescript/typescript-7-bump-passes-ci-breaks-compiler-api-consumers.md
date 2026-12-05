---
tech: typescript
tags: [typescript-7, tsgo, compiler-api, svelte-check, typescript-eslint, nextjs, dependabot, ci-coverage]
severity: high
---
# A TypeScript 7 bump can pass CI while breaking every compiler-API consumer

## PROBLEM
TypeScript 7 (the Go-native compiler) ships no JavaScript compiler API. Tools that `require('typescript')` for its API break, while `tsc` itself and bundlers that only strip types (Vite, esbuild, Svelte 5) keep working. A Dependabot `typescript` 6 -> 7 PR for a Svelte/Vite folder can therefore be fully green when CI only runs `vite build` there, yet `svelte-check` crashes on startup:

`TypeScript 7 support currently requires both TypeScript 7 and TypeScript 6 installed in your project, and requires using the --tsgo or --tsgo-experimental-api flag.`

The same bump elsewhere broke typescript-eslint (`typescript-eslint does not support TS 7.0`), Next.js with `experimental.useTypeScriptCli: false` (`TypeScript 7.0.2 does not provide the compiler API required by Next.js`), and scripts calling `ts.createSourceFile` (`Cannot read properties of undefined (reading 'ES2020')`).

## WRONG
```json
{
  "devDependencies": {
    "svelte-check": "^4.7.8",
    "typescript": "^7.0.2"
  }
}
```
Merged because CI was green; CI never ran `svelte-check`.

## RIGHT
```json
{
  "devDependencies": {
    "typescript": "^6.0.3",
    "typescript7": "npm:typescript@^7.0.2"
  },
  "scripts": {
    "type-check": "node node_modules/typescript7/bin/tsc --noEmit"
  }
}
```
Keep `typescript` on 6.x for API consumers, use the aliased TS 7 only for `tsc`, and stop the major bump recurring:
```yaml
# .github/dependabot.yml (npm entry)
ignore:
  - dependency-name: "typescript"
    update-types: ["version-update:semver-major"]
```

## NOTES
- Before merging a dependency PR for a folder CI only builds, run that folder's own `check`/`test` scripts locally; green CI covers only the jobs it runs.
- `@dependabot ignore this major version` on the PR records the same ignore without a config commit.
- Revisit once typescript-eslint and svelte-check support TS 7 natively.
