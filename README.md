# Swedish parliamentary motions on education: preprocessing lists and topic chain explorer

Preprocessing lists and the topic chain explorer for the project report *Tracing Thematic Change Reproducibly in
Swedish Parliamentary Motions on Education, 1985/86–2025/26* (Rebecca Lagerkvist, Stockholm University, LIS070,
autumn 2026). The corpus is the motions referred to the Committee on Education (UbU), sessions 1985/86–2025/26.

## Files

| File | Content |
|---|---|
| `boilerplate_phrases.txt` | 467 words and phrases removed from the text (political boilerplate, scanning artifacts, time expressions) |
| `lemma_corrections.txt` | 36 corrections of Stanza lemmatization errors |
| `stopwords_supplementary.txt` | 135 words added to NLTK's Swedish stopword list |
| `period_explorer.html` | The topic chain explorer |
| `chains.csv` | The 32 topics (8 chains × 4 bins): name, share, seed stability, link to the next bin |
| `word_clouds.csv` | The 20 most relevant words of each topic: rank, probability, persistence |

Each file describes its format in its first lines.

## Topic chain explorer

**Open it as a web page:** https://rebeccalagerkvist.github.io/lda_parliamentary/period_explorer.html

The explorer shows the eight topic chains across the four time bins. For each topic it shows a word cloud of the
20 most relevant words (relevance with λ = 0.6; Sievert and Shirley, 2014), the topic's share of the bin's motions
and its seed stability (stable = found again in at least 3 of 4 other seed models). Word size shows the word's
probability in the topic, on one scale per chain. Word colour shows in how many of the chain's bins the word
appears. A weak link between two bins (cosine below 0.50) is marked with its value.

The page is built only from `chains.csv` and `word_clouds.csv`. The two files can be joined on `chain_name` and
`bin` (1 = 1985/86–1993/94, 2 = 1994/95–2005/06, 3 = 2006/07–2013/14, 4 = 2014/15–2025/26).

## Order of the preprocessing steps

1. Lemmatization with Stanza's Swedish model.
2. Boilerplate removal (`boilerplate_phrases.txt`) and lemma corrections (`lemma_corrections.txt`).
3. Normalization: digits removed, punctuation inside words turned into spaces, single characters dropped.
4. Stopword removal: NLTK's Swedish list plus `stopwords_supplementary.txt`.

## License

MIT License; see `LICENSE`.
