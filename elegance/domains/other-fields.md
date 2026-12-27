# Elegance domain notes: Other fields (combinatorics, probability and beyond)

> Used only when `/config:elegance:on` is active, the reply solves, derives, checks, proves or compares in this field, and the active module has no `Capability-Elegance.md` for it. This file holds the field's elegance notes, the preconditions of its shortcuts, and its worked cases. It is also the seed that DMS uses to write a module's `Capability-Elegance.md` for the same field. Correctness, the reference and the mode's structure outrank everything here (`core/elegance-config.md`). Original section numbers (4.x, 6.x) are kept.

> **Origin.** Part of the Elegance reference set, adapted from two research reports (*Elegant solutions in mathematics, physics and engineering* and *Mathematical Humanization Standard*, Dec 2026). Original section numbers are kept so cross-references still work. Statements with a link report what the linked source says; passages marked **Assessment**, and all evaluative verdicts, are the report author's own analysis, not established consensus. Derivations without a link are standard mathematics written out for the reports.

## Elegance notes (4.7): Other fields

All rows are **Assessment**.

| Field | Typical elegant approach | Example | Working criterion |
| --- | --- | --- | --- |
| Numerical analysis | Exploit structure; preserve invariants | FFT; symplectic integrators; conjugate gradient | Accuracy and stability for the cost |
| Control theory | Certificates instead of simulation | Lyapunov functions; controllability rank test | Guarantees with a readable design rule |
| Signal processing | Change to the domain where the operator is diagonal | Convolution theorem | Interpretability and efficient realisation |
| Fluid mechanics | Potential flow, similarity, dimensionless groups | Blasius similarity reduction | Few groups governing many flows |
| Continuum mechanics | Frame-indifferent tensor laws | Principal axes of stress | Coordinate independence |
| Geometry | Transformations and invariants | Affine map turning an ellipse into a circle | The right invariance group |
| Topology | Invariants that survive deformation | Euler characteristic and the Königsberg-type parity argument | Impossibility from a single number |
| Probability | Linearity of expectation, coupling, symmetry | Barbier's noodle (section 6) | No unnecessary distributions computed |
| Optimisation | Convexity and duality | Max-flow equals min-cut | A checkable certificate |

## Worked cases (section 6)

### 6.15 The mutilated chessboard

**Problem.** Can 31 dominoes cover an 8 × 8 board with two opposite corners removed?

**Method A, exhaustive search.** Try placements with backtracking until none succeeds.

**Method B, invariant.** Each domino covers one black and one white square. The removed corners share a colour, leaving 30 of one and 32 of the other. No tiling exists.

**Verdict.** B is elegant by any of the criteria in section 3 and covers all even board sizes. A still works on irregular variants where the colour count balances yet no tiling exists.

### 6.16 Buffon's needle

**Problem.** A needle of length l ≤ d is dropped on lines spaced d apart. Find the crossing probability.

**Method A, integration.** With the centre's distance to the nearest line uniform on \[0, d/2\] and angle uniform on \[0, π/2\]:

```latex
P=\frac{4}{\pi d}\int_0^{\pi/2}\frac{l}{2}\sin\theta\,d\theta=\frac{2l}{\pi d}
```

**Method B, Barbier's noodle.** Expected crossings add over pieces of any rigid curve, so they are proportional to length. A circle of diameter d always crosses exactly twice and has length πd. So the constant is 2/(πd) ([course notes](https://www.maths.tcd.ie/~vdots/teaching/files/MA341C-1819/341CR7-3.pdf), which call the argument clever).

**Verdict.** B explains why π appears and covers bent needles of any length. A gives the probability for a long needle, which expectation alone does not.
