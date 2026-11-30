---
tech: git
tags: [git, binary-detection, nul-byte, control-characters, grep, diff, typescript, javascript, line-endings]
severity: high
---
# A raw NUL in a string literal makes git store the whole source file as binary

## PROBLEM
A raw control byte typed straight into a string literal, usually a NUL used as a key
separator or sentinel, makes git classify the whole file as binary. `git ls-files --eol`
shows `i/-text`. The code runs correctly, the editor shows the file normally, and
type-check, lint and tests all pass. The side effects are all silent:

- `git diff`, `git show` and review tools print `Binary files differ`, so no line diff
  and no blame. Reviewers see nothing of any later change.
- Two concurrent edits become a binary conflict that git will not auto-merge.
- grep and ugrep skip binary files without a message. A search for a class name in the file
  returns nothing, which reads as "not found".
- Line-ending normalisation never applies, so a CRLF file stays CRLF unnoticed.
- Some agent edit tools refuse the file because it contains NUL bytes.

One repository had four such files: two `${a}\0${b}` composite keys, a `"\0unassign"`
select sentinel and a test's control-character inputs.

## WRONG
```ts
// The character between the quotes is a literal 0x00 byte, invisible in most editors.
const UNASSIGN = "␀unassign"
const key = `${mspId}␀${jobId}`
```

## RIGHT
```ts
// The same runtime strings, written as escapes. The file stays plain text.
const UNASSIGN = "\u0000unassign"
const key = `${mspId}\u0000${jobId}`
```

Find existing cases:
```bash
git ls-files --eol | awk '$1=="i/-text"' | grep -E '\.(ts|tsx|js|jsx|mjs|go|py|sh|md|json)$'
```

## NOTES
- Use `\u0000` instead of `\0` in template literals: `\0` followed by a digit is a syntax error.
- The escape produces a byte-identical runtime string, so the fix is a no-op at runtime.
  After it, `git ls-files --eol` flips to `i/lf`, and later diffs are text.
- The first commit of the fix still shows `Bin a -> b bytes`. To review it, diff by hand with
  `diff -a <(git show HEAD:f | tr -d '\r') f | cat -v`.
- Fix CRLF in the same commit. The file was never normalised while git saw it as binary.
- Related: [`git diff` without `--binary`](git-diff-without-binary-leaves-new-binary-files-out-of-the-patch.md).
