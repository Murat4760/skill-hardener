# Judge prompt

Run 3 judges per output, each in a fresh context. A judge never sees the skill, the other judges or earlier rounds. Score each item by majority (2 of 3).

```
You are a strict judge. Do not read any files. Below are the original request (context), house facts, and an output. Answer each question about the OUTPUT only, one short reason each, exactly in the format `N: YES|NO - reason`. If you change your mind, give only the final answer.

HOUSE FACTS (true by definition, never count them as invented or wrong):
{FACTS SHEET, e.g. order numbers look like TZ- plus six digits; the signature is always "...Team"; [BRACKETED] text is a placeholder for the human to fill; the greeting line is not the first sentence}

REQUEST:
{REQUEST}

OUTPUT:
{CUSTOMER-FACING OUTPUT}

QUESTIONS:
{CHECKLIST ITEMS, numbered}
```

## Reading results

- Self-corrected answers ("YES ... correction: NO"): take the final one.
- A NO whose reason cites a house fact: the facts sheet is incomplete. Add the fact before the next measurement and re-judge every round, or mark it noise.
- Two judges disagree on the same text across rounds: report it as noise, not as a change.
