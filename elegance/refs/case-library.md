# Case library: worked comparisons

> **Origin.** Part of the Elegance reference set, adapted from two research reports (*Elegant solutions in mathematics, physics and engineering* and *Mathematical Humanization Standard*, Dec 2026). Original section numbers are kept so cross-references still work. Statements with a link report what the linked source says; passages marked **Assessment**, and all evaluative verdicts, are the report author's own analysis, not established consensus. Derivations without a link are standard mathematics written out for the reports.

## How to use this file

Read the index when a problem resembles one of the cases below, when you must compare two methods fairly, or when you want a worked example of how an elegant method earns its place (or fails to). The index says what each case teaches and **where the full derivations live**: cases are kept with their field, so open only the file that holds the case you need. Each case lists Method A and Method B with a verdict.

The electromagnetism cases (6.1, 6.2, 6.17, 6.18) are in the active Electrodynamics module's `Capability-Elegance-Cases.md`. If the active module has no such file, say so and continue without them.

| Case | Domain | Lesson in one line | Where |
| --- | --- | --- | --- |
| 6.1 Point charge above a grounded plane | EM | An image is the shortest route when the boundary is a mirror; deriving it (method B) is what generalises | `module: Capability-Elegance-Cases.md (Electromagnetism)` |
| 6.2 Charge between two grounded plates | EM | Direct image series is infinite; one auxiliary problem plus translation invariance is cleaner; neither gives the charge distribution | `module: Capability-Elegance-Cases.md (Electromagnetism)` |
| 6.3 Infinite resistor grid | Circuits | Superposition plus symmetry gives neighbours in three lines and says nothing about other pairs | `elegance/domains/circuits.md` |
| 6.4 One source, many loads | Circuits | Thevenin wins when the load varies; nodal analysis is equal for one number | `elegance/domains/circuits.md` |
| 6.5 Capacitor across a bridge | Circuits | Extra element theorem gives separated poles and zeros; bookkeeping grows with reactive elements | `elegance/domains/circuits.md` |
| 6.6 Brachistochrone | Variational | Optics analogy is vivid; both methods find a candidate, minimality needs more | `elegance/domains/classical-physics.md` |
| 6.7 Harmonic oscillator spectrum | Quantum | Ladder operators explain equal spacing; the ODE route works when no ladder exists | `elegance/domains/classical-physics.md` |
| 6.8 Inverse-square orbit | Mechanics | A conserved vector avoids the ODE and shows no precession; it must be known or motivated | `elegance/domains/classical-physics.md` |
| 6.9 Gaussian integral | Calculus | Rotational symmetry in the plane is transparent; the hat-trick alternative has an unmotivated choice | `elegance/domains/calculus.md` |
| 6.10 Fourier-type integral | Complex analysis | Work moved is not work removed: a known transform pair shortens only if you already have it | `elegance/domains/calculus.md` |
| 6.11 Burgers' equation | PDE | Cole-Hopf is exact but does not extend to most nonlinear equations | `elegance/domains/differential-equations.md` |
| 6.12 Every operator has an eigenvalue | Linear algebra | Preference between determinant-free and determinant proofs is contested; both use the fundamental theorem of algebra | `elegance/domains/algebra.md` |
| 6.13 Fibonacci numbers | Algebra | Closed form is short but needs to be known; integer matrix powering beats it for large exact values | `elegance/domains/algebra.md` |
| 6.14 Sum of two squares (Zagier) | Number theory | Short and explanatory are different; an unmotivated first map costs understanding | `elegance/domains/algebra.md` |
| 6.15 Mutilated chessboard | Combinatorics | A colouring invariant beats search and generalises, but fails on irregular variants where counts balance | `elegance/domains/other-fields.md` |
| 6.16 Buffon's needle | Probability | Linearity of expectation shows why pi appears; the integral covers the long-needle case | `elegance/domains/other-fields.md` |
| 6.17 Charged ball | EM | Gauss's law makes symmetry do the integration but yields E only; direct integration also gives V and handles any shape | `module: Capability-Elegance-Cases.md (Electromagnetism)` |
| 6.18 Grounded sphere in a uniform field | EM | Image/dipole limit shows what the answer is; the limit needs charges that grow as D^2 | `module: Capability-Elegance-Cases.md (Electromagnetism)` |
| 6.19 Predator-prey cycles | ODE | A conserved quantity proves cycling for every start; it does not give the time course | `elegance/domains/differential-equations.md` |

**Recurring lessons** (the points the verdict lines return to):
1. The elegant method usually wins under a condition (a symmetry, a narrow question, a fixed geometry) and loses that advantage when the condition goes. Name the condition.
2. Short and explanatory are different virtues (6.14, 6.13 part C, 6.10).
3. A shortcut that rests on a known result has moved the work, not removed it (6.10, 6.13).
4. The systematic method is the fallback and often delivers more (a distribution, a time course, a different boundary) (6.2, 6.17, 6.19).
5. A step that looks pulled from a hat should be motivated or the method downgraded (6.9, 6.14).
6. Hidden preconditions (uniqueness for images, translation invariance, interchange of limits, large-source limits) are where elegant arguments break (6.2, 6.18).

## 6. Comparative case studies: general note

In most cases the elegant method is better under a condition, usually a symmetry or a narrow question, and loses that advantage when the condition goes. Each *Verdict* is **Assessment** unless a linked author is named. The derivations are written out in the case files and the key results were checked symbolically or numerically. Cases, or parts of cases, without a linked source rest on standard textbook mathematics written out for the reports.
