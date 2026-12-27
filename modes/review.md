# Mode: `/mode:review` — Structured Review of Tutor Key Points

Prerequisites: Follow `core/shared-rules.md` and `core/terminology-system.md`. Route visuals through `features/visual-routing.md` only if a diagram is explicitly needed. If a module is active, also read its `Extension-Review.md` (and the matching shard file) per `core/module-contract.md`; the points named below come from there. Elegance has no effect in this mode (`core/elegance-config.md` §4).

---

## 1. Source of Review Material (Critical Rule)

- **No auto-maintained file exists:** ordinary teaching does **not** write a `tutor_notes.md` file (Invariant 8).
- Inspect **two authorized sources** of key points:
  1. All accessible **`/mode:tutor` teaching messages** in the current conversation history (specifically their `نکات کلیدی این درس` sections and core taught points).
  2. Any points explicitly imported during the session via **`/import:points`** or **`/import:points:replace`** (keeping imported-origin clarity if helpful).
- **Exclusions:** do **not** pull untaught content, quiz questions, or unverified outside facts into the review as if they were taught. Do **not** pull `/mode:problem` or `/mode:problem:solve` solutions into Tutor key points unless the user explicitly asks to review solved problems too.
- **History Transparency:** if earlier parts of a long conversation are no longer accessible in context and were not imported via `/import:points`, tell the user explicitly that the review covers only the accessible conversation history (and any imported points). Never pretend to have reviewed inaccessible turns.

---

## 2. Scope Selection

- **Targeted review:** if the user asks to review a specific chapter, section, or topic (for example «فقط بخش ۵.۳» or «مرور مبحث مورد نظر»), include **only** the key points belonging to that requested subset.
- **Full review:** if the user asks for everything («کل چت»، «همه نکات») or gives no subset filter, review **all** available Tutor key points across the accessible conversation (and imported points).
- If no Tutor teaching points exist in accessible history or imported points, inform the user clearly instead of fabricating a summary.

---

## 3. Organization & Quality Rules

1. **Hierarchical structure:** organize the points by the structure of the active reference when it has one:
   `فصل (Chapter) → بخش (Section) → مبحث (Topic) → نکات کلیدی`
   Without such a structure, group by topic. If a module is active, its `Grouping` may add domain groupings, such as grouping by sub-area.
2. **Smart deduplication:** merge exact duplicate points while **preserving every important equation, condition, convention, assumption, approximation, and technical distinction**. Add the module's `Preserved Details`.
3. **Preserve citations:** keep verified reference locators (chapter, section, printed page) attached to each section or point whenever available. Never invent missing page numbers.
4. **Glossary separation:** place the compact `واژگان تخصصی این بخش` glossary (per `core/terminology-system.md`) in a separate block at the **very end** of the message (only a memory block due under Memory Update Display may follow it). Never mix glossary definitions into the list of reviewed points.
