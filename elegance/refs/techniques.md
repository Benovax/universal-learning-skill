# Elegance techniques: twenty ways to find a structure-exploiting method

> **Origin.** Part of the Elegance reference set, adapted from two research reports (*Elegant solutions in mathematics, physics and engineering* and *Mathematical Humanization Standard*, Dec 2026). Original section numbers are kept so cross-references still work. Statements with a link report what the linked source says; passages marked **Assessment**, and all evaluative verdicts, are the report author's own analysis, not established consensus. Derivations without a link are standard mathematics written out for the reports.

Open this file when the structure scan (`elegance/method.md`) suggests a technique that should be applied carefully, or when the problem is in an unfamiliar area. For each technique: what it is, when it helps, where it fails. Field-by-field notes are in `elegance/domains/` and in the active module's `Capability-Elegance.md`.

## 4. Elegance discipline by discipline: how the notes are organised

Each field rewards a different thing: physics rewards symmetry and invariance, circuit engineering rewards answers that expose design dependence, and algebra rewards the right structure. The judgments in these tables are **Assessment** unless linked.

The field notes (4.1 to 4.7) are kept with their field: `elegance/domains/` for circuits, classical and modern physics, differential equations, algebra, calculus and other fields (4.2 to 4.7), and the Electrodynamics module's `Capability-Elegance.md` for electromagnetism (4.1).

## 5. Techniques for finding elegant solutions

Almost every technique below works for one reason: it finds something the problem leaves unchanged, or a description in which its parts separate. None guarantees elegance. A practical loop is to look for symmetry and units first, choose a representation, solve, then check limits and ask what the answer is telling you. The explanations and limits are **Assessment**; the examples are standard results.

### 5.1 Symmetry

- **Why it works:** if data and equations are invariant and the solution is unique, the solution is invariant too.
- **Use for:** fields, networks, integrals, optimisation.
- **Example:** across the body diagonal of a cube of twelve resistors R, current I splits into thirds, then sixths, then thirds. So V = IR(1/3 + 1/6 + 1/3) and the resistance is 5R/6.
- **Limit:** broken symmetry; nonunique or symmetry-breaking solutions.

### 5.2 Dimensional analysis

- **Why it works:** physical laws cannot depend on the choice of units; the Buckingham Pi theorem counts the independent dimensionless groups.
- **Use for:** scaling laws and checks.
- **Example:** a pendulum must have T = √(L/g) f(θ₀); the mass cannot appear.
- **Limit:** f and pure numbers such as 2π remain unknown; a missed variable gives a wrong law.

### 5.3 Conservation laws

- **Why it works:** a first integral lowers the order of the problem.
- **Use for:** before-and-after questions.
- **Example:** a frictionless loop of radius R needs a release height of at least 5R/2, since the top requires v² ≥ gR.
- **Limit:** dissipation; gives no time dependence by itself.

### 5.4 Choosing coordinates

- **Why it works:** coordinates aligned with the structure decouple equations or simplify boundaries.
- **Use for:** coupled oscillators, curved boundaries, central forces.
- **Example:** for two equal masses joined by three equal springs, x₁ + x₂ and x₁ − x₂ oscillate independently with ω² = k/m and 3k/m.
- **Limit:** finding the coordinates may equal solving the problem.

### 5.5 Changing variables

- **Why it works:** an invertible change preserves solutions while changing the equation's form.
- **Use for:** differential equations and integrals.
- **Example:** for y' = y − y², put v = 1/y to get v' = 1 − v, so v = 1 + Ce^(−t).
- **Limit:** the change can lose solutions (here y = 0).

### 5.6 Invariants

- **Why it works:** what every allowed move preserves separates reachable states from unreachable ones.
- **Use for:** impossibility and termination questions.
- **Example:** write 1 to 10, repeatedly replace a and b by |a − b|. The parity of the sum never changes and 55 is odd, so the last number is odd.
- **Limit:** equal invariants do not prove reachability.

### 5.7 Equivalent representations

- **Why it works:** a hard operation in one language can be easy in another.
- **Use for:** trigonometric sums, phasors, signals.
- **Example:** summing e^(ikθ) as a geometric series gives Σ cos kθ (k = 0 to N−1) = cos((N−1)θ/2) sin(Nθ/2) / sin(θ/2), for θ not a multiple of 2π.
- **Limit:** translating back can be costly.

### 5.8 Duality

