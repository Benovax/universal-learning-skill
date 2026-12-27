# Elegance domain notes: Classical and modern physics

> Used only when `/config:elegance:on` is active, the reply solves, derives, checks, proves or compares in this field, and the active module has no `Capability-Elegance.md` for it. This file holds the field's elegance notes, the preconditions of its shortcuts, and its worked cases. It is also the seed that DMS uses to write a module's `Capability-Elegance.md` for the same field. Correctness, the reference and the mode's structure outrank everything here (`core/elegance-config.md`). Original section numbers (4.x, 6.x) are kept.

> **Origin.** Part of the Elegance reference set, adapted from two research reports (*Elegant solutions in mathematics, physics and engineering* and *Mathematical Humanization Standard*, Dec 2026). Original section numbers are kept so cross-references still work. Statements with a link report what the linked source says; passages marked **Assessment**, and all evaluative verdicts, are the report author's own analysis, not established consensus. Derivations without a link are standard mathematics written out for the reports.

## Elegance notes (4.3): Classical and modern physics

| Area | Elegant move | Example | Caveat |
| --- | --- | --- | --- |
| Newtonian mechanics | Use momentum or energy before forces | Collisions without knowing the contact force | Says nothing about time history |
| Lagrangian mechanics | Choose generalised coordinates that build in constraints | Pendulum in one angle | Friction and non-holonomic constraints need care |
| Hamiltonian mechanics | Work in phase space; use canonical transformations | Action-angle variables for integrable motion | Most systems are not integrable |
| Symmetry and conservation | [Noether's theorem](https://math.osu.edu/sites/math.osu.edu/files/Noether_Theorem.pdf): each continuous symmetry of the action gives a conserved quantity | Time, space and rotation invariance give energy, momentum and angular momentum | Needs a variational formulation |
| Dimensional analysis | Fix the form of a law from units | Blast radius R ∝ (Et²/ρ)^(1/5) | Cannot supply dimensionless constants |
| Special relativity | Use invariants and four-vectors | Threshold energy from the invariant mass | Frame-dependent details still need components |
| General relativity | Geometry and covariance | Symmetry reduces the field equations to the Schwarzschild solution | Generic cases require numerics |
| Thermodynamics | State functions and reversible paths | Entropy change computed on any convenient reversible path | Equilibrium theory |
| Statistical mechanics | One partition function yields all thermodynamic averages | Two-level system, ideal gas | Computing it is often the hard part |
| Quantum mechanics | Operator algebra | Ladder operators; hydrogen from [SO(4) symmetry](https://arxiv.org/pdf/quant-ph/0212010) | Special to symmetric potentials |
| Wave mechanics | Travelling-wave or normal-mode representation | u = f(x − ct) + g(x + ct) | Dispersion and variable media break the first |

Two warnings from the history of the subject.

- **An elegant exact solution need not have had an elegant birth.** Onsager's 1944 solution of the two-dimensional Ising model used a new algebra, and Kaufman simplified it with spinors. C. N. Yang called his own 1952 derivation of the magnetisation, M = (1 − k²)^(1/8), "full of local, tactical tricks" ([history](https://ar5iv.arxiv.org/html/1103.3347)). The result is compact; the route was not.
- **Beauty is not evidence.** Dirac ranked beauty above fit with experiment. Einstein, by contrast, wrote that he followed Boltzmann's precept that "matters of elegance ought to be left to the tailor and to the cobbler", speaking of clarity of exposition ([preface to *Relativity*](https://www.marxists.org/reference/archive/einstein/works/1910s/relative/preface.htm)).

## Preconditions of shortcuts and theorems (section 3)

For each shortcut: the condition, and what goes wrong without it. Verify the condition **in the text of the answer** (a clause is enough), not silently.

- **Noether and conservation laws.** Energy conservation needs no explicit time dependence; angular momentum needs rotational invariance; canonical vs kinetic momentum differ in a magnetic field.
- **Variational principles.** Stationary points are candidates, not necessarily minima (case 6.6).
- **Perturbation expansions.** The small parameter must be dimensionless; state the order kept and the neglected scale.
- **Quantum mechanics.** Operators and their domains, ordering in commutators, normalisation, Hermiticity; $[x,p]=i\hbar$ fixes conventions for $p=-i\hbar\,d/dx$.
- **Delta functions and formal manipulation (D5).** Accepted in physics when standard; mark where a distributional or limiting argument is being used if the audience is mathematical.
- **Symmetry and group arguments.** State the group and how the quantity transforms.

## Worked cases (section 6)

### 6.6 The brachistochrone

**Problem.** A bead starts at rest and slides without friction in uniform gravity between two points. Find the curve of least time, with y measured downward.

**Method A, Johann Bernoulli's optical analogy.** Treat the path as a light ray in layers where the speed is v = √(2gy). Snell's law holds in each layer, so sin θ / v is constant, θ measured from the vertical. Since sin θ = 1/√(1 + y′²):

```latex
y\,(1+y'^2)=2a\;\Rightarrow\; x=a(\phi-\sin\phi),\quad y=a(1-\cos\phi)
```

**Method B, calculus of variations.** The integrand does not depend on x, so the Beltrami identity applies:

```latex
F=\sqrt{\frac{1+y'^2}{2gy}},\qquad F-y'\frac{\partial F}{\partial y'}=\frac{1}{\sqrt{2gy\,(1+y'^2)}}=\text{const}
```

This is the same differential equation, hence the same cycloid.

**Verdict.** A is the more surprising and vivid: mechanics is solved by optics. B is systematic and handles other functionals. Strictly, both find a candidate; proving it is the minimum needs a further argument.

**History and source:** Bernoulli posed the problem in 1696 and used thin strips with Fermat's principle. He remarked on the "unexpected identity" of this curve with Huygens' tautochrone ([MacTutor](https://mathshistory.st-andrews.ac.uk/HistTopics/Brachistochrone.html)).

### 6.7 Spectrum of the harmonic oscillator

**Problem.** Find the energies of H = p²/2m + mω²x²/2 for normalisable states.

**Method A, series.** With ξ = x√(mω/ħ), ψ = h(ξ) exp(−ξ²/2) and K = 2E/ħω:

```latex
h''-2\xi h'+(K-1)h=0,\qquad a_{j+2}=\frac{2j+1-K}{(j+1)(j+2)}\,a_j
```

The series must terminate to be normalisable, so K = 2n + 1.

**Method B, ladder operators.** Factor H = ħω(a†a + 1/2) with \[a, a†\] = 1. The operator a lowers the number a†a by one. That number cannot be negative, so lowering must end at a state with a|0⟩ = 0. Hence E = ħω(n + 1/2).

**Verdict.** B explains the equal spacing and carries over to field quantisation. A needs no insight and gives wave functions directly, and its method applies to potentials with no ladder structure.

**Source:** [Tong, *Quantum Mechanics*](https://www.damtp.cam.ac.uk/user/tong/qm/qm.pdf) for the series method; the ladder argument is standard.

### 6.8 The inverse-square orbit

**Problem.** Show that orbits under F = −k r̂/r² are conic sections.

**Method A, Binet equation.** With u = 1/r and angular momentum L:

```latex
u''(\theta)+u=\frac{mk}{L^2}\;\Rightarrow\; r=\frac{L^2/mk}{1+e\cos\theta}
```

**Method B, a hidden conserved vector.** Let A = p × L − mk r̂. Since dp/dt × L = mk dr̂/dt, A is constant. Now dot with r:

```latex
Ar\cos\theta=L^2-mkr\;\Rightarrow\; r=\frac{L^2}{mk+A\cos\theta}
```

**Verdict.** B needs no differential equation and shows why the ellipse does not precess. Its weakness is that A must be known or motivated. A adapts to perturbed force laws. The same vector underlies Pauli's [algebraic hydrogen spectrum](https://arxiv.org/pdf/quant-ph/0212010), whose author calls the approach elegant.
