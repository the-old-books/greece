# Greece

Run `make` to open the lead book. Run `make help` or use completion to see the available book targets.

Run `make check` to validate the verse data. `make rebuild-BOOK` typesets a fresh PDF into `build/`. `make build` stages the checked-in reading PDFs from `editions/`. The Iliad and Odyssey open with the series cover, Greek lettering, and a page on Homer’s accent marks.

The editable sources were copied from We The Nameless at `0bce6b76093f0943b92317d7b3982b3f4739fbd1`. Each verse block has an original, an English translation, and a slot for future commentary. The edition READMEs explain numbering, source witnesses, and which alignments still need review.

## Editing the Greek editions

- The opening specimens are editable in [Iliad front matter](greece-iliad/frontmatter.tex) and [Odyssey front matter](greece-odyssey/frontmatter.tex).
- For commentary, follow the verse blocks in [Iliad Book 1](greece-iliad/tex/01-iliad/01.tex) and [Odyssey Book 1](greece-odyssey/tex/01-odyssey/01.tex). Each block’s first argument is the polytonic Greek, the second is English, and the third is the editable commentary slot. Normalization regenerates the first two from corpus data and carries forward the third.
