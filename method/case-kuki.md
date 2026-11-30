# Case study: Kuki Shūzō, *The Problem of Contingency*

The first vector translation. A summary of what was done, for comparison with later runs. The project is listed on the [Vector Humanities site](https://vector-humanities.github.io/); its working repository is private, and the translation, the literal translation and the book are on the public [research bench](https://vector-humanities.github.io/kuki-bench/).

## Text
- Kuki Shūzō (1888–1941), 偶然性の問題 *Gūzensei no mondai* (Tokyo: Iwanami Shoten, 1935), a book-length study of contingency in its categorical, hypothetical and disjunctive forms. No complete English translation had been published.
- Translated from the 1948 fourth printing, National Diet Library Digital Collections, public domain in Japan. 331 printed pages, 174 image spreads.

## Run
- 20–21 October 2026.
- The coordinator translated the Introduction itself as the pilot; the translator set the register and the first glossary.
- Chapters 2 and 3 (with the Conclusion) went to two batches of seven parallel parts, each producing a literal version and a translation with editor's notes.
- A terminology pass followed the existence/being decision (rule 4), with checkers comparing every occurrence against the images.
- Seven read-through checkers compared the translation against the literal: 116 fixes applied (the run's log summed them as 106; its per-range figures, 17, 39, 19 and 41, give 116).
- External check of about twenty passages quoted from the 1966 French translation in the secondary literature; a concordance with the *Collected Works* (vol. 2) from 46 anchors.
- Apparatus: Preface from a sourced fact sheet, Translator's Note, four appendices (translation choices, contents of the 1948 printing, concordance, index of persons and works), glossary; 22 figures cropped from full-resolution scans with English keys.
- Book: three design samples, one chosen; a 250-page book built with Pandoc and Typst.

## Output
- Translation of 96,603 words (in the deposited build) with 481 translator's notes, and a literal version, sentence by sentence; both on the research bench (rule 21).
- A 238-page book, front matter in roman numerals, built with Vector Book: preliminary edition, version 1.1, deposited on Zenodo, [doi:10.5281/zenodo.24631692](https://doi.org/10.5281/zenodo.24631692) (rule 29).

## Cost
- Measured from the Claude Code session transcripts, 20 October to the end of 27 November, coordinating session and agents together. Translation (the translation session and its 104 subagents: translation, both versions, apparatus, book builds, checks against the page images, the note check): 1,826 million tokens through the models in 6,910 calls, 97.7% of them cache reads, 4.83 million of them output; $783 at Anthropic's API list prices with caching as it ran. Tooling (the research bench, Vector Book, the imprint and this repository, 15 subagents): 1,541 million tokens, $582. Together 3,367 million tokens, $1,365.
- Tokens by stage of the translation: first translation (20 and 21 October) 598 million; revision, apparatus, book and other work (22 October to 8 November) 285 million; term checks against the page images (9 and 10 November) 425 million; 11 to 26 November 9 million; note check and book 1.1 (27 November) 509 million.
- The work ran on a subscription shared with other work, so these prices are what the same calls would cost through the API, not what was paid. This replaces the figure of 4.8 million tokens in earlier versions, which did not count the coordinating session.

## November 2026
- **Capitals for three pairs** (9 November): 根據 Ground and 理由 ground, 邂逅 Encounter and 遭遇 encounter, 樣相性 Modality and 樣相 modality; 217 edits on 66 pages, after agents had read every page image and matched each of these English words to its Japanese.
- **Page reading** (10 November, method §7.6): ten readers read both versions against the images and found 28 errors of meaning, 31 queries, 180 places where one English word stood for two terms and 101 departures from the glossary; 86 edits on 26 pages.
- **Shared words separated** (10 November): 451 edits on 157 pages (基礎づける found, 基く rest on; 契機 moment, 瞬間 instant; 規定 determination, 限定 delimitation, 決定 decision; free-standing 偶然 the contingent, 現實 the actual), 52 proposals dropped; then 71 edits separating 必然, 可能, 不可能 from their -性 forms. "Determine" still renders both 規定 and causal 決定, and the Translator's Note lists the words that remain shared.
- **Positional reading** (12 November): macOS Vision read all 331 pages, a box for each character, with IIIF annotations on the library's canvases (method §2).
- **Notes** (27 November): fourteen notes, chosen by the translator, checked on the full-resolution images and against primary sources; a wrong page number (Poincaré) and two digrams printed reversed were corrected.
- **Book** (27 November): Translator's Preface, Translator's Note and Chronology in roman numerals; an epigraph from Kuki's gravestone; the unchecked concordance taken out of the book and kept in the repository.
- **Queries closed** (27 November): the translator went through the queries left by the separation passes in one sitting: "ground" kept for 理由 and 根據 alone, free-standing 偶然 as "contingency" in Chapter 3 §14 and the Conclusion; 17 lines changed in 5 files.
- **Every note** (27 November, rule 27): eight readers checked all 481 notes against the page and the sources, checks A to F: 427 correct, 47 fixes (24 transcription, 11 facts, 9 consistency, 3 wording), 11 queries; 45 fixes applied. The note check also found 必然－偶然者 rendered two ways, and the translator fixed "the necessary-contingent" throughout. One correction (肌 to 𩨒) needed a font for a single character (rule 28). The text after this check is version 1.1.
- **Deposit** (28 November, rule 29): DOI reserved, printed on the imprint page and back cover, PDF uploaded and checked by checksum, then published under CC BY 4.0; the book alone, the literal version staying on the bench. The record links the page images (NDL, doi:10.11501/1037966), this method, Vector Book and the bench.

## Open
- Not yet checked against the *Collected Works* or against Omodaka's French in full; the 1935 and 1948 printings not compared.
- Monographs on the book not consulted: Ebersolt, *Contingence et communauté* (2021, print only) and the Japanese monographs of Murakami (2006), Furukawa (2015) and Miyano (2019); to be named in the Translator's Note in version 1.2 (rule 30).
- The chronology gives Kuki's 1929 post at Kyoto as lecturer where Nara (2004) has assistant professor; to be checked against a Japanese source.
- About 590 source words still to be added to the literal at first use (rule 21).
- The translator read samples and particular passages, and decided every change from the page reading, but did not read every sentence against the image. The sample review in method §10 was not run.
