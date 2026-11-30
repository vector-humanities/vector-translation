# Rules from practice

Each rule below comes from something that went wrong, or had to be corrected, in the first vector translation (Kuki Shūzō, *The Problem of Contingency*, October 2026). The incident is given so that the rule can be judged, and dropped if a new text makes it irrelevant.

## Source

**1. Translate from the images unless the OCR has been tested.**
The OCR of the pre-war vertical Japanese was unusable: 偶然 (contingency) came out as 借然, 必ず as 流す. It was kept for searching only. For a new script or typeface, test the OCR on a sample page against the image before deciding what it is good for.

**2. Survey every page before partitioning.**
The printed contents gave wrong section pages throughout, which cost three rounds of boundary corrections between parts. The author's own preface stood on an unnumbered page before the contents and was found only at the book-design stage. A contact sheet of every image in the first hour would have shown both.

**3. Set boundaries by headings, not page numbers.**
Headings fall partway down pages. Each part runs from its first heading to the next part's first heading; page numbers in a brief are approximate and say so.

## Terms and register

**4a. Build a translation corpus before the pilot, and keep it as a reference.**
On the first run, existing translations were consulted as they came to hand: a specialist's draft of the opening section, a thesis quoting the French translation, an essay with its own renderings. Each changed the translation, and each arrived late: the existence/being correction after two chapters, the French readings at the end. A corpus collected first, of the work's translations, the author's other translated works and the circle that shares its vocabulary, gives the glossary attested alternatives from the start and keeps the scholarly finds (identifications, readings, disagreements) in one place for the notes, the Preface and the translation-choices appendix. It records alternatives; the translator still decides.

**4. Collect existing translations before the pilot, and fix the core terms against them.**
Two distinct Japanese terms (存在 and 有) were both rendered "being" for two chapters, the default of the English philosophical corpus. A specialist's draft of the opening section showed the distinction (existence and being). The correction then needed a terminology pass over the whole book, with every occurrence checked against the image.

**5. Count competing renderings after every merge.**
Drift is visible in counts before it is visible in reading. `vt_check.py --glossary` reports each glossary term's rendering and its listed competitors.

**6. Agree the register on a page, not a description.**
A list of style rules produced varied results across agents. One page revised by the translator and given as the model does better.

**7. The translation adds nothing absent from the literal.**
The read-through of the whole book found 116 faults in the translation. None reversed the argument; most were added inference words ("therefore" where the source has "and"), dropped hedges and moved emphasis. Glosses go in marked notes, insertions in marked brackets, and nothing else is added.

**8. Never drop the literal version, and make it the master.**
The literal version was skipped for one chapter to save time and had to be restarted. Every later correction to the translation was found by comparing it with the literal.

**9. Run the read-through per part, as parts return.**
On the first run it came at the end, as a separate stage over the whole book. Run per part, it finds faults while the brief can still be corrected for the parts not yet drafted.

**10. The literal version and the translation from one agent are not independent.**
Both versions come from the same reading, so comparing them cannot catch a misreading they share. Hard passages (verse, classical quotation, logic notation) get two independent literal drafts and a third agent to compare them. These remain internal checks: a second draft by the same model is recorded as "same model", and one by a different model family as "other model", which still shares the corpus. Witnesses are human readers with the source, earlier translations, and the translator's sample review (method §7.4).

## Conventions

**11. Decide every convention once, before the first batch.**
On the first run the following changed mid-run, and each change needed retrofitting across finished parts: footnotes or inline glosses; the brackets for insertions; citation form; era dates; how verse and classical Chinese are presented. `templates/conventions.md` lists them.

**12. Mark everything the translator adds.**
Glosses had begun to sit unmarked or inline in the author's sentences. All translator's notes now carry a fixed prefix ("Tr."), and every insertion into the author's text stands in marked brackets (on the first run, 〔 〕, the Japanese editorial convention).

**13. Footnote labels unique per section, one definition each.**
Labels collided when parts were merged. Labels now carry chapter and section (`c3s8-4`), and the check counts definitions per marker.

## Agents and checks

**14. Delete an attribution that cannot be verified.**
Agents supplied names, dates and identifications in notes that could not be traced. The attribution pass checks each one against a named source or the reference manager; one that fails is deleted, not hedged, since a hedged date still lodges in the reader's head.

