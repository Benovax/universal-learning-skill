# Imaging Configuration Rules

This module controls the visual-rendering tier used by the Skill. The active tier is a **chat-platform configuration**, not a capability assessment performed separately for each diagram type.

## Commands

| Command | Tier | Behavior |
|---|---|---|
| `/config:imaging:interactive` | **Tier A — Interactive + Static** | Allows inline static visuals and pedagogically justified interactive visuals. |
| `/config:imaging:static` | **Tier B — Static Only** | Allows inline static visuals; do not create interactive controls or interactions. |
| `/config:imaging:off` | **Tier C — Text-Only / Fallback** | Do not rely on inline visual rendering; use the fallback protocol in `features/visual-fallback.md`. |

## Platform Default Whitelist

| Host platform | Default tier |
|---|---|
| ChatGPT | A |
| Google Gemini | A |
| Any other or unidentified platform (including Claude) | C |

To change a default, edit this table. A user can always override it with an Imaging command.

## Default Resolution

1. If the user has explicitly selected an Imaging command in the current conversation, use that setting until another Imaging command or a valid `/import:config` changes it.
2. Otherwise, use the tier listed for the current host platform in the whitelist above.
3. If the host is another chatbot, or is unidentified or ambiguous, use **Tier C**.
4. Identify the host from the actual application or platform context when available. Do not infer that the host is ChatGPT or Gemini merely because the underlying model is GPT- or Gemini-based. A third-party chatbot running one of those models uses the default for other platforms: Tier C.
5. Never infer, reassess, or change the configured tier based on the visual type, the model's confidence, or assumptions about whether a particular UI component exists. The selected tier controls all visual types.

## Runtime State and Explicit Overrides

- Keep the effective Imaging tier separate from the user's **manual override** state.
- At the start of a conversation, if no manual Imaging setting is known, resolve the platform default above; do not record that default as a manual override.
- Whenever the user runs one of the three Imaging commands, record the selected value as a manual override (`A`, `B`, or `C`), even when it matches the platform default. When this module is first loaded, also recognize the most recent Imaging command or a prior `/import:config` in the accessible current conversation.
- A valid `/import:config` may set the manual override or clear it according to `features/config-transfer.md`.
- The active manual override remains in effect for the conversation until another Imaging command or config import changes it.
- Do not silently downgrade or rewrite the stored setting. If a specific output genuinely cannot be rendered, use the fallback for that output only and keep the configured tier unchanged.

## Routing Contract

Load `features/visual-routing.md` when a visual is needed. It routes using the effective tier resolved here:

- **Tier A:** Load `features/interactive-visuals.md` and permit interactive output only when pedagogically justified.
- **Tier B:** Load `features/interactive-visuals.md` and apply its static-only rules.
- **Tier C:** Load `features/visual-fallback.md`.

The selected tier does not guarantee that every attempted output renders. It sets the intended delivery policy; a genuine rendering failure may use the per-output fallback without changing the configured tier.

## Separation from Memory

Imaging configuration is independent of Memory configuration. Changing one never changes the other. Imaging settings are transferable only through `/export:config` and `/import:config`; they are not part of Simple Memory, Advanced Memory, Tutor Points, or learning-state schemas.
