# DOCX / PPTX RTL Fixer

Single static file: open `index.html` in a browser, choose a `.docx` or `.pptx`, and the fixed file downloads as `name.fixed.docx` / `name.fixed.pptx`.
Everything runs locally; there are no dependencies and no uploads.

## What it fixes
In mixed Hebrew/English text, neutral characters (spaces, brackets, quotes, `:` …) are sometimes stored in runs with the wrong
direction, e.g. the second space in `השועל jumped גבוה`, or `:` and the space after it in `דוגמה example: עברית`.
The tool re-resolves the direction of every character with a simplified Unicode Bidi Algorithm
(bracket pairs, numbers with separators/terminators, neutrals between strong characters, paragraph direction as tie-breaker)
and rewrites `<w:rtl/>` on the runs, splitting runs where one run contains both directions.
Runs are resolved across the whole paragraph, so neutrals at run boundaries are handled too.

Paragraph direction comes from `w:bidi` (direct, style chain, doc defaults), else from the first strong character.

### PowerPoint (.pptx)
Same resolver, applied to DrawingML paragraphs (`a:p`) on slides, notes, layouts, masters, charts and SmartArt data. Paragraph direction is
`<a:pPr rtl="1">` (or the text body's `a:lstStyle`), else the first strong character. A run's direction is `<a:rtl val="0|1"/>` in `a:rPr`;
when absent it inherits the paragraph direction, so the tool only writes the element where a run differs from its paragraph
(e.g. `<a:rtl val="0"/>` on English runs in an RTL paragraph) and removes it where it is redundant or wrong.

## Options
- **Keep size / bold / italic** (default on, `.docx` only): copies `sz`/`b`/`i` to `szCs`/`bCs`/`iCs` when missing, since Word formats RTL runs with the complex-script properties.
- **Set `w:bidi` / `rtl="1"`** (default off): marks Hebrew/Arabic-led paragraphs without explicit direction as RTL. In Word this can flip left/right alignment.

## Limitations
- Explicit embeddings/isolates (LRE, RLI, …) are ignored; text in tracked deletions and math is not touched.
- PPTX: layout/master direction inheritance is not followed, field (`a:fld`) text is read for context but never changed, and the output has not been verified in PowerPoint itself (only by XML inspection, python-pptx and LibreOffice).
- Needs a browser with `DecompressionStream`/`CompressionStream` (Chrome/Edge, Firefox 113+, Safari 16.4+). ZIP64 is not supported.
- Untouched parts of the docx are copied byte-for-byte; only changed XML parts are rewritten.
