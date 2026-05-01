# citazione_lm

Analyze a thesis PDF (and optionally a NotebookLM notebook) to produce a complete citation guide: identify every sentence that needs a footnote, state the exact word after which to insert the note number, and write the full footnote content in **Chicago Notes-Bibliography** format — matching the style already used in the document.

## When to use
- User provides a thesis/paper PDF and says "place the citations", "generate the footnotes", "create the citation guide"
- User passes a NotebookLM URL alongside the PDF for richer source lookup
- User wants to know which claims are uncited and what footnote text to insert
- Output must match the footnote style of chapters already written (Chicago Notes-Bibliography: full first citation, short-form for repeats)

## Invocation syntax
```
/citazione_lm <PDF_PATH> [NOTEBOOKLM_URL] [OUTPUT_FOLDER]
```

**Arguments:**
| Arg | Required | Description |
|-----|----------|-------------|
| `PDF_PATH` | ✅ | Absolute path to the thesis/paper PDF |
| `NOTEBOOKLM_URL` | optional | Full URL of a NotebookLM notebook for source lookup |
| `OUTPUT_FOLDER` | optional | Where to save the HTML/PDF output. Defaults to the PDF's parent folder |

---

## Execution procedure

### Step 1 — Read the PDF in full

Read the entire PDF with the Read tool. If > 20 pages, read in 10-page chunks.

```
Read(PDF_PATH)          # pages 1–10
Read(PDF_PATH, 11–20)   # etc.
```

Extract and record:
- **All existing footnotes** (number + full text) → build a "cited sources" registry
- **The citation style** in use (Chicago Notes-Bibliography assumed; confirm from existing notes)
- **The last footnote number** used → new notes start from `last + 1`
- **Every sentence that already contains an inline parenthetical** like `(Author Year)` → these must be converted to footnotes, not left as-is
- **The full bibliography** at the end of the document → use it as the source pool

### Step 2 — Query NotebookLM (if URL provided)

If a NotebookLM URL is given, extract the notebook ID from the URL (last path segment) and ask:

```bash
python "C:/Users/enric/.claude/scripts/notebooklm_skill.py" ask <NOTEBOOK_ID> \
  "List every source in this notebook with: author, year, title, journal/publisher, and the key claim or statistic each source supports. Format as a numbered list."
```

Store the result as the **source pool** to match against uncited claims.

If no URL is provided, use only the bibliography already extracted from the PDF.

### Step 3 — Identify citation points

Read chapters to be processed (user specifies; default = all chapters without existing footnotes).

For each paragraph, flag every sentence that:

| Trigger | Action |
|---------|--------|
| States a specific statistic or number | Needs citation |
| Attributes a claim to an author (e.g., "Whited et al. dimostrano che…") | Needs footnote at the claim's end |
| Contains an inline parenthetical `(Author Year)` | **Convert** to footnote; remove parenthetical from body text |
| Cites a model, framework, or named theory by author | Needs citation |
| Describes findings of an empirical study | Needs citation |
| References a regulatory document, report, or institutional publication | Needs citation |
| Is a general transition or structural sentence | ✅ No citation needed |
| Restates something already cited two sentences earlier | ✅ No new note needed (same passage) |

### Step 4 — Match each uncited claim to a source

For each flagged sentence:

1. Check the **cited sources registry** (from Step 1). If already cited → use abbreviated form.
2. Check the **bibliography** for a matching author/year → use that entry.
3. If NotebookLM was queried → cross-reference the NotebookLM source list for the matching claim.
4. If no match is found → mark as `⚠ SOURCE NOT FOUND — verify manually`.

### Step 5 — Determine the anchor word

For each citation point, identify the **exact word** after which the footnote superscript goes:

- **End of sentence** → last word before the period.
- **End of a clause with a specific claim** → last word of that clause.
- **Inline parenthetical** → last word before the `(Author Year)` — remove the parenthetical entirely.
- **Author-named attribution** (e.g., "Bindseil (2020) dimostra che X.") → anchor = last word of the result/claim `X`, not after the author name.

### Step 6 — Write the footnote content

Follow the **same style as the existing footnotes** in the document.

#### First citation of a source (full entry)
```
Last, First. Year. "Article Title." Journal Volume (Issue): pages.
Last, First. Year. Book Title. City: Publisher[, p. X].
Last, First. Year. "Chapter." In Edited Volume, edited by Name, pages. City: Publisher.
Institutional Author. Year. Report Title. City: Publisher[, p. X].
```

#### Subsequent citations (abbreviated)
```
Last, "Short Title," page.
Last, Short Title, page.          ← italics for book/report title
Multiple authors: Last et al., "Short Title," page.
```

