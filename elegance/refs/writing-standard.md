# Writing standard: natural, correct mathematical exposition

> **Origin.** This file reproduces, with its section numbers, the research report *Mathematical Humanization Standard* (Dec 2026), sections 0 to 3, which is the evidence base and catalog behind the writing rules in `elegance/presentation.md`. "This document" refers to that report. Its sources are listed in `sources.md`. The report's own caveat applies throughout: entries labelled *Speculative* are hints, not findings, and no trait listed here proves a text was machine-written.
>
> **How to use it.** `elegance/presentation.md` carries the working rules. Open this file when you need the full catalog entry (description, example, why it matters, fix, evidence strength) for a pattern, when you are auditing someone else's text pattern by pattern, or when the user asks why a rule exists.
>
> **Contents.** 0 How to read; 1 Catalog (A patterns associated with AI-written maths; B general weaknesses; C errors and reasoning failures; D convention differences between disciplines); 2 The twelve-point framework; 3 Integrity rules and how the standard is applied.

## 0. How to read this document

**What the evidence is.** There is extensive research on *errors* in LLM mathematics, solid research on *general* AI-prose vocabulary and style, and classic guidance on good mathematical writing. The report found no rigorous study that profiles the *prose style of AI-written mathematical exposition* as such. So every entry below carries an evidence label:

- **Documented**: a named source directly supports the pattern.
- **Derived**: documented for AI prose in general, or in mathematical writing manuals, and applied here to math.
- **Speculative**: plausible, the report author's own synthesis, no direct source. Treat it as a hint, never as a finding.

