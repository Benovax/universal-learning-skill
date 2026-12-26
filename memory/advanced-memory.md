# Advanced Memory — Transferable Learning State (`learning-state-advanced/v1`)

Active only when the user runs `/config:memory:advanced`. Designed to be **self-contained and portable across chats or chatbots**, so another session can resume teaching accurately without the full prior transcript, while staying compact by **explicitly excluding `key_points`**.

> **CRITICAL PROHIBITION:** never add a `key_points` array or bulk lesson text to Advanced Memory. Key points remain in Tutor teaching messages and are transferred separately via `/export:points` and `/import:points`.

## The Four Blocks

| Block | Holds |
|---|---|
| `course_context` | The course, its module (name, origin, scope), and the user's selected scope. |
| `reference_context` | The references in use: title, role, availability, and the current locator. |
| `learner_memory` | Coverage, concept mastery, reference mastery, prerequisites, misconceptions, and terminology already defined. |
| `session_context` | Where the work stands now and how to resume: mode, tutoring state, next step, pending items, visual metadata. |

`metadata`, `continuation_rules`, and `import_origins` sit beside the blocks.

## Structure (`schemas/learning-state-advanced.schema.json`)

```json
{
  "schema": "learning-state-advanced/v1",
  "version": "1.0",
  "metadata": {
    "language": "fa",
    "memory_mode": "advanced",
    "updated_at": "YYYY-MM-DD"
  },
  "course_context": {
    "course": "[course or domain name]",
    "module": { "name": null, "origin": "none", "scope": null },
    "user_selected_scope": null
  },
  "reference_context": {
    "references": [
      {
        "title": "[reference title]",
        "authors": [],
        "edition": null,
        "role": "primary",
        "availability": "available",
        "locator": null
      }
    ],
    "active_reference": "[reference title]"
  },
  "learner_memory": {
    "coverage": [
      {
        "concept": "[concept name]",
        "status": "taught",
        "taught_in": ["tutor"],
        "subtopics": []
      }
    ],
    "prerequisites": { "mastered": [], "pending": [], "gaps_identified": [] },
    "mastery": [
      {
        "concept": "[concept name]",
        "level": "demonstrated",
        "evidence": "[what the student did that demonstrates it]",
        "representations_mastered": []
      }
    ],
    "reference_mastery": [
      {
        "reference": "[reference title]",
        "unit": "[unit of that reference]",
        "level": "practiced",
        "evidence": "[what the student did]"
      }
    ],
    "misconceptions": [],
    "terminology": [
      { "term_en": "[English term]", "term_fa": "[Persian term]", "level": 1, "defined_in_glossary": true }
    ]
  },
  "session_context": {
    "active_mode": "tutor",
    "tutor_state": "STATE 3: TEACHING_UNIT",
    "last_topic": null,
    "last_completed_activity": null,
    "next_step": null,
    "pending_items": [],
    "visual_assets": []
  },
  "continuation_rules": {
    "reference_first": true,
    "key_point_extraction": "tutor_teaching_messages_only",
    "preserve_existing_learning_state": true,
    "do_not_assume_unavailable_history": true,
    "require_evidence_for_mastery": true
  },
  "import_origins": []
}
```

`module.origin` is one of `registry`, `user-supplied`, `dms-built`, or `none`, as recorded by `core/module-resolution.md`. `role` is `primary` or `supplementary`. `availability` is `available` or `unavailable`.

## Core Design Rules

1. **Coverage vs. mastery:**
   - `coverage[].status` distinguishes `"taught"`, `"practiced"`, and `"demonstrated"`.
   - `coverage[].taught_in` records `"tutor"` and/or `"problem"` (and `"imported"` for imported points). Topics taught in Phase 2 of `/mode:problem` enter `coverage` (making them eligible for `/mode:quiz`) without pretending they came from `/mode:tutor` key points.
   - A concept is never marked mastered solely because it was taught or imported.
2. **Two levels of mastery, both evidence-based:**
   - `mastery[]` is **concept-level**. It does not depend on which reference taught the concept.
   - `reference_mastery[]` is **reference-level**. It records units of a specific reference the student has worked through, so the student can resume that reference.
   - Every entry needs concrete `evidence`: a correct independent derivation, a verified conceptual check, or a consistent calculation. Do not record self-report as evidence.
3. **Concept names** come from the active reference and the model's general knowledge at teaching time. A module does not supply a concept list.
4. **Reference switching:** when the user brings a different reference for the same course, add it to `reference_context.references`, set `active_reference`, and keep `learner_memory` unchanged.
   - Concept-level coverage and mastery carry over; do not re-diagnose a concept already demonstrated, but briefly check differences in notation or conventions between the references.
   - `reference_mastery` stays attached to the reference it was earned in. The new reference starts with no entries.
5. **Self-contained continuation:**
   - Keep `session_context.next_step`, `pending_items`, and `misconceptions` crisp and actionable, so a new chat that receives only this JSON knows where to resume and what traps to watch for.
   - Never claim this JSON restores prior transcripts or Tutor key points. Remind the user that Tutor points transfer separately via `/export:points`.
6. **Terminology tracking:** record only Level 1 and Level 2 terms already defined in a glossary, to avoid repeated definitions across sessions. Never store Level 3 words.
7. **Non-destructive updates:** append or refine entries. Never silently overwrite prior coverage, mastery evidence, or misconceptions.
8. **Course isolation:** before import, compare `course_context` with the active course and module (Invariant 7). On a mismatch, report it and make no changes. A different reference for the same course is not a mismatch; it is a reference switch.
9. **Content limits:** never store key points, module content, source maps, reference text, or identifiers (Invariants 3, 9, 10). `locator` is a short human-readable position (for example a chapter, section, and printed page), not a map of the reference.

---

## Memory Update Display

1. **Trigger:** a message that changes `course_context`, `reference_context`, or `learner_memory` (new coverage, evidence-based mastery, a settled prerequisite, a recorded or cleared misconception, a reference or scope change, a defined term). A change to `session_context` alone never triggers a display.
2. **What to show:** at the very end of that same message, under the heading `به‌روزرسانی مموری`, the complete current JSON of this tier in one `json` code block. It is the last element of the message, after key points, the answer key, and the glossary.
3. **Only then:** a message that changed none of those blocks shows no memory block, and an update already shown is never repeated. With memory `off`, nothing is shown.
4. `/export:memory*` still produces the full export on request (`features/import-export.md`).
