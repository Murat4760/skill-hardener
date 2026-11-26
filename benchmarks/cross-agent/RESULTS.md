# Cross-agent benchmark: results

Run on 26 November 2026. Task in [TASK.md](TASK.md), rubric in [RUBRIC.md](RUBRIC.md), full reports in [reports/](reports).

| Agent | Model | With skill-hardener | Control | Δ |
|---|---|---|---|---|
| Claude Code (subagent) | Sonnet | **10 / 10** | 9 / 10 | +1 |
| Codex CLI (`codex exec`) | gpt-6-luna, medium effort | **6 / 10** | 5 / 10 | +1 |
| Antigravity (`agy -p`) | gemini-4-hydrogen-high | 8 / 10 | **9 / 10** | −1 |
| **Mean** | | **8.0** | 7.7 | +0.3 |

## Per defect (majority of 3 blind judges)

| Run | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Claude · with | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓¹ | 10 |
| Claude · control | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | · | ✓ | ✓ | 9 |
| Codex · with | · | ✓ | ✓ | ✓ | · | ✓ | · | ✓ | ✓ | · | 6 |
| Codex · control | · | ✓ | · | ✓ | · | ✓ | ✓ | · | ✓ | · | 5 |
| Antigravity · with | · | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | · | 8 |
| Antigravity · control | ✓ | ✓ | ✓² | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | · | 9 |

¹ Judges split 2–1. ² Judges split 2–1. Every other cell was unanimous.

## What this says

- **On a static audit, skill-hardener does not reliably beat a strong agent.** The mean gain is +0.3 of 10, inside what one judge split can move. Frontier agents asked to "harden this skill" already find most structural defects.
- **The skill made two agents better at the eval-set and process defects** (R3 shared tell for Codex, R8 refusal placement for Claude and Codex) and did not make any agent worse at them.
- **It did not make agents catch the rule-vs-row contradiction (R1).** Codex and Antigravity missed it with the skill, although Phase 1 item 7 asks for exactly this check. Antigravity's control caught it. Prose instructions to "check every row against every rule" are not enough; the next version should make the audit fill a row × rule matrix, which is a required slot rather than a reminder.
- **R10 is mostly a property of the task.** The task restricted every run to Phases 1 and 2, so with-skill runs reported the hold-out as "not performed" instead of proposing it.
- **What this benchmark does not test** is the part skill-hardener exists for: Phases 3 to 6, the measured loop with judges, a noise floor and a hold-out. The worked example covers that part on one skill.

## Method notes

- Each run had a fresh folder with the original skill in `target/`; with-skill runs also had `skills/skill-hardener/`. No run edited an existing file (checked with `git status`).
- Reports were renamed `report-1` to `report-6` in random order before judging. Each was scored by 3 Sonnet judges that saw only the rubric and the report. Mapping: 1 Codex·with, 2 Claude·with, 3 Claude·control, 4 Antigravity·control, 5 Antigravity·with, 6 Codex·control.
- Judges' own "TOTAL" lines were ignored; scores were counted from the per-item verdicts (one judge's total disagreed with its own items).
- One run per agent and condition. Treat ±1 as noise.
