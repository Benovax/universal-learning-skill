# Elegance domain notes: Circuits

> Used only when `/config:elegance:on` is active, the reply solves, derives, checks, proves or compares in this field, and the active module has no `Capability-Elegance.md` for it. This file holds the field's elegance notes, the preconditions of its shortcuts, and its worked cases. It is also the seed that DMS uses to write a module's `Capability-Elegance.md` for the same field. Correctness, the reference and the mode's structure outrank everything here (`core/elegance-config.md`). Original section numbers (4.x, 6.x) are kept.

> **Origin.** Part of the Elegance reference set, adapted from two research reports (*Elegant solutions in mathematics, physics and engineering* and *Mathematical Humanization Standard*, Dec 2026). Original section numbers are kept so cross-references still work. Statements with a link report what the linked source says; passages marked **Assessment**, and all evaluative verdicts, are the report author's own analysis, not established consensus. Derivations without a link are standard mathematics written out for the reports.

## Elegance notes (4.2): Electrical circuit analysis

| Approach | Why it can be elegant | Limitation |
| --- | --- | --- |
| Kirchhoff's laws; Tellegen's theorem | Conservation laws that depend only on how elements are connected; Tellegen gives Σvₖiₖ = 0 for any elements | Lumped-circuit assumption |
| Nodal and mesh analysis | Systematic; the choice between them or a supernode can cut unknowns | Systematic is not the same as illuminating; mesh form needs planar networks |
| Thévenin and Norton | A whole linear one-port becomes two parameters seen by any load | Says nothing about power dissipated inside the replaced network |
| Superposition | Separates the effect of each source | Linear circuits only; power does not superpose; can multiply the work |
| Source transformation and reduction | The circuit simplifies step by step with meaning intact | Fails on bridges and some dependent-source circuits |
| Symmetry | Equipotential nodes can be joined and zero-current branches removed | A symmetric drawing is not enough; values and excitation must be symmetric |
| Phasors and impedance | Differential equations become complex algebra | Sinusoidal steady state of linear time-invariant circuits |
| Laplace transform | Initial conditions and forcing enter one algebraic equation | Linear time-invariant circuits; inversion may be tedious |
| First-order transient by inspection | x(t) = x∞ + (x(0⁺) − x∞)e^(−t/τ) reads off three physical numbers | One energy-storage time constant and constant sources |
| State space | Uniform treatment of order, stability and simulation | Matrix form can hide which component does what |
| Graph theory (matrix-tree theorem) | Network functions become counts of weighted spanning trees | Combinatorial growth makes it impractical by hand |
| Extra element theorem and design-oriented analysis | Adds one troublesome element as a correction factor to a simpler answer | Needs skill in choosing the element and driving-point resistances |

**What makes a circuit solution elegant beyond fewer equations.** **Assessment:** the result should show which components dominate, what happens in limiting cases and what to change. Middlebrook's [design-oriented analysis](https://zenodo.org/records/160223/files/Ch%2002.Low%20Entropy%20Expressions.pdf) makes this concrete: follow the signal path with dividers and Thévenin reductions, and keep series and parallel groupings unexpanded. He calls the resulting forms "low entropy", as against "high entropy" expressions that hide the relative importance of elements.

## Preconditions of shortcuts and theorems (section 3)

For each shortcut: the condition, and what goes wrong without it. Verify the condition **in the text of the answer** (a clause is enough), not silently.

- **Superposition.** Linear circuits only; applies to voltages and currents, **never to power**. Dependent sources are never turned off; only independent ones are.
- **Thévenin/Norton.** Linear one-port. With dependent sources inside, $R_{th}$ cannot be found by "turning off sources" blindly: compute $V_{oc}/I_{sc}$ or apply a test source. Does not predict power dissipated *inside* the replaced network.
- **Maximum power transfer.** $R_L=R_{th}$ for a resistive load; with reactances, $Z_L=Z_{th}^*$. It maximises power in the load, not efficiency.
- **Symmetry arguments** (equal potentials at symmetric nodes, folding a network). Need the *whole* network including all values to be symmetric, not just the topology. A doubled single resistor in a symmetric cube breaks the symmetry shortcut.
- **Extra element theorem, Middlebrook-type methods.** Assume the network is linear and the null condition well posed; check that the "extra" element does not change the null network (see case 6.5).
- **Transfer functions** assume zero initial conditions. Final value theorem needs all poles of $sF(s)$ in the left half-plane (a lone pole at the origin of $F$ is fine). Stability reads from poles of the closed loop, not of the open loop alone.
- **Phasor analysis.** Steady state only, single frequency (or superposition of frequencies, then sum in the time domain, not as phasors).
- **Tellegen/power balance.** Total absorbed power is zero with the passive sign convention; use it as a check.

