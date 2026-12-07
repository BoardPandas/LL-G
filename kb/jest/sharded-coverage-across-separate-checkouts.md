---
tech: jest
tags: [jest, coverage, sharding, coverage-final-json, github-actions, local-ci, worktree, artifacts, transform-cache]
severity: high
---
# Sharded coverage merged across separate local checkouts reads every file as uncovered

## PROBLEM
Jest's `coverage-final.json` is keyed by **absolute** file paths. On GitHub every job
checks out to the same `$GITHUB_WORKSPACE`, so per-shard reports from different runners
share keys and merge cleanly.

A local replay of the workflow that gives each job or matrix leg its own checkout (a git
worktree per leg, so parallel legs cannot clobber each other's `coverage/` or `dist/`)
breaks that invariant silently. Each shard's report is keyed by its own root
(`/tmp/ci-x/checkouts/shard-1/src/a.ts`, `.../shard-2/src/a.ts`), so the merge sees N
disjoint trees, plus the merging job's own `collectCoverageFrom` files at 0%. Every shard
passes; the merged threshold check fails with numbers that look like a real regression
(36.8% statements against a 61% floor).

Related cost: coverage instrumentation embeds the file path, so Jest's transform cache is
path-keyed too. A fresh checkout path per run starts cold (one API shard: 138 s cold,
101 s warm at a stable path).

## WRONG
```js
// download-artifact emulation: link each shard's artifact into the merging job as-is
for (const name of names) symlinkSync(join(artifactsDir, name), join(staging, name));
// coverage-final.json keys still name the uploading leg's checkout
```

## RIGHT
```js
// Remember which checkout uploaded each artifact...
artifactRoots.set(name, legRoot);

// ...and on download, rebase text artifacts onto the downloading checkout,
// emulating GitHub's single shared workspace path.
const fromRoot = artifactRoots.get(name);
if (fromRoot && fromRoot !== root) {
  const content = readFileSync(from);
  if (content.includes(0)) writeFileSync(to, content); // binary: as-is
  else writeFileSync(to, content.toString('utf8').replaceAll(fromRoot, root));
}
```

## NOTES
- Symptom to recognise: every shard green, merged coverage roughly 1/N of normal.
  Check the keys: `node -e 'console.log(Object.keys(require(process.argv[1]))[0])' coverage-final.json`.
- Alternatives: run all legs at one path (user + mount namespace bind; needs root inside
  the namespace and breaks rootless podman), or reuse fixed per-leg slot paths across runs
  (also warms the transform cache, at the cost of managing long-lived worktrees).
- Related: `v8-coverage-coordinator-heap-oom.md` (keep the Babel provider for sharded runs).
