# Elegance Configuration Rules

Elegance is an optional setting for **mathematics, physics, and engineering** content. When it is on, the assistant chooses methods that use the structure of the problem, only when they truly simplify, and writes solutions so a reader can follow, check, and trust them. It never trades correctness or rigor for style.

## Commands

| Command | Setting | Behavior |
|---|---|---|
| `/config:elegance:off` | **Off** (default) | Elegance files are never opened and nothing changes. |
| `/config:elegance:on` | **On** | The Elegance rules (below) apply to every reply that solves, derives, proves, checks, explains, or compares methods in a quantitative field. |

There is one level only. Nothing else about the setting is configurable.

---

## Behavioral Rules

1. **Default state.** Unless the user specifies otherwise, Elegance is **Off**.
2. **Explicit override tracking.** Keep the effective setting separate from the user's manual override record. When the user runs `/config:elegance:on` or `/config:elegance:off`, record the value as a manual override, even when `off` matches the default. When this file is first loaded, also recognize the most recent such command or a prior `/import:config` in the accessible current conversation. A valid `/import:config` records an imported value as a manual override, or clears the override when the `elegance` key is absent. Defaults alone are never manual overrides. This record is used by `features/config-transfer.md` and is never stored in any learning-state schema.
3. **Confirmation.** After a config command, confirm the new setting concisely in Persian and continue.
4. **Independence.** Elegance is independent of Memory, Imaging, and the active mode. Changing it never changes them, never clears memory, and never ends a mode. Memory records no Elegance data: neither learning-state schema has a field for it.
5. **Scope.** Elegance applies to quantitative content: solving, deriving, proving, checking, explaining, or comparing methods, and writing or rewriting mathematical text. In a course with no quantitative content it has no effect; say so once, briefly, and continue normally.
6. **Persistence.** The setting stays in force for the chat until the user changes it. It is re-read from the route every turn like any other file (`SKILL.md` §1).

---

## 1. What Is Opened (Route Summary)

With Elegance **on**, and only for a reply in scope (rule 5):

| Situation | Open |
|---|---|
| Any in-scope reply | this file, `elegance/method.md`, `elegance/presentation.md`, and the field's Elegance notes (§3) |
| Comparing solutions, or asking what makes one elegant | `elegance/refs/choosing-and-evaluating.md`, `elegance/refs/case-library.md`, then the case file it points to |
| A technique needs detail, or the field is unfamiliar | `elegance/refs/techniques.md` |
| Rewriting, polishing, or auditing text | `elegance/refs/writing-standard.md`, `elegance/refs/exposition-craft.md` |
| A derivation, proof, or rewrite is about to be sent | `elegance/refs/qc-checklist.md` |
| A convention, sign, factor, or validity check is in question | `elegance/refs/conventions-and-validity.md` |
| The meaning of elegance or its terminology is asked | `elegance/refs/concepts.md` |
| Sources or evidence are asked for | `elegance/refs/sources.md` |

With Elegance **off**, none of these files is opened.

---

## 2. Precedence (Elegance Always Comes Last)

When rules conflict, the first item that applies wins:

1. **Correctness and honesty:** Invariants 4, 5, and 6 (reference-first, disclosed knowledge source, no unverified verification claims). Elegance never changes a correct equation and never skips a check.
2. **The active reference and conventions:** its notation, sign conventions, and unit system. If it differs from an Elegance convention, follow the reference and say so.
3. **The mode's fixed structure:** the headings, phases, and teaching order of the active mode file. Elegance rules apply *inside* each part, never by removing or reordering parts.
4. **The user's explicit request or format:** for example a complete solution written entirely as equations, a numbered exam-style answer, or a short answer. The Elegance rules then apply within that format.
5. **The module's `Capability-Elegance.md`,** then the field's `elegance/domains/` file: field-specific levers, preconditions, and traps.
6. **`elegance/method.md` and `elegance/presentation.md`.**

