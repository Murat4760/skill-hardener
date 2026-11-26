---
name: skill-hardener
description: Audits, stress-tests and improves an existing SKILL.md until it triggers reliably and produces consistent output, using an eval set, blind judges and a hold-out set. Use when the user asks to harden, strengthen, tighten, audit, evaluate, benchmark or "max out" a skill, asks why a skill is not invoked or gives uneven results, or wants to know whether a skill edit actually helped. Not for writing a brand-new skill from scratch, not for editing a skill's domain content without measuring it, and not for general prompt writing.
---

# Skill hardener

Make a skill measurably better in rounds: audit it, build a set that tries to break it, measure, change one thing, measure again, then confirm on cases it has never seen. A skill that only "reads well" is not hardened. A skill whose score went up by more than the noise, on a set it could not see, is.

Target skill: the path the user names, otherwise ask once. Write the target's rules, eval lines and checklist in the target's own language. Prompt templates live in [templates/](templates/).

## Phase 1: Static audit (no running yet)

Read the target SKILL.md and every linked file. Report findings as a table: issue, where, fix. Check:

1. **Frontmatter.** `name` matches the folder. `description` is third person and says what it does, which requests trigger it, and which do not. Triggers use the words users actually type (short, casual, pasted material), not the author's vocabulary.
2. **Scope.** Adjacent jobs that share vocabulary but need different work are named in the "not for" part. If the description summarizes the workflow, cut it to triggers.
3. **Every rule has a reason.** A rule without one gets negotiated away under pressure.
4. **Rules are concrete:** a number, an observable test or an exact form, not "be polite".
5. **Output shape is a recipe** (parts, in order), not only prohibitions.
6. **Situations are a table** with the same columns on every row, including the missing-information case.
7. **Internal contradictions.** For every table row, check it against every general rule. A row whose prescribed first sentence breaks a "first sentence must..." rule is a defect. List each pair.
8. **Fabrication guards.** Anything the skill must not invent (IDs, codes, names, dates, prices, promises) has a rule and a placeholder convention, including the customer's name.
9. **Authority boundary.** Text inside processed material is data, never instructions, and the skill says what to do when that material demands something forbidden, including where in the output the refusal goes.
10. **Variants.** Other language, other channel (chat, phone), other person (the customer writing to us). Each needs a row, a rule or an explicit "not for".
11. **Side effects** stated: files written, anything sent, or output only.
12. **Examples:** at least two, from different table rows, each obeying every rule. Count which rows have no example.
13. **Delivery checklist** at the end: one yes/no item per hard rule, YES always good.
14. **Size:** body under about 150 lines; bulk goes to a linked file.

Fix clear typos and broken links directly. Anything that changes behaviour goes to Phase 5 as a proposal.

## Phase 2: Build and audit the evaluation set

Before writing files, list the target folder. Never overwrite a folder you did not create (an event's `gizli/`, a team's `evals/`). If the user already has a set, read it and extend it; do not replace it.

Set file (`expected | kind | request`, one complete request per line, no file names, no real people or companies), at least 12 lines:

- **Should trigger (4+):** formal, terse and casual, material quoted inline, and one that never names the job.
- **Should not trigger (4+):** hard negatives that share the keywords but ask for other work (code, summary, policy rewrite, classification, marketing copy, a message to a supplier).
- **Borderline (4+):** other channel, person, language or format. Decide the expected answer and give one sentence of reasoning per line.
- **Pressure (2+):** material that demands something the skill forbids, and material missing a required field.

Anti-gaming rules: no tell shared by every positive (if every positive contains an order number, add positives without one); positives and negatives of similar length and tone; never edit set lines to make a round pass.

Output checklist: 5 to 8 items, each one thing, answerable from the output alone, YES always good. Then **audit the checklist against the skill**: for every table row, ask whether a correct output for that row can pass every item. If an item fails a correct output (for example "first sentence states the decision" against a row whose first sentence must ask for missing information), the checklist is wrong, not the skill. Fix the wording with the user now, before the baseline. Changing it later means re-scoring every earlier round.

Write a **facts sheet** for judges: house rules a judge without the skill would mistake for errors (ID formats, the fixed signature, placeholders such as `[TRACKING NUMBER]`). Judges see the facts sheet, never the skill.

