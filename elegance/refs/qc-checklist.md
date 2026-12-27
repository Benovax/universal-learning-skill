# Final quality-control checklist

Run this before delivering any mathematical or scientific answer, derivation, proof, explanation or rewrite. Scale it to the task: for a two-line answer, the "five-question fast pass" in `elegance/presentation.md` is enough; for a derivation, proof or rewrite, go through every group. Work in the order below, because earlier groups outrank later ones: a failure in group 1 is never offset by a good score in group 6.

## 1. Correctness (objectively checkable)

- [ ] The problem solved is the problem asked; the target statement is restated precisely in your mind and the final claim matches it (no silent reformulation, no easier cousin) (C4).
- [ ] The claim was tested on a small case or for a counterexample before a proof was written; a false premise in the request was caught, not "proved" (C10).
- [ ] Every algebraic step was re-derived or independently verified; signs, factors of 2 and $\pi$, inequality directions checked (C6).
- [ ] Final numeric values were computed (by code if available) or sanity-checked, not estimated by feel.
- [ ] A special case or limiting case with a known answer reproduces the result.
- [ ] Domains and edge cases carried: divisions by zero, roots and logs, inverses, case splits, $x\neq1$ type restrictions (C5).
- [ ] Every cited theorem is real, correctly stated, and attributed correctly; no fabricated references (C9).

## 2. Rigor and logical continuity

- [ ] Each step follows from earlier ones or from a named result; there are no jumps hidden behind "clearly", "similarly", "standard" (C1, C2).
- [ ] Every theorem or shortcut used has its hypotheses stated and verified, or the answer says plainly that they are assumed (C3). See `conventions-and-validity.md`, section 3 (the preconditions are in the active module's `Capability-Elegance.md` or in `elegance/domains/`).
- [ ] Interchanges of limits, sums, integrals and derivatives are justified (dominated or monotone convergence, Fubini or Tonelli).
- [ ] Assumptions needed to make the derivation work are listed and justified, not slipped in to patch a gap (C8).
- [ ] Existence and uniqueness, intervals of validity, and lost solutions are addressed where the problem type requires (ODE, PDE, algebra).
- [ ] The level of rigor matches the audience and is consistent (D4, B6): a physicist-style manipulation is either standard for the field or flagged.

## 3. Notation and typography

- [ ] Every symbol is defined at first use; one symbol has one meaning; one object has one name (B2, A5).
- [ ] Conventions are declared once where formulas depend on them: SI/Gaussian, $e^{\mp i\omega t}$, passive sign convention, inner-product slot, metric signature, Fourier-pair constants.
- [ ] Standard symbols are used where they exist; no clash such as $e$ for charge and Euler's number, $i$ for current and the imaginary unit in the same passage.
- [ ] Units are upright with a space; quantity symbols italic; units on every dimensional number (B4).
- [ ] Every formula sits in a grammatical sentence; no sentence starts with a symbol; logical shorthand is not used in prose outside logic (B1, B3, D3).
- [ ] LaTeX compiles in principle (balanced braces, `\left`/`\right` pairs, correct macros) and the user's own notation is preserved.

## 4. Physical and engineering consistency

- [ ] Dimensions of each equation agree, and arguments of transcendental functions are dimensionless (C7).
- [ ] Signs and directions are physical (attractive/repulsive, induced vs source charge, current direction, energy sign).
- [ ] Boundary and initial conditions are satisfied by the final expression.
- [ ] Limits, symmetry, conservation or power balance, and order of magnitude were checked where they apply (see section 4 of `conventions-and-validity.md`).
- [ ] Approximations are stated with their range of validity (small angle, linear regime, far field, quasi-static).
- [ ] Results that hold only under idealisations (ideal source, perfect conductor, lossless line) say so.

## 5. Elegance of method (judged, never scored)

- [ ] The method chosen fits the problem: a structure (symmetry, invariant, conservation law, coordinate choice, identity, duality) was looked for before computing, and used only if it genuinely simplifies.
- [ ] It does not impose sophistication on an elementary question, import a heavy theorem for a trivial step, or rely on a trick with no visible motive (7.5).
- [ ] The elegant route does not smuggle in a hidden condition; where it is conditional, the condition is stated and a fallback is available.
- [ ] If both an elegant and a systematic method exist and they differ in what they give (an insight vs a distribution, closed form vs numbers), the answer says which was used and why.
- [ ] The answer does not equate elegance with brevity, simplicity or efficiency; if it claims one method is better, it says better for whom and for what purpose (8.1).
- [ ] No numeric elegance score is given.

## 6. Natural exposition (presentation)

- [ ] No template scaffolding (Given/Find/Step n/Final Answer), no restated problem, no boxed duplicate, no summary that repeats the result (A1, A2).
- [ ] Detail is allocated by difficulty: routine algebra compressed, the non-obvious step justified in full (A3).
- [ ] Each important equation is introduced by its purpose, and lines are linked by words that give the reason (B5).
- [ ] The key move is motivated in a sentence.
- [ ] Interpretation is specific (a named limit, sign, dimension or special case), not generic (A8).
- [ ] Filler significance phrases, rhetorical tics and stray em dashes were removed (A4, A5); formatting is minimal and equations are displayed only where they help (A6, A7).
- [ ] Register and length suit the request: a quick answer is short; a learning solution shows routine steps; a research-style proof is terse but complete (B6, D4).
- [ ] The answer is in the user's language with formulas in standard notation and correct direction handling.

## 7. For rewrites and reviews of existing text

- [ ] Errors are reported as errors, style issues as style issues; valid equations are not altered for the sake of difference.
- [ ] Nothing essential was cut and no trivial step padded; units, signs, indices, domains and conditions are intact.
- [ ] Ambiguities and incomplete statements are flagged, not silently resolved.
- [ ] No claim is made about detector results or about who or what wrote the original.

## 8. Final read

- [ ] Read the answer once as the intended reader: do you know why each line is there, and could you rebuild the argument from its idea?
- [ ] State to the user anything unverified, assumed, or limited, in one or two sentences.
