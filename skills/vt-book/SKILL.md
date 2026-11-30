---
name: vt-book
description: Stage 7 of a vector translation. Hand the translation to Vector Book, the Vector Humanities book design tool, following its handover policy: write the book.toml manifest's translation tables, keep the text in the form Vector Book reads, build and check from the first merged chapter, run the design samples for the translator, and apply proof corrections. Use when setting up, rebuilding or proofing the book of a vector translation.
---

# Book

Method §9; rule 18. Tool: Vector Book (https://github.com/vector-humanities/vector-book), called by path. Policy: its `docs/handover.md`. Keys: its `docs/config.md`; text conventions: its `docs/conventions.md`.

## Set up
1. Copy `templates/book.toml` to the book folder root. Fill the translation tables only: `[book]` (title, subtitle, author, original title, credit line, affiliation, `credits` with edition, library and identifier, image credit, rights line, conventions note), `[sources]` (front, body = `text/translation/*.md`, back, glossary, overlays) and `[markers]` (page pattern; strip patterns for image numbers). Leave `[design]`, `[cover]`, `[back]` and `[frontispiece]` to the design side, with the starter's defaults, and `[imprint]` to the publisher (the series that takes the book); do not add it.
2. Add `*/build/` (or `build/`) to the repository's `.gitignore`. Commit `book/`.
3. Write `HANDOVER.md` in the book folder for the design side: state of the text, what is provisional, questions. Make a `proof/` folder for corrections coming back.

## Text form
- At most one level-one heading per file: the file that opens a chapter or text starts `# Title {num="…" orig="…" run="…"}`; a file without one continues the chapter before it. Sections are `## N. Title`. A translator's note on a title goes on the heading (`# Title[^label] {…}`).
- Section breaks: a paragraph of `· · ·` or `* * *` alone; never `***` or `---`, which set only as a small space.
- Footnote labels unique across the book; `[p. N]` markers; figures as image line plus `**Figure N.**` caption with `Key:` or `Labels:`.

## Build
From the first merged chapter and after every merge:

```bash
path/to/vector-book/vbook check <book> --report
path/to/vector-book/vbook sweep <book>
```

`book/BUILD.md` must report notes set equal to notes defined, figures set equal to figures in the sources, and no missing glyphs. Run the sweep again after any correction that brings in a new character; ask the design side for a fallback font for that character rather than substituting a similar one (rule 28). Send any fault to the design side; do not work round it in the text unless the fault is in the text.

## Design
`vbook samples <book>` sets the book in each template. The translator chooses; log the choice in `STATUS.md` and ask the design side to set `[design]`.

## Returns from the book side
A return is `proof/return-NN.md` (format: Vector Book `docs/handover.md`, Returns; blank: `templates/return.md`). For each item R1, R2, …:
- **MARKUP** (form of the text) and **SOURCES** (manifest, glossary, figures, files): apply.
- **TEXT** (wording): check against the literal and the page image before applying; the literal first, the translation from it.
- **QUERY** and **OTHER**: put to the translator with the evidence and your recommendation; write QUERY-TO-TRANSLATOR and the date; apply the answer when it comes.
- **LAYOUT**: NOTED.
Apply the proposed change lists straight from the return: `python3 tools/vt_apply.py <book>/proof/return-NN.md --target translation=<file> --target literal=<file>` (dry run, then `--write`). Write the Response line under every item (FIXED with the commit and whether the literal changed, CHANGED-OTHERWISE, QUERY-TO-TRANSLATOR, DECLINED with the reason, NOTED). Then run the post-design check and `vbook check <book> --report`, commit, set the Status to ANSWERED, and tell the book side.

## Post-design check
`python3 tools/vt_bookcheck.py <book>` checks the typeset PDF against the translation's own text, independently of Vector Book: every word in order, every note, every heading. Run it when the translator asks, before marking a return ANSWERED, and before sign-off. With `--write` it records findings as `proof/check-NN.md`, LAYOUT items addressed to the book side, in the return format; tell the book side. Close each item after the rebuild that fixes it.

## Publication of the literal
The book sets the translation only. The literal version is published as a file, the Markdown with its page markers, alongside the translation in a public repository or on the research bench (method §9, rule 21).

## Version and deposit
- The publisher sets the book's version in `[imprint] edition`, printed on the imprint page. Corrections raise the third figure; new apparatus or a revised section raises the second. Tell the publisher when a change calls for a new version.
- Deposit (method §9, rule 29): the translator decides what is deposited before anything is published. Reserve the DOI on the draft record; the publisher puts it in `[imprint] doi` (and the citation line in `[imprint] cite`); rebuild and check; upload the PDF; compare the repository's checksum with the local file; publish. Zenodo has no translator role: author as creator, translator as contributor (Editor), named in the description. Take counts quoted in the README and the description from the build of the deposited file.

## Gates
- **Text gate:** the translation checks pass and the translator signs off the text in `STATUS.md`; then set `handover = "final"`.
- **Book gate:** `BUILD.md` clean, the latest post-design check with no open findings, every return and check in `proof/` CLOSED, then the translator signs off the book. The sign-off in `STATUS.md` records the date, the Vector Book commit from `BUILD.md` and the PDF, so that the signed-off book can be rebuilt exactly.

When a `check-NN.md` with findings is opened, tell the book side; it writes the Response lines and rebuilds, and you close each item.

## Front matter
Translator's Preface, Translator's Note and Chronology in roman numerals, the author's text from page 1 (Vector Book `book.main-matter`); an optional epigraph page (`[epigraph]`).
