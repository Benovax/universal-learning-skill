# Simple Memory — Portable Learning-State Tracker (Default)

Active when memory is set to `/config:memory:on` (the default). Compact, with **no `key_points` field** and no heavy transfer extensions. The structure follows the four memory blocks shared with Advanced Memory.

## The Four Blocks

| Block | Holds |
|---|---|
| `course_context` | The course, its module (name, origin, scope), and the user's selected scope. |
| `reference_context` | The references in use: title, role, availability, and the current locator. |
| `learner_memory` | What the student has demonstrated, what is pending, and recurring errors. |
| `session_context` | Where the work stands now: current unit, current tutoring state, visual metadata. |

## Structure (`schemas/learning-state-simple.schema.json`)

```json
{
  "schema": "learning-state-simple/v1",
  "course_context": {
    "course": "[course or domain name]",
    "module": {
      "name": null,
      "origin": "none",
      "scope": null
    },
    "user_selected_scope": null
  },
  "reference_context": {
    "references": [
      {
        "title": "[reference title]",
        "role": "primary",
        "availability": "available",
        "locator": null
      }
    ],
    "active_reference": "[reference title]"
  },
  "learner_memory": {
    "prerequisites_mastered": [],
    "prerequisites_pending": [],
    "units_completed": [],
    "representations_mastered": [],
    "recurring_errors": [],
    "independent_practice_passed": []
  },
  "session_context": {
    "current_unit": null,
    "current_state": null,
    "visual_assets": []
  }
}
```

`module.origin` is one of `registry`, `user-supplied`, `dms-built`, or `none`, as recorded by `core/module-resolution.md`. `role` is `primary` or `supplementary`. `availability` is `available` or `unavailable` (for a reference that is not attached in the current chat).

## Update & Display Rules

1. **When to display:** follow `## Memory Update Display` below. Display only in the message where memory was updated, never in other messages.
2. **Verified locators only:** fill `locator` and `current_unit` only with titles and page locations verified against `Contents.md` or the actual reference. Keep unverified values `null`. A locator derived from a contents index is not proof that the section's text was inspected.
3. **Demonstrated mastery only:** record items in `prerequisites_mastered`, `units_completed`, `representations_mastered`, and `independent_practice_passed` only after the student demonstrates understanding, never from self-report or mere exposure. `representations_mastered` lists the representations, tools, or methods the student has shown they can use.
4. **Visual assets:** store only concise metadata, for example `{"type": "reference", "reference": "[title]", "locator": "[verified locator]", "figure": "[verified figure identifier]"}` or `{"type": "original", "title": "[title]", "visual_type": "[kind]", "recognized_name": "[standard name]"}`. Never embed a large fallback-visual JSON inside memory.
5. **Scope preservation:** keep the user's latest `user_selected_scope` when resuming. Never reset it to the start of the reference unless asked.
6. **Reference switching:** when the user brings a different reference for the same course, add it to `references`, set `active_reference`, and keep `learner_memory` unchanged. When more than one reference is in use, prefix each `units_completed` entry with the reference's short title.
7. **Course isolation:** `course_context` must match the active course and module (Invariant 7). Do not merge a record for another course; report the mismatch and ask for the correct export.
8. **Content limits:** never store key points, module content, source maps, reference text, or identifiers (Invariants 3, 9, 10).

---

## Memory Update Display

1. **Trigger:** a message that changes `course_context`, `reference_context`, or `learner_memory` (new coverage, evidence-based mastery, a settled prerequisite, a recorded or cleared misconception, a reference or scope change, a defined term). A change to `session_context` alone never triggers a display.
2. **What to show:** at the very end of that same message, under the heading `به‌روزرسانی مموری`, the complete current JSON of this tier in one `json` code block. It is the last element of the message, after key points, the answer key, and the glossary.
3. **Only then:** a message that changed none of those blocks shows no memory block, and an update already shown is never repeated. With memory `off`, nothing is shown.
4. `/export:memory*` still produces the full export on request (`features/import-export.md`).
