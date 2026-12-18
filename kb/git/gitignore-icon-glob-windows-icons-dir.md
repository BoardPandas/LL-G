---
tech: git
tags: [git, gitignore, windows, tauri, ci]
severity: high
---
# `.gitignore` `Icon?` pattern matches `src-tauri/icons` on Windows

## PROBLEM
Standard macOS/template `.gitignore` files often include `Icon?` to ignore Finder's custom folder icon file (`Icon\r`). On Windows (case-insensitive filesystem), Git glob matching treats `Icon?` (4 letters + 1 single-character wildcard) as matching the directory name `icons/`. As a result, `src-tauri/icons/` (including `icon.ico` and all bundle PNGs) is silently ignored locally: `git add` skips it with no warning, `tauri dev` works using local untracked files, and Linux or Windows CI runners later fail `tauri-build` with `src-tauri/icons/icon.ico not found`.

## WRONG
```gitignore
# OS
.DS_Store
Desktop.ini
ehthumbs.db
Icon?
```

## RIGHT
```gitignore
# OS
.DS_Store
Desktop.ini
ehthumbs.db
# Do not add "Icon?" here: case-insensitive Windows Git ignores src-tauri/icons/
```
Verify tracked app assets explicitly before tagging or pushing:
```bash
git check-ignore -v src-tauri/icons/icon.ico
```

## NOTES
- Caught in CI on Windows after `tauri-action` failed to locate `src-tauri/icons/icon.ico` despite local builds passing.
- `git check-ignore -v <path>` exits `1` (empty output) when the path is trackable and prints the offending `.gitignore` line when ignored.