---
name: rtk
description: Run shell commands through rtk (Rust Token Killer) to cut the output read into context. Use before running noisy commands such as git status/diff/log, ls, tree, find, grep, curl, tests, builds or logs, or when asked to "use rtk", save tokens on command output, or show rtk savings.
---

# rtk

`rtk` is a command proxy that filters output before it reaches context. Installed at `~/.local/bin/rtk` (rtk-ai/rtk, open-source edition).

## Use
Prefix the command: `rtk <command> <args>`.

| Instead of | Run |
|---|---|
| `git status`, `git diff`, `git log` | `rtk git status`, `rtk git diff`, `rtk git log` |
| `ls`, `tree`, `find`, `grep` | `rtk ls`, `rtk tree`, `rtk find`, `rtk grep` |
| a large JSON file | `rtk json <file>` (`--keys-only` for shape) |
| a noisy log or build | `rtk log <file>`, `rtk err <cmd>` |
| a test run | `rtk test <cmd>` |

`rtk --help` lists the rest.

## When not to
- Exact bytes matter: piping into a script, checksums, grepping downloaded HTML or CSS for exact strings. Run the plain command.
- Output looks cut off or something seems missing: `rtk recall`, or rerun without `rtk`.

## Savings
`rtk gain` shows totals, `rtk gain --history` the recent commands.

## Not set up
No automatic hook. `rtk init -g` would rewrite commands through rtk in every project; run it only if the user asks. Telemetry is off; leave it off.
