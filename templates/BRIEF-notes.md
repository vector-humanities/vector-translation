# Brief: note check, [batch N]

Method §7.7; rule 27. From the Kuki note check (481 notes, eight readers, November 2026).

You are checking the translator's notes in an English translation of [author, title, printing]. Every translator's note begins "[Tr.]". Your job is to find errors of fact and of transcription in the notes and to report them with evidence. You do not edit the translation.

## Input

Your batch file gives, for each note:
- its label, section and the source page where it is called (none for front matter);
- `IMAGES`: a reading-size image of that page and the full-resolution page;
- `POSITIONAL READING`, where the project has one: a machine reading of the page with a box for each line and character, in the full-resolution image's pixels. Use it to find where a word is; it misreads single characters, Latin and figures. The image is the authority;
- the text of the translation where the note is called, and the note itself.

[Describe the script: direction, character forms of the printing, any old forms to expect.] To read small print, crop the full-resolution image around a box and enlarge it before reading. Put crops in [scratch folder], with your batch number in the name.

## What to check, in this order

A. **Source language quoted in the note** (the author's words, a classical text, Greek, Latin, a European language): it must match the page character for character, in the forms the printing uses, with the page's own punctuation. Copy from the page, not from a received, modern or punctuated edition; if the received text is needed, give it in a separate clause. Check every character on the image.

B. **Romanisation**: [the project's system]. Report only real errors (a wrong word, a missing or wrong diacritic that changes the word).

C. **The note's own translation** of a quoted passage: it must say what the source says. Report mistranslations, omissions and additions, not matters of style.

D. **Facts**: names, life dates, titles and their dates, places, publishers, who said or wrote what, sources of quotations (text, chapter, section). Verify each with a reliable source and give its URL: primary texts in page images or scholarly online editions first, then reference works, authority files and catalogues. Wikipedia may point to a source but is never enough on its own. Descriptions of figures are facts too: check them against the figure.

E. **Consistency**: the note must agree with the sentence it annotates (the same reading, the same page, the same names; a translation in the note must match the sentence as it now stands) and with the term rules: [the glossary's core renderings].

F. **Wording a published note should not carry**: hedges a check could resolve ("not certain", "check before citing", "probably", "reading uncertain"); internal labels (note ids, image numbers, file names); references to the literal version, to working files or to apparatus the book does not have; [house-style faults: dashes, spelling]. Resolve the point and give the fix if you can, or report it as a query.

Do not report matters of style or taste beyond F. Do not rewrite notes that are correct.

## Output: write as you go

Append to your output file after each note, before reading the next, with a new append each time:

```
OK | <label>

FIX | <label> | <check letter>
OLD: exact text copied from the note, long enough to be unique in it
NEW: the same text with the correction and nothing else changed
WHY: one plain sentence
SOURCE: URL, or "page image" with what it shows

Q | <label> | <check letter> | what you could not settle, what you found, and where
```

One FIX per correction. Write in plain British English.

## Rules

- Write only to your output file and your crops. Do not edit any other file, do not use git, do not download files (reading web pages is fine).
- Do not guess. If a source cannot be reached or does not settle the point, write a Q line.
- Final message: the number of notes checked, FIX lines and Q lines.

The coordinator converts FIX lines to a change list (`ORIGIN: internal`), the translator decides the queries, and after any FIX that introduces a new character the glyph sweep is run (rule 28).
