---
name: vt-apparatus
description: Stage 6 of a vector translation. Build the scholarly apparatus: a sourced fact sheet and Preface, the Translator's Note, appendices (translation choices, contents of the printing, concordance, index of persons and works), the glossary, and the figures with captions and English keys. Use once the text is translated and checked.
---

# Apparatus

Method §8; rule 14. Template: `templates/facts-sheet.md`.

## Preface
1. A sub-agent compiles the fact sheet: every fact tied to a source and page, disagreements between sources listed, unsourced claims listed separately. The reference manager is the first source for citations.
2. The translator sets the Preface's scope and length.
3. Draft from the fact sheet only. Nothing from the "could not be sourced" list goes in.

## Translator's Note
Drafted for the translator to revise and sign: the text and printing; status (what has and has not been checked); the method in a paragraph; the conventions; debts to earlier translators and scholars; and which passages were checked by witnesses, by whom (from `checks/witness-*.md`), and which only by internal checks. The translator's wording is final.

## Corpus
Translator's notes, the fact sheet and Appendix A draw on `corpus/finds.md` and the corpus tables, citing source and page.

## The literal version
Not part of the book. It is published as a file, the Markdown with its page markers, alongside the translation in a public repository or on the research bench (method §9, rule 21); whether the deposit carries it too is the translator's decision, made before the deposit (rule 29). Before publication, check that it gives the source word in brackets at the first use of each glossary term in each section.

## Appendices
- **A. Notes on translation choices**, for other translators: the core terms and why, attested alternatives from the corpus and the witness checks, the witnesses' disagreements and how each was resolved, conventions and their reasons, misprints kept.
- **B. Contents of the printing** with the real section pages (from the survey).
- **C. Concordance** with the standard edition (from `vt-check`).
- **D. Index of persons and works**, built by script from the literal with the translator's notes excluded; pages checked by script.
- **Glossary** from `glossary.csv`.

## Figures
A sub-agent finds every figure from the contact sheet, crops each at full resolution (IIIF region where available), applies a gentle contrast curve that keeps marks, and writes one row per figure to `figures/figures.csv` (copy `templates/figures.csv`; columns `n,file,original,page,image,region,overlays,placement,labels_note`, defined in method §8). The draft caption and English key go in the translation as the `**Figure N.**` line after the image, not in the list. Measure label positions for English overlays at this stage, at the book's type size, and write them to `figures/overlays.json` (format: bench-kit `docs/figure-labels.md`). Processing notes may go in `figures/FIGURES.md` as prose; tools read only the CSV. The author's own references to figures stay as written, with the figure number added in the insertion brackets. Credit the image source as the library requires.

## Notes, Translator's Note, chronology, concordance
- Check notes against primary sources and printed editions, read in page images; resolve each doubt or state what is not known (rule 25). Once the text has settled, every note is read against the page in the note check (`vt-check`, rule 27).
- List the monographs on the source text and mark each consulted or not; the Translator's Note names those not consulted, and says so where the checks read only digitised material (rule 30).
- Record the source URL and caption of every image (portrait, cover, figure) when it is first used, with rights and provenance as separate entries in the third-party register. Identify a sitter from a captioned source that names the person; an image on a page about the person is a lead, not a source.
- The Translator's Note is the only place that discusses the two versions; it lists the English words still shared by two source terms (rule 22).
- A chronology of the author from the fact sheet, sourced where only one source gives a fact.
- The concordance goes in the book only once checked against the standard edition; otherwise the Translator's Preface gives the overall correspondence.
- Edit the masters; appendix files outside them are copies (rule 26).
