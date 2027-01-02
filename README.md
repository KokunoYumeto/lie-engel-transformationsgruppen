# Sophus Lie with Friedrich Engel, *Theorie der Transformationsgruppen* — German text and English translation

Volumes II and III of Lie's *Theory of Transformation Groups* (Leipzig: B. G. Teubner, 1890 and 1893), written with Friedrich Engel: the German text and an English translation, made by AI.

**For the phone:** *Theory of Transformation Groups, volume II*: [read](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Lie_Engel_Theory_of_Transformation_Groups_II_original_and_English.epub) (EPUB, 1.6 MB) · [to be read aloud](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Lie_Engel_Theory_of_Transformation_Groups_II_English_to_listen_to.epub); *Theory of Transformation Groups, volume III*: [read](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Lie_Engel_Theory_of_Transformation_Groups_III_original_and_English.epub) (EPUB, 2.2 MB) · [to be read aloud](https://kokunoyumeto.github.io/mathematical-classics-epub/books/Lie_Engel_Theory_of_Transformation_Groups_III_English_to_listen_to.epub) · [all books for the phone](https://kokunoyumeto.github.io/mathematical-classics-epub/)

| Volume | German and English | LaTeX | How it was made | Misprints | Hexagon |
| --- | --- | --- | --- | --- | --- |
| **II** (1890): contact transformations, function groups, groups of contact transformations | [PDF](volume-2/Lie_Engel_Transformation_Groups_II_German_and_English.pdf) (845 pages) | [source](volume-2/tex/) | [file](volume-2/how_it_was_made.yaml) | [144](volume-2/misprints.tsv), [10 remarks](volume-2/remarks.tsv) | [2612.04999](https://hexagonmath.org/2612.04999) |
| **III** (1893): the groups of the straight line, the plane and space, the foundations of geometry, the general theory, index to all three volumes | [PDF](volume-3/Lie_Engel_Transformation_Groups_III_German_and_English.pdf) (1,196 pages) | [source](volume-3/tex/) | [file](volume-3/how_it_was_made.yaml) | [235](volume-3/misprints.tsv), [38 remarks](volume-3/remarks.tsv) | [2612.05000](https://hexagonmath.org/2612.05000) |

**The English is new (24 December 2026).** The first English version was accurate, but often stiff. The whole text is now unstiffened and revoiced: it was translated again from the German, so that Lie is heard with his own voice. The meaning is the same, and every paragraph was read beside the German. [Some passages in German, in the first English and in the new](passages_before_and_after.pdf) show the difference. The files named "how it was made" give the instructions, the costs and what did not work, for anybody who wants to do the same with another book or another language.

**Volume I (1888) is not in this repository, because it is free online in the English of Joël Merker:** [arXiv:1003.3202](https://arxiv.org/abs/1003.3202) (Springer, 2015). Volumes II and III now follow his terms and his notation, so that the three volumes can be read as one work: *r-term group*, *composition*, *equally composed*, *excellent*, $`[X_i, X_k]`$. The sentences are not his. This is a separate translation, made by AI, and Merker has neither made nor reviewed it. For Volume III, Joël Merker’s [*Lie Algebras of Holomorphic Vector Fields in Dimensions 1, 2 and 3*](https://www.imo.universite-paris-saclay.fr/~joel.merker/10Pieces/cut-engel-lie.pdf#page=38) (December 2009 draft, Part II, pp. 42 ff.) gives a commented English translation of Chapters 1–4, and his [French translation](https://arxiv.org/abs/0910.0801) covers Chapters 20–23 of Part V (German pp. 393–523); for Volume III in Russian see L. A. Frai’s translation, edited by A. V. Bolsinov (2015, ISBN 978-5-4344-0272-9).

The original stands first and the English after it. The contents lead to both languages, a page number of the print in the margin opens the same place in the other language, and the chapters, sections, propositions, theorems, formulas and pages to which the text refers are links. An appendix has a guide to the notation, a German–English glossary with the places in Volume I or in other works, the misprints and remarks, an account of the translation, and the sources.

**The words, side by side.** The glossary of this book is not a list for it alone: [the German words of all our books side by side](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/glossaries/side-by-side/german.md) shows where the same word occurs in several of our books, what each has for it, and why, where they differ. Since 29 December 2026 that table is also the common list from which our translations start: one English word for one meaning, and the authors' own words kept with a note. Where this book has another English word for the same meaning, its next version takes the common one: 14 words (Bahncurve: path curve; Bedingungsgleichung: equation of condition; Bogenelement: element of arc, and others). All our glossaries stand together in [one collection](https://github.com/KokunoYumeto/mathematical-glossaries), where you can [look up a word](https://kokunoyumeto.github.io/mathematical-glossaries/) in all of them.

## Misprints, and places where more is at stake

The German keeps the misprints of the print, and the English has what is meant. A small circle marks such a place in both and leads to the list, which gives the reason wherever it is not plain. The corrections that Lie and Engel printed themselves are carried out in the English.

Where a statement needs more than another sign or index, the text stays as it is and a remark gives the calculation or an example. The most important:

- Volume II, p. 206, Proposition 7 of Chapter 9, on function groups: not true in general. The group $`p_1, x_1, x_2, x_3`$ with the subgroup $`x_1,\ x_1x_2+x_3`$ is an example.
- Volume III, p. 223, Proposition 3 of Chapter 11: the twisted cubics it names admit $`\infty^2`$ similitudes, but only $`\infty^1`$ movements. Only the straight lines remain there.
- Volume III, pp. 253 f.: the table of § 59 is not complete. The remarks name the missing cases.
- Volume III, p. 541: the proposition has to name two more groups, number 8 of p. 434 with $`c=-1`$ and number 6 with $`c=0`$. Both are similar to projective groups; the remark on p. 538 gives the substitution.
- Volume III, p. 697: Theorem 62 needs $`r-m\geqslant2`$, and Proposition 14, on the same page, needs $`n\gt m`$.
- Volume III, p. 802, Proposition 17 of Chapter 29, on groups with rational invariants: the condition, which is Maurer's, is sufficient but not necessary.

## How far the text was checked

All comparisons were made by AI; the model was Claude Opus 5.6 (Anthropic), at the effort named with each step.

- **The German.** Every word was compared by program with the machine reading of the scan, page by page; no line is missing (effort max). Forty-eight pages of the two volumes, drawn at random, were read sign by sign beside the scans by four readers (effort high). They found all 22 errors that had been hidden there as a test, and two of our own, both a u for a worn μ.
- **The English.** Nineteen readers (effort high) read all of it beside the German, 5,450 paragraphs. They found 131 of the 133 changes of meaning that had been planted there as a test, and 99 places were changed. After the terms of Volume I had been put in, six readers (effort medium) read all 5,990 sentences this had touched once more; they found all 48 errors planted there, and 135 places were mended.
- **Both.** Programs compared the formulas, numbers, notes and references of the two languages.

Some mistakes will remain, so consult the print where the exact wording or notation matters. Corrections are welcome through the [issues page](https://github.com/KokunoYumeto/lie-engel-transformationsgruppen/issues).

## How it was made

- German text: Gemini 4 Neon (Google) at extra-high effort, December 2026.
- First English version: GPT-6.2 Sol (OpenAI) at reasoning effort ultra, with pp. 1–7 and 404–406 of Volume II by Claude Opus 5.5 (Anthropic) at high effort; editing and typesetting by GPT-6.3 Astra (OpenAI) at maximum effort.
- The English of today: GPT-6.2 Sol at reasoning effort max, through the Batch API, on 24 December 2026, for \$10.76.
- Terms and notation, corrections, misprints, remarks, glossary and typesetting: Claude Opus 5.6 at effort max.
- Scope of earlier translations and editorial updates: OpenAI GPT-6.3 Astra (Codex, reasoning effort max) and Google Gemini 4 Carbon at high effort.
- Coordination: Floris Alderliefste.

The scans are those of the Internet Archive, [Volume II](https://archive.org/details/theotransformation02liesrich) and [Volume III](https://archive.org/details/theotransformation03liesrich). Our way of working is described in [this account of the method](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/editions/METHOD.md).

## Terms and notation

- [terms/glossary.tsv](terms/glossary.tsv): 231 German terms with the English word, the page of the print, the place in Volume I or in another work, and a remark.
- [terms/notation.tsv](terms/notation.tsv): where the notation of the English differs from that of the print.

## Building

Run `pdflatex main.tex` in `volume-2/tex/` or `volume-3/tex/` until the references settle (three runs).

## To translate it into another language

Start from `de.tex` in the folder of the volume. Build a glossary from works in the target language, and settle first the words that have more than one meaning (*gliedrig*, *Ordnung*, *ausgezeichnet*, *gleichberechtigt*). Translate the running text in parts of some 7,000 words with that glossary, for example through a batch API, including headings, notes and the words inside formulas. A program can set the formulas aside and put them back, so that the model returns only the words. Leave the mathematics, the page marks and the marks of misprints as they are, and compare each part with the German. The instruction we used stands in `how_it_was_made.yaml`.

## The earlier version

The edition of 20 December 2026 with the first English is in the [state of 22 December](https://github.com/KokunoYumeto/lie-engel-transformationsgruppen/tree/6ff5b77f867b), and as version 1 of [hexagon:2612.04999](https://hexagonmath.org/2612.04999) and [hexagon:2612.05000](https://hexagonmath.org/2612.05000).

## Rights

Sophus Lie died in 1899 and Friedrich Engel in 1941. The texts are in the public domain in the European Union and in the United States. The transcription, the translation, the corrections and the typesetting were made by AI. Any rights we hold in them are dedicated to the public domain under [CC0 1.0](LICENSE). The edition is published for educational, non-profit purposes, and we claim no rights we do not hold.

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
