# Elegance domain notes: Calculus, vector calculus and engineering mathematics

> Used only when `/config:elegance:on` is active, the reply solves, derives, checks, proves or compares in this field, and the active module has no `Capability-Elegance.md` for it. This file holds the field's elegance notes, the preconditions of its shortcuts, and its worked cases. It is also the seed that DMS uses to write a module's `Capability-Elegance.md` for the same field. Correctness, the reference and the mode's structure outrank everything here (`core/elegance-config.md`). Original section numbers (4.x, 6.x) are kept.

> **Origin.** Part of the Elegance reference set, adapted from two research reports (*Elegant solutions in mathematics, physics and engineering* and *Mathematical Humanization Standard*, Dec 2026). Original section numbers are kept so cross-references still work. Statements with a link report what the linked source says; passages marked **Assessment**, and all evaluative verdicts, are the report author's own analysis, not established consensus. Derivations without a link are standard mathematics written out for the reports.

## Elegance notes (4.6): Calculus and engineering mathematics

| Approach | Elegant use | Caveat |
| --- | --- | --- |
| Coordinates and Jacobians | Polar coordinates for the Gaussian integral | The limits and Jacobian must be handled correctly |
| Vector calculus and integral theorems | Turn a volume integral into a boundary integral | Singularities and topology matter |
| Fourier series and transforms | Filtering and convolution become multiplication | Convergence; Gibbs phenomenon |
| Residue theory | A real integral from a few local numbers | Needs a suitable contour and decay |
| Differentiation under the integral sign | Embed one integral in a solvable family | The interchange needs justification |
| Optimisation and duality | A dual point certifies optimality | Duality gap in non-convex problems |
| Variational methods | One scalar functional encodes the equations | Stationary need not mean minimum |
| Tensor calculus | Coordinate-free laws | Index manipulation can bury meaning |
| Special functions | A named function packages a whole solution | A name is not an explanation |
| Numerical methods | Algorithms that respect structure | See below |

Gauss quadrature is a case where elegance and practical advantage part ways. Trefethen calls it "a beautiful and powerful idea", yet finds that the simpler Clenshaw-Curtis rule is [about equally accurate for most integrands](https://www.sci.utah.edu/~beiwang/teaching/cs6210-fall-2016/CC.pdf), despite Gauss's apparent factor-of-two advantage.

## Preconditions of shortcuts and theorems (section 3)

For each shortcut: the condition, and what goes wrong without it. Verify the condition **in the text of the answer** (a clause is enough), not silently.

- **Interchanging limit, sum, integral or derivative.** Needs a theorem: monotone or dominated convergence for $\sum$ with $\int$ and limits with $\int$; Fubini (absolute integrability) or Tonelli (nonnegative) for iterated integrals; for differentiating under the integral, an integrable bound on the derivative, uniform in the parameter. Example: $\frac{d}{db}\int_0^\infty e^{-x^2}\cos 2bx\,dx$ is justified by the bound $|2x e^{-x^2}\sin 2bx|\le 2xe^{-x^2}$, which is integrable.
- **Change of variables.** The map must be injective (almost everywhere) and the Jacobian enters as an **absolute value**; polar coordinates degenerate at the origin; spherical-coordinate Jacobian $r^2\sin\theta$ needs $\theta\in[0,\pi]$.
- **Improper integrals and principal values.** Conditional convergence is not absolute convergence; principal value is a choice that must be named.
- **Contour integration.** Closed contour, arcs that vanish (Jordan's lemma for $e^{iaz}$ with $a>0$ in the upper half-plane; estimate the arc otherwise), poles on the contour (indent or take a principal value), branch cuts chosen and respected. Example: $\int_{-\infty}^\infty\frac{\cos x}{1+x^2}dx=\pi/e$ from the residue at $z=i$ of $e^{iz}/(1+z^2)$, taking the real part.
- **Conservative fields.** Zero curl implies a potential only on a simply connected domain: $\mathbf F=\dfrac{(-y,x)}{x^2+y^2}$ has zero curl away from the origin and nonzero circulation around it.
- **Stokes and divergence theorems.** Orientation (right-hand rule, outward normal), regularity of the surface, no singularities inside unless included.
- **Series.** Radius of convergence; L'Hôpital needs the indeterminate form and an existing limit of the quotient of derivatives.
- **Transcendental functions** take dimensionless arguments.
- **Numerics.** Catastrophic cancellation (quadratic formula, case 7.2), conditioning and stability; do not quote more digits than the data justify.
- **Linearisation.** Valid for small deviations about the operating point; say how small.

## Worked cases (section 6)

### 6.9 The Gaussian integral

**Problem.** Evaluate G = ∫₀^∞ exp(−x²) dx.

**Method A, polar coordinates.** G² is an integral over a quarter plane:

```latex
G^2=\int_0^{\pi/2}\!\int_0^\infty e^{-r^2}r\,dr\,d\theta=\frac{\pi}{4}
```

**Method B, a parameter.** Define

```latex
f(t)=\left(\int_0^t e^{-x^2}dx\right)^{\!2},\qquad g(t)=\int_0^1\frac{e^{-t^2(1+x^2)}}{1+x^2}\,dx
```

Differentiation gives f′ + g′ = 0. So f + g = g(0) = π/4, and g → 0 as t → ∞. Both methods give G = √π/2.

**Verdict.** A uses rotational symmetry and is the more transparent. B avoids two-dimensional change of variables but its choice of g looks pulled from a hat.

**Source:** [Conrad, *Differentiating under the integral sign*](https://kconrad.math.uconn.edu/blurbs/analysis/diffunderint.pdf) gives a parameter proof of the same integral.

### 6.10 A Fourier-type integral

**Problem.** Evaluate J = ∫ cos x / (1 + x²) dx over the real line.

**Method A, residues.** Integrate exp(iz)/(1 + z²) over a large upper half circle. The arc vanishes and only z = i lies inside: J = 2πi · e^(−1)/(2i) = π/e.

**Method B, known transform pair.** The transform of exp(−|t|) is 2/(1 + k²). Invert it and set t = 1:

```latex
e^{-|t|}=\frac{1}{\pi}\int_{-\infty}^{\infty}\frac{\cos kt}{1+k^2}\,dk\;\Rightarrow\; J=\frac{\pi}{e}
```

**Verdict.** B is shorter if the pair is already known: the work has been moved, not removed. A is self-contained and extends to many rational integrands.
