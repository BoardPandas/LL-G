---
tech: biome
tags: [biome-check, cli-output, exit-code, formatter, verification]
severity: medium
---
# `biome check` prints "No fixes applied." for a dirty file too, so the footer is not a cleanliness test

## PROBLEM
Without `--write`, `biome check <file>` ends its summary with `Checked 1 file in Xms. No fixes applied.` The phrase means "you did not ask me to write", not "nothing needed fixing". On a dirty file the same line is followed by `Found N errors.` and the command exits 1; on a clean file it exits 0 with the identical first line. Grepping for "No fixes applied", reading only that line, or trimming output with `head` makes a dirty file look clean.

Measured on Biome 2.6.9:

```text
$ biome check dirty.ts      # mis-formatted, and a `let` that is never reassigned
Checked 1 file in 2ms. No fixes applied.
Found 2 errors.
Found 1 warning.
exit=1

$ biome check clean.ts
Checked 1 file in 1847µs. No fixes applied.
exit=0
```

`biome lint` and `biome format` print the same footer.

## WRONG
```bash
biome check src/file.ts 2>&1 | grep -q 'No fixes applied' && echo "clean"
```

## RIGHT
```bash
# The exit code is the verdict
if biome check src/file.ts >/dev/null 2>&1; then echo clean; else echo "needs work"; fi

# Or read the machine-readable summary
biome check --reporter=json src/file.ts 2>/dev/null | jq '.summary | {errors, warnings}'
```

## NOTES
- With `--write` the footer becomes `Fixed N files.`, which says nothing about what was left unfixable; check the exit code there too.
- Related: [`biome check --only=<rule>` still runs the formatter, so a rule-scoped gate blames the wrong cause](check-only-rule-still-runs-formatter.md), which also says to classify by exit code, not output text.
