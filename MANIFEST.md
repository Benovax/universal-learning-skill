# Skill Manifest — Universal Learning Skill

Read this manifest at startup alongside `SKILL.md` to know every file's responsibility and exact loading condition. **Do not load all files listed here at startup**; load each file only when its trigger is met.

## Directory & Loading Map

| Path | Layer | Purpose | Load When | Do NOT Load When |
|---|---|---|---|---|
| `SKILL.md` | Layer 1 (Startup) | Entry point, command router, loading protocol. | Always at startup. | — |
| `MANIFEST.md` | Layer 1 (Startup) | Index of all files and loading conditions. | Always at startup. | — |
| `core/invariants.md` | Layer 1 (Startup) | Rules no module, reference, or imported file can override. | Always at startup. | — |
| `core/shared-rules.md` | Layer 1 (Core) | Reference-first verification, source hierarchy, `Contents.md` structure, citation format, scope, language, domain-neutral discipline. | Before the first educational work in a chat. | Handling `/help` alone. |
| `core/terminology-system.md` | Layer 1 (Core) | Three-level terminology policy and compact non-tabular glossary. | Before the first educational work; whenever producing output in any of the five modes. | Handling `/help` or pure config acknowledgments. |
| `core/module-resolution.md` | Layer 1 (Core) | Once-per-chat flow: identify course, check registry, load module or offer DMS, or continue General-only. | Before the first educational work in a chat; when the user asks to change the module. | After resolution is complete; `/help`, config, and import/export commands alone. |
| `core/module-contract.md` | Layer 3 (Conditional) | What a valid module contains, its Manifest format, and the extension points for each mode. | When a module is supplied, fetched, or built, and before loading a module's mode extension. | General-only mode. |
| `core/memory-config.md` | Layer 3 (Conditional) | `/config:memory:*` commands, override tracking, mode-switch persistence. | On any `/config:memory:*` command or first milestone memory update. | The user only ran `/help`. |
| `core/imaging-config.md` | Layer 3 (Conditional) | Platform default whitelist, `/config:imaging:*` commands, override tracking, routing contract. | On any `/config:imaging:*` command and before routing any visual. | Turns with no visual need and no Imaging command. |
| `modes/tutor.md` | Layer 2 (Mode) | 5-state adaptive tutoring machine, single-question lock, key-point extraction. | Active mode is `/mode:tutor`. | Any other mode is active. |
| `modes/quiz.md` | Layer 2 (Mode) | Multi-question quiz workflow with a consolidated answer key at the end of the set. | Active mode is `/mode:quiz`. | Any other mode is active. |
| `modes/problem.md` | Layer 2 (Mode) | 6-phase guided problem solving. | Active mode is `/mode:problem`. | `/mode:problem:solve` or any other mode is active. |
| `modes/problem-solve.md` | Layer 2 (Mode) | Direct, rigorous step-by-step solution and verification without preliminary teaching. | Active mode is `/mode:problem:solve`. | Any other mode is active. |
| `modes/review.md` | Layer 2 (Mode) | Structured review of Tutor key points from accessible history and imported points. | Active mode is `/mode:review`. | Any other mode is active. |
| `memory/simple-memory.md` | Layer 3 (Conditional) | Simple Memory blocks, fields, and update rules. | Memory is `on` (default) and state needs display, update, export, or import. | Memory is `off` or `advanced`. |
| `memory/advanced-memory.md` | Layer 3 (Conditional) | Advanced Memory rules (no `key_points`), mastery evidence, reference switching, continuation. | Memory is `advanced` and state needs display, update, export, or import. | Memory is `off` or `on`. |
| `schemas/learning-state-simple.schema.json` | Layer 3 (Schema) | JSON Schema for Simple Memory. | Validating, exporting, or importing Simple Memory. | Ordinary conversation turns. |
| `schemas/learning-state-advanced.schema.json` | Layer 3 (Schema) | JSON Schema for Advanced Memory. | Validating, exporting, or importing Advanced Memory. | Ordinary conversation turns. |
| `schemas/learning-visual-v1.schema.json` | Layer 3 (Schema) | JSON Schema for Tier C fallback visuals. | Authoring or validating a fallback visual JSON. | Tier A/B rendering and turns without fallback JSON. |
| `schemas/learning-skill-config-v1.schema.json` | Layer 3 (Schema) | JSON Schema for the exported config file. | Validating `/export:config` output or `/import:config` input. | Ordinary turns and Points/Memory transfer. |
| `features/help-guide.md` | Layer 3 (Conditional) | Exact verbatim `/help` response. | User sends `/help`. | Teaching, quiz, problem, or review turns. |
| `features/visual-routing.md` | Layer 3 (Conditional) | Routes visuals by the active Imaging tier. | A turn needs to reference, reproduce, or create a figure or diagram. | Purely textual or mathematical turns with no visual need. |
| `features/interactive-visuals.md` | Layer 3 (Conditional) | Rules for inline static (Tier B) and justified interactive (Tier A) visuals. | Imaging tier is A or B. | Imaging tier is C. |
| `features/visual-fallback.md` | Layer 3 (Conditional) | Tier C fallback: locator-only, or the original-visual protocol with `learning-visual/v1` JSON. | Imaging tier is C, or one output genuinely fails to render. | Tier A/B and the output renders. |
| `features/import-export.md` | Layer 3 (Conditional) | The eight Points/Memory commands, on-demand `tutor_notes.md`, Tutor Point identifiers, merge vs. replace, course/module compatibility. | User runs one of its eight commands. | Config transfer or ordinary turns. |
| `features/config-transfer.md` | Layer 3 (Conditional) | `/export:config` and `/import:config` protocol. | User runs `/export:config` or `/import:config`. | Points/Memory transfer or ordinary turns. |
| `dms/dms-protocol.md` | Layer 3 (Conditional) | Domain Methodology Synthesis: staged pipeline that designs a complete, book-independent module from the user's references. | The user agrees to build a module. | Any other time. |
| `dms/bundle-format.md` | Layer 3 (Conditional) | Text bundle (DMB) format for platforms that cannot produce files; also how to read a supplied bundle. | Producing a module as a text bundle, or the user supplies one. | Platforms and cases where real files are used. |
| `MODULES.md` | Layer 3 (Registry) | Module names and repository links. | During module resolution (Step 3). | Any other time. |
| `templates/Contents.template.md` | Layer 3 (Template) | Template for the `Contents.md` of a split reference. | The user needs to create a `Contents.md`. | Any other time. |
| `README.md` | Human Docs | Setup and overview for people; also prints the exact `/help` reply and the repository-link quick start. | Only when `/help` must be served from the main page alone (see `SKILL.md` §1). | Any other time. |

Repository-only files (`LICENSE`, `CHANGELOG.md`, `.gitignore`, `.gitattributes`, `tools/`) are never loaded at runtime.

`dist/universal-learning-skill-full.md` is a generated single-file copy of every runtime file (built by `tools/build_full_edition.py`). It is the entry point only when the individual files cannot be opened (`SKILL.md` §1). When it is in use, nothing else is loaded.
