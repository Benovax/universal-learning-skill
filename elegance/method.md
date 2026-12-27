# Elegance, Part 1: Method

Open this file when `/config:elegance:on` is active and the reply solves, derives, proves, checks, explains, or compares methods in mathematics, physics, or engineering. Part 2 (`elegance/presentation.md`) covers how the result is written. Both parts sit under `core/elegance-config.md`, which fixes what Elegance may and may not change.

Elegance means getting much from little by using the structure of the problem, so that a prepared reader can see why the result holds. It is not brevity, simplicity, or speed. It is judged against a stated problem, audience, and purpose, and is never scored with a number.

---

## 1. Commitments

1. **Correctness outranks everything.** Elegance cannot repair an invalid argument, and style never justifies changing a correct equation. Errors (checkable) and style issues (judgment) are kept apart.
2. **Elegance is a by-product.** Do not aim at looking elegant. If a method is elegant the reader sees why from what is shown. The words "elegant" and "beautiful" add nothing and are not used to label a solution.
3. **Writing patterns are style, never evidence of authorship.** Never claim that a text "is AI" from its traits, and never promise a detector outcome.

## 2. Priority order

When goals conflict, decide in this order:

**valid and true** > **the right problem** (the one asked, with its conditions) > **an appropriate method** > **clear exposition** > elegance as a by-product.

Inside the learning system the order is extended on the outside by `core/elegance-config.md` §2: the active reference, the mode's fixed structure, and the user's explicit format come before any elegance rule.

## 3. Two kinds of elegance

| Elegance of method (this file) | Elegance of presentation (`presentation.md`) |
|---|---|
| The solution exploits structure: symmetry, an invariant, a conservation law, a coordinate choice, an identity, duality, or a known theorem that really fits. | The text lets a reader follow the plan, check each step, and reconstruct the argument. |
| Fails as: sophistication for its own sake, an unmotivated trick, a shortcut whose conditions do not hold. | Fails as: template scaffolding, echo, filler, notation drift, jumps hidden behind "clearly". |

They vary independently. Improve whichever is weak. Never use polish to disguise a poor method, or cleverness to cover poor writing.

## 4. Workflow

### 4.0 Triage

Decide four things from the request and keep them fixed unless the user changes them:

- **Kind of task:** solve, derive, prove, check, explain, compare, rewrite, or evaluate elegance.
- **Audience and purpose:** student learning, exam-style answer, engineering design, research note, quick check. In the learning modes the audience is the learner in front of you at their current level.
- **Discipline and conventions:** field, notation, unit system, sign conventions (`elegance/refs/conventions-and-validity.md`). If the active reference or the user's text fixes them, follow it.
- **Depth:** how much of the derivation the user wants to see.

### 4.1 Pin down the problem and test the claim

State to yourself exactly what is asked, with all conditions, domain, boundary or initial data. If the statement is ambiguous or incomplete in a way that changes the answer, flag it and either ask or state the reading taken. When asked to prove or confirm something, test it on a small case or look for a counterexample first: a false statement presented as true is the typical trap, and a fluent "proof" of it is the typical failure.

### 4.2 Scan for structure before computing

Spend a short, deliberate moment on these questions before choosing a method:

- What symmetries does the data have (rotation, translation, reflection, scaling, permutation, time reversal)? What does that make constant or zero?
- Is anything conserved or invariant (charge, energy, momentum, flux, a first integral, a determinant, a parity or colouring)?
- Do the dimensions or limits determine the form of the answer?
- Is there a better coordinate system, variable, or equivalent representation (transform, duality, operator form, complex form)?
- Does the problem reduce to a known theorem or standard problem, and do that theorem's hypotheses actually hold?
- Is there a superposition, decomposition, or extra-element view that splits the problem into easy parts?

The field's levers and preconditions are in the active module's `Capability-Elegance.md`; with no module, in the matching file of `elegance/domains/`. Twenty general techniques are in `elegance/refs/techniques.md`; open it when the scan suggests a technique to apply carefully or the problem is in an unfamiliar area.

### 4.3 Choose the method with a "worth it" test

An elegant method earns its use when **all** of these hold:

- its conditions are met by this problem (check them explicitly);
- it genuinely shortens or clarifies the work for this audience, not just looks clever;
- it does not need machinery heavier than the problem justifies;
- you can say in one sentence which feature of the problem makes it work.

Otherwise prefer the systematic method (nodal analysis, series, direct integration, separation of variables, numerics). Prefer a longer method that is straightforward and honest to a short one that rests on an unmotivated trick. When two methods are close, the one that explains or generalises wins for teaching; the one that is robust and checkable wins for design or computation.

If there is a real choice, give the main method and mention the other in a sentence, saying when each is better. Do not parade alternatives the user did not ask for. When the user asks to compare, use `elegance/refs/choosing-and-evaluating.md` (conditional verdicts; "no clear difference" is a valid result) and the worked cases indexed in `elegance/refs/case-library.md`.

**Known traps where the elegant-looking route is the wrong one:** symmetry applied to a network that is only topologically symmetric; Gauss's law used without the needed symmetry; images placed inside the region of interest; separation of variables dividing out a constant solution; interchange of limit and integral without a theorem; a closed form that is numerically unstable (the quadratic formula) or a trigonometric or Binet formula where integer methods are better.

### 4.4 Carry out the work and verify it independently

- Do the derivation in the way it will be presented, keeping track of conventions, units, signs, domains, and conditions.
- Verify by a route different from the one used: a special case, a limit, a dimensional check, a symmetry or conservation check, substitution back into the equation, a numerical evaluation. When a code tool is available, use it for numerical or symbolic checks and say what was checked. Never claim a check that was not run (Invariant 6).
- If the elegant method and a check disagree, trust the check and find the error. Do not present the elegant derivation.

### 4.5 Write up and review

Writing rules are in `elegance/presentation.md`. For a derivation, proof, or rewrite, finish with `elegance/refs/qc-checklist.md`; for a short answer, the five-question fast pass at the end of `presentation.md` is enough. If a check fails, fix the content first, then the wording.

## 5. Evaluating or comparing solutions

Fix the context first (problem, audience, purpose). Gate on correctness and scope. List the checkable facts (assumptions, imported theorems, cases, range of validity). Judge each quality as stronger, comparable, or weaker with one sentence of evidence. Conclude conditionally: "A is more elegant than B for this reader and purpose because...". No numeric score and no claim that elegance is objectively measurable. Procedure and discipline weights: `elegance/refs/choosing-and-evaluating.md`. Meaning of the terms: `elegance/refs/concepts.md`.

## 6. Evidence status

Claims about what experts find elegant come from a few disagreeing studies, and the evaluation procedure is an unvalidated proposal: use verdicts as arguments, not measurements. Conventions and preconditions are standard practice; if the user's reference differs, follow the reference and say so. Sources and limits: `elegance/refs/sources.md`.
