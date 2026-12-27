# Choosing between solutions and evaluating elegance

> **Origin.** Part of the Elegance reference set, adapted from two research reports (*Elegant solutions in mathematics, physics and engineering* and *Mathematical Humanization Standard*, Dec 2026). Original section numbers are kept so cross-references still work. Statements with a link report what the linked source says; passages marked **Assessment**, and all evaluative verdicts, are the report author's own analysis, not established consensus. Derivations without a link are standard mathematics written out for the reports. The worked cases are indexed in `case-library.md`; techniques are in `techniques.md`.

## Contents
- 7. Elegance versus other kinds of solution (7.1–7.5, including false indicators of elegance)
- 8. A framework for evaluating elegance (8.1–8.7)

## 7. Elegance versus other kinds of solution

Elegance is one virtue among several, and it often trades against the others. The comparisons are **Assessment**, with evidence linked.

| Contrast | The difference | A case where they separate |
| --- | --- | --- |
| Elegant vs non-elegant | A non-elegant solution can be fully correct; it gets there without using the problem's structure | Mesh equations on a symmetric network that symmetry solves by inspection |
| Elegant vs short | Length counts symbols; elegance weighs what they reveal | Zagier's proof against the Gaussian-integer argument (6.14) |
| Elegant vs computationally efficient | Cost per run against conceptual economy | The closed Fibonacci formula is neat; integer matrix powering is better for exact large terms |
| Elegant vs brute force | Search certifies; an idea explains | Mutilated chessboard (6.15) |
| Elegant vs highly rigorous | Rigor is completeness of justification; it can be added to either kind | The formal four-colour proof below |
| Elegant vs intuitive | Intuition is how easily it is accepted; an elegant step may be counterintuitive | Barbier's noodle becomes intuitive only after the idea is seen |
| Elegant vs general | Generality costs abstraction | Images against Fourier-Bessel methods (6.1) |
| Analytical vs numerical | Formula against approximation; either can be well or badly designed | Gauss and Clenshaw-Curtis quadrature (section 4.6) |
| Theoretical vs practical engineering elegance | Theory rewards exactness and unity; practice rewards robustness and usable form | The textbook quadratic formula below |

### 7.1 Computer proofs and brute force

