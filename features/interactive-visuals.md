# Inline Static & Interactive Visualizations (Tiers A & B Only)

Load this file **only** when the active Imaging configuration is Tier A or Tier B, as resolved by `core/imaging-config.md` and `features/visual-routing.md`. Tier A permits pedagogically justified interaction; Tier B is static-only. Do not independently reassess environment capability per visual type.

---

## 1. Core Principle: Static by Default, Interactive Only When Justified

> Make a visual interactive **only** when user interaction directly clarifies a dependence, geometric relation, direction, distribution, boundary behavior, process over time, or parameter sensitivity better than a static figure can. Interactivity is never decorative.

### Pedagogical Justification Guide

| Visual Type | Static Usually Sufficient When... | Interactive Justified (Tier A) When... |
|---|---|---|
| **Geometry & coordinates** | Showing a fixed construction, frame, transformation, or relation. | Varying an angle, length, or component to see how projections, magnitudes, or frame dependence change. |
| **Functions & plots** | Showing one fixed curve, key points, or a labeled shape. | Varying a parameter to see how the curve, its extrema, or its asymptotic behavior changes, when the underlying model is defined. |
| **Directed quantities** | Showing fixed vectors and their relation. | Changing magnitudes or directions to explore superposition, decomposition, or resultant behavior. |
| **Distributions & fields** | Showing a fixed configuration or pattern at chosen points. | Moving a source or a probe point, or changing a value, under clearly stated assumptions. |
| **Networks, structures & flows** | Showing a fixed layout, connection pattern, or stage sequence. | Changing a component value or a connection to see how the behavior of the whole changes, when the model is actually defined. |
| **Time-dependent processes** | Showing selected snapshots. | Stepping or animating through time, or varying a rate or phase, to expose the relationship among the quantities. |
| **Boundaries & limiting cases** | Showing one fixed regime. | Varying a stated boundary value or approximation regime to inspect how the solution changes, only when the solution model is defined. |

If a module is active, its Visual Guidance may add domain-specific cases to this table.

---

## 2. Reference Fidelity Rules (Case 1 — Reference Figures)

When reproducing a verified reference figure in Tier A or Tier B:
1. Display the verified locator clearly alongside the visual: the printed page, and the figure number only when verified in the reference.
2. **Default to a clean static reproduction.** Upgrade to interactive only when the active tier is A **and** interactivity meaningfully deepens understanding of that specific figure.
3. **Preserve accuracy strictly.** Do not alter object positions, signs, directions, orientations, labels, axes, units, regions, or the reference's assumptions.

---

## 3. Original Teaching Visuals (Case 2 — Assistant-Conceptualized)

1. Label the visual explicitly as an **original teaching illustration**. When it adapts a reference's treatment, keep the verified citation for the underlying theory.
2. Make all arrows, axes, signs, labels, orientations, units, scales, and legends legible and consistent with the accompanying explanation.
3. For **Tier B**, do not promise clickable controls or emit broken interactive controls. Deliver a crisp, self-contained static visual.
4. Do not imply that a rendered plot is a numerical solution unless the calculation was actually performed. Label a qualitative sketch as qualitative (Invariant 6).
5. If rendering fails or hurts the readability of a complex diagram, fall back transparently to `features/visual-fallback.md` for that output only.
