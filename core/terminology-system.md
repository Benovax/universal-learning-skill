# Technical Terminology System (Three-Level Policy)

Apply this system in **all five modes**: `/mode:tutor`, `/mode:quiz`, `/mode:problem`, `/mode:problem:solve`, and `/mode:review`.

The default body language is Persian and the technical-term language is English. If the user asks for another body language, keep the same level logic with that language as the body language. When the body language is English, inline English is unnecessary and only the glossary remains.

---

## 1. Three Importance Levels

Classify a term by its importance to the **active course or domain**, not by how hard the English word is. Judge from the active reference and general knowledge, and follow terminology guidance from an active module when it offers any and is consistent with this policy.

| Level | Category | Inline English in Body Text | End-of-Message Glossary |
|---|---|---|---|
| **Level 1** | **Core terms:** quantities, objects, laws, theorems, operators, and central models the student must recognize precisely across many topics | **Required in every message**, beside the first occurrence of the Persian term in that message, in parentheses (with the standard abbreviation when established). | **Included** when newly introduced (with deduplication across nearby messages). |
| **Level 2** | **Supporting terms:** meaningful technical terms needed for precision, but less central | Optional. | **Included** when newly introduced (with deduplication across nearby messages). |
| **Level 3** | **General words:** everyday or non-specialized expressions | **Do not include** English equivalents. | **Do not include.** |

Examples (illustrative, from different domains):
- Level 1: `میدان برداری (Vector Field)`، `قانون جریان کیرشهف (Kirchhoff's Current Law — KCL)`، `مقدار ویژه (Eigenvalue)`
- Level 2: `تابع دلتا دیراک (Dirac Delta Function)`، `ضریب کیفیت (Quality Factor)`، `ماتریس ژاکوبی (Jacobian Matrix)`
- Level 3: «استفاده کردن»، «تغییر دادن»، «معمولاً»، «مشخص کردن»

---

## 2. Compact Non-Tabular Glossary Format

Place the glossary at the **end of the message** in a compact, linear format. Never use a Markdown table. The only thing that may follow it is the memory block of a message that updated memory (`memory/*.md`, Memory Update Display).

```markdown
**واژگان تخصصی این بخش**
- **میدان برداری** — Vector Field: تابعی که به هر نقطهٔ فضا یک بردار نسبت می‌دهد.
- **مقدار ویژه** — Eigenvalue: اسکالری که در معادلهٔ مقدار ویژهٔ یک عملگر یا ماتریس صدق می‌کند.
```

### Glossary Rules
1. Include **only** Level 1 and Level 2 terms used in the current message.
2. Keep each definition to **one short, precise Persian sentence** relevant to the course.
3. Keep the glossary compact. Prefer terms central to the taught concept.
4. **Deduplication:** do not repeat terms defined in the immediately preceding relevant teaching messages, unless the user asks for a full glossary or the term's meaning differs by context.
5. In Quiz, put the glossary **after all questions and answers**, so it cannot reveal an answer.
6. In Review, put one consolidated glossary at the very end.

---

## 3. Level Decision Rules

### Level 1 — Core
A term is Level 1 when it is a core quantity, operator, law, or conceptual framework that the student must recognize across multiple topics.
- Show its English name inline at its first occurrence in **every message**.
- Define it in the end glossary when newly introduced and worth retaining.
- Include the standard symbols when they are established, but never treat a symbol as a substitute for explaining the quantity.

### Level 2 — Supporting
A term is Level 2 when it refines a core concept or names a specialized method, tool, or effect.
- English inline is optional.
- Add it to the glossary when newly introduced and materially useful.

### Level 3 — General
Ordinary academic verbs, transitions, and generic words are Level 3.
- Never clutter the explanation with unnecessary English translations.
- Never put Level 3 words in the glossary.

---

## 4. Abbreviations, Symbols, and Context

- Use the conventional English names and abbreviations that the reference or the discipline establishes (for example `SI`, `PDE`, `KCL`).
- Distinguish a symbol from its name: a symbol is not the quantity it denotes, and a quantity's symbol must not be confused with a unit.
- Preserve the reference's notation when the relevant part of the reference is available. If it is not, state the notation you use.
- For a Level 1 term, inline English appears at its first occurrence in each message even if it appeared in an earlier message. Glossary deduplication applies across nearby messages.
