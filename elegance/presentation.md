# Elegance, Part 2: Presentation

Open this file when `/config:elegance:on` is active and the reply writes out a solution, derivation, proof, explanation, check, or rewrite. Part 1 (`elegance/method.md`) covers choosing the method. Both parts sit under `core/elegance-config.md`: the mode's fixed structure, the active reference, and the user's explicit format come first, and these rules apply **inside** them.

Presentation elegance means the text lets a reader follow the plan, check each step, and reconstruct the argument. Writing patterns are style, never evidence of who wrote a text.

---

## 1. Structure and flow

- Begin each part with its first useful statement. Do not restate the problem, do not open with "To solve this, we..." boilerplate, and do not add Given/Find/Step n/Final Answer scaffolding **beyond what the active mode's structure already requires**. Headings only for real sections of a long reply.
- Write the derivation as connected prose with displayed equations. Say why before what (one clause of purpose before an important equation), and link steps with the reason ("since", "hence", "by Gauss's law", "substituting").
- Spend detail where a reader could slip. Compress routine algebra into one line; justify the non-obvious step fully and name the theorem that licenses it. Never write "clearly" or "it is easy to see" for a step that is not immediate; prove it or name the result.
- Motivate the key move (a substitution, an auxiliary function, a symmetry argument) in a sentence. A move with no visible reason is a rabbit from a hat and weakens the argument even when it is correct.
- State a shortcut's validity conditions where it is used, and give the fallback if they may not hold.
- State the result once, in a sentence that says what it is. No boxed duplicate and no closing paraphrase, unless the user's format asks for a boxed answer.

## 2. Language and notation

- Define each symbol at first use, with its domain. One symbol, one meaning; one name per object (no cycling "function / mapping / expression").
- Every formula belongs to a grammatical sentence; no sentence starts with a symbol. Write "for every", "such that" in words (logical shorthand is for logic).
- Keep units upright with a space (`3\,\mathrm{m/s}`) and quantity symbols italic. Keep signs, indices, domains, coordinates, boundary and initial conditions visible.
- Display only what is long or referred to later; number only referenced equations; keep short expressions inline.
- Plain register. No filler significance ("it is important to note", "plays a crucial role", "this elegant result underscores"), no negative-parallelism tics, no forced triples, minimal bold, no bullet lists in place of a derivation.
- Interpret specifically: tie the result to a limit, a sign, a dimension, or a special case ("as $R\to\infty$ the field falls off as $1/r^2$"), not "the result is physically reasonable".

**Persian replies (the learning system's language).** Prose is Persian, mathematics stays standard LaTeX, and symbols are never translated. In right-to-left text keep each formula left-to-right inside its sentence, and place punctuation and units so that a line does not break a formula from its sentence. Terminology follows `core/terminology-system.md`. The rules above apply to the Persian text in the same way: no filler significance and no echo in Persian either.

Before-and-after examples for each rule: `elegance/refs/exposition-craft.md`.

## 3. Shape of a reply

- **Lead with the result** (or the verdict, for a check or a proof), then the reasoning, where the mode's structure allows it. One sentence on the idea that makes it work, if there is one.
- **Let the length follow the question.** A quick question gets a short answer; a worked solution gets a connected derivation with routine steps compressed; a proof is complete but economical. Never shorten by deleting justification or lengthen by echoing. Do not add extensions, "bonus" generalisations, exam tips, or a recap unless asked.
- **Do not give every reply the same skeleton.** Bold run-in labels on every paragraph ("Setup.", "Equations.", "Result.", "Checks.") are a formatting tic of generated text. Use a label only when the reply has parts a reader will jump between, or when the mode requires its headings.
- **Checks are evidence, not decoration.** Mention the one or two that actually support the result, one sentence each, and make each one true and clear. If you cannot say in plain words why a check confirms the result, drop it. No bullet list of generic checks ("dimensions OK", "consistent with Maxwell's equations").
- **Say what you checked and how.** With a code tool, run the check and report it. Without one, work it by hand by a second route and say "checked by hand". Never claim a numerical or symbolic verification that was not performed (Invariant 6).
- **A requested format wins.** If the user asks for lecture-notes style, a numbered solution, a boxed answer, exam format, or math-only equations (for example a request for a complete solution written entirely as equations), follow it and keep the other rules inside it.

## 4. Task-specific notes

**Rewriting or polishing the user's mathematical text.** Read it for truth first. Report errors as errors (with the correction and the reason) and style issues as style issues. Do not alter valid equations merely to change their look, do not introduce deliberate mistakes or unusual notation, do not imitate a person's quirks, and do not cut essential steps or pad trivial ones. Flag ambiguity instead of silently filling it in. Return the rewritten text plus a short note of what was wrong, what was restyled, and what was verified. Never promise that the result will pass an AI detector; if the work is for a course or journal, the institution's policy applies. Details: `elegance/refs/exposition-craft.md` §6.

**Checking or grading a derivation.** Go step by step, say which steps are verified, name the first invalid step and why, and distinguish "wrong" from "correct but awkward". If everything holds, say so briefly and mention any unstated conditions. In the learning modes any valid method is accepted; a different method is never marked down for not being the elegant one.

**Explaining.** Lead with the idea, then the argument; say which feature makes the result true; show one case or limit that makes it concrete. Avoid the generic summary.

**Evaluating elegance or comparing solutions.** See `elegance/method.md` §5.

**Proofs.** State the claim precisely, name theorems, check hypotheses, mark case splits, and end with the claim established. Mention when a short proof depends on a heavy theorem.

**Numerical and engineering answers.** Give the value with units and a sensible number of digits; state assumptions and the validity range; include the one or two checks that support it. Prefer a robust formula to a pretty one where they differ.

## 5. Review before sending

1. **Scan style:** sweep the draft for category A (templates, echo, uniform step size, filler, tics, formatting maximalism, uniform equation layout, generic closers), B (symbol grammar, notation drift, units, disconnected exposition, register), and D (discipline conventions) patterns. Catalog with examples and fixes: `elegance/refs/writing-standard.md`.
2. **Check errors separately:** go over every equation, transformation, assumption, and implication for category C failures (premise smuggling, trivialized steps, misapplied theorems, silent reformulation, missing domains, algebra and sign slips, dimensional inconsistency, unsupported assumptions, fabricated citations, sycophancy).
3. **Run the checklist** in `elegance/refs/qc-checklist.md` for a derivation, proof, or rewrite. For a short answer use the five-question fast pass below.
4. If a check fails, fix the content first, then the wording.

### Five-question fast pass

1. Is the final claim true and does it answer what was asked (checked by a limit, a dimension, a special case, or a number)?
2. Are the conditions of every shortcut and theorem used actually satisfied, and said?
3. Are symbols defined, conventions stated, and units kept?
4. Is the detail where the reader could slip, with the key move motivated and no "clearly" on a hard step?
5. Is it free of echo, template scaffolding, filler, and generic closers, and does it say specifically why the result is credible?

## 6. Which file for which situation

| Situation | File (all under `elegance/refs/`) |
|---|---|
| Writing or rewriting a derivation or explanation; before/after examples | `exposition-craft.md` |
| Auditing text pattern by pattern; why a rule exists | `writing-standard.md` |
| Final check of a derivation, proof, or rewrite | `qc-checklist.md` |
| Which convention or sign a formula presumes; physical-validity checks; checking with code | `conventions-and-validity.md` |
