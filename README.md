# Universal Learning Skill

An adaptive, Persian-language learning skill for any course or technical domain. It teaches, quizzes, guides problem solving, solves problems, and reviews, grounded in the study material you supply.

> **خلاصه (فارسی):** این مخزن یک «مهارت یادگیری عمومی» است که برای هر درس یا حوزهٔ فنی کار می‌کند. پنج Mode ثابت (آموزش، آزمون، حل راهنمایی‌شده، حل مستقیم، مرور)، حافظهٔ یادگیری، تنظیمات تصویر و اصطلاح‌نامهٔ سه‌سطحی در خود مهارت است. روش‌شناسی هر حوزه در یک «ماژول» مستقل نگهداری می‌شود که از طریق `MODULES.md` پیدا می‌شود یا با DMS از روی رفرنس‌های شما ساخته می‌شود.

## Quick Start for DeepSeek (If you are not deepseek, just ignore this section.)

This repository is a learning skill: a set of instructions an AI assistant follows to teach, quiz, guide problem solving, and review. Everything needed for a first reply is on this page.

- **The message is this link plus `/help`:** reply with the text in this link [`help-guide.md`](https://raw.githubusercontent.com/Benovax/universal-learning-skill/refs/heads/main/features/help-guide.md), and nothing else.
- **Any other command or request:** the entry file is [`SKILL.md`](https://raw.githubusercontent.com/Benovax/universal-learning-skill/main/SKILL.md). It points to `MANIFEST.md`, which lists every file and when to load it. The address of any file is `https://raw.githubusercontent.com/Benovax/universal-learning-skill/main/<path>`. Because the user supplied this link, opening these files needs no further permission.
- **If you cannot open links yourself, do not stall.** Ask the user (in Persian) to send one of these: the link to the whole skill in one file, [`dist/universal-learning-skill-full.md`](https://raw.githubusercontent.com/Benovax/universal-learning-skill/main/dist/universal-learning-skill-full.md), or the repository ZIP. Never pretend a file was read.

## Quick Start for AI Assistants

This repository is a learning skill: instructions an AI assistant follows to teach, quiz, guide problem solving, and review. It is meant to be read **on every message, not once**. The assistant keeps only the Route Table below in mind and opens the listed files from the repository each turn.

- **The message is this link plus `/help`:** reply with the section **Exact /help Reply** at the bottom of this page, and nothing else.
- **Any other message:** read the entry file [`SKILL.md`](https://raw.githubusercontent.com/Benovax/universal-learning-skill/main/SKILL.md) once at the start. Then, for every user message, decide which rows of the Route Table apply, open those files fresh, and reply. The address of any file is `https://raw.githubusercontent.com/Benovax/universal-learning-skill/main/<path>`. Because the user supplied this link, opening these files needs no further permission.
- **If you cannot open links yourself, do not stall.** Ask the user (in Persian) to send one of: the whole skill in one file, [`dist/universal-learning-skill-full.md`](https://raw.githubusercontent.com/Benovax/universal-learning-skill/main/dist/universal-learning-skill-full.md), or the repository ZIP. Never pretend a file was read.

### Route Table

| When the message… | Open |
|---|---|
| teaches, quizzes, solves, or reviews (any mode) | `core/invariants.md`, `core/shared-rules.md`, `core/terminology-system.md` |
| is under `/mode:tutor` | `modes/tutor.md` |
| is under `/mode:quiz` | `modes/quiz.md` |
| is under `/mode:problem` | `modes/problem.md` |
| is under `/mode:problem:solve` | `modes/problem-solve.md` |
| is under `/mode:review` | `modes/review.md` |
| runs with memory `on` (Simple) | `memory/simple-memory.md` |
| runs with memory `advanced` | `memory/advanced-memory.md` |
| runs with an active module | from the module's installed or supplied files, otherwise from its repository: `Manifest.md`, `Methodology-Core.md`, `Extension-<Mode>.md`, and the shard files the topic falls under |
| needs a visual | `core/imaging-config.md`, `features/visual-routing.md`, then `features/interactive-visuals.md` (Tier A or B) or `features/visual-fallback.md` (Tier C) |
| needs fallback visual JSON | `schemas/learning-visual-v1.schema.json` |
| is the first educational work of the chat, or changes the module | `core/module-resolution.md`, `MODULES.md` |
| supplies, fetches, or builds a module | `core/module-contract.md` |
| agrees to build a module | `dms/dms-protocol.md`, plus `dms/bundle-format.md` for a text bundle |
| is `/config:memory:*` | `core/memory-config.md`, plus the tier file of the new setting |
| is `/config:imaging:*` | `core/imaging-config.md` |
| is `/config:elegance:*` | `core/elegance-config.md` |
| runs with Elegance `on` and the reply solves, derives, proves, checks, explains, or compares methods in mathematics, physics, or engineering | `core/elegance-config.md`, `elegance/method.md`, `elegance/presentation.md`, and the field's notes: the module's `Capability-Elegance.md`, otherwise the matching file of `elegance/domains/` (`core/elegance-config.md` §3) |
| runs with Elegance `on` and compares or evaluates solutions, or asks what makes one elegant | `elegance/refs/choosing-and-evaluating.md`, `elegance/refs/case-library.md`, then the case file it points to |
| runs with Elegance `on` and needs a technique in detail, or the field is unfamiliar | `elegance/refs/techniques.md` |
| runs with Elegance `on` and rewrites, polishes, or audits text | `elegance/refs/writing-standard.md`, `elegance/refs/exposition-craft.md` |
| runs with Elegance `on` and is about to send a derivation, proof, or rewrite | `elegance/refs/qc-checklist.md` |
| runs with Elegance `on` and a convention, sign, factor, or validity check is in question | `elegance/refs/conventions-and-validity.md` |
| runs with Elegance `on` and the meaning of elegance, or its sources, is asked | `elegance/refs/concepts.md`, `elegance/refs/sources.md` |
| is `/export:config` or `/import:config` | `features/config-transfer.md`, `schemas/learning-skill-config-v1.schema.json` |
| is a points or memory export or import | `features/import-export.md`, plus `schemas/learning-state-simple.schema.json` or `schemas/learning-state-advanced.schema.json` for memory |
| is `/help` | `features/help-guide.md` |
| needs a `Contents.md` template | `templates/Contents.template.md` |

<!-- The Route Table above must stay identical to the one in SKILL.md section 1. -->

## How It Works

- **General Skill (this repository)** owns the five modes, memory, configuration, imaging, Elegance, terminology, and import/export.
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

Other commands cover memory (`/config:memory:*`), imaging (`/config:imaging:*`), Elegance (`/config:elegance:*`), configuration transfer (`/export:config`, `/import:config`), points and memory transfer (`/export:*`, `/import:*`), and `/help`. The full list is in `SKILL.md`.

## Repository Layout

```
SKILL.md              Entry point and command router
MANIFEST.md           File index and loading conditions
MODULES.md            Module registry (names and repository links)
core/                 Invariants, shared rules, terminology, module resolution and contract, memory, imaging and Elegance config
modes/                The five mode files
memory/               Simple and Advanced Memory
schemas/              JSON Schemas (memory, visuals, config)
features/             Help, visuals, import/export, config transfer
dms/                  Domain Methodology Synthesis protocol and text-bundle format
elegance/             Optional Elegance rules: method, presentation, references, field notes
templates/            Templates (Contents.md for split references)
dist/                 Generated single-file edition of every runtime file
tools/                Script that regenerates the single-file edition
```

The repository root is the skill root, so the whole repository can be zipped and uploaded as a skill where the platform supports that.

## Setup

1. Add the repository (or its ZIP) to your platform as a skill, project instructions, or knowledge, and tell the assistant to follow `SKILL.md`.
2. Attach your study material in the chat when you start.
3. Optionally set memory, imaging, and Elegance with the `/config:*` commands. The default memory is Simple, Elegance is Off, and the default imaging tier depends on the platform (see `core/imaging-config.md`).

## Recommended First Message

To make an assistant consult the repository on every turn, start the chat with this (the link first, your instruction after it; adding a command such as `/help` is optional):

```text
https://github.com/Benovax/universal-learning-skill
طبق این مخزن عمل کن: در هر پیام، فایل‌های مسیر مربوط را طبق Route Table از مخزن باز کن و بعد پاسخ بده.
```

## References

Attach a reference as either:
- **A single PDF**, or
- **Split PDFs plus a `Contents.md`** that maps chapters and sections to pages. Copy `templates/Contents.template.md` to start one.

Lecture notes, slides, and problem sets are ordinary references.

## Adding a Module to the Registry

After a module repository exists, add one row to `MODULES.md` with the module name and its repository link. Nothing else is stored in the registry.

## Platform Notes

- Imaging defaults come from the whitelist in `core/imaging-config.md` (ChatGPT and Gemini: Tier A; everything else: Tier C). Override with `/config:imaging:*`.
- Elegance (`/config:elegance:on`, default Off) applies to mathematics, physics, and engineering. Its rules are in `core/elegance-config.md` and `elegance/`; a module may add field rules in `Capability-Elegance.md`. The single-file edition holds the core rules only, not `elegance/refs/` or `elegance/domains/`.
- On platforms that cannot produce files, DMS can output a module as a text bundle (`dms/bundle-format.md`).

## Exact /help Reply

For AI assistants: when the user sends `/help`, reply with exactly the text between the lines **BEGIN /help REPLY** and **END /help REPLY**. Do not print those two lines, and add no introduction, comment, or closing sentence. The same text is stored in `features/help-guide.md`.

**BEGIN /help REPLY**

# راهنمای استفاده

این Skill برای کمک به یادگیری **هر درس یا حوزهٔ فنی** طراحی شده است: تدریس مباحث، حل تمرین، آزمون و مرور مطالب. مرجع آموزشی را خودت در گفتگو ارائه می‌دهی؛ یک فایل PDF کامل، یا چند PDF تفکیک‌شده همراه فایل `Contents.md`. جزوه و اسلاید هم مرجع محسوب می‌شوند.

## شروع کار

در ابتدای گفتگو، درس یا حوزه‌ات را بگو. Skill بررسی می‌کند که برای آن درس «ماژول روش‌شناسی» آماده‌ای در مخزن ماژول‌ها وجود دارد یا نه:

- اگر وجود داشته باشد، از آن استفاده می‌شود.
- اگر وجود نداشته باشد، می‌پرسد که می‌خواهی با DMS یک ماژول جدید از روی مرجع‌هایت بسازی یا نه، و پیش‌نیازهای ساخت را می‌گوید.
- اگر نخواهی، می‌توانی فایل‌های یک ماژول موجود را بدهی؛ در غیر این صورت کار با قواعد عمومی و دانش عمومی مدل ادامه پیدا می‌کند و این موضوع به‌صراحت اعلام می‌شود.

هر گفتگو برای یک درس است. برای درس دیگر، گفتگوی جدیدی شروع کن.

## انتخاب شیوهٔ کار

با یکی از دستورهای زیر، نوع فعالیت را مشخص کن:

- `/mode:tutor` — **تدریس:** آموزش مرحله‌به‌مرحلهٔ مباحث، همراه با مثال و سنجش درک مطلب. در پایان پیام‌های تدریس، نکات مهم همان درس نیز ارائه می‌شوند.
- `/mode:quiz` — **آزمون:** ابتدا مباحث تدریس‌شده نمایش داده می‌شوند؛ سپس مباحث، تعداد سؤال‌ها و سطح دشواری را انتخاب می‌کنی. سطح متوسط برابر با سطح مثال‌ها و پرسش‌های آموزشی مطرح‌شده است؛ سطح ساده پایین‌تر و سطح دشوار بالاتر از آن است. پاسخ همهٔ سؤال‌ها در یک پاسخنامه، بعد از آخرین سؤال ارائه می‌شود.
- `/mode:problem` — **حل تمرین آموزشی:** تمرین را می‌فرستی؛ تئوری لازم آموزش داده می‌شود، سپس خودت تلاش می‌کنی و پاسخ و راه‌حلت بررسی می‌شود.
- `/mode:problem:solve` — **حل مستقیم تمرین:** تمرین بدون تدریس مقدماتی و بدون درخواست تلاش مستقل، مرحله‌به‌مرحله حل می‌شود.
- `/mode:review` — **مرور:** نکات مهمی که در پیام‌های تدریس Tutor مطرح شده‌اند مرور می‌شوند؛ می‌توانی یک مبحث مشخص یا تمام نکات تدریس‌شده را درخواست کنی.

## تنظیم حافظه

- `/config:memory:off` — خاموش‌کردن مموری ساختاریافتهٔ آموزشی.
- `/config:memory:on` — فعال‌کردن مموری ساده؛ حالت پیش‌فرض.
- `/config:memory:advanced` — فعال‌کردن مموری پیشرفته برای انتقال جزئیات بیشتری از وضعیت یادگیری به چت دیگر.

هر پیامی که مموری را به‌روز کند، در پایان همان پیام وضعیت کامل مموری را با عنوان «به‌روزرسانی مموری» نشان می‌دهد. در پیام‌هایی که مموری تغییری نکرده، چیزی نشان داده نمی‌شود.

## تنظیم تصویرسازی

سطح پیش‌فرض تصویرسازی در ChatGPT و Gemini برابر A است؛ در سایر Chatbotها یا محیط‌های نامشخص، سطح پیش‌فرض C خواهد بود. این تنظیم به پلتفرم گفتگو مربوط است، نه صرفاً مدل زیربنایی آن.

- `/config:imaging:interactive` — سطح A؛ تصویرسازی ایستا و ابزارهای تعاملیِ آموزشی.
- `/config:imaging:static` — سطح B؛ فقط تصویرسازی ایستا، بدون کنترل‌ها و تعاملات.
- `/config:imaging:off` — سطح C؛ استفاده از روش‌های جایگزین متنی و JSON.

تنظیم دستی تا زمان تغییر مجدد، در همان گفتگو فعال می‌ماند.

## تنظیم ظرافت ریاضی و نگارش (Elegance)

این تنظیم برای محتوای ریاضی، فیزیک و مهندسی است و به‌طور پیش‌فرض **خاموش** است:

- `/config:elegance:on` — روشی انتخاب می‌شود که از ساختار مسئله (تقارن، کمیت پایسته، مختصات مناسب و مانند آن) استفاده کند، فقط وقتی واقعاً کار را ساده‌تر یا روشن‌تر کند؛ و حل و توضیح به‌صورت پیوسته و بدون عبارت‌های قالبی نوشته می‌شود.
- `/config:elegance:off` — خاموش؛ حالت پیش‌فرض.

درستی پاسخ، مرجع آموزشی، ساختار هر Mode و قالبی که خودت بخواهی همیشه بر این تنظیم مقدم‌اند. این تنظیم در `/mode:review` اثری ندارد.

## خروجی گرفتن و واردکردن اطلاعات

**Export:**

- `/export:config` — خروجی گرفتن از تمام تنظیمات دستی `/config:*` در فایل `skill_config.json`؛ پیش‌فرض‌های پلتفرم صادر نمی‌شوند.
- `/export:points` — ساخت فایل Markdown از نکات تدریس‌شده در Tutor.
- `/export:memory:simple` — خروجی گرفتن از مموری ساده.
- `/export:memory:advanced` — خروجی گرفتن از مموری پیشرفته.
- `/export:memory` — انتخاب نوع مموری برای خروجی.

**Import:**

- `/import:config` — واردکردن تنظیمات از `skill_config.json`؛ تنظیمات دستی محیط مقصد با تنظیمات فایل جایگزین می‌شوند و پس از تأیید اعمال خواهند شد. تنظیمات غایب به پیش‌فرض پلتفرم مقصد بازمی‌گردند. داده‌های آموزشی و Memory منتقل نمی‌شوند.
- `/import:points` — ادغام نکات فایل واردشده با نکات در دسترس گفتگوی فعلی.
- `/import:points:replace` — جایگزینی نکات فعلی با نکات فایل واردشده؛ پس از تأیید.
- `/import:memory` — واردکردن مموری از فایل ارائه‌شده.
- `/import:memory:replace` — جایگزینی مموری فعلی با مموری فایل واردشده؛ پس از تأیید.

نکات تدریس‌شده در طول گفتگو به‌صورت خودکار به فایل جداگانه تبدیل نمی‌شوند. دستور `/mode:review` نکات را از پیام‌های تدریس Tutor در تاریخچهٔ در دسترس گفتگو مرور می‌کند؛ فقط با اجرای `/export:points` فایل خروجی ساخته می‌شود.

برای Import، فایل مربوط را در گفتگو بارگذاری کن. نکات و مموری فقط برای همان درس پذیرفته می‌شوند.

## شروع

اگر دربارهٔ هر دستور یا نحوهٔ کار سؤال داری، بپرس. اگر آماده‌ای، درس و مرجعت را معرفی کن، Mode موردنظرت را انتخاب کن و موضوع یا تمرین را بفرست تا شروع کنیم.

**END /help REPLY**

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
