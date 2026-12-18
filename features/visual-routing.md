# Visual Routing (Reference Figures vs. Original Illustrations)

Load this file only when a response needs a figure, diagram, graph, geometric construction, or other visualization. Resolve the active Imaging tier first through `core/imaging-config.md`.

---

## 1. Branch Selection

| Active tier | File |
|---|---|
| Tier A / Tier B | `features/interactive-visuals.md` |
| Tier C | `features/visual-fallback.md` |

> Load the branch for the active Imaging tier. For Tier A/B, keep `features/visual-fallback.md` unloaded unless a specific attempted output genuinely fails to render; then load it for that output only. Do not downgrade, upgrade, or rewrite the configuration based on assumptions about a visual type or the model's confidence. A local fallback never changes the active tier.

---

## 2. Two-Case Visual Decision Matrix

### Case 1 — The exact visual exists in an active reference
1. Verify the figure in the reference first. Locate the page with `Contents.md` (split PDFs) or the PDF's own contents (single PDF), and inspect the rendered page whenever available. Never guess a figure number from nearby text or from a contents index.
2. Report the verified locator: the printed page, and the figure number (or `Unnumbered diagram — Printed Page: N`). Never report an unverified figure number.
3. **Delivery by tier:**
   - **Tier A / Tier B:** reproduce an accurate, reference-faithful **static** representation inline, next to its verified locator. Make it **interactive** (Tier A only) **strictly when** interaction genuinely improves understanding, without changing the assumptions, values, directions, labels, coordinate system, or geometry of the original.
   - **Tier C:** follow `features/visual-fallback.md` Mode A (locator only; do not redraw or emit fallback JSON).

### Case 2 — The visual is conceptualized by the assistant (not in a reference)
Label it clearly as an **original teaching illustration**. Never pass an original diagram off as a figure from the reference.
- **Tier A:** render a **static** or **interactive** visual inline, choosing interactivity **only** when pedagogically justified (see `features/interactive-visuals.md`).
- **Tier B:** render a **static** visual inline.
- **Tier C:** follow `features/visual-fallback.md` Mode B (four-part fallback protocol).

### Fidelity Checks
Before rendering, confirm as applicable:
- axes, origin, basis or reference frame, units, scale, and orientation;
- the position and type of every object in the diagram;
- directions, arrowheads, signs, and conventions for any directed quantity;
- regions, boundaries, paths, and the orientation chosen for them;
- the distinction between similar-looking quantities, so that each is labeled and not conflated;
- stated assumptions, symmetries, and approximations used in the accompanying explanation.

If a module is active, also apply its **Visual Guidance** (`core/module-contract.md` §3) for domain-specific fidelity checks and useful diagram types.

### Tie-Breaking Rule
- Prefer **Case 1** whenever the right move is to direct the student to a figure that already exists in the reference.
- If the figure's existence, page, or number cannot be verified (for example the file is missing), say explicitly that the location is unverified. Never fabricate a page or figure number.
