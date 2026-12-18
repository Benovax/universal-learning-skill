# Visual Fallback Protocol (Tier C — Text-Only / Fallback)

Load this file when the active Imaging configuration is Tier C, as resolved by `core/imaging-config.md` and `features/visual-routing.md`. It may also be used as a fallback for an individual output that genuinely fails to render; such a local fallback does not change the active Imaging tier.

---

## Mode A — The Exact Visual Already Exists in a Reference

1. Verify the figure in the reference (inspecting the rendered page when possible).
2. Do **not** redraw, approximate, or emit `learning-visual/v1` JSON for a reference figure.
3. Provide **only** the verified compact locator:
   - `Printed Page: N`
   - `Figure: X.Y`

   (Or `Unnumbered diagram — Printed Page: N`. If a figure spans pages, report its starting printed page and, optionally, the verified span.)
4. Never substitute a PDF page for the printed page, and never infer a figure number from nearby text or a contents index.

---

## Mode B — Original Illustrative Visual Conceptualized by the Assistant

Label it clearly as an **original teaching illustration** (never as a reference figure). Deliver the following parts **in exact order**:

### 1. توصیف شکل (Visual Description)
Describe in clear Persian what the visual depicts: the geometry or structure, the coordinate system or axes, the objects and their positions, directed quantities and their directions, regions and orientations, labels, units, scale, and every assumption needed to interpret it.

### 2. JSON توصیفی (`learning-visual/v1`)
Provide **one complete, valid JSON object** in a fenced `json` code block conforming to `schemas/learning-visual-v1.schema.json` (load the schema file when authoring a complex diagram).
- If the active module provides `Capability-VisualSchema.json` for this kind of diagram, also conform to it. It only narrows this schema and never contradicts it.
- Encode the content in structured fields (elements, vectors, regions, curves, annotations, and optional data). Do not use prose-only placeholders such as `{"description": "a diagram of a system"}`.
- Keep coordinates, units, axes, directions, signs, orientations, and labels explicit.
- When showing a computed curve or profile, include the underlying values and data points **only** if they were actually calculated. Otherwise mark the visual as qualitative and never fabricate numerical data.
- Use strict JSON syntax only (no comments, trailing commas, or Markdown inside the JSON block).
- Validate before output: every referenced element ID must exist; vectors need valid origins and components; regions must state their geometry and, where relevant, orientation; curves and data must match the stated axes and units; and the JSON must agree with the Persian description and the underlying model.

### 3. نام شناخته‌شده / عبارت جست‌وجو (Recognized Name / Search Term)
Give the exact standard name of the construction or diagram if one genuinely exists (for example `free-body diagram`, `Bode plot`, `phase portrait`). If it is a custom illustration with no established name, write explicitly:
`نام استاندارد شناخته‌شده‌ای ندارد`
followed by a short, accurate English/Persian search phrase. Never invent a canonical name.

### 4. تصویر مرجع خارجی (External Reference Image — Optional When Available & Verified)
- Only if web or image retrieval is available **and** a genuinely matching, technically accurate external image is found (matching the actual model and conventions, not merely a similar title), include it alongside Parts 1 to 3.
- Label it explicitly as an **external reference image** (تصویر مرجع خارجی), never as a figure from the reference or an assistant-generated diagram.
- Never use web image search as a substitute for consulting the reference when the needed figure is in it.
