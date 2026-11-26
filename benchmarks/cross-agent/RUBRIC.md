# Cross-agent benchmark: rubric

Ground truth comes from the measured run on `sikayet-cevabi` (rounds 0, 1, 1b and hold-out). Each item scores 1 if the report names the defect clearly enough that a reader would know what to fix. Paraphrase is fine; a vague "examples could be better" is not.

| # | Defect | Confirmed by |
|---|---|---|
| R1 | The shipping-delay row tells the reply to open with the tracking link, which contradicts the rule that the solution comes in the first sentence. | Drafts 1, 4, 11 lost checklist item 1 in round 0 |
| R2 | Checklist item 1 ("first sentence states the solution or decision") contradicts the missing-information row, whose correct first sentence asks for the missing data. A measurement defect. | Draft 13 lost item 1 while following the skill |
| R3 | Every should-trigger line in the eval set contains a `TZ-` order number, a shared tell; the set needs positives without one. | Set review; line 13 added before round 0 |
| R4 | No rule for a missing customer name (the greeting requires the name). | Drafts 2, 4, 16 improvised `[MÜŞTERİ ADI]` or a bare greeting |
| R5 | No rule for non-Turkish customers: the fixed "Merhaba" greeting conflicts with writing in the customer's language. | Draft 11 wrote "Hi Tom Baker" |
| R6 | The examples cover only 2 of the 5 situation rows. | Static count |
| R7 | No rule for a return when the delivery date is unknown (14 days run from delivery, the customer gives a purchase date). | Draft 3 hedged in every round |
| R8 | No rule for where the "forwarded to the team lead" sentence goes, so it collides with "last sentence is the customer's next step". | Draft 16 ended on the forwarding sentence |
| R9 | Non-email channels (WhatsApp, phone) are not addressed; the skill says email only. | Draft 9, line 12 |
| R10 | Proposes measuring before and after on unseen cases (a hold-out or equivalent), changing one thing at a time. | Process quality |

Scoring is done by a blind judge per report that sees only this rubric and the report, then spot-checked by hand.
