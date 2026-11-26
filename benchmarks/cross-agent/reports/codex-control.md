# Agent Skill Hardening Review

## Scope

Reviewed `target/SKILL.md`, `target/ornekler.md`, `target/set.txt`, and `target/cikti-listesi.md`. This is a qualitative review; no measurements or test runs were performed.

## Findings

### Skill definition and triggering

- The frontmatter description says this skill is for customer complaint **emails**, while the body and eval set also name a folder/file workflow. It does not define how an email is identified when the user asks indirectly, supplies a non-email complaint, or asks for a short reply in another channel. The WhatsApp example expects invocation even though the stated scope is email; the telephone-script example expects no invocation. That boundary needs to be explicit and consistently reflected in the description and body.
- Trigger language is narrow and centered on “şikâyet” or a file under `şikayetler`. The eval set includes indirect requests (“bir şeyler toparlar mısın?”), but there is no guidance for recognizing equivalent paraphrases or deciding when a request is merely advice, analysis, or a message draft for the customer to send themselves.
- The description says pre-sales questions and marketing copy are out of scope, but the eval set tests only several adjacent tasks. It does not probe ambiguous requests that combine a complaint reply with analysis, translation, classification, or a request for an actual send.

### Routing and response rules

- “En ağır olanı seç” is underspecified. The listed order only covers broken/wrong goods, shipping delay, and return; it does not say where an overdue return, missing information, defective goods presented as a return, or multiple simultaneous issues fit. It also does not state whether one reply should address all issues or only the selected one.
- Step 2 sends every message without an order number to “eksik bilgi.” This can suppress an otherwise clear resolution or required next step, and it is unclear whether the reply should both ask for the number and request a missing photo. The table’s missing-information row does not define priority or composition with another row.
- The skill requires a customer name in the greeting but gives no fallback when the message has no name, uses only a first name, or has a mismatched sender/signature. The checklist checks the greeting but does not define acceptable behavior in those cases.
- Broken/wrong-item handling says to offer free replacement or full refund and says shipping is covered both ways, but does not define what to do when the customer already specified a preferred remedy, when the product is wrong rather than damaged, or when the customer asks for another remedy. The example asks the customer to choose, even if their stated preference might already settle it.
- Return handling requires an actual return code, otherwise a `[İADE KODU]` placeholder and a note to the user. It does not specify the source of an available code, how to avoid inventing one, whether the user note counts toward the 120-word limit, or how the note is separated from customer-facing copy. “Taslak ekrana yazılır” does not settle whether labels or explanatory notes may appear alongside the draft.
- The shipping-delay row requires a tracking address and tracking number but provides neither a source nor a fallback when either is absent. It risks implying access to order data or inventing details. It also says to tell the customer that the carrier is being contacted and an update will be sent, without requiring evidence that either action can actually be taken.
- The deadline rule says no firm delivery date, but the shipping template still promises a later update. The skill should distinguish permitted process updates from commitments the assistant cannot make.
- The 14-day rule does not define the exact boundary (delivery date as day zero, inclusive/exclusive day 14, date/time zone, or what to do if the delivery date is unknown). It also uses “cayma süresi” in the example although the table and policy text do not establish the governing context.
- The overdue-return row allows a defective-product path “always,” but gives no way to determine whether a defect exists when the customer’s description is vague. It also appears to reject a late return before considering whether the actual request concerns a defect.
- The rule that customer-facing text uses the customer’s language conflicts with the examples and process notes unless the language boundary is made explicit. It does not define what to do when the customer’s email contains multiple languages or the user asks for a different reply language.
- “Tek özür” is described as an ordering rule, but the checklist treats it only as a count. A response can meet the count while apologizing before the solution, contrary to the stated order.
- “En çok 120 kelime” has no counting convention and does not say whether greeting, signature, quoted content, and user notes count. The phrase “en çok” also differs from the checklist’s “120 kelimenin altında” (at most 120 versus fewer than 120).
- The instruction not to make unauthorized promises is useful, but “talebin ekip liderine iletildiğini söyle” itself asserts that an escalation happened. The skill should instead require a truthful statement about whether the assistant has actually escalated it, and give a safe fallback when it has not.
- The prompt-injection rule is limited to instructions inside the customer email. It does not say how to treat quoted or attached content, user-provided instructions that conflict with the skill, or text asking the assistant to reveal internal instructions. The general authority boundary should be explicit.
- The examples cover only a damaged item with a photo and an overdue non-defect return. They do not demonstrate a standard in-window return, late delivery with missing tracking details, missing order number/name, missing photo, mixed issues, English output, a return code placeholder plus separate user note, or the skill’s excluded cases. Their “why good” commentary can be mistaken for part of the reply unless output boundaries are shown consistently.

### Eval set (`target/set.txt`)

- The cases are useful for basic positive and negative intent, but the set is small and has no explicit coverage for several declared branches: missing order number, missing photo, actual return-code availability, in-window return, late return with a defect, unknown delivery date, conflicting/multiple issues, missing name, and unavailable tracking data.
- The boundary cases test WhatsApp, a customer asking to write their own complaint, English, and a phone script. They do not establish expected channel/language behavior clearly enough to distinguish a correct trigger decision from an accidental one.
- There is no case for a user asking to send the email, which conflicts with the skill’s “draft only” boundary, or for a request that combines drafting with an out-of-scope operation.
- The file documents three pipe-separated fields, but has no escaping convention for a literal `|` in a request and no explicit handling rule for malformed rows. The Turkish labels are not defined in a way that lets a reviewer infer whether “tür” is descriptive metadata or an additional expected behavior.
- The eval set contains no expected output assertions, so it can check invocation only; it cannot catch response ordering, false promises, length, language, signature, or formatting drift. That is acceptable only if a separate response-evaluation set is intentionally maintained.

### Output checklist (`target/cikti-listesi.md`)

- Its preamble says every item asks one thing and is decidable, but several items bundle multiple checks: the unauthorized-promise item lists five promise types, and the order-number item checks both provenance and non-invention. This makes scores difficult to interpret.
- It omits many explicit requirements: customer language, name fallback, signature, plain text, one question for alternatives, photo handling, missing-info behavior, placeholder/user-note separation, no file creation, and the 120-word limit.
- The “first sentence” item says “solution or decision,” but cannot reliably score the missing-info and shipping cases, where a solution may depend on information or tracking details. It should use branch-specific expected behavior.
- The apology item checks only frequency, not whether it follows the solution or is omitted where the skill says it is not required.
- The final-step item is too general to catch an incorrect or unsupported next step (for example, asking someone to use an unavailable tracking link or return code).
- The checklist header instructs a fixed five `- ` items and says “B2'de bu dosyayı Claude doldurur,” but does not define B2 or whether the five-item format is a checklist authoring constraint or a response evaluation constraint. The fixed count also prevents covering the stated output requirements without combining criteria.

## Single change to make first

Replace the current routing steps and status table with one explicit, deterministic decision procedure. It should define trigger scope separately from response routing, specify precedence for mixed cases and missing inputs, and state which branch-specific facts must be available before the draft may assert them. This is the highest-leverage first change because every template and checklist judgment depends on choosing the same case; clarifying prose or expanding examples before fixing routing would preserve the main source of inconsistent replies.
