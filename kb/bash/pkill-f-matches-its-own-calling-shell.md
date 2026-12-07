---
tech: bash
tags: [pkill, pgrep, process-management, self-match, background-jobs, agents]
severity: high
---
# `pkill -f` matches the shell that runs it, and the `[x]` bracket trick fails if the literal appears anywhere else on that command line

## PROBLEM
`pkill -f PATTERN` matches the regex against every process's full command line. pkill excludes itself, but not the shell that launched it, and that shell's command line contains the pattern text. So `bash -c 'pkill -f "sleep 4242"; echo done'` kills its own `bash -c` (exit 143, `done` never prints). In an agent's Bash tool, the launching shell is the tool's wrapper, whose command line holds the whole command you sent, heredocs included: the tool call ends with exit 144 and nothing after `pkill` runs.

The usual fix, a bracket in the pattern (`[s]leep 4242`), works only because the literal text `[s]leep` does not match the regex `[s]leep`. Write the target's real name anywhere else on the same command line (a path argument, an `echo`, a comment, the heredoc that creates the script) and the shell matches again. Any OTHER shell whose command line holds that text is also a match: a background wrapper that had launched the processes was killed along with them, orphaning the runs it was waiting on.

Reproduced, each case launched from a script file so only the inner `bash -c` could match:

```text
pkill -f "sleep 42421"                                   -> calling shell killed (exit 143)
pkill -f "[s]leep 42422"                                 -> calling shell survives (exit 0)
pkill -f "[s]leep 42423"; : ...this line names sleep 42423 -> calling shell killed (exit 143)
```

## WRONG
```bash
node states.mjs --out /tmp/run-7 &
pkill -f "states.mjs --out /tmp/run-7"              # kills this shell too
pkill -f "[s]tates.mjs"; ls /tmp/run-7/states.mjs   # the literal appears later on the line: still kills it
```

## RIGHT
```bash
# Record PIDs at launch and kill exactly those
node states.mjs --out /tmp/run-7 & echo $! >> /tmp/run-7.pids
xargs kill < /tmp/run-7.pids

# Or look first, then kill by PID
pgrep -fa 'states\.mjs'        # does the list include a shell or a wrapper? leave those out
kill <pid> <pid>
```

## NOTES
- `pgrep -f` has the same self-match; read `pgrep -fa` output before turning it into a kill.
- If you must use `pkill -f`, run it as its own command, with nothing else on the line that contains the target's name.
- `pkill -x <name>` without `-f` matches only the process name, so it cannot hit a shell, but it also cannot tell two `node` processes apart.
