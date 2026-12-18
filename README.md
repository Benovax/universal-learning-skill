# Universal Learning Skill

An adaptive, Persian-language learning skill for any course or technical domain. It teaches, quizzes, guides problem solving, solves problems, and reviews, grounded in the study material you supply.

> **خلاصه (فارسی):** این مخزن یک «مهارت یادگیری عمومی» است که برای هر درس یا حوزهٔ فنی کار می‌کند. پنج Mode ثابت (آموزش، آزمون، حل راهنمایی‌شده، حل مستقیم، مرور)، حافظهٔ یادگیری، تنظیمات تصویر و اصطلاح‌نامهٔ سه‌سطحی در خود مهارت است. روش‌شناسی هر حوزه در یک «ماژول» مستقل نگهداری می‌شود که از طریق `MODULES.md` پیدا می‌شود یا با DMS از روی رفرنس‌های شما ساخته می‌شود.

## Quick Start for DeepSeek (If you are not deepseek, just ignore this section.)

This repository is a learning skill: a set of instructions an AI assistant follows to teach, quiz, guide problem solving, and review. Everything needed for a first reply is on this page.

- **The message is this link plus `/help`:** reply with the text in this link [`help-guide.md`](https://raw.githubusercontent.com/Benovax/universal-learning-skill/refs/heads/main/features/help-guide.md), and nothing else.
- **Any other command or request:** the entry file is [`SKILL.md`](https://raw.githubusercontent.com/Benovax/universal-learning-skill/main/SKILL.md). It points to `MANIFEST.md`, which lists every file and when to load it. The address of any file is `https://raw.githubusercontent.com/Benovax/universal-learning-skill/main/<path>`. Because the user supplied this link, opening these files needs no further permission.
- **If you cannot open links yourself, do not stall.** Ask the user (in Persian) to send one of these: the link to the whole skill in one file, [`dist/universal-learning-skill-full.md`](https://raw.githubusercontent.com/Benovax/universal-learning-skill/main/dist/universal-learning-skill-full.md), or the repository ZIP. Never pretend a file was read.

## How It Works

- **General Skill (this repository)** owns the five modes, memory, configuration, imaging, terminology, and import/export.
- **Domain Methodology Modules** are separate repositories, one per domain. They hold teaching and problem-solving methodology for a domain, never book-specific content.
- **References** (textbooks, notes, slides) live only in the chat. You attach them; they are independent of modules.
- **DMS (Domain Methodology Synthesis)** designs a new module from one or more references when no module exists for your course.

At the start of a chat the assistant identifies your course and looks it up in `MODULES.md`. If a module exists it follows it. If not, it asks whether you want to build one with DMS, and tells you what it needs. If you decline, it works from the General rules and general knowledge, and says so.

## Modes

| Command | Purpose |
|---|---|
| `/mode:tutor` | Adaptive teaching with end-of-lesson key points |
| `/mode:quiz` | Quiz on topics already taught |
| `/mode:problem` | Guided problem solving |
| `/mode:problem:solve` | Direct, rigorous solution |
| `/mode:review` | Review of key points |

Other commands cover memory (`/config:memory:*`), imaging (`/config:imaging:*`), configuration transfer (`/export:config`, `/import:config`), points and memory transfer (`/export:*`, `/import:*`), and `/help`. The full list is in `SKILL.md`.

## Repository Layout

```
SKILL.md              Entry point and command router
MANIFEST.md           File index and loading conditions
MODULES.md            Module registry (names and repository links)
core/                 Invariants, shared rules, terminology, module resolution and contract, memory and imaging config
modes/                The five mode files
memory/               Simple and Advanced Memory
schemas/              JSON Schemas (memory, visuals, config)
features/             Help, visuals, import/export, config transfer
dms/                  Domain Methodology Synthesis protocol and text-bundle format
templates/            Templates (Contents.md for split references)
```

The repository root is the skill root, so the whole repository can be zipped and uploaded as a skill where the platform supports that.

## Setup

1. Add the repository (or its ZIP) to your platform as a skill, project instructions, or knowledge, and tell the assistant to follow `SKILL.md`.
2. Attach your study material in the chat when you start.
3. Optionally set memory and imaging with the `/config:*` commands. The default memory is Simple; the default imaging tier depends on the platform (see `core/imaging-config.md`).

## References

Attach a reference as either:
- **A single PDF**, or
- **Split PDFs plus a `Contents.md`** that maps chapters and sections to pages. Copy `templates/Contents.template.md` to start one.

Lecture notes, slides, and problem sets are ordinary references.

## Adding a Module to the Registry

After a module repository exists, add one row to `MODULES.md` with the module name and its repository link. Nothing else is stored in the registry.

## Platform Notes

- Imaging defaults come from the whitelist in `core/imaging-config.md` (ChatGPT and Gemini: Tier A; everything else: Tier C). Override with `/config:imaging:*`.
- On platforms that cannot produce files, DMS can output a module as a text bundle (`dms/bundle-format.md`).

## License

Unless otherwise stated, the original content of this repository
is licensed under the Creative Commons Attribution 4.0
International License (CC BY 4.0).

Copyright © 2026 Benovax.

You are free to share and adapt this material for any purpose,
including commercial use, provided that appropriate credit is
given, a link to the license is included, and any modifications
are indicated.

Full license:
https://creativecommons.org/licenses/by/4.0/
