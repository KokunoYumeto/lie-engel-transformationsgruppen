# Sophus Lie with Friedrich Engel, *Theorie der Transformationsgruppen* — German text and English translation

Volumes II and III of Lie's *Theory of Transformation Groups* (Leipzig: Teubner, 1890 and 1893), written with the help of Friedrich Engel. AI models transcribed the German from the scans and translated it into English.

| Volume | Reader | LaTeX | Also on Hexagon |
| --- | --- | --- | --- |
| II (1890): contact transformations, systems of differential equations, function groups and their invariants | [PDF](volume-2/Lie_Engel_Transformation_Groups_II_German_and_English.pdf) (853 pages) | [source](volume-2/tex/) | [2612.04999](https://hexagonmath.org/2612.04999) |
| III (1893): the groups of one, two and three dimensions, the foundations of geometry | [PDF](volume-3/Lie_Engel_Transformation_Groups_III_German_and_English.pdf) (1,210 pages) | [source](volume-3/tex/) | [2612.05000](https://hexagonmath.org/2612.05000) |

**Volume I (1888) is not in this repository.** Joël Merker has translated it into English: [arXiv:1003.3202](https://arxiv.org/abs/1003.3202).

The original stands first and the English after it. The contents lead to both languages, and a page number of the print in the margin opens the same place in the other language.
An appendix gives a glossary with references, a guide to the notation and a list of the sources.

## Completeness and checks

- Both volumes are complete in German and English, with the printed corrections; volume III also with its registers.
- The two languages were compared with each other. Selected passages were compared with the scans, among them the display on p. 93 of volume II and the statement on p. 399 of volume III.
- The text has not been read against the scans line by line from beginning to end, and nobody has certified the mathematical arguments. Corrections are welcome through the
  [issues page](https://github.com/KokunoYumeto/lie-engel-transformationsgruppen/issues).

## How it was made

- German text: Gemini 4 Neon (Google) at extra-high effort, December 2026.
- English: GPT-6.2 Sol (OpenAI) at reasoning effort ultra; pp. 1–7 and 404–406 of volume II from an earlier translation by Claude Opus 5.5 (Anthropic) at high effort.
- Comparison of the languages and glossary: GPT-6.2 Sol at reasoning effort ultra. Comparison of selected passages with the scans, editing and typesetting: GPT-6.3 Astra (OpenAI) at maximum effort.
- Coordination: Floris Alderliefste.

The scans are those of the Internet Archive, [volume II](https://archive.org/details/theotransformation02liesrich) and [volume III](https://archive.org/details/theotransformation03liesrich).

## Building

Run `pdflatex main.tex` in `volume-2/tex/` or `volume-3/tex/` until the references settle (three to five runs).

## To translate it into another language

Start from `de.tex` in the folder of the volume. Make a glossary from standard works in the target language first. Give a translation model short sections together with that glossary, for example through a
batch API, and have the prose in displays, tables and notes translated too. Keep the formulas, labels, citations and page marks. Give the new links a prefix of their own. Compile
until the references settle, then compare the two texts and test the links.

## Rights

Sophus Lie died in 1899 and Friedrich Engel in 1941. The texts are in the public domain in the European Union and in the United States. The transcription, the translation, the corrections and the typesetting were made by AI. Any rights we hold in them are dedicated to the public domain under
[CC0 1.0](LICENSE). The edition is published for educational, non-profit purposes, and we claim no rights we do not hold.

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
