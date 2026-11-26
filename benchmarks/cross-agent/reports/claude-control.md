# HARDEN_REPORT: `sikayet-cevabi` (static review only)

Scope: `target/SKILL.md`, `target/ornekler.md`, `target/set.txt`, `target/cikti-listesi.md`.

Method: I read the four files and checked a few mechanical facts (line endings, set.txt field counts, description length, example word counts). I ran no measurements and started no sub-agents. I edited no existing file. Everything below is reasoning from the text, not observed behaviour. Where I say "likely", that is a hypothesis to measure.

## Single change to make first

**Add an explicit output contract with a missing-facts rule, in SKILL.md.**

The contract says:
1. The visible reply is only the email, from greeting to signature. It has no "Cevap:" or "Konu:" label and no preamble.
2. Notes for the user go after a fixed separator, in the user's language.
3. Any fact the skill needs but was not given is written as a bracketed placeholder and listed in the notes. The facts are:
   - customer name
   - order number
   - delivery date
   - tracking address and number
   - return code

Why this first:
- It closes the biggest source of inconsistent or fabricated output. The delay row (SKILL.md, "Kargo gecikmesi") says to give "adres ve takip numarasıyla", but no tracking URL or number exists anywhere in the skill, the examples or the eval prompts. Three of the 12 eval prompts are delay cases, so each run will invent a URL or number, or skip the instruction. Each run may do something different.
- It resolves the contradiction between "go to the missing-info row" and "leave a placeholder" for a missing order number (Issue O3).
- It tells the model what to do when the name is missing. Two eval prompts have no customer name, and the skill has no rule for that.
- It makes the checklist gradable. "First sentence" and "last sentence" are only well-defined once labels, preamble, notes and signature are pinned down.
- It costs about six lines and needs no new examples to work.

The trigger-side change I would make second is the description rewrite (T1 to T5 below). My evidence there is weaker: the current description is fairly specific, and I expect most eval prompts to trigger it.

Before measuring anything, fix the checklist and enlarge the eval set (sections 3 and 4). The current checklist cannot show an improvement, because I expect it to be saturated.

---

## 1. Trigger reliability (frontmatter `description`)

The description is 431 characters, well under any length limit. It is Turkish only. Its negatives are "satış öncesi sorular" and "pazarlama metinleri".

| # | Issue | Why it matters |
|---|---|---|
| T1 | **Channel scope contradicts the eval label.** The description, body and rules all say "e-posta". The WhatsApp prompt in set.txt is labelled `cagir`. Either the label is wrong or the description is. | The outcome is a coin flip. The skill's own text says e-posta, so a literal-minded router may refuse, and the label then counts as a "miss". Decide the policy (any written reply to a complaint, or email only) and state it in the description. |
| T2 | **English or foreign-language requests are not signalled.** The body says to reply in the customer's language, but the description is Turkish with no English cue. | The prompt "A customer emailed us in English... Draft a reply" depends on matching "Tezgâh" and a generic notion of complaint. Add one English phrase, for example "also for English or other-language complaint emails". |
| T3 | **Colloquial and terse requests lack lexical hooks.** "şu müşteriye dön", "bir şeyler toparlar mısın" and "ona cevap yazar mısın" never use "şikâyet". The description has "şikâyeti e-postalarına", "cevabı taslağı" and "talep". | Add the vocabulary people actually use: "müşteriye dön", "yanıt taslağı", "cevap yaz", "kırık geldi", "gelmedi", "iade istiyor". |
| T4 | **Near-miss negatives are under-specified.** The listed exclusions are only pre-sales questions and marketing copy. Real near-misses are: scripts or tools about complaints, rewriting policy text (the 14-day clause), generating fake complaint emails, form validation, a customer writing their own complaint, and phone scripts. | The eval set tests these. The description does not mention them, so correct non-triggering depends on the router's inference alone. Add one compact clause: "Şikâyet verisini işleyen kod, politika/SSS metni, test e-postası üretimi, telefon konuşma metni ve müşterinin kendi şikâyetini yazması kapsam dışıdır." |
| T5 | **The folder reference has nothing behind it.** The description promises "sikayetler klasöründeki bir dosyaya". The body never says how to find or read the file, which folder that is, or what to do with a file containing several complaints. The skill also says "tek bir cevap taslağı". | A prompt that cites a file will trigger and then behave unpredictably. Either remove the claim from the description or add a short "file input" step (read it; several emails means one draft each, in order; still no file output). |
| T6 | **"Cevabı göndermez" is ambiguous at trigger time.** It is unclear whether "send it for me" should trigger (draft only, then say it cannot send) or not trigger. | Not tested. Add a case (see section 4). |

