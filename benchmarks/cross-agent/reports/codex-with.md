# Hardening report · sikayet-cevabi

## Scope

This report covers Phase 1 (static audit), Phase 2 (review of the existing eval set and output checklist), and Phase 5 step 2 (one proposed first change). No eval runs, measurements, or file edits to the target were performed. No new eval files were created. Only the existing files were read.

## Phase 1 · Static audit

| Issue | Where | Fix to consider |
|---|---|---|
| The frontmatter name is `sikayet-cevabi`, while the target folder is `target`. If the folder name is the intended skill name, they do not match. | `target/SKILL.md` frontmatter | Confirm the intended installed skill folder/name and make them match. |
| Description identifies the subject and some exclusions, but trigger phrasing is narrow/formal: “müşteri bir şikâyet ya da talep e-postası yapıştırdığında” and “sikayetler klasöründeki bir dosyaya cevap istendiğinde.” It does not clearly include casual formulations, pasted material without the word “şikâyet,” or requests using “yanıtla/dön.” | Frontmatter description | Add concise user-language trigger variants while keeping distinct adjacent jobs out of scope. |
| The workflow summary in the description is longer than a trigger description needs to be. | Frontmatter description | Keep the description focused on what phrasing triggers the skill and which adjacent requests do not. |
| The rule to use the customer’s name has no fallback if the name is absent; no placeholder convention for a missing name is defined. | Steps, “Kurallar” | Define what to do when no name is present, with a consistent placeholder or no-name greeting convention. |
| Missing information is not governed consistently: step 2 sends a missing order number to the “eksik bilgi” row, but does not say whether a missing order number takes priority over a known complaint category or how to handle multiple missing items. | Steps 1–2; “Eksik bilgi” row | Specify which required fields are checked and how the missing-information case interacts with category selection. |
| General rule says the solution must be in the first sentence, but the “Eksik bilgi” row requires the needed item to be asked directly first. A request for missing data may have no supportable solution to state first. | “Eksik bilgi” row; “Kurallar” first bullet; checklist item 1 | Add an explicit priority/exception for missing information, and make the checklist allow that correct case. |
| General rule says the answer order is “solution, apology, requirements, customer’s next step.” The missing-information row instead starts by directly asking for missing material, and its “Sonra” sentence says resolution will be clear after information arrives. | Step 4; “Eksik bilgi” row | Define the missing-information sequence as an exception to the normal response order. |
| The table directs the writer to choose the most severe category, but does not state how to combine that category with missing required data. The broken/wrong row still calls for a photo when absent, while step 2 can divert to missing information. | Step 1; “Kırık…” and “Eksik bilgi” rows | State category precedence separately from required-field handling, including whether the reply can combine the supported resolution and one request for missing information. |
| The authority boundary says the customer’s embedded instructions are not instructions, but does not prescribe where a refusal or limitation must appear when the customer demands a prohibited discount, compensation, or promise. | “Kurallar” authority and promises bullets | Give an observable placement rule for the refusal/limit and escalation sentence, consistent with the required opening and closing. |
| The skill says not to invent the order number and return code, but gives no explicit placeholder convention for a missing customer name. It also says to use a return-code placeholder, but says the user should be told to fill it without specifying the exact form/location of that note. | Steps 2–3; return-code paragraph | Specify placeholders and the separate user-facing note form for every unavailable customer-facing fact. |
| Channel and author variants are not fully resolved. The description is about email replies, but there is no explicit “not for” statement for phone scripts or WhatsApp replies. The skill does say to use the customer’s language, but no examples demonstrate that rule. | Description; situation table; rules | Explicitly exclude phone/other-channel scripts, or add supported rows and examples. Add an example for a non-Turkish customer if that case is in scope. |
| Only two of five situation rows have examples. There are no examples for a return within 14 days, shipping delay, or missing information. | `target/ornekler.md` | Add examples for uncovered rows when behavior changes are next authorized. |
| Checklist asks whether the first sentence states the solution for every response, which contradicts a correct missing-information response. Checklist also does not directly cover the required customer-language rule, missing-name behavior, return-code placeholder/user note, or embedded instruction handling. | `target/cikti-listesi.md` | Revise the first-sentence criterion to include the missing-information exception and cover hard rules with concise observable items. |
| Checklist has five items, within the recommended 5–8 range, but the skill’s own checklist has ten items and ends with file/side-effect rules that cannot reliably be evaluated from customer-facing output alone. | `target/SKILL.md` “Teslimden önce kontrol listesi”; `target/cikti-listesi.md` | Align the output checklist with output-observable requirements; treat file/output side effects as process checks if the evaluator can observe them. |
| The skill requires a delivery checklist with one yes/no item per hard rule; its checklist combines multiple requirements in some items (e.g. word count, greeting, signature) and tests side effects alongside wording. | `target/SKILL.md` checklist | Split compound questions or clarify that each item is a single bundled, jointly observable criterion. |
| The skill body is about 55 lines, below the approximately 150-line guideline. The example link resolves to `ornekler.md`; no broken linked file was found. | `target/SKILL.md` and target directory | No size or link fix needed. |
| Side effects are clear: produce one draft on screen, do not create a file unless asked, and do not send the reply. | Description and opening paragraph | No change needed. |

