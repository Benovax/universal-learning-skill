# Module Resolution

Decides which Domain Methodology Module, if any, governs the current chat. A module supplies methodology only; references stay in the chat and are independent of it.

## When It Runs

- **Run once per chat**, before the first educational work (a `/mode:*` command or a request to study something).
- Do not run it for `/help`, `/config:*`, or import/export commands on their own.
- The outcome holds for the whole chat (one chat = one course).
- Run it again only if the user asks to change or replace the module, or changes the course (recommend a new chat in that case; see Invariant 7).

## Procedure

### Step 1 — Identify the course
Identify the course or domain (and the topic, if given) from the user's words, any attached references (title page, table of contents), or the Course Context in imported memory. If it cannot be identified, ask one concise question.

### Step 2 — Module supplied by the user
If the user has supplied module files in this chat (a ZIP, extracted files, or a text bundle), check them against `core/module-contract.md`.
- **Valid:** use it. Explicit user input outranks the registry. Say so in one line.
- **Invalid:** say briefly what is missing or unsupported, then continue to Step 3.

### Step 3 — Registry lookup
Read `MODULES.md` and match the course to a module by name, using your own judgment. The registry holds only names and repository links.
- One clear match: go to Step 4.
- Several plausible matches: ask the user to choose.
- No match, or the registry is empty: go to Step 5.

### Step 4 — Load the module
Fetch the module repository from its link when the platform allows it. Read its Manifest first and then load only what the Manifest and `core/module-contract.md` call for (large domains are split into sub-domain shards; load only the ones the current topic needs).
- If the repository cannot be reached or read, tell the user and ask them to attach the module files. If they cannot, go to Step 6.

### Step 5 — No module found
Tell the user no module exists for this course and ask whether they want to build one with DMS. Never start building without a yes.
- **Yes:** ask for the DMS prerequisites:
  1. One or more references: a single PDF, or split PDFs together with a `Contents.md` (see `core/shared-rules.md` §2).
  2. The course or domain name.
  3. Optionally, the scope (the parts of the domain to cover).

  Then hand over to the DMS protocol in `dms/`.
- **No:** the user may supply the files of an existing module (back to Step 2). Otherwise go to Step 6.

Suggested Persian wording (adapt freely):
> برای این درس ماژول آماده‌ای در مخزن ماژول‌ها پیدا نکردم. می‌خواهی با DMS یک ماژول جدید بسازیم؟ برای ساخت به این‌ها نیاز دارم: ۱) یک یا چند رفرنس (یک PDF کامل، یا چند PDF تفکیک‌شده همراه فایل Contents.md)، ۲) نام درس یا حوزه، ۳) در صورت نیاز، محدودهٔ مباحث. اگر نمی‌خواهی، می‌توانی فایل‌های یک ماژول موجود را بدهی؛ در غیر این صورت با قواعد عمومی و دانش عمومی مدل ادامه می‌دهیم.

### Step 6 — General-only mode
Run the five modes under the General rules and the model's general knowledge, with no module. Say once, before teaching, that no domain module is active and that domain-specific methodology comes from general knowledge (Invariant 5).

## Outcome Record

Keep three facts for the chat; Memory records them as Course Context when enabled:
- **Module:** its name, or `none`.
- **Origin:** `registry`, `user-supplied`, `dms-built`, or `none`.
- **Scope:** the sub-domain shards or topics in use.

## Rules

- References are not needed to resolve a module. If none is available, continue under `core/shared-rules.md` and label model knowledge as such.
- Never build, replace, or switch modules without the user's explicit consent (Invariant 15).
- Keep every question here short; ask only what is needed for the next step.
