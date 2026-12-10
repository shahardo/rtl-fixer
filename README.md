# DOCX RTL Fixer

Single static file: open `index.html` in a browser, choose a `.docx`, and the fixed file downloads as `name.fixed.docx`.
Everything runs locally; there are no dependencies and no uploads.

## What it fixes
In mixed Hebrew/English text, neutral characters (spaces, brackets, quotes, `:` …) are sometimes stored in runs with the wrong
direction, e.g. the second space in `השועל jumped גבוה`, or `:` and the space after it in `דוגמה example: עברית`.
The tool re-resolves the direction of every character with a simplified Unicode Bidi Algorithm
(bracket pairs, numbers with separators/terminators, neutrals between strong characters, paragraph direction as tie-breaker)
and rewrites `<w:rtl/>` on the runs, splitting runs where one run contains both directions.
Runs are resolved across the whole paragraph, so neutrals at run boundaries are handled too.

Paragraph direction comes from `w:bidi` (direct, style chain, doc defaults), else from the first strong character.

## Options
- **Keep size / bold / italic** (default on): copies `sz`/`b`/`i` to `szCs`/`bCs`/`iCs` when missing, since Word formats RTL runs with the complex-script properties.
- **Set `w:bidi`** (default off): marks Hebrew/Arabic-led paragraphs without explicit direction as RTL. This can flip left/right alignment.

## Limitations
- Explicit embeddings/isolates (LRE, RLI, …) are ignored; text in tracked deletions and math is not touched.
- Needs a browser with `DecompressionStream`/`CompressionStream` (Chrome/Edge, Firefox 113+, Safari 16.4+). ZIP64 is not supported.
- Untouched parts of the docx are copied byte-for-byte; only changed XML parts are rewritten.