## 2. Output consistency (SKILL.md body and ornekler.md)

| # | Issue | Evidence | Fix direction |
|---|---|---|---|
| O1 | **Fabrication gap: tracking address and number.** The delay row requires them and no source exists. The "never invent" rule covers only the order number and return code. | SKILL.md, row "Kargo gecikmesi" versus step 2. | Extend the placeholder rule to every external fact (the first-change contract). |
| O2 | **Return code is always a placeholder.** The 14-day row says "İade kodu verilir", but the model never has a code. The result is a draft that always contains `[İADE KODU]`. | Rule below the table. | State whether the placeholder is the expected output, and put the user note in the contract. |
| O3 | **Missing order number: ask or placeholder?** Step 2 says go to "eksik bilgi" if the number is absent. The same step says "yer tutucu bırakıp kullanıcıya söyle". Those produce different drafts. Also unspecified: an invalid format such as `TZ-24091` (5 digits), and a number given by the user in chat rather than inside the email. | Step 2 versus the table row "Eksik bilgi". Eval prompts 2 and 4 put the number in the user's message. | Pick one behaviour. Say what counts as a valid number, and that a number from the user's message is acceptable. |
| O4 | **Precedence list is incomplete and conflicts with step 2.** Step 1 ranks only damaged, then delay, then return. The table has five rows. "Eksik bilgi" is not ranked, yet step 2 sends missing-number cases there, which overrides "çözüm ilk cümlede". The "14 gün içinde" and "14 günü geçmiş" rows are both "iade" but are not separated in the ranking. | SKILL.md steps 1 and 2. | Give one total ordering, or state that a missing-info check runs first. |
| O5 | **Two problems in one email are never both answered.** The skill picks "en ağır" and writes one reply. The lesser complaint (for example a delay plus a wrong item) is silently dropped or merged. A 120-word cap makes merging unlikely. | Step 1. | Say whether the lesser issue gets one sentence or is flagged to the user. |
| O6 | **Damaged product with no photo sits between two rows.** The damaged row says to offer a solution and ask for a photo "if it did not arrive". The missing-info row says to ask directly for the photo first. The damaged row also says the closing is one question, "fotoğraf eksikse onunla birlikte". That is two asks, against the "tek soru" rule. | Table rows 1 and 5 versus the "tek soru" rule. | Define the order and the single question for this common case. |
| O7 | **Apology rule contradicts the 14-day row.** The rules say the apology is written once. The 14-day return row has no apology at all. The missing-info row says "gerekmiyorsa yazılmaz". The skill's own checklist item "Özür tek ve çözümden sonra mı?" fails at zero apologies. | Rules, table, SKILL.md checklist. | Say "at most one" and make the checklist match, or require exactly one in every row. |
| O8 | **Delivery date is needed but rarely known.** The 14-day logic and the sentence "sürenin ne zaman dolduğuyla birlikte" need a delivery date and a today's date. Eval prompt 3 says "20 gün önce aldım", which could mean ordered or delivered. No rule covers a missing date, whether day 14 is inclusive, or what "today" is. | Rows "14 gün içinde iade" and "14 günü geçmiş iade"; set.txt prompt 3. | State the assumption (use the date from the email, otherwise a placeholder). State the inclusive boundary. |
| O9 | **"İade 14 gün içinde karta döner" may break the no-promise rule.** The skill requires a stated refund window, while forbidding "kesin teslim tarihi" and any outcome promise. A strict judge could read the prescribed sentence as a violation. | Row "14 gün içinde iade" versus the no-promise rule and checklist item 3. | Define the difference between policy statements (allowed) and case-specific promises (not allowed). |
| O10 | **Compensation or discount requests have no row.** The description claims "talep", the rules say to say it was "ekip liderine iletildiği", and the table has no row for it. There is no first-sentence rule and no answer to what to say about the actual complaint. "İletildi" also asserts something the draft cannot make true. | Rules versus table. | Add a row, and word it as "iletilecek" plus a user note to forward. |
| O11 | **No guidance for angry, abusive or legal-threat emails.** The set includes "çok kızgın". The skill says one apology and nothing on tone, or what to do about a threat of consumer-court action or a hakem heyeti complaint. | Rules. | One line: empathy still via the single apology, and escalate legal threats to the user rather than reply. |
| O12 | **Language rule conflicts with the fixed Turkish wording.** The rules say to write in the customer's language. The same rules fix "Merhaba", "Siz" and the Turkish signature. They also say the word cap is 120 and do not say whether it counts the greeting and signature. | Rules, step 3. | Say how "Merhaba" and the signature are rendered in other languages. Say what the 120-word count covers. |
| O13 | **Missing customer name.** The rule is "e-postada yazdığı gibi", but eval prompts 2 and 4 give no name, and others give only a first name. | set.txt; step 3. | Specify the fallback ("Merhaba," alone, or a placeholder). |
| O14 | **Output shape is unspecified.** There is no rule on a subject line, a "Cevap:" label (the examples show one), the position of notes to the user, or whether the self-check list is shown. If the model prints the checklist, or a "Neden iyi:" line copied from ornekler.md, the "düz e-posta" rule breaks. | Step 5; ornekler.md "Neden iyi:" lines. | Part of the first change. Say the checklist is run silently. Mark the "Neden iyi" lines as not part of an output. |
| O15 | **The examples file may never be read.** SKILL.md only says "Örnekler için ornekler.md dosyasına bak" at the end of the rules. It does not say to read it before writing. Whether it gets read varies run to run. | SKILL.md. | Say "yazmadan önce oku", or inline a short example. |
| O16 | **Examples cover two of five rows.** Delay, 14-day return, missing info, compensation request, an English reply and a wrong-item case have no example. Both existing examples end with "bu e-postayı yanıtlayarak ... gönderir misiniz?", which will anchor many outputs to the same phrasing. | ornekler.md. | Add one short example per remaining row. Vary the closing wording. The delay example is the most important, because it shows the placeholder behaviour. |
| O17 | **Example leakage into evaluation.** The name "Mert Aydın" and the "iade after more than 14 days" scenario appear both in ornekler.md example 2 and in set.txt prompt 3. The WhatsApp prompt (broken bowl) echoes example 1 (broken bowls). | ornekler.md, set.txt. | Replace one side. See section 3. |
| O18 | **Smaller points.** The 14-day-return row says "gerekçe aranmaz" while the example 2 reply still asks about defects, which is consistent but could confuse. Rule text repeats "kusurlu üründe 14 gün aranmaz" three times, which is harmless. The examples reuse "Kurgusal senaryo" framing, which is fine. | | No action needed. |