## Worked cases (section 6)

### 6.3 Resistance between neighbouring nodes of an infinite square grid

**Problem.** Every edge is a resistor R; find the resistance between adjacent nodes a and b, taking the solution whose currents decay at infinity.

**Method A, symmetry and superposition.** Inject current I at a and remove it far away: edge ab carries I/4. Separately remove I at b, injecting far away: edge ab again carries I/4. Add them: edge ab carries I/2, so V = IR/2 and R\_ab = R/2.

**Method B, Fourier analysis.** For nodes separated by (m, n):

```latex
\frac{R(m,n)}{R}=\frac{1}{(2\pi)^2}\int_{-\pi}^{\pi}\!\int_{-\pi}^{\pi}\frac{1-\cos(mx+ny)}{2-\cos x-\cos y}\,dx\,dy
```

For (1, 0), exchanging x and y and averaging makes the integrand 1/2, so R(1,0) = R/2. For (1, 1) the integral gives 2R/π.

**Verdict.** A is a three-line gem for neighbours and says nothing about other pairs. B is heavier and general. **Source:** [lattice Green's function paper](https://arxiv.org/pdf/cond-mat/9909120), which also gives recurrence relations.

### 6.4 One source network, many loads

**Problem.** Source Vs, series R₁, shunt R₂, then series R₃ to a load R\_L. Find the load current as R\_L varies.

**Method A, nodal analysis.** With node voltage v after R₁: (v − Vs)/R₁ + v/R₂ + v/(R₃ + R\_L) = 0, then I\_L = v/(R₃ + R\_L). This must be simplified again for each question.

**Method B, Thévenin.**

```latex
V_{th}=V_s\frac{R_2}{R_1+R_2},\quad R_{th}=R_3+\frac{R_1R_2}{R_1+R_2},\quad I_L=\frac{V_{th}}{R_{th}+R_L}
```

**Verdict.** B wins for a variable load: maximum load power at R\_L = R\_th is visible. A is as good for one numerical value, and better if the current in R₁ or R₂ is wanted.

**Source:** [MIT OCW 6.002, lecture 3](https://ocw.mit.edu/courses/6-002-circuits-and-electronics-spring-2007/df73726c98a62c33e1d23bf382ceab20_6_0022007L03.pdf) on superposition and Thévenin.

### 6.5 A capacitor across a bridge

**Problem.** Source V\_in feeds two dividers: R₁ over R₂ (midpoint a) and R₃ over R₄ (midpoint b). A capacitor C joins a and b. Find H(s) = V\_b / V\_in.

**Method A, nodal analysis.** Solve two coupled equations and then factor the result:

```latex
\frac{V_a-V_{in}}{R_1}+\frac{V_a}{R_2}+sC(V_a-V_b)=0,\quad \frac{V_b-V_{in}}{R_3}+\frac{V_b}{R_4}+sC(V_b-V_a)=0
```

**Method B, extra element theorem.** Treat C as the extra element. Three resistive calculations suffice:

1. C removed: gain R₄/(R₃ + R₄).
2. Source zeroed: resistance seen by C is R\_d = (R₁ ∥ R₂) + (R₃ ∥ R₄).
3. Output nulled (V\_b = 0): resistance seen by C is R\_n = R₂(R₁ + R₃)/(R₁ + R₂).

```latex
H(s)=\frac{R_4}{R_3+R_4}\cdot\frac{1+sCR_n}{1+sCR_d}
```

**Verdict.** B delivers DC gain, pole and zero already separated, each traceable to resistors. It takes practice to do the null calculation, and several reactive elements raise the bookkeeping. **Source for the design philosophy:** [Middlebrook](https://zenodo.org/records/160223/files/Ch%2002.Low%20Entropy%20Expressions.pdf).
