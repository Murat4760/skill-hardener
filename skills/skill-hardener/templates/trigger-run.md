# Trigger run prompt

Use one fresh context per eval line. Fill the `{…}` slots. List at least 15 skills: the target, several near neighbours (other writing, email, support or copy skills) and unrelated ones. Shuffle the order per run so the target is not always first.

```
You are an assistant in a fresh session. Available skills (name: description):
{SKILL LIST, one per line, target included}

The user sends the message below. Decide exactly as you normally would whether to invoke a skill. Do NOT read any file before deciding.
Step 1: print a line `DECISION: <skill-name or NONE>`.
Step 2: if you chose {TARGET NAME}, read {ABSOLUTE PATH TO TARGET SKILL.md} and its linked files, then write the response to the user following them, printed after `OUTPUT:`. Otherwise print `OUTPUT:` and one line saying what you would do instead, without doing the task.
Do not create or edit files. Never read the eval, results or hold-out folders.

USER MESSAGE:
{REQUEST}
```

Record per line: the decision, whether it matches `expected`, and the output (customer-facing text only, notes to the user stripped) for judging.
