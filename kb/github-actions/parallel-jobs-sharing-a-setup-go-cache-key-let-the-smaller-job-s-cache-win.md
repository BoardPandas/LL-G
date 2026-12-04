---
tech: github-actions
tags: [setup-go, actions-cache, cache-key, parallel-jobs, go, windows, defender, ci-speed]
severity: medium
---
# Parallel jobs sharing a setup-go cache key let the smaller job's cache win

## PROBLEM
`actions/setup-go` keys its cache on OS, arch, Go version and the hash of
`cache-dependency-path` (by default `go.sum`). It restores on every run but saves
only when the primary key missed ("Cache hit occurred on the primary key ..., not
saving cache"). Once a key exists, its contents are frozen until `go.sum` changes.

Split one Go job into two parallel jobs with the same `setup-go` inputs and both
jobs miss together on the next `go.sum` change. Whichever finishes first saves;
the other's save is refused. The smaller job (a few native builds, one `-race`
package) usually finishes first, so its GOCACHE -- holding only what it compiled
-- becomes the cache for the key. The full `go test ./...` job then restores that
partial cache and compiles most of the module from cold on every run until
`go.sum` changes again. Nothing fails or warns; the suite is just minutes slower,
which reads as runner noise.

## WRONG
```yaml
  go-tests:            # go test ./... -- big GOCACHE
    steps:
      - uses: actions/setup-go@v7
        with:
          go-version-file: agent/go.mod
          cache-dependency-path: agent/go.sum
  native-gates:        # finishes first, small GOCACHE
    steps:
      - uses: actions/setup-go@v7
        with:
          go-version-file: agent/go.mod
          cache-dependency-path: agent/go.sum   # same key: races go-tests to save
```

## RIGHT
```yaml
  native-gates:
    steps:
      # go.mod as well as go.sum hashes differently, so this job has its own key
      # and can never claim the one the full suite saves under.
      - uses: actions/setup-go@v7
        with:
          go-version-file: agent/go.mod
          cache-dependency-path: agent/go.*
```

## NOTES
- Any input that changes the hashed file set works; a glob matching `go.mod`
  and `go.sum` is the least surprising. The cost is one more cache entry per
  `go.sum` change against the repo's cache quota.
- Matrix legs on the same OS have the same race.
- Related speed myth on GitHub-hosted `windows-latest`: Defender real-time
  scanning is already off and `C:\` and `D:\` are excluded (actions/runner-images
  `Configure-WindowsDefender.ps1`; a runner reports
  `RealTimeProtectionEnabled=False ExclusionPath=C:\;D:\`). Adding Defender
  exclusions for GOCACHE/GOMODCACHE there saves nothing. Self-hosted Windows
  runners are a different matter.