**15. Scripts check everyone, the coordinator included.**
A footnote-matching regular expression in one of the coordinator's own scripts ate newlines and merged note definitions into paragraphs; banned words entered through the coordinator's edits. The integrity checks run after every write, whoever made it.

**16. One change-list applier, with a dry run.**
Four ad hoc appliers grew up during the run. `tools/vt_apply.py` is the single one: it reports every match before writing and refuses an edit whose old text does not match exactly once.

**17. Persist as you go.**
Agents append each section to their output file on completion, so that an interrupted agent loses one section, not a part.

## Book and publication

**18. Build the book from the first merged chapter.**
Problems appeared late: tables that could not break overprinted the glossary page, notes inside captions were dropped, bold became italic, and characters were missing from the font stack. Each would have shown in a one-chapter build.

**19. Keep the private log out of the repository, and scan before every push.**
The first push of the Kuki repository included the private working log, email addresses and local paths. They were removed and the history rewritten. Correspondence and contacts stay in a private log outside the repository.

**20. Third-party scholarship stays out of public repositories.**
Copyrighted secondary material used for checking, and the full texts of the translation corpus, are kept in the translation's private repository and never committed to a public one. The corpus texts are removed, from the history too, once the translator signs off the translation, and only after two separate commands from the translator, so that a mistaken instruction cannot delete them.

**21. Publish the literal version with the translation.**
Two Japanese terms, 存在 and 有, were rendered "being" for two chapters, the default of the English philosophical corpus, and the translation read smoothly throughout. No check the agents ran on their own output found the drift; a specialist's draft of the opening section, made outside the run, showed it. A text judged by how well it reads in English pulls towards default English, and only a reader with the source in hand can see where it has. The literal version is published as a file, the Markdown with its page markers, alongside the translation, in a public repository or on the research bench, and gives the source word in brackets at the first use of each glossary term in each section, so that a reader of the source language can follow the renderings. The bracket for source words differs from the bracket for the translator's insertions (conventions, row 5), so that a reader can tell a source word from an insertion: on Kuki, insertions in 〔 〕 and source words in [ ]. It is not set as a book; facing pages remain a later option. Whether the deposit carries it as well is decided before the deposit is published (rule 29): the Kuki deposit holds the book alone, and the literal version is on the bench.

## From the second reading of Kuki (November 2026)

**22. Give each source term its own English word.**
After the read-through, a reading of every page against the images found 180 places where one English word stood for two of Kuki's terms: "ground" for 根據 and 理由, "encounter" for 邂逅 and 遭遇, "modality" for 樣相 and 樣相性, "moment" for 契機 and 瞬間, "determination" for 規定, 限定 and 決定, "contingency" for 偶然性 and free-standing 偶然. Separating them took 217 edits for the three pairs the translator kept apart with a capital, 451 for the others and 71 for the modal terms (必然, 可能 and 不可能 apart from their -性 forms). Fix a distinct English word for each glossary term before the first batch. Test a proposed separation against every use before adopting it: 決定 as "decide" failed for its causal uses, and all 30 edits proposed for them were dropped. List in the Translator's Note the shared words that remain. A compound rendered one way in one note and another way in another is a glossary decision, made once and applied everywhere: one Kuki note explained 者 in 必然－偶然者 as "entity" while another note and the text had "the necessary-contingent", which the translator then fixed throughout, with a glossary row. `vt_check.py --glossary` reports any English rendering the glossary gives for more than one source term, and counts renderings that differ only by case separately.

**23. Read both versions against the page images once the other checks are done.**
The read-through compares the translation with the literal, so it cannot find a fault the two share. Ten readers, each with a block of pages, read both versions against the 1948 images after every other pass and found 28 errors of meaning: a dropped clause and a dropped sentence, modality strengthened or weakened ("too" for "originally", "in order to" for "only in order to"), a misread reflexive, 目的々 read as "purpose" where Kuki means "teleological". They also found a wrong citation page, romanisation and transcription faults in the notes, and working notes left in the masters. 86 edits on 26 pages were applied, each checked on the scan first.

**24. Settle doubts on the full-resolution image, and match symbols by shape.**
Readers worked from crops about 1,000 pixels wide. Of four readings left doubtful at that size, three were settled at once on the full-resolution page. Two of Kuki's digrams were printed reversed because their Unicode characters had been chosen by name: Unicode draws "lesser yang" and "lesser yin" the other way up from his figures. A doubtful reading goes back to the full-resolution image before it is kept as a doubt, and every symbol is compared with the print by shape.

