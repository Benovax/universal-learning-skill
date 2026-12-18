# <Reference Title> — Reference Contents and Page Map

**Author:** <Author>  
**Edition:** <Edition>  
**Title:** *<Reference Title>*

This file is the navigation index for the split reference PDFs. It maps chapter and section titles to page locations. It does not verify what a section contains.

## Page-number conventions

1. **Printed page** — the page number printed in the book.
2. **Original-book PDF page** — the 1-based position in the complete-book PDF: `original-book PDF page = printed page + <N>`. (State the anchors that determine N, for example "printed p. 1 = PDF p. <N+1>".)
3. **Split-file PDF page** — the 1-based position inside the corresponding split PDF: `split-file PDF page = printed page − first printed page of that file + 1`.

## Expected PDF files and split ranges

| Reference file (exact filename) | Printed-page range | Original-book PDF range | Expected pages in split PDF |
|---|---:|---:|---:|
| `<Chapter 1 filename>.pdf` | <first>–<last> | <first>–<last> | 1–<count> |
| `<Chapter 2 filename>.pdf` | <first>–<last> | <first>–<last> | 1–<count> |

## Chapter 1 — <Title>

**File:** `<Chapter 1 filename>.pdf`  
**Chapter starts:** printed p. <n> · original-book PDF p. <n+N> · split-file PDF p. 1  
**Expected split range:** printed pp. <first>–<last> · original-book PDF pp. <first>–<last> · <count> pages

| Section | Title | Printed page | Original-book PDF page | Split-file PDF page |
|---|---|---:|---:|---:|
| 1.1 | <Section title> | <n> | <n+N> | <local> |
| 1.1.1 | <Subsection title> | <n> | <n+N> | <local> |
