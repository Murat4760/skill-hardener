# Worked example: `sikayet-cevabi`

A Turkish customer-support skill that drafts replies to complaint emails for **Tezgâh**, a fictional kitchenware shop. It was written during the *Skill Lab: Write, Test, Improve* workshop (Claude Community Istanbul, 26 November 2026), then put through skill-hardener. The shop, customers and orders are all made up.

The files are in Turkish because the skill is. Summaries below are in English.

| Folder | What it holds |
|---|---|
| [before/](before) | The skill, eval set and checklist as they were before hardening. The cross-agent benchmark uses this. |
| [after/](after) | The skill after hardening (one table row changed). |
| [eval/](eval) | The final eval set (16 lines) and the final output checklist (item 1 reworded). |
| [holdout/](holdout) | 10 hold-out lines, written before any edit and run once at the end. |
| [results/](results) | Round files `tur-0`, `tur-1`, `tur-1b` and the final report `rapor.md`. |

## What happened

| Measurement | Trigger | Checklist | Per draft |
|---|---|---|---|
| Round 0 | 16 / 16 | 31 / 40 | 3.9 |
| Round 1 | 16 / 16 | 33 / 40 | 4.1 |
| Round 0, checklist fixed | 16 / 16 | 35 / 40 | 4.4 |
| Round 1, checklist fixed | 16 / 16 | 36 / 40 | 4.5 |
| **Hold-out** | **10 / 10** | **23 / 25** | **4.6** |

1. **Audit** found that the shipping-delay row told replies to open with a tracking link, which contradicts the skill's own "solution in the first sentence" rule.
2. **Round 1** changed that one row. Measured effect: none beyond judge noise. It stayed because it removes a contradiction.
3. **The checklist was wrong.** Item 1 failed drafts that correctly followed the missing-information row. Rewording it was a measurement fix, so both rounds were re-scored (`tur-1b`).
4. **Hold-out** stayed level with the visible set, so nothing overfit.

The biggest lesson went back into skill-hardener v2: one judge per output is too noisy, a checklist can contradict the skill it measures, and a trigger test with 8 distractor skills flatters the description.

## Gaps still open

Missing customer name, non-Turkish greeting, WhatsApp and phone channels, returns with no delivery date, and examples for only 2 of 5 rows. See [results/rapor.md](results/rapor.md).
