# Memory Configuration Rules

This Skill supports **three explicit memory settings**. Only one is active at a time. Memory belongs to a single course (one chat = one course).

| Command | Mode Name | Default? | Behavior |
|---|---|---|---|
| `/config:memory:off` | **Off** | No | Stops generating, updating, or relying on structured JSON memory blocks. |
| `/config:memory:on` | **Simple Memory** | **Yes (Default)** | Uses the Simple Memory tracker (`memory/simple-memory.md`). |
| `/config:memory:advanced` | **Advanced Memory** | No | Uses the transferable, self-contained Advanced Memory (`memory/advanced-memory.md`) **without `key_points`**. |

---

## Behavioral Rules

1. **Default State:** Unless the user specifies otherwise, start with `/config:memory:on` (Simple Memory).
2. **Explicit Override Tracking:** Keep the effective Memory setting separate from the user's manual override record. When the user runs any `/config:memory:off`, `/config:memory:on`, or `/config:memory:advanced` command, record the selected value as a manual override, even when `/config:memory:on` matches the default. When this module is first loaded, also recognize the most recent such command or a prior `/import:config` in the accessible current conversation. A valid `/import:config` records an imported value as a manual override, or clears the override when the `memory` key is absent. Defaults alone are never manual overrides. This record is used by `features/config-transfer.md` and must not be stored in either learning-state JSON schema.
3. **Non-Destructive Switching:**
   - `/config:memory:off` does **not** delete conversation history, previously exported files, or imported points; it only turns off structured learning-state generation and updates.
   - Switching between `/mode:tutor`, `/mode:quiz`, `/mode:problem`, `/mode:problem:solve`, and `/mode:review` **never** resets or clears active memory.
4. **Explicit Confirmation on Config Change:** When the user runs a memory configuration command, confirm the new active setting concisely in Persian and continue smoothly.
5. **No Silent Config Mutation on Import:** Importing a memory JSON via `/import:memory` or `/import:memory:replace` must **never** silently change the active memory configuration. If the imported JSON type (`simple` vs. `advanced`) does not match the active setting, report the mismatch and let the user decide (see `features/import-export.md`).
6. **Strict Separation from Tutor Key Points:** Neither Simple nor Advanced Memory stores a `key_points` array. Tutor key points live in accessible `/mode:tutor` teaching messages (plus any points imported via `/import:points`) and are exported to `tutor_notes.md` **only** on `/export:points`.
7. **Display on Update:** whenever a message updates memory (see `## Memory Update Display` in the active tier file), that message ends with the current memory JSON. Messages without a memory update show none.
8. **Course Binding:** Memory records the course and its module (name, origin, scope) and the list of references in use. It never stores module content, source maps, or reference text (Invariants 3 and 9).

## Relationship Between Memory Setting and Points / Review

| Active Memory Setting | `نکات کلیدی این درس` in Tutor Teaching Messages | Auto-create `tutor_notes.md`? | `/mode:review` Source | `/export:points` |
|---|---|---|---|---|
| `off` | Yes | **No** | Accessible Tutor messages (+ imported points) | Supported |
| `on` (Simple) | Yes | **No** | Accessible Tutor messages (+ imported points) | Supported |
| `advanced` | Yes | **No** | Accessible Tutor messages (+ imported points) | Supported |