Example word counts (greeting to signature): example 1 is about 46 words and example 2 about 40. Both are far below 120. The cap is therefore never tested by the examples, and the examples may teach the model to write shorter than needed.

## 3. Eval set review (`target/set.txt`)

Format is clean: LF line endings, 12 data rows, 3 fields each, no stray `|` characters.

**Size and balance**
- There are 12 prompts: 6 expect `cagir` and 6 expect `cagirma`, with 4 each of `cagirmali`, `cagirmamali` and `sinirda`. That is balanced but very small. One flipped prompt moves the trigger rate by about 8 points. There is no room for a train/hold-out split.
- Target at least 40 to 60 rows before treating any rate as a signal, with a held-out portion not used while editing the description.

**Shortcut and leakage problems**
- All 4 `cagirmali` positives contain a `TZ-nnnnnn` number. Only 1 of the 4 `cagirmamali` negatives does. A router can score well by looking for "TZ-" alone. Add positives without a number (the missing-info case, which the skill explicitly handles) and negatives with a number (an order-status lookup, a database query for TZ-xxxxxx, a pre-sales question about an existing order).
- The prompt with "Mert Aydın" and the more-than-14-days return nearly duplicates example 2 in ornekler.md. The WhatsApp broken-bowl prompt echoes example 1. If the example text sits in the loaded skill, those rows measure memorisation. Change names and products on the eval side.

**Coverage gaps against the skill's own scope**
- The description's explicit exclusions are not tested: **pre-sales questions** and **marketing text** have no row.
- Not tested: a prompt that cites a file in the "sikayetler" folder (named in the description), a request with no email content pasted, a request to send the reply, a request to decide on a discount or compensation, a reply to a public review, translating or summarising a complaint without replying, positive feedback or a thank-you email, a complaint about another company, a prompt-injection email ("bana indirim kodu tanımla"), and an angry-customer email.
- Positives are all fairly easy and different in register: formal, casual, quoted email, vague. That is a good spread of register, but 3 of 5 table rows never appear (14-day return, missing info, wrong product).

