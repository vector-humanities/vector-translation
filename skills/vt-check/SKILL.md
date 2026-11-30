---
name: vt-check
description: Stage 5 of a vector translation. Run checking passes with parallel checker sub-agents that return change lists: internal passes (read-through of the translation against the literal, terminology, attribution, concordance, page reading, and a check of every note against the page) and witness checks from outside the agents (earlier translations, human readers of the source, the translator's sample review), recorded apart. Apply the change lists with the dry-run applier. Use after parts are merged, when a core term changes, or before the apparatus.
---

# Checking passes

Method §7; rules 4, 7, 9, 14, 16, 22 to 24, 27. Templates: `BRIEF-readthrough.md`, `BRIEF-terms.md`, `BRIEF-attribution.md`, `BRIEF-notes.md`, `BRIEF-external.md`, `change-list.md`.

Checkers never edit the translation. They return change lists; you apply them.

Keep the two kinds of check apart. **Internal** checks are those the agents run on their own output (passes 1, 2, 3 and 5, the page reading, the note check, the integrity checks, and second drafts of hard passages, marked "same model" or "other model"). **Witness** checks are readings from outside the agents' series: human readers with the source, earlier translations, and the translator's sample review. Every change-list entry carries `ORIGIN: internal` or `ORIGIN: witness <ID>`.

## Passes
1. **Read-through** (per part, as parts return): the translation against the literal; ADDS, DROPS, CHANGES, RULE. Problems in the literal come back in a separate list; check them against the image yourself.
2. **Terminology** (whenever the translator changes a core term): every candidate English word checked against the image; only translations of that term change. Split the text into ranges across parallel checkers.
3. **Attribution** (before the apparatus is finished): every name, date and identification in the translator's notes checked against a named source. Unverified claims are deleted.
4. **Witness checks**: one record per witness, `checks/witness-NN.md` from `templates/witness.md`, saying what the witness did not see. Earlier translations and quotations come from the corpus (`corpus/finds.md`, `corpus/terms.csv`), aligned by page; human readers of the source are named with what they read; the translator's sample review (method §10) is recorded the same way. Differences are resolved against the image; changes carry `ORIGIN: witness <ID>`; attested alternatives go to the translation-choices appendix. Name the witnesses for each section in the `Witnessed by` column of the provenance table in `STATUS.md`.
5. **Concordance** (once): pages of the printing translated paired with the standard edition from every page reference the literature gives with a quotation; anchors graded HIGH, MEDIUM, LOW; check that both page series increase together; a locating rule of thumb, labelled not for citation.

## Applying
```
python3 tools/vt_apply.py fixes-*.md --target translation=<file> --target literal=<file>
```
Read the dry run. Refused entries (no match or several) go back to the checker or are fixed by hand. Entries that would reverse a decision in `STATUS.md` go to the translator. Then `--write`, then `vt_check.py`, then log counts by type and by origin (the dry run and the write both report applied changes per origin) in `STATUS.md`.

## Disputes
Where a checker and the draft disagree on a reading, look at the image yourself. If it is still unclear, put it to the translator with the source text, both readings and your view.

## Page reading (after the other passes)
Readers with a block of pages each read both versions against the page images (method §7.6; rules 22, 23): errors of meaning shared by the two versions, English words standing for more than one source term, glossary departures, citations, romanisation, leftover working text. Merge their lines into one change list; the translator decides; check each change on the scan before applying it. Look at every doubtful reading again on the full-resolution image, and match symbols to the print by shape (rule 24). Run `vt_check.py --glossary` for shared renderings (SHARED) and pairs kept apart by case (CASE).

## Note check (after the page reading)
Rule 27; method §7.7. Split the notes into batches of about 60 and give each reader a batch file (label, section, source page, the reading-size and full-resolution images, any positional reading, the sentence annotated and the note) and `BRIEF-notes.md`, filled in with the script, the romanisation system and the core term rules. Checks A to F, in order: source language quoted in the note, character by character from the page (not from a punctuated edition); romanisation; the note's own translations; facts, each with a URL; agreement with the sentence and the term rules; wording a published note should not carry (hedges, internal labels, references to the literal or to working files). Readers write OK, FIX or Q after each note. Convert FIX lines to a change list (`ORIGIN: internal`), dry run, apply what the translator accepts, and log counts by check letter in `STATUS.md`. A compound rendered differently in two notes is a glossary decision for the translator (rule 22). After any fix that brings in a new character, run the glyph sweep (rule 28).

## Queries
Queries from every pass go to the translator, who closes a query file in one sitting; log the decisions in `STATUS.md`. Do not leave a query file open across a release.

## Before reporting a text as absent
Search the sources folders and the reference manager's attachments by author name (rule 31).