The four-colour theorem is the standard test. Thurston read the controversy over the Appel-Haken computer proof as reflecting ["a continuing desire for human understanding of a proof"](https://ar5iv.labs.arxiv.org/html/math/9404236), not doubt about the theorem. Gonthier later [machine-checked the whole argument](https://www.cl.cam.ac.uk/~lp15/Pages/4colproof.pdf). That raised certainty sharply without making the proof short or surveyable. Rigor, certainty and elegance can therefore move independently.

Brute force is not automatically inelegant. A small, clean reduction followed by a finite check can be the honest structure of a problem.

### 7.2 When the neat formula is the wrong tool

x = \[−b ± √(b² − 4ac)\]/2a is compact and general, yet in floating-point arithmetic it can lose most significant digits through [cancellation](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html). A better procedure for real roots, with a, c nonzero and b ≠ 0, is:

```latex
q=-\tfrac12\left(b+\operatorname{sign}(b)\sqrt{b^2-4ac}\right),\qquad x_1=\frac{q}{a},\quad x_2=\frac{c}{q}
```

It is less symmetric on paper and better in practice. Cancellation inside b² − 4ac itself can still need extra precision.

### 7.3 When longer is more elegant

- The longer argument removes an unexplained step.
- It proves a sharper or wider statement with the same idea.
- It builds one tool that makes several later results immediate.
- It stays within the concepts of the problem, where the short one imports a heavy theorem.
- Its stages are each obvious, where the short one must be checked line by line.

A computationally expensive method can likewise be conceptually superior. A variational or full Fourier formulation may cost more for one number and still show how all cases are related.

### 7.4 Trade-offs

| Gaining… | often costs… | because |
| --- | --- | --- |
| Brevity | Clarity | Checks and motives are omitted |
| Generality | Simplicity | Hypotheses and vocabulary grow |
| Rigor | Readability | Edge cases and foundations become explicit |
| Efficiency | Transparency | Optimised algorithms reorder the natural steps |
| Exactness | Usability | An exact expression can hide which terms matter |
| Explanation | Economy | Motivation takes space |

None of these is a law. The best solutions are admired partly because they avoid a usual trade-off.

### 7.5 False indicators of elegance

- **Sophistication:** advanced machinery for an elementary question.
- **Abstraction:** a general language that adds no case and no understanding.
- **A rabbit from a hat:** a substitution or auxiliary function with no visible motive.
- **Brevity by citation:** "one line" that rests on a much harder theorem, sometimes circularly.
- **Pretty formulas:** symmetry of notation that reflects no symmetry of the problem.
- **Hidden conditions:** images, superposition or interchange of limits used where they do not apply.
- **Familiarity or reputation:** admiration for a famous result transferred to every proof of it.

## 8. A framework for evaluating elegance

A universal numerical score is not defensible; a shared procedure with discipline-specific weights is. This whole section is a proposal by this document (**Assessment**), not an established or validated instrument.

**Why no single score.** Appraisals of the same proof diverge widely ([Inglis and Aberdein](https://philarchive.org/archive/INGDIP)), the qualities have no canonical ordering ([Tao](https://arxiv.org/pdf/math/0702396)), and recent work on grading machine-written proofs uses [proxies for conciseness, computational ease and cognitive simplicity](https://arxiv.org/pdf/2605.10379) while noting that proof quality has no objective measure.

### 8.1 The procedure

1. **Fix the context.** State the problem, the assumptions, the audience, the tools they know and the purpose.
2. **Gate: correctness.** An invalid solution is not ranked. State the standard of rigor, and check domains and special cases.
3. **Gate: scope.** Compare only solutions to the same problem, or record what one proves beyond the other.
4. **Record the checkable facts.** Assumptions, imported theorems, variables, cases, computation, range of validity.
5. **Judge the qualities.** For each, write *stronger*, *comparable* or *weaker*, with one sentence of evidence.
6. **Conclude conditionally.** "A is more elegant than B for this reader and purpose because…". "No clear difference" is a valid result.

### 8.2 What is checkable and what is judged

| Quality | Checkable indicator | Judgment still needed |
| --- | --- | --- |
| Economy | Unused hypotheses; repeated computation; number of cases | Whether an extra step aids understanding |
| Simplicity | Prerequisites; number of distinct ideas | What counts as elementary |
| Clarity | Can a reader restate the plan? | Which reader |
| Insight and explanation | Can one say which feature makes the result true? Does varying it change the result predictably? | Whether that feature is the reason |
| Generality | The set of cases covered | Whether the added cases matter |
| Structural fit | Which symmetry, linearity or invariant is used | Whether it is natural or imposed |
| Surprise | None reliable | Almost wholly personal |
| Usability | Limits and sensitivities readable from the answer | Which decisions matter |

### 8.3 Questions that separate two solutions

- Which steps could be deleted without loss?
- What does each solution need that the problem did not give?
- If a parameter or boundary changes, which solution survives?
- After closing the page, which argument can be rebuilt from its idea?
- What new question does each one suggest?

### 8.4 How the qualities interact

Read them in this order: validity, then explanation and fit, then economy and clarity, then generality, then surprise. The first protects truth. The next two groups carry most of what distinguishes an elegant solution. The last two can raise an assessment but rarely rescue a weak one. Efficiency is reported separately, because it answers a different question.

### 8.5 Discipline weights

| Field | Weighted most | Weighted less |
| --- | --- | --- |
| Pure mathematics | Explanation, depth, economy | Computation cost |
| Theoretical physics | Symmetry, unification, few independent assumptions | Formal completeness, though empirical success is decisive for theories |
| Applied mathematics and numerics | Stability, structure preservation, range of validity | Closed form |
| Circuit and electrical engineering | Design insight, limits, robustness under tolerances | Generality beyond the design space |
| Teaching | Clarity, motivation, low prerequisites | Maximal generality |

### 8.6 Worked use of the procedure

For case 6.5 with an undergraduate circuits reader who wants to choose component values: both methods are correct and solve the same problem. The extra element theorem is stronger on usability and structural fit, weaker on prerequisites, and comparable on rigor. It is preferable for design. For a reader who has not met null calculations, nodal analysis may be clearer.

### 8.7 Developing elegance in one's own solutions

1. Solve the problem correctly, by any method.
2. Look at the answer: note its symmetries, factors, limits and units.
3. Ask which feature of the problem produced each.
4. Re-solve starting from that feature.
5. Remove what the new argument no longer needs.
6. Test it on a changed version of the problem, and state where it fails.
