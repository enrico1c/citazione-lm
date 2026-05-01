# citazione_lm

A **Claude Code skill** that reads a thesis or paper PDF, identifies every sentence that needs a citation, and produces a ready-to-use citation guide in **Chicago Notes-Bibliography** format — complete with the exact word after which each footnote number should be inserted.

Optionally integrates with a **Google NotebookLM** notebook to pull richer source metadata.

---

## What it produces

For every uncited claim in the document the skill generates a **citation card**:

```
┌─────────────────────────────────────────────────────┐
│ Nota 31 — Nuova fonte: Foo et al. 2024 + Zhang 2025 │
│                                                     │
│ Passaggio testuale                                  │
│   «Le transazioni avvenute in questa città sono     │
│    state il 75% del volume totale…»                 │
│                                                     │
│ Parola-ancora  →  economica                         │
│                                                     │
│ Contenuto della nota a piè di pagina                │
│   Foo, Ooi, and Chang, "Central Bank Digital        │
│   Currency: A Case Study in China," 88;             │
│   Zhang, Jianwei. 2025. "Impact of Digital          │
│   Yuan (e-CNY)…" Law and Economy 4 (1): 27.        │
└─────────────────────────────────────────────────────┘
```

Output: an **HTML file** (styled, printable) + an **A4 PDF** with page numbers.

---

## Installation

Copy `citazione_lm.md` into your Claude Code skills folder:

```bash
cp citazione_lm.md ~/.claude/skills/citazione_lm.md
```

Claude Code will pick it up automatically. Invoke with `/citazione_lm`.

---

## Usage

```
/citazione_lm <PDF_PATH> [NOTEBOOKLM_URL] [OUTPUT_FOLDER]
```

| Argument | Required | Description |
|----------|----------|-------------|
| `PDF_PATH` | ✅ | Absolute path to the PDF |
| `NOTEBOOKLM_URL` | optional | URL of a NotebookLM notebook for source lookup |
| `OUTPUT_FOLDER` | optional | Where to save output (defaults to PDF's parent folder) |

**Examples:**

```bash
# PDF only — uses the document's own bibliography
/citazione_lm "C:/thesis/my_thesis.pdf"

# PDF + NotebookLM for richer source matching
/citazione_lm "C:/thesis/my_thesis.pdf" "https://notebooklm.google.com/notebook/abc123"

# Custom output folder
/citazione_lm "C:/thesis/my_thesis.pdf" "" "C:/thesis/citations/"
```

---

## How it works

1. **Read PDF** — extracts all existing footnotes (builds a cited-sources registry) and the bibliography
2. **Query NotebookLM** (optional) — asks the notebook to list every source and the claim it supports
3. **Flag uncited sentences** — statistics, empirical findings, attributed claims, inline `(Author Year)` parentheticals
4. **Match to sources** — from the bibliography or NotebookLM response; marks unmatched claims with ⚠
5. **Find anchor word** — the exact word after which the footnote superscript goes
6. **Write footnote content** — full entry for first citation; short-form for repeats (`Last, "Title," page.`)
7. **Generate HTML** — styled citation cards, summary table, missing-bibliography table
8. **Export PDF** — via Playwright, A4, with footer page numbers

---

## Citation style

Chicago Notes-Bibliography (18th edition):

| Type | Format |
|------|--------|
| First citation — article | `Last, First. Year. "Title." Journal Vol (Issue): pages.` |
| First citation — book/report | `Last, First. Year. Title. City: Publisher[, p. X].` |
| Subsequent citation | `Last, "Short Title," page.` |
| Subsequent citation (book) | `Last, Short Title, page.` *(italics)* |
| Combined | `Source A citation; Source B citation.` |
| Inline parenthetical conversion | Remove `(Author Year)` from body → footnote number at anchor word |

---

## Requirements

- Claude Code with the `Read` tool (for PDF reading)
- Playwright MCP (for PDF export) — if unavailable, HTML-only output is generated
- NotebookLM Python API (`notebooklm-py`) — only needed if passing a NotebookLM URL

---

## Reference output

The skill was developed and validated against:

> *Il rischio di disintermediazione bancaria in seguito all'implementazione delle CBDC*  
> Corso di laurea in Economia e Management, LUISS — A.A. 2025/2026

49 citation cards generated across Chapters 3 and 4, notes 21–69, covering:  
Xu (2022) · Foo et al. (2024) · Zhang (2025) · BIS (2024) · ECB (2025) · Bagehot (1873)

---

## License

MIT
