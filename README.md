# citazione_lm

> **Claude Code skill** — auto-generates a citation guide from a thesis PDF.

Reads a thesis or academic paper PDF, identifies every sentence that needs a footnote, and produces a ready-to-use guide in **Chicago Notes-Bibliography** format. For each uncited claim it tells you the exact word after which to insert the note number and provides the complete footnote text, ready to paste.

Optionally connects to a **Google NotebookLM** notebook to pull richer source metadata.

---

## Quick start

### 1. Install

```bash
cp citazione_lm.md ~/.claude/skills/citazione_lm.md
```

### 2. Open Claude Code and call the skill

```
/citazione_lm "C:/path/to/thesis.pdf"
```

### 3. Get your files

Claude saves two files in the same folder as the PDF:

| File | What it is |
|------|-----------|
| `Citazioni_<chapters>_<date>.html` | Styled citation guide, one card per footnote |
| `Citazioni_<chapters>_<date>.pdf` | A4 PDF version, ready to print or annotate |

---

## Installation (detailed)

**Requirements:**
- [Claude Code](https://claude.ai/code) (any plan)
- Playwright MCP — for PDF export (if missing, HTML-only output is produced)
- `notebooklm-py` Python package — only needed when passing a NotebookLM URL

**Steps:**

```bash
# 1. Clone or download this repo
git clone https://github.com/enrico1c/citazione-lm.git

# 2. Copy the skill file into your Claude Code skills folder
cp citazione-lm/citazione_lm.md ~/.claude/skills/citazione_lm.md

# 3. Restart Claude Code (or open a new session)
#    The skill loads automatically — no configuration needed
```

---

## Usage

```
/citazione_lm <PDF_PATH> [NOTEBOOKLM_URL] [OUTPUT_FOLDER]
```

| Argument | Required | Description |
|----------|----------|-------------|
| `PDF_PATH` | ✅ | Absolute path to the thesis/paper PDF |
| `NOTEBOOKLM_URL` | optional | Full URL of a NotebookLM notebook for source lookup |
| `OUTPUT_FOLDER` | optional | Destination folder for output files (default: same folder as PDF) |

### Example calls

```bash
# Minimal — uses only the bibliography already in the PDF
/citazione_lm "C:/Users/me/thesis/tesi.pdf"

# With NotebookLM — richer source matching from the notebook
/citazione_lm "C:/Users/me/thesis/tesi.pdf" "https://notebooklm.google.com/notebook/abc123def"

# Custom output folder
/citazione_lm "C:/Users/me/thesis/tesi.pdf" "" "C:/Users/me/Desktop/citations/"

# Specifying both notebook and output folder
/citazione_lm "C:/Users/me/thesis/tesi.pdf" "https://notebooklm.google.com/notebook/abc123def" "C:/Users/me/Desktop/citations/"
```

---

## What the output looks like

For every uncited claim the skill produces a **citation card**:

```
┌──────────────────────────────────────────────────────────────────┐
│ Nota 31 — Nuova fonte: Foo et al. 2024 + Zhang 2025              │
│                                                                  │
│ PASSAGGIO TESTUALE                                               │
│   «Le transazioni avvenute in questa città sono state il 75%     │
│    del volume totale (26,8 volte il volume medio delle altre     │
│    città dello studio pilota)…»                                  │
│                                                                  │
│ PAROLA-ANCORA  →  economica                                      │
│   (insert footnote superscript immediately after this word)      │
│                                                                  │
│ CONTENUTO DELLA NOTA A PIÈ DI PAGINA                             │
│   Foo, Ooi, and Chang, "Central Bank Digital Currency:           │
│   A Case Study in China," 88; Zhang, Jianwei. 2025.              │
│   "Impact of Digital Yuan (e-CNY) Promotion on Traditional       │
│   Banking: Challenges and Response Strategies."                  │
│   Law and Economy 4 (1): 27.                                     │
└──────────────────────────────────────────────────────────────────┘
```

At the end of the document, a **summary table** lists all notes by number, and a **missing-bibliography table** flags any new sources that need to be added to the document's reference list.

### Card color coding (HTML output)

| Color | Meaning |
|-------|---------|
| Blue left border | New source — full first citation |
| Grey left border | Source already cited — abbreviated form used |
| Yellow box | ⚠ Warning: source not in bibliography, or inline parenthetical being converted |

---

## Step-by-step walkthrough

Here is exactly what happens when you run the skill:

**Step 1 — Read the PDF**  
Claude reads the entire document and builds a registry of all existing footnotes (number → full citation text). It records the last footnote number used so new notes continue the sequence without gaps.

**Step 2 — Query NotebookLM** *(if URL provided)*  
Claude asks the notebook: *"List every source with author, year, title, journal, and the key claim each supports."* This extends the source pool beyond the bibliography.

**Step 3 — Flag uncited sentences**  
Claude scans every paragraph and flags:
- Sentences with a specific statistic or number
- Claims attributed to an author by name
- Inline `(Author Year)` parentheticals — these are converted to footnotes and removed from the body text
- References to empirical studies, models, or institutional reports

**Step 4 — Match claims to sources**  
Each flagged sentence is matched against the bibliography and (if available) the NotebookLM source list. Unmatched claims are marked ⚠ for manual resolution — Claude never invents a citation.

**Step 5 — Find the anchor word**  
The anchor word is the **last word of the claim**, not the last word of the sentence. If a sentence contains multiple claims from different sources, each gets its own note at the right position.

**Step 6 — Write the footnote content**  
Chicago Notes-Bibliography format:
- **First citation:** full entry — `Last, First. Year. "Title." Journal Vol (Issue): pages.`
- **Subsequent citations:** short form — `Last, "Short Title," page.`
- **Books/reports:** `Last, Short Title, p. X.` *(title in italics)*
- **Multiple sources in one note:** separated by semicolons

**Step 7 — Generate the HTML file**  
One citation card per note, grouped by chapter and section, with a summary table and missing-bibliography list at the end.

**Step 8 — Export to PDF**  
The HTML is printed to an A4 PDF via Playwright, with a footer showing the document title and page numbers.

---

## Citation style reference

Chicago Notes-Bibliography, 18th edition:

| Type | Full first citation |
|------|---------------------|
| Journal article | `Last, First. Year. "Title." Journal Vol (Issue): pages.` |
| Book | `Last, First. Year. Title. City: Publisher.` |
| Book chapter | `Last, First. Year. "Chapter." In Title, edited by Name, pages. City: Publisher.` |
| Report / institutional | `Institution. Year. Title. City: Publisher[, p. X].` |

| Type | Abbreviated subsequent citation |
|------|--------------------------------|
| Article | `Last, "Short Title," page.` |
| Book or report | `Last, Short Title, page.` *(title in italics)* |
| 3+ authors | `Last et al., "Short Title," page.` |
| Two sources in one note | `Source A; Source B.` |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| NotebookLM returns an auth error | Run `python -m notebooklm login` in your terminal, then retry |
| PDF is very long (> 50 pages) | Claude processes it in 10-page chunks automatically |
| A claim is marked ⚠ SOURCE NOT FOUND | Add the missing source to your bibliography, then re-run |
| Playwright is not installed | The skill produces HTML only; open it in Chrome and use Print → Save as PDF |
| Anchor word appears twice in one sentence | The card quotes the full surrounding clause for clarity |

---

## Reference output

The skill was developed and validated on:

> *Il rischio di disintermediazione bancaria in seguito all'implementazione delle CBDC*  
> Economia e Management, LUISS Guido Carli — A.A. 2025/2026

Result: **49 citation cards**, notes 21–69, across Chapters 3 and 4.  
Sources covered: Xu (2022) · Foo et al. (2024) · Zhang (2025) · BIS (2024) · ECB (2025) · Bagehot (1873) · Yang & Zhou (2022) · Bindseil (2020) · Whited, Wu & Xiao (2023)

---

## License

MIT
