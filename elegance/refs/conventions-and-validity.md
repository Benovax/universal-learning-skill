# Conventions, preconditions and validity checks

**Status of this file.** It is the Elegance author's synthesis of standard textbook practice, written to make the two research reports operational (the Humanization Standard's categories C3, C5, C7 and D1–D5, and the elegance report's "hidden conditions" warning in 7.5). It is not drawn from a retrieved source unless a link appears. Everything here is well established, but when the user follows a particular textbook, that book's convention wins; state the convention you use.

## Contents
1. Why this file exists
2. Conventions that change formulas (state once, then keep)
3. Preconditions of shortcuts and theorems, by area (kept with the field, see below)
4. Physical-validity checks
5. Verifying with code

---

## 1. Why this file exists

Elegant methods are elegant because they lean on a structure: a symmetry, a uniqueness theorem, linearity, an interchange of limits. The structure is only present under conditions, and an answer that ignores the condition is the most common way a beautiful solution goes wrong. Conventions, meanwhile, are the second way: two correct sources disagree by a sign or a factor of $4\pi$ because they chose different conventions. Before using a method, read the precondition row for it; before writing a formula, know which convention it presumes.

## 2. Conventions that change formulas

| Area | Convention choice | What changes | Rule |
| --- | --- | --- | --- |
| Electromagnetism | SI vs Gaussian (vs Heaviside–Lorentz) | $\mathbf F=\frac{q_1q_2}{4\pi\varepsilon_0 r^2}\hat r$ (SI) vs $\frac{q_1q_2}{r^2}\hat r$ (Gaussian); Gauss: $\oint\mathbf E\cdot d\mathbf a=Q/\varepsilon_0$ vs $4\pi Q$; $c$ appears in different places | Use SI unless the user's text is Gaussian; never mix the two inside one derivation |
| Phasors | Physics $e^{-i\omega t}$ vs engineering $e^{j\omega t}$ | Inductor impedance $-i\omega L$ vs $j\omega L$; capacitor $i/(\omega C)$ vs $1/(j\omega C)$; sign of reactance and of phase | Say which, and use $j$ for engineering, $i$ for physics |
| Phasor amplitude | Peak vs RMS | $P=\tfrac12 V_mI_m\cos\theta$ with peak values, $V_{\rm rms}I_{\rm rms}\cos\theta$ with RMS | State the amplitude convention when quoting power |
| Circuits | Passive sign convention | Current enters the positive terminal; $p=vi$ is power absorbed. Sources then deliver when $p<0$ | Mark the polarity and current arrows in words before writing KVL/KCL |
| Laplace transform | Unilateral with $0^-$ vs $0^+$ initial conditions | Impulses at $t=0$ and initial-value problems | Say $0^-$ for circuits with switching and impulses |
| Fourier transform | Placement of $2\pi$, sign in the exponent | Transform tables, Parseval's constants, the Gaussian pair | State the pair $\hat f(\omega)=\int f e^{\mp i\omega t}dt$ with the inverse |
| Green's functions | $LG=\delta$ vs $LG=-\delta$ | Overall sign; for Poisson, $\nabla^2G=-\delta$ gives $G=\frac1{4\pi|\mathbf r-\mathbf r'|}$ | State the equation $G$ satisfies |
| Inner products | Antilinear in first vs second slot (D1) | $\langle\alpha u,v\rangle=\bar\alpha\langle u,v\rangle$ (physics, linear in the second) vs $\alpha\langle u,v\rangle$ | Declare once; do not mix |
| Relativity | Metric signature $(+,-,-,-)$ vs $(-,+,+,+)$; natural units $c=\hbar=1$ | Signs in $p^\mu p_\mu=\pm m^2$; hidden constants | Declare; restore units in the final numeric answer |
| Thermodynamics | Sign of work | $dU=\delta Q-\delta W$ (work done by system) vs $dU=\delta Q+\delta W$ (work done on system) | Declare |
| Mathematics | $\mathbb N$ with or without 0; $\log$ base; $\arg$ range | Index ranges, base cases | Declare when it matters |

## 3. Preconditions of shortcuts and theorems, by area

The preconditions live next to the field they belong to, so that only the relevant ones are opened:

- Electromagnetism: the Electrodynamics module's `Capability-Elegance.md` (section "Technique Preconditions").
- Circuits, classical and modern physics, ODE and PDE, algebra and linear algebra, calculus and vector calculus, other fields: the matching file in `elegance/domains/` (section "Preconditions of shortcuts and theorems").
- A field with its own module: the module's `Capability-Elegance.md` takes precedence over the domain file.

For each shortcut: the condition, and what goes wrong without it. Verify the condition **in the text of the answer** (a clause is enough), not silently. If no file covers the shortcut you are about to use, state its conditions yourself and check them before relying on it.

## 4. Physical-validity checks

Run the ones that apply and use the one or two that support the result when writing up (this is what replaces the generic "the result is physically reasonable").

1. **Dimensions and units** of every equation, before and after manipulation (pendulum: $T=2\pi\sqrt{L/g}$, not $\sqrt{g/L}$).
2. **Signs and directions**: force attractive or repulsive, current direction, induced charge opposite to the source, energy lowered by binding.
3. **Limits**: parameters to $0$ and $\infty$, far field (point-charge $1/r^2$, dipole $1/r^3$), small amplitude, large load, DC and high frequency.
4. **Special cases** with a known answer (uniform case, one element removed, spherical symmetry restored).
5. **Symmetry**: does the answer respect the symmetry of the data?
6. **Conservation and balance**: charge, energy, power (Tellegen), flux, probability.
7. **Boundary and initial conditions** actually satisfied by the final expression, not only assumed.
8. **Order of magnitude** and plausibility against a rough estimate.
9. **Monotonicity and positivity** where the physics demands it (resistance, energy density, variance).
10. **Numerical spot check**: substitute numbers, or integrate/solve numerically (section 5).

## 5. Verifying with code

When a code tool is available, use it as an independent check, not as a substitute for the reasoning. Typical uses: symbolic simplification and series with SymPy; confirm an ODE solution by substituting it back and checking the residual; check a circuit by solving the nodal equations numerically; compare a closed form with numerical quadrature; spot-test an identity at random points; confirm a determinant or eigenvalue identity on random matrices. Report what was checked ("verified numerically at several values") rather than pasting scripts, unless the user wants them. If no code tool exists, do the special-case and limit checks by hand. Do not claim a numerical check you did not run.
