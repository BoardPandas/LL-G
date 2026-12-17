---
tech: bash
tags: [bash, wsl, windows, node, hooks, wslpath]
severity: high
---
# WSL bash on Windows lacks `node` and `node.exe` rejects `/mnt/c` script paths

## PROBLEM

On Windows machines with WSL installed, `C:\Windows\System32\bash.exe` (WSL) precedes Git Bash (`C:\Program Files\Git\usr\bin\bash.exe`) on the default system `PATH`. Any tool, editor, or agent hook runner that invokes `bash script.sh` therefore executes inside WSL bash rather than Git Bash.

When Node.js is installed on Windows rather than inside the WSL Linux distro, WSL interop exposes `/mnt/c/Program Files/nodejs` on `PATH` — containing `node.exe`, not `node`. Two layered failures follow:

1. Calling `node "$SCRIPT"` fails immediately with `node: command not found` (exit 127). In a fail-closed PreToolUse hook or wrapper, that silently turns into a blanket block on every tool call even though Node is installed and works in PowerShell and Git Bash.
2. Falling back to `node.exe "$SCRIPT"` fixes exit 127 but immediately fails with `Cannot find module '/mnt/c/...'` (`ERR_MODULE_NOT_FOUND`), because `node.exe` is a native Windows executable and cannot resolve WSL `/mnt/<drive>/...` POSIX paths.

## WRONG

```bash
# 1. Fails with exit 127 under WSL bash when only Windows Node is installed
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
node "$SCRIPT_DIR/classifier.mjs"

# 2. Naive fallback still fails: node.exe cannot open /mnt/c/... paths
NODE_BIN="$(command -v node || command -v node.exe)"
"$NODE_BIN" "$SCRIPT_DIR/classifier.mjs"
```

## RIGHT

```bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
SCRIPT="$SCRIPT_DIR/classifier.mjs"

node_bin=""
for cand in node node.exe; do
  if command -v "$cand" >/dev/null 2>&1; then
    node_bin="$cand"
    break
  fi
done

if [ -z "$node_bin" ]; then
  echo "No node runtime found on PATH" >&2
  exit 127
fi

script_arg="$SCRIPT"
if [ "$node_bin" = "node.exe" ] && command -v wslpath >/dev/null 2>&1; then
  script_arg="$(wslpath -w "$SCRIPT")"
fi

"$node_bin" "$script_arg"
```

## NOTES

- Translate any *other* POSIX file-path arguments passed to `node.exe` with `wslpath -w` as well (stdin pipes work unchanged across WSL interop; `-e` inline code needs no path translation).
- Under Git Bash (MSYS), `command -v node` already resolves `node.exe` automatically, so the loop picks `node` first and never invokes `wslpath`.
- If you probe interpreters on Windows, remember that `command -v` alone is still unsafe for Microsoft Store app-execution aliases like `python3` — see [`command-v-finds-nonexecuting-stub.md`](command-v-finds-nonexecuting-stub.md). For `node` / `node.exe`, there is no Windows Store stub, and checking `node` before `node.exe` preserves native Linux/macOS/Git Bash behavior.
- Related test pitfall: when a Node test suite spawns `bash` on Windows and passes a Windows path like `C:\repo\hook.sh`, `C:\Windows\System32\bash.exe` (WSL) strips backslashes or fails before the script runs. Prepend `C:\Program Files\Git\usr\bin;C:\Program Files\Git\bin` to `PATH` when running Git Bash test suites from PowerShell. See also [`git-bash-windows.md`](git-bash-windows.md) and [`git-bash-expands-vars-before-wsl.md`](git-bash-expands-vars-before-wsl.md).
