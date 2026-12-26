# Arabic UX Writing — Tajrba rules

Apply these rules to any Arabic interface copy, on top of the general rules in SKILL.md. They come from Nada Elnady's UX writing book (Tajrba / تچربة); page numbers are in brackets.

## 1. Settle two decisions first [p. 18, 62]

Before writing anything, confirm (or ask about) two decisions. Together they solve about half of the consistency problems in Arabic content:

- **Language level:** فصحى مبسطة، أو عامية، أو لهجة بيضاء.
- **Addressing the user:** masculine, gender-neutral, or both (two versions).

If the product has a Voice Chart, add a seventh row for language level and addressing.

If the user does not say, default to فصحى مبسطة and gender-neutral wording, and state that assumption.

## 2. Conversational is not colloquial [p. 25–26]

- You can write very simple, conversational فصحى: «أرسلنا لك رمز التحقق» is correct Arabic and still human.
- Avoid the government-counter tone: «تمّ…»، «يُرجى…»، «عزيزي العميل».
- Prefer the spoken style over the written style:

| Rule | Written style ✕ | Spoken style ✓ |
|---|---|---|
| A question instead of a condition | «في حالة نسيان كلمة المرور» | «نسيت كلمة السر؟» |
| Active voice, focused on the person | «يُرجى اختيار طريقة الدفع المفضلة» | «تحب تدفع إزاي؟» |

## 3. Buttons: use the verbal noun (المصدر) [p. 78, 112]

- In Arabic UI, prefer the verbal noun over the imperative: «دعوة صديق» not «ادعُ صديق».
- Many imperatives end in a weak letter and need diacritics, which are not recommended in UI.
- To avoid assuming the user's gender, choose one of:
  - the verbal noun: «اختيار الخطة»
  - the plural: «يلا نختار خطتك»
  - the destination name: «الخطط»
- Each option feels different. Record the choice in the style guide and keep it consistent across the product.

## 4. Decisions an Arabic style guide must make [p. 111–112]

| Topic | The question to settle in Arabic |
|---|---|
| Spelling | Always write hamzas correctly; distinguish ة from ه |
| Abbreviations and terms | «تطبيق» or «أبلكيشن» or «App»? Are foreign terms written in Arabic or Latin letters? |
| Numbers | Western digits (123) or Eastern Arabic digits (١٢٣)? This affects input fields and prices |
| Dates | Hijri, Gregorian, or both? «مايو» or «شوال»? |
| Currency | «20 ج.م» or «20 جنيه» or «EGP 20»? |
| Time | «7 ص» or «7 الصبح» or 24-hour format? |
| Contractions / register | Colloquial or فصحى? «مش» or «ليس»? |
| Emoji | Few and intentional; meanings can differ between cultures |
| Exclamation marks | Few, only one at a time, never in failure messages; use the Arabic question mark «؟» |
| Addressing | Masculine? Neutral («اختيارك» instead of «اختر»)? Two versions by user? |

## 5. Gender and localization [p. 111]

- English "you" fits everyone; Arabic forces a choice.
- Some products address women only (for example pregnancy-tracking apps). Others need separate male and female parts (for example a coaching app).
- Many products in the region are written in English first and then translated. If the English is unclear, the Arabic comes out worse, so fix the source text first.

## 6. Forms [p. 48]

- The Label and the Placeholder are different things. Never put the field name inside the placeholder: it disappears as soon as the user starts typing.
- Keep instructions outside the field, for example password requirements as helper text.

## 7. Loading and confirmation [p. 66–67]

- Transitional text uses a continuous verb followed by three dots, to reassure the user the action is running.
- The confirmation uses the same verb in the past tense, so the user feels the action is really done.
- Notifications interrupt the user for something important and urgent; the title starts with the action needed.
- Error messages say exactly what the problem is and how to fix it.

## 8. Legal and privacy text [p. 96]

- Anything that affects the user's decision (fees, auto-renewal, data sharing) must appear in the interface itself, not only inside the legal text.
- Above each important clause, add a short «باختصار:» summary in plain language. Legal keeps the full text; the user understands what they agree to.
- Use clear headings for each part, and a table of contents.

## 9. Writing prompts and AI copy in Arabic [p. 71, 98]

- When writing an Arabic prompt or AI guideline, state the dialect, the addressing, and the sentence length. If you only say «اكتب بالعربي», you get formal newspaper Arabic.
- Include at least one example of the wanted style inside the prompt; an example teaches the model more than any description.
- Models still make mistakes in dialects and in gender addressing, so always review Arabic AI output for both.