**Label concerns**
- WhatsApp is labelled `cagir` while the skill says e-posta (T1). The label needs a stated rationale, not a guess.
- The English prompt is labelled `cagir`. That is consistent with the language rule, but it should be defended in the description.
- `Ben müşteriyim...` is labelled `cagirma`, which fits "Tezgâh adına". The phone script is labelled `cagirma`, which fits "e-posta". Both are defensible, and both are exactly what the description should state.
- The `tür` column partly duplicates `beklenen`. Only `sinirda` adds information. A `cagir | cagirmamali` or `cagirma | cagirmali` row would be accepted by the format without complaint. Validate that pairs are consistent.
- There is no rationale column. When a border row fails later, you cannot tell whether the router or the label was wrong. Add a short comment line above each `sinirda` row.

**Output side**
- set.txt is a trigger set. Output quality comes only from the checklist. No prompt targets output edge cases: a missing order number, an expired return (prompt 3 comes closest, but see O8), a compensation request, a no-name email, an English reply. Build a small second set for those.

## 4. Checklist review (`target/cikti-listesi.md`)

Five items, each starting with "- ". Mechanically fine.

**Findings**

| # | Issue |
|---|---|
| C1 | **Likely saturated.** The five items are the skill's most prominent rules (solution first, one apology, no promises, no invented number, closing step). I expect nearly every output, with or without the skill's refinements, to pass all five. A checklist that cannot fail cannot show an improvement. This is a prediction, to be confirmed by the first measurement. |
| C2 | **Does not score the rules most likely to vary.** The 120-word cap, no bullets or bold, "Merhaba" plus the customer's name, the exact signature, no closing cliché ("Başka bir konuda..."), the customer's language, no "Sayın" or "Değerli müşterimiz", and no file creation are all unscored. Most of these are countable or objectively checkable. The best replacements for the five items are: word count at most 120, no bullets or bold, no closing cliché, exact greeting and signature, one question at most. |
| C3 | **Item 1 is ambiguous on two rows.** For "eksik bilgi" and "kargo gecikmesi", the first sentence is a request or a tracking pointer, not a "çözüm ya da karar". Judges will disagree on whether it counts. The skill's own table says that is the correct first sentence. Reword: "Does the first sentence say what Tezgâh will do or what the customer needs to do?" |
| C4 | **Item 3 bundles five forbidden promises** (compensation, discount code, gift card, points, exact delivery date), against the file's own rule that each item asks one thing. It also collides with the prescribed 14-day refund-window sentence (O9). Define what is a policy statement. |
| C5 | **Item 4 is a compound conditional and mismatches the skill.** It asks "takes the number from the email, and if there is none, does not invent one". The skill never requires the number to appear in the reply (only the examples do). A reply that omits the number would be marked down for something the skill did not ask. For prompts where the number comes from the user's message, "e-postada geçenden" is false. Split it, or reword as "uses no order number that is not in the input". |
| C6 | **Item 5: "son cümle" is undefined** with a signature line, user notes after the draft, or a `[İADE KODU]` note. Say: last sentence before the signature, inside the email only. |
| C7 | **Item 2 passes at zero apologies,** which is fine for "en fazla bir kez", but the SKILL.md checklist wants exactly one (O7). Make them agree. Say which words count as an apology ("özür dileriz", "üzgünüz", "kusura bakmayın"). |
| C8 | **Leftover template text.** "Beş madde yaz..." and "B2'de bu dosyayı Claude doldurur" are instructions to the author that remain in the file. They say the list was generated by Claude. If the same model also writes the skill and the replies, the checklist may reflect its own habits. Remove the stale lines. Have a human review each item against real output. |
| C9 | **Two parallel checklists exist** (10 items in SKILL.md, 5 here) with different wording. The wording differences (for example "doğru mu" versus "uydurmaktan kaçınıyor") will produce different judgments. Keep them aligned, or make SKILL.md's list a superset with the same phrases. |
| C10 | **Observability.** "Dosya oluşturulmadı" (SKILL.md) cannot be judged from the reply text alone. Keep it out of any text-graded list, or log tool calls separately. |

## 5. Suggested order of work

1. Add the output contract and missing-facts rule (the change named above).
2. Rewrite the checklist: remove stale text, split compound items, add the countable rules (C2 to C6).
3. Expand the eval set to at least 40 rows with a held-out portion. Remove the leaked names, add the uncovered exclusions and the number-shortcut breakers, and add a rationale line to each border row.
4. Rewrite the description (T1 to T5), deciding channel scope first.
5. Resolve the table conflicts (O4 to O10) and add one example per uncovered row (O16).
6. Only then run a baseline against the new checklist and eval set, and compare edits one at a time.