#### Combined citations (multiple sources in one note)
```
Source A citation; Source B citation.
```

#### Conversion of inline parentheticals
Remove `(Author Year[, page])` from the body text entirely. Replace with a footnote number superscript. The footnote content = abbreviated form if already cited, full form if first occurrence.

### Step 7 — Generate the HTML output file

Create a file named `Citazioni_<ChapterRange>_<YYYY-MM-DD>.html` in the output folder.

**Document structure:**

```
Title + metadata block
  (document name, chapters covered, format, date)

For each chapter section:
  H2 = chapter heading
  H3 = section heading

  For each citation point:
    Card containing:
      [Note number] [status: NEW SOURCE / ABBREVIATED / CONVERSION]
      Passaggio testuale  → exact italic quote from the text
      Parola-ancora       → the anchor word in red monospace
      ⚠ AZIONE (only for conversions) → instruction to delete inline ref
      Contenuto della nota a piè di pagina → blue-highlighted box with the footnote text

Summary table at the end:
  Note# | Section | Anchor word | Source (short)

Missing-from-bibliography table:
  Any new sources that must be added to the document's reference list
```

Use the exact HTML/CSS template from the example output (see Reference Implementation below).

### Step 8 — Export to PDF

Use Playwright to convert the HTML to PDF:

```javascript
// Playwright run_code
async (page) => {
  await page.goto('file:///' + htmlPath.replace(/\\/g, '/'));
  await page.waitForLoadState('networkidle');
  await page.pdf({
    path: pdfPath,
    format: 'A4',
    margin: { top: '15mm', bottom: '18mm', left: '15mm', right: '15mm' },
    printBackground: true,
    displayHeaderFooter: true,
    headerTemplate: '<div></div>',
    footerTemplate: '<div style="font-size:8.5px;font-family:Arial;color:#999;width:100%;text-align:center;padding-top:4px;"><span class="title"></span> | Chicago Notes-Bibliography | p. <span class="pageNumber"></span>/<span class="totalPages"></span></div>'
  });
}
```

### Step 9 — Report to user

Output a short summary:
```
✅ Citation guide generated:
   HTML: <path>
   PDF:  <path>
   Notes added: <count> new / <count> abbreviated / <count> conversions
   ⚠ Sources missing from bibliography: <list or "none">
```

---

## Reference Implementation

The canonical output format was first produced for:
> *Il rischio di disintermediazione bancaria in seguito all'implementazione delle CBDC*, LUISS 2025/2026

Output file: `C:/Users/enric/OneDrive - LUISS Libera Università Internazionale degli Studi Sociali Guido Carli/tesi aiuto/Dettaglio/Guida_Citazioni_Cap3_Cap4.html`

**Card color coding:**
- Blue left border = new full citation
- Grey left border = abbreviated (already cited)
- Yellow warning box = ⚠ source missing from bibliography or inline-to-footnote conversion

**Footnote text style** (copy exactly):
```
Xu, Jianguo. 2022. "Developments and Implications of Central Bank Digital Currency: The Case of China e-CNY." Asian Economic Policy Review 17 (2): 237.

Xu, "Developments and Implications of Central Bank Digital Currency," 237.

ECB, Preparation Phase of a Digital Euro, 47.
```

---

## Quality gates

Before finishing, verify:
- [ ] Every sentence with a specific statistic has a note
- [ ] Every inline `(Author Year)` has been converted to a numbered footnote
- [ ] No new note number is skipped
- [ ] Abbreviated forms are used for all sources cited more than once
- [ ] The bibliography section at the end lists every newly introduced source
- [ ] The PDF export completed without errors
- [ ] ⚠ items are clearly flagged for manual resolution

---

## Error handling

| Error | Action |
|-------|--------|
| NotebookLM auth expired | Tell user to run `python -m notebooklm login` then retry Step 2 |
| PDF too large (> 50 pages) | Process 10 pages at a time; generate one card section per batch |
| Source not found in bibliography or NotebookLM | Mark card with ⚠ and leave blank — never invent a citation |
| Playwright not available | Generate HTML only; tell user to print-to-PDF manually |
| Ambiguous anchor word (same word appears twice in sentence) | Quote the full clause context in the card |

---

## Notes for Claude

- **Never invent page numbers** you are not certain about. Use `[p. ?]` if uncertain.
- **Never invent sources** not present in the bibliography or NotebookLM response.
- The anchor word must be **the last word of the claim**, not the last word of the sentence if the sentence contains multiple claims.
- Prefer **one note per claim**, not one note per sentence.
- If the user specifies a citation style other than Chicago, adapt the footnote format accordingly but keep the same HTML/PDF structure.
