# Elegance domain notes: Algebra, linear algebra and number theory

> Used only when `/config:elegance:on` is active, the reply solves, derives, checks, proves or compares in this field, and the active module has no `Capability-Elegance.md` for it. This file holds the field's elegance notes, the preconditions of its shortcuts, and its worked cases. It is also the seed that DMS uses to write a module's `Capability-Elegance.md` for the same field. Correctness, the reference and the mode's structure outrank everything here (`core/elegance-config.md`). Original section numbers (4.x, 6.x) are kept.

> **Origin.** Part of the Elegance reference set, adapted from two research reports (*Elegant solutions in mathematics, physics and engineering* and *Mathematical Humanization Standard*, Dec 2026). Original section numbers are kept so cross-references still work. Statements with a link report what the linked source says; passages marked **Assessment**, and all evaluative verdicts, are the report author's own analysis, not established consensus. Derivations without a link are standard mathematics written out for the reports.

## Elegance notes (4.5): Algebra and linear algebra

| Approach | Example | What the structure buys |
| --- | --- | --- |
| Identities and factorisation | a⁴ + 4b⁴ = (a² + 2b² + 2ab)(a² + 2b² − 2ab) | A hidden difference of squares appears |
| Substitution | x + 1/x = t for palindromic polynomials | The degree is halved |
| Inequalities | Cauchy-Schwarz from the non-negativity of ‖a − tb‖² | One geometric fact covers sums and integrals |
| Groups, rings, fields | Impossibility of trisecting a general angle by ruler and compass | Field degrees turn geometry into divisibility |
| Basis choice and diagonalisation | Matrix powers, coupled oscillators | Independent scalar problems |
| Rank and nullity | A square linear map is injective exactly when surjective | Counting dimensions replaces solving |
| Invariants | Trace, determinant, parity, colouring | Impossibility proofs without search |
| Geometric interpretation | Least squares as orthogonal projection | The normal equations become one picture |

Diagonalisation is not universal: defective matrices need Jordan form, and nearly defective ones are numerically delicate. Axler's [determinant-free development](https://sites.math.rutgers.edu/~zeilberg/akherim/axler1995.pdf) shows that the choice of foundation changes which proofs feel natural; he argues it gives simpler, clearer proofs with more insight.

## Preconditions of shortcuts and theorems (section 3)

For each shortcut: the condition, and what goes wrong without it. Verify the condition **in the text of the answer** (a clause is enough), not silently.

- **Field and characteristic.** "Divide by 2" fails in characteristic 2; "every operator has an eigenvalue" needs a finite-dimensional space over an algebraically closed field (e.g. $\mathbb C$); a real rotation by $90^\circ$ has none. Diagonalizability depends on the field.
- **Determinant identities.** $\det(AB)=\det A\det B$ for square matrices of the same size. For rectangular $A$ ($n\times m$) and $B$ ($m\times n$), use $\det(I_n+AB)=\det(I_m+BA)$ and its proof by block factorization, not a product rule.
- **Spectral theorem.** Real symmetric (or Hermitian/normal over $\mathbb C$); for non-normal matrices eigenvectors need not be orthogonal or even a basis.
- **Matrix manipulations.** Not commutative: $(A+B)^2\neq A^2+2AB+B^2$ in general; $(AB)^T=B^TA^T$; $(AB)^{-1}=B^{-1}A^{-1}$.
- **Inequalities.** Multiplying by a negative flips the direction; squaring preserves it only for nonnegative sides; AM–GM needs nonnegative terms; $\sqrt{x^2}=|x|$. After squaring an equation, check for extraneous roots.
- **Induction.** State the base case and the exact induction hypothesis; strong vs ordinary induction.
- **Dividing by an expression.** Record when it can vanish.

## Worked cases (section 6)

### 6.12 Every operator has an eigenvalue

**Problem.** T is a linear operator on a complex vector space V of dimension n ≥ 1.

**Method A, determinant.** det(T − λI) is a degree-n polynomial in λ. It has a complex root, and there T − λI is singular.

**Method B, [Axler](https://sites.math.rutgers.edu/~zeilberg/akherim/axler1995.pdf).** For v ≠ 0 the n + 1 vectors v, Tv, …, Tⁿv are dependent. Factor the dependence as a polynomial in T:

```latex
c\,(T-r_1I)(T-r_2I)\cdots(T-r_mI)\,v=0,\quad c\neq0,\;m\ge1
```

So some factor is not injective, and that root is an eigenvalue.

**Verdict.** Axler argues that B is simpler, clearer and more insightful. Both rest on the fundamental theorem of algebra. A is immediate once determinants have been built properly, and supplies the characteristic polynomial for computation by hand. A [published reply](https://arxiv.org/pdf/2307.01912), *Yay for Determinants!*, shows the preference is contested; its title was seen in search, its argument was not reviewed here.

### 6.13 Fibonacci numbers

**Problem.** F₀ = 0, F₁ = 1, Fₙ₊₁ = Fₙ + Fₙ₋₁. Find Fₙ.

**Method A, diagonalisation.** The matrix \[\[1,1\],\[1,0\]\] has eigenvalues φ and ψ, the roots of x² = x + 1. Fitting the two initial values gives

```latex
F_n=\frac{\varphi^n-\psi^n}{\sqrt5}
```

**Method B, generating function.** Let G(x) = Σ Fₙxⁿ. The recurrence gives (1 − x − x²)G = x. Partial fractions yield the same formula.

**Method C, induction.** Check n = 0 and 1, then use φ² = φ + 1 and ψ² = ψ + 1.

**Verdict.** A explains where φ comes from. B extends to counting problems. C is the shortest proof and the least informative, since the formula must already be known. For large exact Fₙ, repeated squaring of the integer matrix is better than the irrational formula.

### 6.14 A prime p ≡ 1 (mod 4) is a sum of two squares

**Method A, Zagier's involutions.** On the finite set S = {(x, y, z) ∈ ℕ³ : x² + 4yz = p}, a three-case involution has exactly one fixed point, so |S| is odd. Hence (x, y, z) → (x, z, y) also has a fixed point, where y = z and p = x² + (2y)² ([proof and commentary](https://users.cecs.anu.edu.au/~fabian.muehlboeck/papers/zagier.pdf)). The three cases are x < y − z, y − z < x < 2y and x > 2y, mapping to (x+2z, z, y−x−z), (2y−x, y, x−y+z) and (x−2y, x−y+z, y).

**Method B, Gaussian integers.** Let m = (p − 1)/2. Wilson's theorem gives (m!)² ≡ −1 (mod p). So p divides (m! + i)(m! − i) but neither factor. Since ℤ\[i\] has unique factorisation, p is not prime there: p = αβ with neither a unit. Norms give p² = N(α)N(β), so N(α) = a² + b² = p.

**Verdict.** A is astonishingly short and elementary, but its first map appears unmotivated; the cited commentary presents a geometric "windmill" picture that restores motivation. B uses more theory and explains how primes split. This is the clearest case that short and explanatory are different.