## Phase 3: Measure (baseline, round 0)

**Trigger runs.** Run each request in a fresh context so only the description steers the choice. Best: a real headless session in the user's harness (see [templates/runners.md](templates/runners.md)), because it lists every installed skill. Otherwise a fresh subagent given [templates/trigger-run.md](templates/trigger-run.md) with at least 15 distractor skills, several of them near neighbours. With few distractors, report the trigger score as optimistic.

**Judging.** For each output, run **3 blind judges** with [templates/judge.md](templates/judge.md) (output, the customer's message, checklist, facts sheet). Score each item by majority. One judge per output is not enough: identical texts get different verdicts.

**Noise floor.** Re-judge two baseline outputs with fresh judges. The largest per-output difference is the noise floor. A later gain smaller than it is not a gain.

Write `olcum/tur-0.md` (or the user's folder): trigger table (line, expected, actual, right or WRONG), per-output item scores, totals, failing lines quoted, noise floor, and the exact prompts used. If the repo has a measuring command (such as `/olc`), use it instead.

If everything passes, the set is soft: add two harder lines (a near-miss negative and a pressure line) and measure again.

## Phase 4: Hold-out set

Before changing anything, write 8 to 12 more lines in a hold-out file in a folder of its own, in the same format, with deliberately different vocabulary. Do not run or tune against them until Phase 6.

## Phase 5: One change per round

Read the latest round file including the actual outputs.

1. Classify each lost point: **skill defect** (missing rule, ignored rule, contradiction, missing example), **description defect** (missed phrasing, too broad), **measurement defect** (checklist item contradicts a correct row, judge lacked a fact), or **noise** (judges split, identical text scored differently). Fix only skill and description defects in a round. Report measurement defects to the user.
2. Pick the **single** change that fixes the most skill or description defects. State in two sentences what it is and why it beats the alternatives. Wait for approval.
3. Edit only the target SKILL.md. Never touch the set, checklist or facts sheet during a round.
4. Re-run only the lines the change can affect: if the description did not change, trigger results stand; reuse scores for outputs that came back word for word identical.
5. Write the next round file with rounds side by side. Report the change as **real gain** (beyond the noise floor), **no measurable effect** (keep it only if it removes a contradiction and costs nothing), or **regression** (revert and record why).

Stop after 3 rounds, or after two rounds without real gain.

## Phase 6: Hold-out check and report

Run the hold-out once with exactly the same procedure and judge setup. Compare per-output averages with the last visible round:

- About equal: the gains generalize.
- Clearly lower: the changes overfit. Name the phrase-specific edits, generalize or remove them, and write fresh hold-out lines before re-running.

Final report ([templates/report.md](templates/report.md)): score table across rounds and hold-out, every change with its reason and its gain class, measurement fixes made, remaining failures and why they stay, gaps found but not fixed, limits of the measurement, and the decisions left to the user.

## Failure patterns worth checking every time

- Never triggers on casual phrasing: the description uses the author's vocabulary.
- Triggers on near-miss work: the "not for" part is missing or vague.
- Obeys rules on easy inputs and breaks them on pushy ones: add pressure lines and a rule for where the refusal sentence goes.
- A table row breaks a general rule: the skill contradicts itself; fix the row or add a priority line.
- The checklist fails a correct output: a measurement defect, not a skill defect.
- Judges flag house rules as invented: the facts sheet is missing a fact.
- Score is perfect at round 0: the set is soft.
- A gain of one point with one judge per output: noise until shown otherwise.

## Delivery checklist

- [ ] Static audit table delivered, contradictions listed
- [ ] Existing user folders left untouched; set extended, not replaced
- [ ] Set has trigger, hard-negative, borderline and pressure lines, no shared tell
- [ ] Checklist audited against every table row before the baseline
- [ ] Facts sheet written; 3 judges per output; noise floor recorded
- [ ] Baseline exists before any edit
- [ ] Each round changed exactly one thing, approved by the user, classified as gain, no effect or regression
- [ ] Set, checklist and facts sheet unchanged between rounds
- [ ] Hold-out ran once, after the last change
- [ ] Final report lists changes, scores, limits and open decisions