**25. Check notes against primary sources and printed editions, and publish no hedges.**
Notes in the Kuki book still said "not certain" or "check against the edition before citing" where the check could be made. A date for Löwith came from Wikipedia until an account of the primary sources replaced it, and Longfellow's translation of a Goethe poem was quoted from web copies that differ from the 1872 printing in three places and date it 1845. A note in the published apparatus resolves its doubt from a primary source or a printed edition, read in page images, or states plainly what is not known.

**26. Edit the masters, not the copies.**
The book prints Appendix A from the translation master, and `front-and-back-matter/` held a copy of it. An edit made only to the copy did not reach the book. Every change goes into the masters; a copy is regenerated from them or checked against them.

## From the note check and the deposit of Kuki (November 2026)

**27. Check every note against the page in a pass of its own.**
The page reading of the text (rule 23) did not catch faults in the notes. Eight readers then took all 481 translator's notes, about 60 each, and read each note against the full-resolution page and, for its facts, against a primary source or reference work, in a fixed order (template `BRIEF-notes.md`): A, the source language quoted in the note, character by character; B, romanisation; C, the note's own translation of a quotation; D, facts, each with a URL; E, agreement with the sentence annotated and the term rules; F, wording a published note should not carry. 427 notes were found correct, 47 needed a fix and 11 went to the translator as queries; 45 fixes were applied. Of the 47, 24 were transcriptions: classical Chinese punctuated from a modern edition where the 1948 page has only reading marks (9), post-war character forms for pre-war ones (黑, 竝, 淺, 釀), a missing iteration mark (3), a wrong character, Greek the page does not print, and a citation misread at low resolution (Aristotle Λ, read as Δ). Eleven were facts (a page range, a dictionary claim credited to Kuki that belongs to Zhu Xi, two colleagues who never overlapped at Kyoto, descriptions of figures, a sutra quotation made of two phrases from different places), nine disagreed with the sentence or the term rules, and three were working text (an image number, a reference to editor's notes the book does not have). Quotations in a note are copied from the page, not from a received or punctuated edition. A note's translation of a quotation is checked against the sentence it annotates after the last change to that sentence. Internal labels (note ids, image numbers, file names) never appear in text a reader sees.

**28. Sweep the glyphs after any correction that brings in a new character.**
A correction in a note on p. 30 (肌 to 𩨒, a character in a quotation from the *Liezi*) put into the text a character none of the book's fonts had. A font for that one character (Hanazono Mincho) was added to the font list, and the next sweep found no missing glyphs. After any change that introduces a character, run the glyph sweep before the build is accepted, and add a fallback font rather than substituting a similar character.

**29. Reserve the DOI, print it, then deposit the file that carries it.**
The Kuki book was deposited on Zenodo with its DOI on the imprint page, the back cover and in the PDF metadata. The order was: reserve the DOI on the draft record, write it into `book.toml`, rebuild and check the book, upload the PDF, compare Zenodo's checksum with the local file, publish. Files cannot be changed once a record is published, so what is deposited (the book alone, or the book with the literal version and source files) is decided before. On Kuki the translator deposited the book alone, reversing an earlier plan to deposit the literal version too. Zenodo has no translator role among its creator roles: the author was entered as the creator, the translator as a contributor with the role Editor and named in the description, so Zenodo's generated citation omits the translator, while the citation printed in the book names the translator. The README still gave 244 pages and about 98,000 words when the deposited PDF had 238 pages and the translation 96,603 words; counts quoted in a README or a record description are taken from the build of the file deposited.

**30. Say which scholarship on the text was not consulted.**
The Kuki translation was checked against the texts in its corpus and against primary sources online. It did not consult the French monograph on the book (Ebersolt, *Contingence et communauté*, 2021), which is in print only, or the Japanese monographs (Murakami 2006, Furukawa 2015, Miyano 2019), though the bench's Library lists them. A method that reads only digitised material says so. Before publication, list the monographs on the source text and mark each consulted or not; print-only scholarship is ordered or borrowed, or the Translator's Note names it as not consulted.

**31. Search the sources before reporting a text as absent.**
Asked whether a monograph on Kuki was held, an agent said it was not; the PDF was in the local sources folder and attached in the reference manager. Search the sources folders and the reference manager's attachments by author name before reporting that a text is not held.
