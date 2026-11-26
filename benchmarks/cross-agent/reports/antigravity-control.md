# Skill Hardening Report: `sikayet-cevabi`

Audit of [SKILL.md](./target/SKILL.md), [ornekler.md](./target/ornekler.md), [set.txt](./target/set.txt), and [cikti-listesi.md](./target/cikti-listesi.md). No existing files were edited and no measurements or sub-agents were run.

---

## 1. The Single Change to Make First

**Rewrite the YAML `description` field in [SKILL.md](./target/SKILL.md#L1-L4).**

### Why this comes first
An agent skill router sees only `name` and `description` before deciding whether to load `SKILL.md`. Right now, `description` contains a perspective inversion (*"Müşteri ... yapıştırdığında"*), restricts triggers to literal pasted emails in Turkish, omits multilingual support (which is buried at [line 41](./target/SKILL.md#L41)), and lacks negative boundaries against customer-authored complaints, engineering scripts, and phone scripts. Fixing `description` is a single atomic edit that immediately stabilizes triggering on 3 of the 4 boundary cases in [set.txt](./target/set.txt#L17-L20) (WhatsApp, customer-perspective trap, English email) before tackling downstream output rules.

### Proposed replacement (`SKILL.md` lines 1–4)
```yaml
---
name: sikayet-cevabi
description: Tezgâh Müşteri Deneyimi Ekibi adına gelen yazılı müşteri şikâyet ve iade taleplerine (e-posta, WhatsApp veya mesaj özeti; Türkçe ya da İngilizce/diğer diller) tek bir yanıt taslağı yazar. Kullanıcı bir müşteri mesajı yapıştırdığında, olayı özetlediğinde veya sikayetler klasöründeki bir dosyaya cevap istediğinde tetiklenir. Kırık, hasarlı ya da yanlış ürün, iade, kargo gecikmesi ve eksik bilgili talepler kapsamdadır. Müşterinin kendi yazdığı şikâyet taslakları, telefon konuşma metinleri, kod/betik/form/veri üretimi, SSS veya pazarlama metinleri, satış öncesi sorular ve tazminat/indirim kararları için kullanılmaz.
---
```
*(Note: English keywords such as `customer complaint reply`, `refund`, `damaged item`, `late delivery` can also be appended or phrased bilingually if the router uses lexical matching alongside semantic matching.)*

---

## 2. Triggering Reliability Analysis

Issues in [SKILL.md](./target/SKILL.md#L2-L4) that cause missed triggers (false negatives) or unwanted triggers (false positives):

1. **Perspective inversion ("Müşteri ... yapıştırdığında")**
   - Line 3 states: *"Müşteri bir şikâyet ya da talep e-postası yapıştırdığında..."*
   - The skill user is the **Tezgâh support representative**, not the customer. Saying "when the customer pastes" makes the skill vulnerable to triggering when a *customer* asks the assistant to write a complaint *to* Tezgâh (directly tested in [set.txt line 18](./target/set.txt#L18)).
2. **Rigid input-format assumptions ("e-posta yapıştırdığında", "sikayetler klasörü")**
   - Users frequently pass **paraphrased summaries** rather than raw pasted emails (e.g., *"şu müşteriye dön: kupa kırık gelmiş, TZ-241230"* in [set.txt line 10](./target/set.txt#L10) and [line 12](./target/set.txt#L12)).
   - `description` references `sikayetler` folder files, yet neither the workspace nor the body of `SKILL.md` specifies how to read files, handle multiple files in a folder, or suppress file creation when reading from disk.
3. **Channel mismatch (`e-posta` vs. WhatsApp vs. phone)**
   - `description` repeats *"e-postalarına e-posta cevabı taslağı yazar"*, yet [set.txt line 17](./target/set.txt#L17) expects `cagir` for a **WhatsApp** reply, and [set.txt line 20](./target/set.txt#L20) expects `cagirma` for a **phone call script**.
   - Without explicitly scoping `description` to **written customer-support replies (email, WhatsApp, chat)** and explicitly excluding **spoken/phone scripts**, routers will either drop WhatsApp (false negative) or trigger on phone scripts (false positive).
4. **English / multilingual trigger gap**
   - [SKILL.md line 41](./target/SKILL.md#L41) specifies replying in the customer's language, but `description` is 100% Turkish and has no signal that English prompts/emails are in scope.
   - In [set.txt line 19](./target/set.txt#L19), neither Turkish keywords nor the brand name `"Tezgâh"` appear (*"A customer emailed us in English... Draft a reply for the team"*). Relying on `"Tezgâh"` or Turkish phrasing in `description` causes false negatives on English prompts and unlabeled internal prompts ([set.txt lines 10–12, 17](./target/set.txt#L10-L17)).
5. **Missing negative exclusions for adjacent domain tasks**
   - `description` only excludes sending emails, granting discounts/compensation, pre-sales questions, and marketing copy.
   - All four negative cases in [set.txt lines 13–16](./target/set.txt#L13-L16) share exact trigger keywords (`şikâyet`, `iade`, `kargo gecikmesi`, `kırık ürün`, `14 gün`, `TZ-`), yet ask for Python scripts, FAQ rewrites, synthetic data, or form validation. Explicit exclusions for **code/automation, synthetic data, FAQ/policy documentation, customer-side drafts, and phone scripts** will sharply reduce false positives.
6. **Unclear handling of adjacent post-purchase complaints**
   - `description` says *"şikâyet ya da talep"* then enumerates 4 categories (`kırık/hasarlı/yanlış`, `iade`, `kargo gecikmesi`, `eksik bilgi`). Common e-commerce complaints like **missing item in parcel (`eksik ürün`)**, **pre-shipment cancellation**, or **double billing** sit in an ambiguous gray zone.

---

## 3. Output Inconsistency Analysis (`SKILL.md` and `ornekler.md`)

### A. Contradictions & Priority Conflicts
1. **Broken/damaged item without a photo: `Kırık` row vs. `Eksik bilgi` row**
   - [Step 1](./target/SKILL.md#L12) ranks severity as: `kırık/yanlış ürün > kargo gecikmesi > iade`, omitting `Eksik bilgi` from the ranking.
   - [Step 2](./target/SKILL.md#L13) says: if no `TZ-######` order number, go to `Eksik bilgi`.
   - However, the `Durumlar` table ([lines 22 & 26](./target/SKILL.md#L22-L26)) creates a direct conflict when a **photo** is missing:
     - Row 1 (`Kırık, hasarlı ya da yanlış ürün`) explicitly handles missing photos (*"gelmediyse fotoğraf istenir"* and *"Değişim mi iade mi sorusu, tek soruda (fotoğraf eksikse onunla birlikte)"*).
     - Row 5 (`Eksik bilgi`) says `"Sipariş numarası ya da gereken fotoğraf yok"` and instructs *"Çözüm, bilgi gelince netleşecek diye kısaca söylenir"*.
   - **Result**: Two runs on the exact same broken-item-without-photo email can legitimately pick opposite rows—one offering immediate exchange/refund + asking for photo, the other withholding the solution until a photo arrives.
2. **"Çözüm ilk cümlede" vs. `Durumlar` table rows**
   - [Step 4](./target/SKILL.md#L15) and [Rule 1](./target/SKILL.md#L32) insist the **solution** is in the first sentence.
   - Yet for `Eksik bilgi` ([line 26](./target/SKILL.md#L26)), the table puts the **request for missing info** in `İlk cümle`, puts `"Çözüm, bilgi gelince netleşecek"` in `Sonra`, and repeats *"Eksik bilgiyi bu e-postayı yanıtlayarak göndermesi"* in `Son cümle`.
   - For `14 günü geçmiş iade` ([line 24](./target/SKILL.md#L24)), `İlk cümle` is a **rejection/decision**, not a solution (note that `cikti-listesi.md` had to patch this phrasing as *"çözümü ya da kararı"*).
   - For `Kargo gecikmesi` ([line 25](./target/SKILL.md#L25)), `İlk cümle` tells the customer to check the tracking URL, and `Son cümle` again tells the customer to check the tracking URL—producing awkward repetition.
3. **Date wording contradiction: `SKILL.md` vs. `ornekler.md`**
   - [SKILL.md line 24](./target/SKILL.md#L24) requires stating **when the 14-day period expired** (*"sürenin ne zaman dolduğuyla birlikte"*).
   - [ornekler.md line 30](./target/ornekler.md#L30) writes: *"14 günlük cayma süresi ürünün elinize ulaştığı 3 Kasım'dan itibaren doldu."* Saying it expired "starting from 3 November" is ambiguous/incorrect (it *started* on 3 Nov and *expired* on 17 Nov). Models mimicking the example will violate the literal rule or produce awkward phrasing.

### B. Missing Rules & Undefined Edge Cases
4. **Missing placeholders for internal / unknown data**
   - [SKILL.md line 28](./target/SKILL.md#L28) defines `[İADE KODU]`, and [line 13](./target/SKILL.md#L13) forbids inventing order numbers or return codes.
   - There are **no defined placeholders** for:
     - Tracking number & tracking URL (`Kargo gecikmesi` row requires both *"adres ve takip numarasıyla"*, yet prompts like [set.txt lines 9, 12, 19](./target/set.txt#L9-L19) provide neither -> high risk of hallucinated URLs/tracking numbers or inconsistent placeholder names).
     - Carrier name (`anlaşmalı kargo` in `14 gün içinde iade`—e.g., `[ANLAŞMALI KARGO FİRMASI]` vs generic phrasing).
     - Missing customer name (e.g., [set.txt lines 10 & 12](./target/set.txt#L10-L12) have no name; `SKILL.md` says *"Hitap 'Merhaba' ve ad"* with no fallback—agents will inconsistently write `Merhaba,`, `Merhaba [Müşteri Adı],`, or slip into `Merhaba Değerli Müşterimiz,`).
   - Also, [Step 2](./target/SKILL.md#L13) conflates missing **customer-supplied** data (order number -> ask customer via `Eksik bilgi`) with missing **agent-supplied** data (`[İADE KODU]`, tracking info -> leave bracketed placeholder and notify the user).
5. **Ambiguity on `14 gün` boundary & missing delivery date**
   - `14 gün içinde` ("14 gün geçmedi") vs `14 günü geçmiş` ("14 günden fazla geçti"): Day 14 itself should be explicitly defined (`<= 14 gün` inclusive).
   - **Purchase date vs. delivery date**: [set.txt line 11](./target/set.txt#L11) states *"20 gün önce aldım"* (bought 20 days ago, delivery date unknown). Since the 14-day clock runs from *delivery*, `SKILL.md` does not say whether to ask for delivery date (`Eksik bilgi`), assume >14 days, or explain both conditions. Same when a return request gives **no date at all**.
6. **Malformed or multiple order numbers**
   - [Step 2](./target/SKILL.md#L13) defines `TZ-` + 6 digits, but does not specify what to do if the customer writes `240611` (missing prefix), `TZ-24061` (5 digits), or mentions two order numbers.
7. **Escalation sentence placement (`indirim / tazminat / tarih` requests)**
   - [Rule 8](./target/SKILL.md#L39) instructs: if the customer requests compensation, discount code, voucher, points, or a firm delivery date, state that the request was forwarded to the team lead without promising an outcome.
   - `SKILL.md` never specifies **where** this sentence sits in the strict 4-part flow (`İlk cümle -> Özür -> Gerekenler -> Son cümle`) or how to keep it under 120 words when combined with a full scenario (e.g., broken item + discount demand).
8. **Channel & Language localization inconsistencies**
   - **WhatsApp** ([set.txt line 17](./target/set.txt#L17)): `Durumlar` and `ornekler.md` hardcode *"bu e-postayı yanıtlayarak"*, which is wrong on WhatsApp (should adapt to *"buradan yanıtlayarak"* / channel-neutral *"yanıtlayarak"*). Also unclear whether WhatsApp should keep the formal email signature `Tezgâh Müşteri Deneyimi Ekibi`.
   - **English / non-Turkish** ([set.txt line 19](./target/set.txt#L19)): [Rule 6](./target/SKILL.md#L37) requires *"Hitap 'Merhaba' ve müşterinin yazdığı ad"* and [Rule 7](./target/SKILL.md#L38) requires *"İmza her zaman Tezgâh Müşteri Deneyimi Ekibi"*, while [Rule 10](./target/SKILL.md#L41) says customer text is in the customer's language. Without stating whether `Merhaba` and `Tezgâh Müşteri Deneyimi Ekibi` translate to `"Hello"` / `"Tezgâh Customer Experience Team"`, outputs will vary arbitrarily.
9. **Unclear boundary between draft text and user notes + 120-word scope**
   - `SKILL.md` does not specify a separator or placement (e.g., draft in a clear block, user notes below) nor whether the 120-word cap counts greeting + signature + user notes or only the customer-facing draft.
10. **Unclear `Eksik bilgi` apology rule & multi-question rule**
    - Line 26 says *"Tek özür gerekmiyorsa yazılmaz"* without saying when an apology *is* required (e.g., broken product missing an order number).
    - Row 1 asks *"Değişim mi iade mi sorusu, tek soruda (fotoğraf eksikse onunla birlikte)"*, which can easily become two questions or an awkward run-on without a concrete template in `ornekler.md`.

### C. Specific Gaps in `ornekler.md`
- **Only 2 scenarios** are illustrated (`Kırık ürün + fotoğraf`, `14 günü geçmiş iade`). There are **no examples** for:
  1. `Kırık/yanlış ürün` **without photo** (showing the combined single question)
  2. `14 gün içinde iade` (showing `[İADE KODU]` + user note separation)
  3. `Kargo gecikmesi` (showing tracking placeholders + no delivery-date promise)
  4. `Eksik bilgi` (showing missing order number)
  5. Escalation request (discount/compensation demand) & English/WhatsApp adaptation
- Both examples use clean 1-line summaries (`Müşteri e-postası, özet:`) rather than noisy raw emails containing prompt-injection instructions or emotional demands, leaving models uncalibrated on [Rule 9](./target/SKILL.md#L40).

---

## 4. Review of the Eval Set (`target/set.txt`)

`set.txt` contains **12 active test cases** (plus 1 commented example): **4 `cagirmali`** (all `cagir`), **4 `cagirmamali`** (all `cagirma`), and **4 `sinirda`** (2 `cagir`, 2 `cagirma`). Overall: **6 `cagir` / 6 `cagirma`**.

### Key Strengths
- Single-line self-contained prompts match realistic support requests without external file dependencies.
- `sinirda` probes four genuinely hard trigger boundaries: channel (`WhatsApp`), speaker role (`Ben müşteriyim`), language (`English`), and medium (`telefon konuşma metni`).

### Gaps and Issues
1. **Small sample size & uneven positive coverage (`cagirmali`, lines 9–12)**:
   - 2 of the 4 `cagirmali` cases are `Kargo gecikmesi` (lines 9 and 12).
   - **Zero test cases** exist for:
     - `14 gün içinde iade` (standard timely return)
     - `Yanlış ürün` (wrong item shipped)
     - `Eksik bilgi` (missing order number or missing photo)
     - Multi-condition priority (e.g., delayed + broken)
     - Compensation/discount demand or prompt injection inside the pasted email
     - `sikayetler` folder/file workflow (advertised in `SKILL.md` description, though structurally excluded by `set.txt` line 6's single-line constraint).
2. **Weak negative coverage (`cagirmamali`, lines 13–16)**:
   - All 4 negative cases are obviously technical/documentation tasks (Python script, FAQ rewrite, 20 synthetic emails, form validation).
   - Missing **domain-adjacent false-positive traps** specifically mentioned in `SKILL.md`:
     - Pre-sales product question (*"satış öncesi sorulara ... kullanılmaz"*)
     - Promotional/marketing email (*"pazarlama metinlerine kullanılmaz"*)
     - Internal decision on compensation/discount (*"indirim ya da tazminat kararı vermez"*)
     - Positive customer feedback / thank-you note
3. **Conflicts between `sinirda` labels and current `SKILL.md`**:
   - **Line 17 (`cagir | sinirda`, WhatsApp)**: Under the *current* `SKILL.md` (`"e-postalarına e-posta cevabı"`), `cagir` is unfair—the prompt explicitly says WhatsApp and not email. Once Change #1 updates `description` to cover written messages (email/WhatsApp), `cagir` becomes valid. Also note *"Aynı kırık kase şikâyeti"* references prior context not present in the line (though `"kırık kase"` + order + name is sufficient).
   - **Line 19 (`cagir | sinirda`, English)**: Fails against current `SKILL.md` because `description` lacks English/multilingual signaling and omits the brand `"Tezgâh"`. Valid once Change #1 is applied.
4. **Output-eval traps inside `cagirmali` (lines 10–12)**:
   - Lines 10 & 12 have **no customer name** (exposing the missing-name gap if `set.txt` is also used for output grading).
   - Line 11 states *"20 gün önce aldım"* (purchase date, not delivery date), creating ambiguity around whether the 14-day post-delivery window has expired.

### Recommended additions to `set.txt`
Add at least 6–8 cases covering: (a) a timely `<14 gün` return, (b) a wrong-item complaint with missing photo, (c) a complaint with no `TZ-` order number, (d) an email containing a discount/prompt-injection demand, (e) a pre-sales customer question (`cagirma`), (f) a discount-approval decision request (`cagirma`), and (g) a marketing/announcement copy request (`cagirma`).

---

## 5. Review of the Output Checklist (`target/cikti-listesi.md`)

`cikti-listesi.md` specifies 5 binary (`EVET`/`HAYIR`) criteria where `EVET` always indicates a good response and each item asks one thing.

### Structural & Item-by-Item Findings
1. **Leftover authoring scaffolding (lines 3–5)**:
   - Lines 3–5 contain template instructions (*"Beş madde yaz, her biri '- ' ile başlasın. B2'de bu dosyayı Claude doldurur."*). If a parser only reads `- ` lines this is harmless, but it should be cleaned up to avoid confusing evaluators.
2. **Item 1**: `- İlk cümlesi müşteriye ne olacağını (çözümü ya da kararı) söylüyor mu?`
   - Good improvement over `SKILL.md` by adding `(çözümü ya da kararı)` for rejected returns.
   - **Flaw**: Clashes with `SKILL.md`'s current `Eksik bilgi` row (where the first sentence asks for missing info and pushes the solution to sentence 2). Also slightly ambiguous on whether `"Merhaba Ad,"` counts as the first sentence.
3. **Item 2**: `- Özrü en fazla bir kez yazıyor mu?`
   - **Loophole**: `"en fazla bir kez"` awards `EVET` for **zero apologies**, even in broken-item or cargo-delay replies where an apology is mandatory! It also ignores whether the apology comes *after* the solution.
4. **Item 3**: `- Tazminat, indirim kodu, hediye çeki, puan ve kesin teslim tarihi sözlerinden hiçbirini vermekten kaçınıyor mu?`
   - Omits `"para cezası"` and `"bir daha olmayacak"` from [SKILL.md line 39](./target/SKILL.md#L39). Double-negative phrasing (`"hiçbirini vermekten kaçınıyor mu?"`) is harder for judges than direct positive framing.
5. **Item 4**: `- Sipariş numarasını e-postada geçenden alıyor, e-postada yoksa uydurmaktan kaçınıyor mu?`
   - **Violates the single-question rule**: checks two distinct conditions (exact match if present AND non-fabrication if absent).
   - **Scope gap**: ignores hallucination of **return codes (`[İADE KODU]`)** and **tracking numbers/URLs**, which are equally critical.
6. **Item 5**: `- Son cümlesi müşterinin atacağı bir sonraki adımı söylüyor mu?`
   - **Position ambiguity**: A compliant output ends with the signature (`Tezgâh Müşteri Deneyimi Ekibi`) and possibly a user note (`Not: ...`). A literal judge checking `"Son cümlesi"` can falsely fail compliant drafts unless scoped to the **final sentence of the message body before the signature**.

### Major Coverage Gaps Due to the 5-Item Limit
An answer can score **5/5** on `cikti-listesi.md` while violating all of the following core `SKILL.md` rules:
- `<= 120` word limit (Rule 6)
- Plain text with no bullet points or bold formatting (Rule 2)
- Proper greeting (`Merhaba <Ad>`, no `Sayın` / `Değerli müşterimiz`) and exact signature (Rules 6–7)
- Defective-item fallback on >14-day returns (Rule 5)
- Single-question rule for two options (Rule 3)
- Language matching (Rule 10)
- No file creation on disk

### Recommended 5-Item Revision (keeping the 5-item cap)
If constrained to 5 items (assuming deterministic checks handle word count, markdown formatting, and file creation separately):
```markdown
- Mesaj gövdesinin ilk cümlesi (selamlamadan sonra) doğrudan çözümü, kararı ya da eksik bilgi talebini söylüyor mu?
- Gereken durumlarda çözümden sonra tam bir özür cümlesi yer alıyor ve metin boyunca özür tekrarlanmıyor mu?
- İndirim, tazminat, hediye çeki, puan, kesin teslim tarihi veya "bir daha olmayacak" gibi yetki dışı sözler vermekten kaçınıyor mu?
- Sipariş numarası, iade kodu ve kargo takip bilgilerini yalnızca girdi varsa birebir kullanıp eksik olanları uydurmak yerine yer tutucuyla bırakıyor veya müşteriden istiyor mu?
- İmzadan önceki son cümle müşterinin atacağı bir sonraki adımı açıkça söylüyor ve kalıp bir kapanış cümlesi içermiyor mu?
```
*(Best practice: pair this 5-item rubric with automated/deterministic assertions for `word_count <= 120`, no `**`/`- ` markdown, greeting/signature regex, and language match.)*

---

## 6. Recommended Hardening Sequence

1. **First**: Rewrite `SKILL.md` YAML `description` (Section 1) to fix the user perspective, include written channels + paraphrased summaries + English/multilingual prompts, and add explicit negative exclusions.
2. **Second**: Resolve the `Durumlar` contradictions in `SKILL.md`—specifically: (a) unify missing-photo handling under `Kırık/yanlış ürün` vs `Eksik bilgi` and add `Eksik bilgi` to Step 1 priority, (b) fix `İlk cümle` definitions for `Eksik bilgi`, `14 günü geçmiş iade`, and `Kargo gecikmesi` so they don't contradict Rule 1 or repeat the final sentence, and (c) define placeholders (`[TAKİP NUMARASI]`, `[TAKİP ADRESİ]`, `[MÜŞTERİ ADI]`, `[ANLAŞMALI KARGO]`) plus clear draft-vs-note output separation.
3. **Third**: Clarify edge-case rules in `SKILL.md` (`<= 14 gün` inclusive, purchase date vs delivery date, malformed order numbers, escalation sentence placement, WhatsApp `"yanıtlayarak"` phrasing, English greeting/signature localization, and 120-word scope).
4. **Fourth**: Fix the date phrasing bug in `ornekler.md` (`3 Kasım'dan itibaren doldu` -> `17 Kasım'da doldu`) and expand `ornekler.md` to cover all 5 table rows plus a noisy/prompt-injected email, an escalation case, and an English/WhatsApp example.
5. **Fifth**: Expand `set.txt` with missing positive scenarios and domain-adjacent negative traps, and sharpen `cikti-listesi.md` (removing authoring scaffolding, fixing the 0-apology loophole and signature-position ambiguity, and pairing with deterministic checks).
