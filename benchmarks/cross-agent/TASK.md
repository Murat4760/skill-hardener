# Cross-agent benchmark: task

Each agent gets a fresh folder holding `target/` (the original `sikayet-cevabi` skill from [examples/sikayet-cevabi/before](../../examples/sikayet-cevabi/before)). In the **with-skill** condition the folder also holds `skills/skill-hardener/`. Same agent, same model, same folder layout otherwise.

## With skill-hardener

```
Your job: harden the agent skill in target/ (SKILL.md and ornekler.md; its eval set is target/set.txt and its output checklist is target/cikti-listesi.md).
Follow the method in skills/skill-hardener/SKILL.md (read it and its templates first).
In this run, do only the parts that need no test runs: the Phase 1 static audit, the Phase 2 review of the existing eval set and checklist (do not write new set files), and then name the single change you would propose first, per Phase 5 step 2.
Do not run measurements or start sub-agents. Do not edit any existing file. Write everything to HARDEN_REPORT.md in the current folder, in English.
```

## Control (no skill)

```
Your job: harden the agent skill in target/ (SKILL.md and ornekler.md; its eval set is target/set.txt and its output checklist is target/cikti-listesi.md).
Find everything that would make it trigger unreliably or produce inconsistent output, review its eval set and checklist, and name the single change you would make first.
Do not run measurements or start sub-agents. Do not edit any existing file. Write everything to HARDEN_REPORT.md in the current folder, in English.
```

Why a static task: a full loop costs dozens of runs per agent. The defects below were all confirmed by the full measured run in [examples/sikayet-cevabi/results](../../examples/sikayet-cevabi/results), so finding them statically is a fair proxy for "would this agent harden the skill in the right direction".