- **Why it works:** a systematic exchange of roles maps theorems to theorems.
- **Use for:** circuits, projective geometry, optimisation.
- **Example:** a series RLC circuit has damping R/(2L). Swapping R with conductance G and L with C gives 1/(2RC) for the parallel circuit at once.
- **Limit:** needs an exact dual; nonplanar networks have no planar dual.

### 5.9 Recognising hidden structure

- **Why it works:** known structures bring their theorems with them.
- **Use for:** recursions, counting, networks.
- **Example:** powers of the matrix \[\[1,1\],\[1,0\]\] hold Fibonacci numbers. Taking determinants gives Fₙ₊₁Fₙ₋₁ − Fₙ² = (−1)ⁿ.
- **Limit:** a superficial resemblance can mislead.

### 5.10 Strategic factorisation

- **Why it works:** factors split one hard condition into easier ones.
- **Use for:** polynomials, operators.
- **Example:** u\_tt − c²u\_xx = (∂\_t − c∂\_x)(∂\_t + c∂\_x)u, which leads to two travelling waves.
- **Limit:** variable coefficients usually stop the factors commuting.

### 5.11 Auxiliary variables

- **Why it works:** a larger family can obey a simpler equation than its one member.
- **Use for:** parameter integrals, generating functions.
- **Example:** let I(a) = ∫₀¹ (x^a − 1)/ln x dx. Then I'(a) = 1/(a + 1) and I(0) = 0, so I(a) = ln(a + 1) for a > −1.
- **Limit:** choosing the parameter is an art; exchanging limits needs proof.

### 5.12 Limiting cases

- **Why it works:** a correct formula must reduce to what is already known.
- **Use for:** checking and guessing forms.
- **Example:** an ideal Atwood machine has a = (m₁ − m₂)g/(m₁ + m₂): zero for equal masses, g when m₂ vanishes.
- **Limit:** passing checks does not prove the formula.

### 5.13 Linearity and superposition

- **Why it works:** solutions of a linear problem add.
- **Use for:** fields, circuits, linear differential equations.
- **Example:** a spherical cavity in a uniformly charged sphere is a full sphere plus a negative one. The field in the cavity is uniform, ρd/(3ε₀), where d joins the centres.
- **Limit:** nonlinear systems; power and energy do not superpose.

### 5.14 Operator methods

- **Why it works:** linear differential operators obey an algebra.
- **Use for:** constant-coefficient equations, quantum ladders.
- **Example:** (D − 1)(D − 2)y = e^(3t) has the particular solution e^(3t)/((3−1)(3−2)) = e^(3t)/2.
- **Limit:** resonance and domains need separate care.

### 5.15 Transforming into an easier equivalent problem

- **Why it works:** a bijection preserves the answer.
- **Use for:** geometry, images, combinatorics.
- **Example:** for the shortest path from A to a line and on to B, reflect B in the line. The path becomes a straight segment.
- **Limit:** equivalence must be proved in both directions.

### 5.16 Geometric interpretation

- **Why it works:** distance, angle and projection carry ready-made theorems.
- **Use for:** least squares, inequalities, optimisation.
- **Example:** the minimum of x² + y² + z² on ax + by + cz = d is the squared distance to the plane, d²/(a² + b² + c²).
- **Limit:** pictures in low dimensions can mislead in high ones.

### 5.17 Choosing the governing principle

- **Why it works:** equivalent laws expose different unknowns.
- **Use for:** mechanics, electromagnetism, thermodynamics.
- **Example:** at constant voltage the force on a capacitor's movable part is F = (V²/2) dC/dx, with no fringing-field integration of forces.
- **Limit:** the principle's conditions matter; at constant charge the bookkeeping differs.

### 5.18 Reducing to a known theorem

- **Why it works:** proved results absorb the hard work.
- **Use for:** bounds, extrema, existence.
- **Example:** by Cauchy-Schwarz, 3x + 4y ≤ 5 on the unit circle, with equality at (3/5, 4/5).
- **Limit:** a heavy theorem can hide the reason.

### 5.19 Variational principles

- **Why it works:** many equilibria and motions make one scalar stationary.
- **Use for:** mechanics, fields, approximation.
- **Example:** minimising I₁²R₁ + (I − I₁)²R₂ gives the current divider, I₁ = IR₂/(R₁ + R₂).
- **Limit:** not every system has a variational form; stationary is not always minimal.

### 5.20 Integral or differential form

- **Why it works:** integral forms exploit global symmetry; differential forms handle local variation.
- **Use for:** conservation and field laws.
- **Example:** inside a uniformly charged sphere the integral Gauss law gives E = ρr/(3ε₀) immediately.
- **Limit:** without symmetry, the differential form with boundary conditions is needed.