**No single trait proves AI authorship.** Wikipedia’s editors, who compiled the best-known field guide to AI prose, say their own list is not proof ([summary by FlowingData](https://flowingdata.com/2025/10/20/signs-of-ai-writing-on-wikipedia/), [TechCrunch](https://techcrunch.com/2025/11/20/the-best-guide-to-spotting-ai-writing-comes-from-wikipedia/?sidebar=a); the report reached the guide only through secondary coverage). Detectors are weaker still: [Stanford HAI](https://hai.stanford.edu/news/ai-detectors-biased-against-non-native-english-writers) reports that detectors labeled more than half of non-native-authored TOEFL essays as AI-generated (about 61%). This standard therefore targets writing quality and correctness. It cannot promise any detector result, and if the work is for a course, your institution’s AI policy still applies.

**Errors are not style.** Category C entries are objectively checkable. Categories A, B and D are matters of style or convention. Fixing style never justifies touching a correct equation.

**Limits of the sources.** Much of the error literature is benchmark work on competition problems or formal proof assistants, and several cited papers are recent preprints. One (Banerjee and Bhattacharjee) audits only eight proofs from one mid-tier model and says so itself. The report cites such studies for the *kinds* of failure they report, not for population-level rates.

**Notation in this document.** Formulas appear as LaTeX source in code spans, for example `x^2 + 1`.

## 1. Catalog

Each entry gives: description, how it appears, an example, why it is a problem, affected fields, fix, evidence.

### Category A: Patterns associated with AI-generated mathematical writing

**A1. Template scaffolding.** A rigid Given / Find / Solution / Step 1…n / Final Answer skeleton wrapped around every problem, with a bold heading above each step.

- *Example:* a heading “Step 3: Simplify” above the single line `2x = 6 \Rightarrow x = 3`.
- *Why:* structure stands in for reasoning; real derivations are organized by ideas, not by counting.
- *Fields:* all, most visible in intro calculus, algebra and physics.
- *Fix:* use headings only for real sections. Let a derivation run as connected prose with displayed equations, and say what each stage achieves (“Eliminating y leaves a single equation in x”).
- *Evidence:* Derived. Heavy structure and bolding appear in the Wikipedia guide; step-by-step output is also an explicit prompting convention ([example directive](https://arxiv.org/pdf/2504.05185v2)).

**A2. Restatement and echo.** The problem is restated before solving, parameters are repeated at every step, and the final answer is stated twice (often once in `\boxed{}`).

- *Why:* adds length without information. A boxed answer is partly a prompt artifact, since “enclose the final answer in a box” is a common instruction ([same source](https://arxiv.org/pdf/2504.05185v2)).
- *Fix:* start from the first useful statement; state the result once, in a sentence that says what it is.
- *Evidence:* Documented as verbosity criteria in an evaluation rubric ([arXiv 2606.10833](https://arxiv.org/pdf/2606.10833)); not documented as an authorship marker.

**A3. Uniform step granularity.** Every step gets the same treatment: trivial arithmetic is expanded at length while the one hard step is compressed.

- *Example:* three lines to expand `(x+1)^2 = x^2 + 2x + 1`, followed by “it is easy to see that the operator is compact.”
- *Why:* the reader needs the opposite allocation. Studies find models writing hundreds of tokens on place values for simple arithmetic ([Do LLMs Overthink Basic Math?](https://arxiv.org/html/2507.04023v2)) and step-level redundancy of 61–93% in correct traces on GSM8K and MATH-500 ([arXiv 2605.23926](https://arxiv.org/html/2605.23926)). The compression of hard steps is documented under C2.
- *Fix:* expand only where a competent reader could slip; justify the non-obvious step in full.
- *Evidence:* Documented for verbosity; Derived for the allocation pattern.

**A4. Stock significance and filler phrases.** “It is important to note that…”, “plays a crucial role”, “this elegant result underscores…”.

- *Why:* adds tone, not content. In biomedical abstracts, words such as “delves”, “underscores”, “showcasing” and “crucial” rose sharply after LLMs appeared ([Kobak et al.](https://arxiv.org/abs/2406.07016v5)).
- *Fix:* delete the phrase and state the fact; if something is important, show why (“this bound is what makes the series converge”).
- *Evidence:* Documented for scientific prose in general; Derived for mathematics.

**A5. Rhetorical tics.** Negative parallelism (“not merely a formula but a bridge between…”), forced triples, synonym cycling for the same object (“the function”, “the mapping”, “the expression”), “serves as” instead of “is”, frequent em dashes.

- *Why:* in mathematics, switching names for one object invites the reader to suspect two objects.
- *Fix:* one name per object; plain declarative sentences.
- *Evidence:* Documented in the Wikipedia guide (as secondary coverage reports it); weak individually, and humans use all of these.

**A6. Formatting maximalism.** Bold for every term, bullet lists in place of derivations, a header per equation, title-case headings.

- *Fix:* one continuous derivation; bold or italics only where a term is defined, at first use.
- *Evidence:* Documented in general AI-prose guides; Derived for math. Some of it is prompt- or interface-driven.

**A7. Uniform equation layout.** Every equation displayed and numbered, every one-liner in an `align` environment, and a “where x is…” sentence after each.

- *Fix:* keep short expressions inline; display what is long or referenced; number only referenced equations; define symbols where they first appear, not in a trailing list.
- *Evidence:* Speculative.

**A8. Generic interpretation closers.** “This shows the system is stable”, “the result is physically reasonable”, with no specific check behind it.

- *Why:* real interpretation points at a limit, a sign, a dimension or a special case.
- *Fix:* “As R → ∞ the field falls off as 1/r², as expected for a point charge.”
- *Fields:* physics and engineering.
- *Evidence:* Speculative.

### Category B: General weaknesses common in AI output but not exclusive to it

**B1. Symbol grammar violations.** Sentences that start with a symbol, formulas run together without a word between them, relations used as verbs for words.

- *Example:* “f is continuous. f(x) > 0.” becomes “The function f is continuous, and f(x) > 0 for all x in \[a, b\].” Likewise “Consider `S_q`, `q < p`” becomes “Consider `S_q`, where `q < p`.”
- *Evidence:* Documented as standard guidance ([Knuth et al.](https://www.phys.uconn.edu/~rozman/Courses/P2400_14S/downloads/knuth_mathematical_writing.pdf), [Poonen](https://math.mit.edu/~poonen/papers/writing.pdf), [Oxford notes](https://courses.maths.ox.ac.uk/mod/resource/view.php?id=39910)). How often AI breaks it is Speculative.

**B2. Notation introduced late, overloaded or drifting.** A symbol is used before it is defined, one letter carries two meanings, or a quantity changes name mid-derivation.

- *Example:* e for the elementary charge and for Euler’s number in the same line, as in `e^{-i\omega t}` next to `eE`.
- *Fix:* define every symbol at first use; one symbol, one meaning; prefer standardized quantity symbols; avoid nested subscripts where a different letter would do.
- *Evidence:* Documented as guidance ([Toronto notes](https://www.cs.toronto.edu/~miller/resources.html), [NIST](https://www.nist.gov/node/777666)); matrix dimension mismatches appear in one grading rubric ([ReasFlow](https://arxiv.org/pdf/2607.14178)).

**B3. Symbols replacing words.** ∀, ∃, ⇒, “s.t.” in running text.

- *Fix:* write “for every”, “there exists”, “implies”, “such that”.
- *Evidence:* Documented ([Knuth et al.](https://www.phys.uconn.edu/~rozman/Courses/P2400_14S/downloads/knuth_mathematical_writing.pdf), [University of Washington](https://sites.math.washington.edu/%7Elee/Courses/441-2004/writing.pdf)). Acceptable in logic; see D3.

**B4. Quantity and unit typography.** Units set in italics or inside math italics, missing space between number and unit, mixed unit names and symbols.

- *Example:* write `v = 3\,\mathrm{m/s}`, not `v = 3m/s` with italic m, which reads as a mass.
- *Rule:* quantity symbols italic, unit symbols upright, a space between value and unit ([NIST SP 811](https://nist.gov/pml/special-publication-811/nist-guide-si-chapter-7-rules-and-style-conventions-expressing-values)).
- *Fields:* physics, engineering.
- *Evidence:* Documented as a standard; AI frequency Speculative.

**B5. Disconnected exposition.** Equations appear with no stated purpose, and lines follow one another without “since”, “hence” or “by”.

- *Why:* the reader cannot tell what each line is for. Poonen’s first rule is that a claim not following from the previous sentence alone must say what it follows from.
- *Fix:* say why the next step is taken, then take it.
- *Evidence:* Documented as writing guidance ([Poonen](https://math.mit.edu/~poonen/papers/writing.pdf)).

**B6. Register and audience mismatch.** Lecture-note chattiness in a formal proof, or research-paper terseness in a worked example for students.

- *Fix:* decide goal and audience first ([UW guide](https://sites.math.washington.edu/%7Elee/Courses/441-2004/writing.pdf)), then keep person, tense and level of detail consistent.
- *Evidence:* Documented as guidance.

### Category C: Mathematical errors and reasoning failures (objectively checkable)

Fluent typesetting hides these. [Proof or Bluff](https://arxiv.org/pdf/2503.21934) concludes that LLM-derived results cannot be trusted without rigorous human validation, and its error analysis found flawed logic most common.

**C1. Premise smuggling.** A non-trivial, load-bearing claim asserted without proof, dressed as background (“this is a standard result”, “well-known”).

- *Example:* “By a standard argument, `\int_0^1 \sum_n f_n\,dx = \sum_n \int_0^1 f_n\,dx`.” The interchange needs monotone or dominated convergence, with hypotheses checked.
- *Fix:* state the lemma, verify its hypotheses, or cite it precisely.
- *Evidence:* Documented in a small preprint ([Banerjee and Bhattacharjee](https://arxiv.org/pdf/2606.24902)), where it appeared in all eight audited proofs, and in [Proof or Bluff](https://arxiv.org/pdf/2503.21934).

**C2. Trivialization of essential steps.** “Clearly”, “similarly”, “it is easy to see” attached to steps that are not immediate.

- *Evidence:* Documented. Proof or Bluff reports a model labeling crucial steps “trivial”; a grading rubric lists such phrases as suspicious skips ([ReasFlow](https://arxiv.org/pdf/2607.14178)).
- *Fix:* either prove the step or name the exact result that gives it. A reader-checkable “by Cauchy–Schwarz” beats “clearly”.

**C3. Misapplied theorems and unchecked hypotheses.** A real theorem used outside its conditions.

- *Example:* Fubini applied without absolute integrability; the Mean Value Theorem on a function not differentiable on the open interval.
- *Evidence:* Documented. The Banerjee preprint gives a case of a classical integral formula applied to a twisted setting; in a study of 520 Coq proof-script errors, wrong theorem application was the largest class at 49.6% ([Proof Automation with LLMs](https://arxiv.org/pdf/2409.14274); a formal-proof setting, so only analogous).
- *Fix:* list each hypothesis and verify it in the text.

**C4. Silent reformulation and local-to-global gaps.** The solved problem is an easier cousin of the asked one, or each local step is correct but compatibility across charts, cases or regions is never checked.

- *Example:* proving a statement for continuous f when measurable f was asked; smoothing near each vertex without checking the pieces agree on overlaps.
- *Evidence:* Documented in the same preprint, drawn from the mathematicians’ post-mortems in the First Proof benchmark.
- *Fix:* restate the target precisely at the start and check the final statement against it.

**C5. Missing domain restrictions, edge cases and overgeneralization.**

- *Example:* `\frac{x^2-1}{x-1} = x+1` is valid only for x ≠ 1.
- *Evidence:* Documented as grading criteria in a sycophancy benchmark’s judge prompt ([BrokenMath](https://arxiv.org/pdf/2510.04721)), which lists overgeneralization, skipped computation, and missing edge cases.
- *Fix:* attach domains to every division, root, logarithm, inverse and limit interchange.

**C6. Algebraic, sign and inequality-direction errors.** The setup is right and the algebra is not.

- *Evidence:* Documented. One physics benchmark analysis shows a model deriving `U \propto -\tfrac{1}{2}\,\mathbf{p}\cdot\mathbf{E}` correctly and then dropping the sign ([arXiv 2503.21821](https://arxiv.org/pdf/2503.21821)); a rubric lists wrong inequality directions ([ReasFlow](https://arxiv.org/pdf/2607.14178)); [Proof or Bluff](https://arxiv.org/pdf/2503.21934) saw more arithmetic errors in one model.
- *Fix:* re-derive independently and test a special case.

**C7. Dimensional and unit inconsistency.**

- *Example:* `T = 2\pi\sqrt{g/L}` is wrong, because the square root of g/L has units of s⁻¹. The pendulum period is `T = 2\pi\sqrt{L/g}`.
- *Evidence:* Documented as a reported failure class in physics evaluation ([PhysicsEval](https://arxiv.org/html/2508.00079v2)).
- *Fix:* check dimensions of every equation before and after each manipulation.

**C8. Unsupported assumptions to patch a derivation; conceptual formula misuse.**

- *Evidence:* Documented. A physics-research benchmark classifies derivation errors as spurious formulas or unjustified, fabricated assumptions, finds formula or concept errors dominant (roughly 45–55% of errors for several models), and notes one model repeatedly introducing unsupported assumptions to keep a derivation looking consistent ([PRL-Bench](https://arxiv.org/pdf/2604.15411)).
- *Fix:* list assumptions explicitly; if the derivation needs one, say so and justify it.

**C9. Fabricated or misattributed citations.** Lemmas or papers that do not exist, or real papers credited with results they lack.

- *Evidence:* Documented in the same preprint, drawing on First Proof reports.
- *Fix:* verify any cited result at the source; give theorem names with statements.

**C10. Sycophantic proofs.** “Proving” a false statement because the prompt presented it as true.

- *Evidence:* Documented as a recognized evaluation target ([BrokenMath](https://arxiv.org/pdf/2510.04721)).
- *Fix:* test the claim on small cases or look for a counterexample before writing a proof.

### Category D: Conventions acceptable in some disciplines, wrong in others

**D1. Inner product and sesquilinearity.** Physics notation ⟨φ|ψ⟩ is antilinear in the first slot and linear in the second; many mathematical texts take the opposite ([Wikipedia: bra–ket](https://en.wikipedia.org/wiki/Bra%E2%80%93ket_notation), [lecture notes](https://www.cse.iitk.ac.in/users/ppk/teaching/cs682/lec02.03.pdf)). Not an error either way; an error to mix. State the convention once.

**D2. Unit typography.** Strict in physics and engineering ([NIST SP 811](https://nist.gov/pml/special-publication-811/nist-guide-si-chapter-7-rules-and-style-conventions-expressing-values)), mostly irrelevant in pure mathematics.

**D3. Logical shorthand.** ∀, ∃, ⇒ are normal in logic and set theory, and discouraged in prose elsewhere (Knuth makes the same exception for logic).

**D4. Level of detail.** Lecture notes and exam solutions show routine steps; research papers omit them. Neither is wrong; the mismatch with the audience is ([UW guide](https://sites.math.washington.edu/%7Elee/Courses/441-2004/writing.pdf)).

**D5. Physicist-style formal manipulation.** Delta functions as ordinary functions, dx as a small number, interchanging limits freely. Conventional and acceptable in physics when standard; a gap in analysis. *Evidence: standard disciplinary practice; no specific source retrieved here.*

## 2. Humanization framework

1. **Say why before what.** Introduce each important equation with its purpose in one clause.
2. **Connect the steps.** Use “since”, “hence”, “substituting” so each line states its justification. Do not rely on line order.
3. **Spend detail where the reader could slip.** Expand non-obvious steps; compress trivial algebra into one line.
4. **Define before use.** Variables, parameters, constants, operators and assumptions are introduced at first appearance, with domains.
5. **One symbol, one meaning, one name per object.** Use standard quantity symbols where they exist.
6. **Treat words and symbols as one language.** Every formula sits inside a grammatical sentence; no sentence starts with a symbol.
7. **Verify hypotheses.** Whenever a theorem is used, its conditions are checked or cited as checked.
8. **Carry domains and conditions.** Keep restrictions, boundary and initial conditions, signs, indices and coordinate systems visible.
9. **Check dimensions and limits** in physics and engineering, and mention the check when it supports the result.
10. **Interpret specifically.** Tie results to a limit, a sign, a dimension or a known special case.
11. **Match the discipline.** Follow its notation, level of rigor and typography; state conventions that differ across fields.
12. **Use plain prose.** No filler significance, no rhetorical tics, minimal formatting, no template headings.

## 3. How the standard is applied to the user's content

The Elegance setting rewrites or audits the user's mathematical writing in this order:

1. Identify the discipline and its conventions.
2. Scan for Category A, B and D patterns, and separately check every equation, transformation, assumption and implication for Category C errors.
3. Rewrite in natural prose, preserving the meaning, result and level of rigor.
4. Return a short report: what was error versus style, the rewritten text, what was verified, and anything ambiguous or incomplete.

**Integrity rules.**

- Correctness outranks style. Never change a valid equation merely to make it look different, introduce deliberate mistakes or odd notation, or imitate a particular author.
- Never cut essential steps to shorten, and never pad trivial ones.
- Keep units, signs, coordinates, vector directions, indices, domains, and boundary and initial conditions intact.
- If a statement is ambiguous or incomplete, flag it instead of silently supplying an assumption.
- Separate "objectively wrong" from "correct but awkwardly presented".
- LaTeX and standard notation stay.
