# Runners: fresh contexts in each harness

A trigger run needs a context with no memory of the hardening session. Pick what the harness offers.

| Harness | Fresh run | Notes |
|---|---|---|
| Claude Code | Agent tool subagent, or `claude -p "<prompt>"` in the project folder | `claude -p` lists the real installed skills, so it measures real triggering |
| Codex CLI | `codex exec -C <project> -s read-only --ephemeral -o out.txt "<prompt>"` | Skills in `~/.codex/skills/<name>/SKILL.md` are listed automatically |
| Antigravity | `agy -p "<prompt>" --output-format json --model <model>` run inside the project folder | Use a throwaway git worktree; `--mode plan` is not read-only |
| No CLI, chat only | New chat per line | Paste the trigger prompt; slow but valid |

Rules for every runner:

- One eval line per run. Never batch lines into one context: the model sees the pattern.
- Read-only sandbox where available. A trigger run must not edit the target.
- Save the raw output per line (`olcum/raw/tur-N/line-07.txt`) so judges and later rounds can reuse identical outputs.
- Run judges in the same way, 3 per output, with [judge.md](judge.md).
