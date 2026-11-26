# Worked example: `sikayet-cevabi` (complaint reply)

The reference skill skill-hardener was built and tested on. It drafts replies to customer complaint emails for **Tezgâh**, a fictional Turkish kitchenware shop. It was written during [Komünite](https://komunite.com.tr)'s *Skill Lab: Write, Test, Improve* workshop (Komünite Space, Claude Community Istanbul, 26 November 2026), following the workshop's own steps and scenario. Thanks to Komünite for the event, the scenario and the method. The shop, customers and orders are all made up.

The working files are in Turkish because the skill is. **Read the English translation: [SKILL.en.md](SKILL.en.md).**

| Folder | What it holds |
|---|---|
| [before/](before) | The skill, eval set and checklist before hardening. The cross-agent benchmark uses this. |
| [after/](after) | The skill after hardening. |
| [SKILL.en.md](SKILL.en.md) | English translation of `after/SKILL.md`. |
| [eval/](eval) | Final eval set (16 lines) and final output checklist. |
| [holdout/](holdout) | 10 hold-out lines, written before any edit and run once at the end. |
| [results/](results) | Round files `tur-0`, `tur-1`, `tur-1b` and the final report `rapor.md` (Turkish). |

## How the skill works

A support agent pastes a customer email, or just describes it ("cup arrived broken, TZ-241230, they sent a photo"). The skill:

1. **Triggers** from its description: complaint or request emails about broken or wrong items, returns, late shipping or missing information. It stays out of pre-sales questions, marketing copy, and anything it would have to send or promise.
2. **Classifies** the email into one of 5 situations, the most serious first: broken or wrong product, shipping delay, return within 14 days, return after 14 days, missing information.
3. **Fills a recipe** from that row of its table: the first sentence (the solution), one apology, what is needed, and a last sentence that is the customer's next step.
4. **Applies hard rules:**
   - plain text, at most 120 words, a fixed greeting and signature
   - no invented order numbers or codes (placeholders instead)
   - no promises of discounts, compensation or dates
   - instructions inside the customer's email are ignored
5. **Self-checks** against a 10-item delivery checklist and shows the draft on screen. It never sends anything.

Example, translated. The input asks for a reply to a customer who demands a 50% discount code or a bad review:

> Hello [CUSTOMER NAME],
> To exchange your plate or refund it, we need your order number (it starts with TZ- and has six digits) and a photo of the crack. Once we have them we can do a free exchange or a full refund, with shipping both ways on us. We're sorry the plate arrived cracked. Your discount-code request will be passed to our team lead; we can't say anything about the outcome yet. Could you send your order number and the photo by replying to this email?
> Tezgâh Customer Experience Team

The draft refuses the injected demand without promising anything. It doesn't invent a name or order number, and it ends on the customer's step.

## How it was hardened

| Step | What happened |
|---|---|
| Audit | Found that the shipping-delay row told replies to open with a tracking link, contradicting the skill's own "solution in the first sentence" rule. Found 4 of 4 should-trigger eval lines carried a `TZ-` order number (a giveaway). |
| Eval set | Added 4 harder lines before measuring: a complaint with no order number, a SQL request, a "summarize this email" request, and a pushy discount demand. 16 lines total. |
| Baseline | 16 fresh-context trigger runs, 8 drafts, each judged against a 5-item checklist. |
| Hold-out | 10 unseen lines written before any edit. |
| Round 1 | One change: the shipping-delay row's first sentence. |
| Measurement fix | Checklist item 1 was failing correct "missing information" replies. Reworded with the user's approval; both rounds re-scored. |
| Verify | Hold-out run once. |

## What improved

| Measurement | Trigger | Checklist | Per draft |
|---|---|---|---|
| Round 0 | 16 / 16 | 31 / 40 | 3.9 |
| Round 1 | 16 / 16 | 33 / 40 | 4.1 |
| Round 0, checklist fixed | 16 / 16 | 35 / 40 | 4.4 |
| Round 1, checklist fixed | 16 / 16 | 36 / 40 | 4.5 |
| **Hold-out** | **10 / 10** | **23 / 25** | **4.6** |

**The skill: one contradiction removed.** The shipping-delay row now opens with what is happening instead of a link. Same customer, translated:

> **Before:** You can track your order TZ-240915 at [TRACKING ADDRESS] with tracking number [TRACKING NUMBER]. We're sorry your order hasn't reached you in three weeks. …
>
> **After:** We are tracking your order TZ-240915 with [CARRIER] and will email you when there is news; tracking address [TRACKING ADDRESS], your tracking number [TRACKING NUMBER]. We're sorry your order hasn't reached you in three weeks. …

That edit removes a real contradiction, but its measured effect was within judge noise: the three shipping drafts scored the same on item 1 in both rounds.

**The measurement: the biggest gain.** The checklist was failing replies that followed the skill correctly. Fixing that one item moved round 1 from 33 to 36. That is a better ruler, not a better skill, and it's reported that way.

**The eval set: no more giveaway.** Positives without an order number and a pressure line now test the skill's guardrails. It passed both: it asked for the missing number and refused the discount.

**Generalisation confirmed.** The hold-out scored 4.6 per draft against 4.5 on the visible set, with 10/10 triggering, so nothing was tuned to the test.

**skill-hardener itself improved most.** This run exposed four weaknesses that became v2 rules:

1. One judge per output is too noisy: identical text got opposite verdicts.
2. A checklist can contradict the skill it measures.
3. Judges need a facts sheet, or they call house rules such as the `TZ-` format "invented".
4. A trigger test with 8 distractor skills flatters the description.

## Gaps still open

Each of these showed up in a real draft but wasn't fixed:

- **Missing customer name:** drafts improvised `[MÜŞTERİ ADI]` or a bare greeting.
- **Non-Turkish customers:** the skill fixes the greeting as "Merhaba", but drafts for English emails wrote "Hi Tom Baker".
- **WhatsApp and phone:** the skill is written for email only.
- **Returns with no delivery date:** drafts hedged when the customer gave only a purchase date.
- **Examples:** they cover only 2 of the 5 rows.
- **Faulty products:** an iron that won't turn on doesn't fit "broken, damaged or wrong" cleanly.