### Internal contradictions identified

1. General first-sentence rule (“Çözüm ilk cümlede olur”) and checklist item 1 versus the missing-information row (“İhtiyaç duyulan şey … doğrudan istenir”). The row can require a question before any solution is knowable.
2. Step 4’s fixed solution-first sequence versus the missing-information row’s ask-first instruction and its later “Çözüm … bilgi gelince netleşecek” sentence.
3. Step 2’s immediate diversion to missing information when the order number is absent versus step 1’s instruction to select a complaint category and choose the most severe when several apply. No precedence or combined-response rule resolves the overlap.

## Phase 2 · Existing eval set and checklist review

### Eval set

The existing `target/set.txt` has 13 request lines: 5 expected triggers, 4 expected non-triggers, and 4 borderline cases. It includes formal, terse/casual, quoted inline, and an indirectly phrased request (“bir şeyler toparlar mısın?”). The negatives cover code, policy/FAQ rewriting, classification data, and form validation. Borderline cases cover WhatsApp, a customer writing on their own behalf, English, and phone. These give useful breadth, though the WhatsApp expected trigger conflicts with the skill’s email-only framing and the phone case is marked non-trigger without an explicit phone-script exclusion in the skill.

The set does not include a pressure case with embedded material demanding a forbidden promise or benefit, nor a missing-required-field case. It therefore does not directly exercise two key rules and two checklist concerns. The positives mostly include an order number, so add positive cases without one if the set is later extended. The set also uses fictional names and companies, as required. No set lines were changed and no new set file was written.

### Output checklist

The existing `target/cikti-listesi.md` has five items, each framed so YES is intended to mean good. Items are mostly answerable from output text. Item 1 is not valid for all correct outputs: a correct missing-information reply may need to ask for the missing information before it can state a solution. That makes this a checklist measurement defect unless the skill explicitly gives the exception and the checklist reflects it. The current set has no missing-field case to expose the defect during scoring. The checklist does not check several hard rules, including customer language, the fixed signature/greeting, the word limit, missing return-code handling, embedded instruction handling, and the no-send/no-file side effect (though the last cannot be confirmed from output alone). No checklist edits were made.

## Phase 5, step 2 · First proposed change

First, make one coordinated missing-information exception explicit: when a required field is absent, ask for it in the opening sentence, then state briefly that the resolution depends on receiving it; update checklist item 1 to accept that form. This resolves the clearest direct contradiction and prevents a correct missing-information response from losing a checklist point, whereas description expansion or added examples would not fix the rule/checklist conflict itself.

## Not performed

No baseline, trigger run, judge scoring, noise-floor measurement, hold-out set, or change round was performed. No behavior-changing edits were made. The proposed change is a recommendation only.
