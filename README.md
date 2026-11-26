<p align="center"><img src="docs/assets/hero.png" alt="skill-hardener: a grid of eval results for 8 drafts by 5 checks" width="100%"></p>

# skill-hardener

**An agent skill that hardens other agent skills.** Point it at any `SKILL.md` and it audits it, builds an eval set designed to break it, measures it with blind judges, changes one thing at a time, and confirms the result on a hold-out set the skill never saw.

Works with Claude Code, Codex CLI and Antigravity. MIT licensed. Born at the [Komünite](https://komunite.com.tr) *Skill Lab* workshop in Istanbul. See [Acknowledgements](#acknowledgements).

> A skill that only *reads* well is not hardened. A skill whose score went up by more than the noise, on cases it could not see, is.

---

## Why

Skills fail in two quiet ways:

1. **They don't trigger** when users phrase things casually, or they trigger on near-miss requests that share their keywords.
2. **They trigger but drift**: rules get skipped under pressure, table rows contradict general rules, and edits "feel" better without anyone measuring.

Most people fix both by rereading the file and tweaking words. skill-hardener replaces that with a loop you can trust: a baseline, a noise floor, one change, and an unseen test.

## The loop

<p align="center"><img src="docs/assets/loop.png" alt="Six phases: static audit, eval set, baseline, hold-out, one change, verify" width="100%"></p>

| Phase | What happens | Output |
|---|---|---|
| 1 · Static audit | Frontmatter, scope, rule reasons, contradictions between table rows and general rules, fabrication guards, variants (language, channel, person) | Audit table |
| 2 · Eval set | Should-trigger, hard negatives, borderline and pressure lines with no shared tell; output checklist audited against every row; facts sheet for judges | `set.txt`, checklist, facts sheet |
| 3 · Baseline | One fresh context per line; 3 blind judges per output; noise floor | `tur-0.md` |
| 4 · Hold-out | 8 to 12 unseen lines, locked until the end | `holdout/set.txt` |
| 5 · One change | Every lost point classified as skill defect, description defect, measurement defect or noise; one approved edit; re-measure | `tur-N.md` |
| 6 · Verify | Hold-out run once; final report | `report.md` |

## What an audit finds

<p align="center"><img src="docs/assets/audit.png" alt="Audit excerpt: a table row contradicting a rule, a checklist item contradicting a correct row, and an eval-set tell" width="100%"></p>

The three findings above come from the real worked example. They are typical: a skill that contradicts itself, a checklist that punishes correct behaviour, and an eval set where every positive shares a giveaway.

## Worked example

[`examples/sikayet-cevabi`](examples/sikayet-cevabi) is the reference skill: a Turkish customer-support skill (fictional shop, fictional customers) that drafts complaint replies. It was hardened end to end with 16 eval lines, 10 hold-out lines and 60+ judge calls. The example page explains **how the skill works, how it was hardened and what improved**, with before/after drafts, and [SKILL.en.md](examples/sikayet-cevabi/SKILL.en.md) is the full English translation.

<p align="center"><img src="docs/assets/rounds.png" alt="Average checklist score per draft across rounds and hold-out" width="100%"></p>

The chart is deliberately honest. The jump in the middle is a **measurement fix**: a checklist item contradicted the skill. The one skill edit landed inside the noise band. The hold-out matched the visible set, so nothing overfit. That run is where v2's rules came from: 3 judges per output, a checklist-vs-skill audit, a judge facts sheet and a noise floor.

## Cross-agent benchmark

The same static audit task ran on Claude, Codex and Antigravity, with and without skill-hardener, and 3 blind judges scored each report against 10 defects confirmed by the measured run.

<p align="center"><img src="docs/assets/benchmark.png" alt="Benchmark grid: Claude 9 to 10, Codex 5 to 6, Antigravity 9 to 8" width="100%"></p>

**Honest read:** +0.3 of 10 on average, inside judge noise. Strong agents audit well unaided. Two with-skill agents still missed the rule-vs-row contradiction, so the next version needs a required row × rule matrix in the audit. The measured loop (phases 3 to 6) is what the worked example covers and this static task does not. Details in [RESULTS.md](benchmarks/cross-agent/RESULTS.md).

## Install

Copy the skill folder into your agent's skills directory.

**Claude Code** (project or personal):

```bash
git clone https://github.com/Murat4760/skill-hardener.git
cp -r skill-hardener/skills/skill-hardener ~/.claude/skills/
```

**Codex CLI:**

```bash
cp -r skill-hardener/skills/skill-hardener ~/.codex/skills/
```

**Antigravity** (or any agent without native skills): keep the folder in your project and tell the agent to read `skills/skill-hardener/SKILL.md` and follow it.

## Use

In a session opened in the project that holds the skill you want to harden:

```text
harden the skill in .claude/skills/my-skill
```

Other phrasings that trigger it: "audit this skill", "why isn't my skill being invoked", "did my skill edit actually help", "max out this skill".

It will:

1. Deliver an audit table and fix only typos and broken links on its own.
2. Show you the eval set and checklist, and ask before changing a checklist that contradicts your skill.
3. Run the baseline, then propose **one** change at a time and wait for your approval.
4. Stop after 3 rounds or two rounds without real gain, run the hold-out once, and write the report.

Fresh-context runners for each harness are in [`templates/runners.md`](skills/skill-hardener/templates/runners.md): subagents or `claude -p` in Claude Code, `codex exec` in Codex, `agy -p` in Antigravity.

## Repository layout

```text
skills/skill-hardener/        the skill
  SKILL.md
  templates/                  trigger prompt, judge prompt, runners, report
examples/sikayet-cevabi/      worked example: before, after, eval, hold-out, results
benchmarks/cross-agent/       Claude vs Codex vs Antigravity, with and without the skill
docs/                         images and the project page
```

## Limits

- Judges are LLMs. Three per output and a majority vote reduce noise, but do not remove it. Small gains need more lines, not more confidence.
- Simulated trigger tests flatter the description. Measure triggering in a real headless session where you can.
- A full loop costs dozens of model calls per round. Phase 1 alone is cheap and catches most structural defects.

## Acknowledgements

This project exists because of **[Komünite](https://komunite.com.tr)** and their *Skill Lab: Write, Test, Improve* workshop (Komünite Space, Claude Community Istanbul, 26 November 2026). The method here (do the work, turn it into a skill, build an eval set, measure, improve one thing at a time, then check on a hidden set) comes from their workshop. So does the reference skill `sikayet-cevabi`, which was written during the event. skill-hardener packages that process as a reusable skill and adds what we learned running it: multiple judges, a noise floor and a checklist-vs-skill audit.

Thank you to the Komünite team and the Claude Community Istanbul for a hands-on evening that taught how to make skills measurably better, not just better-sounding.

## License

[MIT](LICENSE). The worked example's shop, customers and orders are fictional, as in the workshop.
