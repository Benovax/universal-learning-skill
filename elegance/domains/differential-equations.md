# Elegance domain notes: Differential equations

> Used only when `/config:elegance:on` is active, the reply solves, derives, checks, proves or compares in this field, and the active module has no `Capability-Elegance.md` for it. This file holds the field's elegance notes, the preconditions of its shortcuts, and its worked cases. It is also the seed that DMS uses to write a module's `Capability-Elegance.md` for the same field. Correctness, the reference and the mode's structure outrank everything here (`core/elegance-config.md`). Original section numbers (4.x, 6.x) are kept.

> **Origin.** Part of the Elegance reference set, adapted from two research reports (*Elegant solutions in mathematics, physics and engineering* and *Mathematical Humanization Standard*, Dec 2026). Original section numbers are kept so cross-references still work. Statements with a link report what the linked source says; passages marked **Assessment**, and all evaluative verdicts, are the report author's own analysis, not established consensus. Derivations without a link are standard mathematics written out for the reports.

## Elegance notes (4.4): Differential equations

| Approach | When it is elegant | When it is not |
| --- | --- | --- |
| Integrating factor, exact equation | The factor or potential has a geometric or physical meaning | Found by pattern-hunting with no interpretation |
| Separation of variables and eigenfunction expansion | The domain and operator share the symmetry of the coordinates | Irregular domain; slowly converging series |
| Fourier and Laplace transforms | Differentiation becomes multiplication | Nonlinear or variable-coefficient problems |
| Green's functions | One response function solves all forcings of a linear problem | The response function is unknown |
| Characteristics | A PDE reduces to ODEs along natural curves | Characteristics cross and shocks form |
| Symmetry (Lie) methods | A reduction of order follows from an invariance, replacing guesses | No useful symmetry exists |
| Linearising substitution | Riccati or Cole-Hopf turns a nonlinear equation into a linear one | Works for special equations only |
| Phase plane, Lyapunov functions | Long-term behaviour is settled without solving | No numbers; a Lyapunov function can be hard to find |
| Energy and maximum-principle arguments | Uniqueness or bounds in a few lines | Gives no formula |

Rota's [*Ten lessons*](https://www.ime.unicamp.br/~rmiranda/wp-content/uploads/2024/03/rota-ode-1.pdf) is a sharp critique of the first row. He calls textbook integrating factors "a joke", proposes a geometric reading through vector fields, and insists that changes of variables are "a coherent theory", not a trick.

## Preconditions of shortcuts and theorems (section 3)

For each shortcut: the condition, and what goes wrong without it. Verify the condition **in the text of the answer** (a clause is enough), not silently.

- **Separation of variables for ODEs.** Dividing by $f(y)$ loses constant solutions $y\equiv y_0$ with $f(y_0)=0$. State whether they matter.
- **Existence interval.** Nonlinear ODEs can blow up in finite time or leave the domain; report the maximal interval. Example: $y'=y-y^2$, $y(0)=2$ gives $y=\dfrac{1}{1-\tfrac12e^{-t}}$, defined for $t>-\ln2$.
- **Uniqueness.** Picard–Lindelöf needs Lipschitz dependence on $y$. $y'=\sqrt{|y|}$, $y(0)=0$ has multiple solutions.
- **Linear constant-coefficient ODEs.** Resonance (forcing matches a homogeneous solution) needs a factor of $t$; do the check before assuming the trial form. Fit the initial conditions *after* adding the particular solution.
- **Variation of parameters.** Needs a nonzero Wronskian.
- **Separation of variables for PDEs.** Needs a separable domain and boundary conditions, orthogonality and completeness of the eigenfunctions; term-by-term differentiation needs uniform convergence. Check compatibility of initial and boundary data.
- **Method of characteristics.** Valid until characteristics cross (shock formation); do not quote the smooth solution past that time.
- **Transform methods.** Say which transform pair, the strip or region of convergence, and whether initial conditions at $0^-$ or $0^+$ are used.

## Worked cases (section 6)

### 6.11 Burgers' equation

**Problem.** Solve u\_t + u u\_x = ν u\_xx with u(x, 0) = u₀(x), ν > 0.

**Method A, direct numerics.** Discretise and time-step, resolving layers whose width shrinks with ν.

**Method B, Cole-Hopf.** Put u = −2ν φ\_x/φ. The equation reduces to φ\_t = ν φ\_xx, which the heat kernel solves:

```latex
u(x,t)=\frac{\int \frac{x-y}{t}\,e^{-\Phi/2\nu}\,dy}{\int e^{-\Phi/2\nu}\,dy},\qquad \Phi=\int_0^y u_0(z)\,dz+\frac{(x-y)^2}{2t}
```

**Verdict.** B is exact and its ν → 0 limit explains how shocks are selected. [Course notes](https://math.nyu.edu/~tabak/PDEs/The_Burgers-Equation.pdf) call the transformation "magical". It does not extend to most nonlinear equations, where A remains the tool.

### 6.19 Why predator and prey numbers cycle

**Problem.** x' = x(a − by), y' = y(−c + dx), with positive constants and x, y > 0. Show that solutions away from equilibrium are periodic.

**Method A, numerical integration.** Step forward from chosen initial values and plot. The loops appear to close, but only for the cases run and up to discretisation error.

**Method B, a conserved quantity.** Dividing the two equations separates the variables and gives

```latex
H(x,y)=dx-c\ln x+by-a\ln y,\qquad \dot H=(dx-c)(a-by)+(by-a)(dx-c)=0
```

H is strictly convex with one minimum at (c/d, a/b). Its other level sets are therefore closed curves containing no equilibrium, so each orbit goes round its curve periodically. Integrating x'/x = a − by over one period also shows that the average of y is a/b; similarly the average of x is c/d.

**Verdict.** B proves the behaviour for every initial state and explains it. A gives the time course and period, and still works when added terms destroy H.
