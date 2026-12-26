# Skill Manifest — Universal Learning Skill

This manifest lists every file's responsibility. **Which files to open in a given turn is decided by the Route Table in `SKILL.md` §1**, applied to every message; this table explains the files and does not replace it. Never open files that are not on the turn's route. Files are named by path relative to the skill root; for an installed copy they are opened by path, never by link (`SKILL.md` §1).

## Directory & Loading Map

| Path | Kind | Purpose | Open When | Do NOT Open When |
|---|---|---|---|---|
| `SKILL.md` | Entry | Entry point, command router, per-turn routing. | Once at the start of a chat. | — |
| `MANIFEST.md` | Entry | Index of all files. | Once at the start of a chat. | — |
| `core/invariants.md` | Entry | Rules no module, reference, or imported file can override. | Every educational reply. | — |
| `core/shared-rules.md` | Core | Reference-first verification, source hierarchy, `Contents.md` structure, citation format, scope, language, domain-neutral discipline. | Every educational reply. | Handling `/help` alone. |
| `core/terminology-system.md` | Core | Three-level terminology policy and compact non-tabular glossary. | Every educational reply. | Handling `/help` or pure config acknowledgments. |
| `core/module-resolution.md` | Core | Once-per-chat flow: identify course, check registry, load module or offer DMS, or continue General-only. | Before the first educational work in a chat; when the user asks to change the module. | After resolution is complete; `/help`, config, and import/export commands alone. |
| `core/module-contract.md` | Conditional | What a valid module contains, its Manifest format, and the extension points for each mode. | When a module is supplied, fetched, or built. | General-only mode. |
| `core/memory-config.md` | Conditional | `/config:memory:*` commands, override tracking, mode-switch persistence. | On any `/config:memory:*` command. | The user only ran `/help`. |
| `core/imaging-config.md` | Conditional | Platform default whitelist, `/config:imaging:*` commands, override tracking, routing contract. | On any `/config:imaging:*` command and before routing any visual. | Turns with no visual need and no Imaging command. |
| `modes/tutor.md` | Mode | 5-state adaptive tutoring machine, single-question lock, key-point extraction. | Every reply under `/mode:tutor`. | Any other mode is active. |
| `modes/quiz.md` | Mode | Multi-question quiz workflow with a consolidated answer key at the end of the set. | Every reply under `/mode:quiz`. | Any other mode is active. |
| `modes/problem.md` | Mode | 6-phase guided problem solving. | Every reply under `/mode:problem`. | `/mode:problem:solve` or any other mode is active. |
| `modes/problem-solve.md` | Mode | Direct, rigorous step-by-step solution and verification without preliminary teaching. | Every reply under `/mode:problem:solve`. | Any other mode is active. |
| `modes/review.md` | Mode | Structured review of Tutor key points from accessible history and imported points. | Every reply under `/mode:review`. | Any other mode is active. |
| `memory/simple-memory.md` | Conditional | Simple Memory blocks, fields, and update rules. | Every reply with memory `on` (default). | Memory is `off` or `advanced`. |
| `memory/advanced-memory.md` | Conditional | Advanced Memory rules (no `key_points`), mastery evidence, reference switching, continuation. | Every reply with memory `advanced`. | Memory is `off` or `on`. |
| `schemas/learning-state-simple.schema.json` | Schema | JSON Schema for Simple Memory. | Validating, exporting, or importing Simple Memory. | Ordinary conversation turns. |
| `schemas/learning-state-advanced.schema.json` | Schema | JSON Schema for Advanced Memory. | Validating, exporting, or importing Advanced Memory. | Ordinary conversation turns. |
| `schemas/learning-visual-v1.schema.json` | Schema | JSON Schema for Tier C fallback visuals. | Authoring or validating a fallback visual JSON. | Tier A/B rendering and turns without fallback JSON. |
| `schemas/learning-skill-config-v1.schema.json` | Schema | JSON Schema for the exported config file. | Validating `/export:config` output or `/import:config` input. | Ordinary turns and Points/Memory transfer. |
| `features/help-guide.md` | Conditional | Exact verbatim `/help` response. | User sends `/help`. | Teaching, quiz, problem, or review turns. |
| `features/visual-routing.md` | Conditional | Routes visuals by the active Imaging tier. | A turn needs to reference, reproduce, or create a figure or diagram. | Purely textual or mathematical turns with no visual need. |
| `features/interactive-visuals.md` | Conditional | Rules for inline static (Tier B) and justified interactive (Tier A) visuals. | Imaging tier is A or B. | Imaging tier is C. |
| `features/visual-fallback.md` | Conditional | Tier C fallback: locator-only, or the original-visual protocol with `learning-visual/v1` JSON. | Imaging tier is C, or one output genuinely fails to render. | Tier A/B and the output renders. |
| `features/import-export.md` | Conditional | The eight Points/Memory commands, on-demand `tutor_notes.md`, Tutor Point identifiers, merge vs. replace, course/module compatibility. | User runs one of its eight commands. | Config transfer or ordinary turns. |
| `features/config-transfer.md` | Conditional | `/export:config` and `/import:config` protocol. | User runs `/export:config` or `/import:config`. | Points/Memory transfer or ordinary turns. |
| `dms/dms-protocol.md` | Conditional | Domain Methodology Synthesis: staged pipeline that designs a complete, book-independent module from the user's references. | The user agrees to build a module. | Any other time. |
| `dms/bundle-format.md` | Conditional | Text bundle (DMB) format for platforms that cannot produce files; also how to read a supplied bundle. | Producing a module as a text bundle, or the user supplies one. | Platforms and cases where real files are used. |
| `MODULES.md` | Registry | Module names and repository links. | During module resolution (Step 3). | Any other time. |
| `templates/Contents.template.md` | Template | Template for the `Contents.md` of a split reference. | The user needs to create a `Contents.md`. | Any other time. |
| `README.md` | Human Docs | Setup and overview for people; also prints the exact `/help` reply and the repository-link quick start. | Only when `/help` must be served from the main page alone (see `SKILL.md` §1). | Any other time. |

Repository-only files (`LICENSE`, `CHANGELOG.md`, `.gitignore`, `.gitattributes`, `tools/`) are never loaded at runtime.

`dist/universal-learning-skill-full.md` is a generated single-file copy of every runtime file (built by `tools/build_full_edition.py`). It is the entry point only when the individual files cannot be opened (`SKILL.md` §1). When it is in use, nothing else is loaded.