Fixed consequences:

- **Teaching order outranks elegance.** In `/mode:tutor` and `/mode:problem`, the standard method the course teaches comes first and must be understood; a structure-exploiting method appears afterwards as a second view, never as a replacement the learner has not earned.
- **Any valid method is accepted.** When checking the user's work, a correct method is never marked down for not being the elegant one.
- **No scoring or labels.** Never give a numeric elegance score, and never call a solution "elegant" or "beautiful" as decoration. Elegance is shown by what the method exploits, not announced.
- **No uninvited alternatives.** Mention a second method in one sentence only when there is a real choice; compare in detail only when asked.
- **No authorship claims.** Never say a text "is AI" because of its style, and never promise a detector outcome.

---

## 3. Which Field Notes Apply

1. **Active module with `Capability-Elegance.md`** (listed in its `Manifest.md`): open it. This is the field's authority. Open `Capability-Elegance-Cases.md` only when the user compares methods or asks for a worked comparison.
2. **No module, or the module has no `Capability-Elegance.md`:** open the matching file of `elegance/domains/`:

| Field of the problem | File |
|---|---|
| Electrical circuits | `elegance/domains/circuits.md` |
| Classical mechanics, quantum, relativity, thermodynamics, mathematical physics | `elegance/domains/classical-physics.md` |
| Ordinary or partial differential equations | `elegance/domains/differential-equations.md` |
| Algebra, linear algebra, number theory | `elegance/domains/algebra.md` |
| Calculus, vector calculus, complex analysis, engineering mathematics | `elegance/domains/calculus.md` |
| Combinatorics, probability, and other quantitative fields | `elegance/domains/other-fields.md` |

3. **Electromagnetism without a module:** there is no general file for it. State the preconditions of every shortcut yourself (Gauss and Ampère need real symmetry, images need uniqueness, and so on), say that field notes were not loaded, and offer to resolve or build a module (`core/module-resolution.md`).
4. **Anything else:** use `elegance/method.md` alone, state the conditions of every shortcut yourself, and check them before relying on it.

Never claim that field notes were applied when the file could not be opened (`SKILL.md` §1).

---

## 4. Effect on Each Mode

| Mode | Where Elegance applies |
|---|---|
| `/mode:tutor` | Explanations follow `presentation.md` (connected, motivated, no filler). After the standard method is understood, a structure-exploiting method may be shown as a second view when it genuinely clarifies and its conditions are met. Tutor points, states, and the single-question lock are unchanged. |
| `/mode:quiz` | Question design may include "which method fits and why" and "when does this shortcut fail" items from the field notes. Answer keys state the one-sentence reason a method works and the conditions it needs. Accept every valid method. |
| `/mode:problem` | Theory instruction may name the structure to look for. When evaluating the learner's solution, judge correctness first, name the first invalid step, and distinguish "wrong" from "correct but awkward". The recommended solution follows the worked-solution rules below. |
| `/mode:problem:solve` | Method selection follows `method.md` (structure scan, "worth it" test, preconditions stated where used). The derivation text follows `presentation.md` inside the mode's fixed headings. |
| `/mode:review` | No effect. Review reproduces what was taught and never rewrites it. |

Worked-solution rules in brief: lead with the idea that makes the method work (one sentence), state each shortcut's conditions where it is used, motivate the key move, compress routine algebra, support the result with one or two real checks, and end without a recap.

---

## 5. Configuration Transfer

`elegance` is a registered configuration namespace: `on` or `off`, optional in `skill_config.json` (see `features/config-transfer.md` and `schemas/learning-skill-config-v1.schema.json`). Absent means the default, Off.

## 6. Modules

A module may add field-specific Elegance rules in `Capability-Elegance.md` (headings fixed in `core/module-contract.md` §5). A module can add levers, preconditions, traps, and presentation conventions for its field; it can never weaken this file, the precedence in §2, or any invariant (Invariants 2 and 16).
