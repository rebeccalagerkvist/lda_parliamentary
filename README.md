# Swedish parliamentary motions on education: preprocessing lists and topic chain explorer

Word lists used to preprocess Swedish parliamentary motions referred to the Committee on Education
(Utbildningsutskottet, UbU), sessions 1985/86–2025/26, before topic modelling with LDA, and the explorer of
the resulting topic chains. They belong to the project report *Tracing Thematic Change Reproducibly in
Swedish Parliamentary Motions on Education, 1985/86–2025/26* (Rebecca Lagerkvist, Stockholm University,
LIS070, autumn 2026).

## Files

| File | Entries | Used for |
|---|---|---|
| `boilerplate_phrases.txt` | 467 words and phrases | Political boilerplate, scanning artifacts and time expressions, removed from the text |
| `lemma_corrections.txt` | 36 corrections | Known errors of the Stanza lemmatizer, corrected after lemmatization |
| `stopwords_supplementary.txt` | 135 words (129 not in NLTK) | Added to NLTK's Swedish stopword list (114 words) |
| `period_explorer.html` | 8 chains × 4 time bins | The topic chain explorer (see below) |
| `chains.csv` | 32 topics (8 chains × 4 bins) | The data of the chains: topic, name, share, seed stability, link to the next bin |
| `word_clouds.csv` | 640 words (20 per topic) | The words of the explorer's clouds: rank, probability, persistence |

Each list explains its format in its header; lines starting with `#` are comments.

## Topic chain explorer

`period_explorer.html` shows the LDA models of the four time bins (8 topics each) as eight topic chains, in
the order of the report's chain figure. For each topic: a word cloud of its 20 most relevant words, its share
of the bin's motions and its seed stability (in how many of 4 other seed models it is found again). A weak
link (cosine similarity below 0.50) is marked with its cosine.

**Open it as a web page:** https://rebeccalagerkvist.github.io/lda_parliamentary/period_explorer.html

(GitHub's file view shows the file as source code, not as a page. The page is self-contained, so the file can
also be downloaded and opened in a browser; an internet connection is needed only for the fonts.)

### Word size and colour

Each cloud shows the topic's 20 most *relevant* words (relevance with λ = 0.6), so a word can be shown because
it is distinctive for the topic even if it is not very frequent in it.

**Relevance** (Sievert and Shirley, 2014):

    relevance = λ · log P(word | topic) + (1 − λ) · log(P(word | topic) / P(word))

where P(word) is the word's share of all words in the bin's modeled motions (counted over the bin's vocabulary). With λ = 1 the words are ranked by
probability alone; lower values favour words that are specific to the topic. λ = 0.6 is the value Sievert and
Shirley found best for interpretation. Ranked by probability alone, words common in many topics (*behov*, *stöd*,
*förslag*) would fill most clouds.

The size shows the word's *probability* in the topic, P(word | topic):

1. **One scale per chain.** The 80 words of a chain's four clouds share one scale, from the chain's lowest to its
   highest probability.
2. **Square root.** The probability is square-rooted before it is placed on the scale, so that the most probable
   word does not dwarf the others and the rare ones stay readable.
3. **Font size.** The scale runs from 12 to 40 pixels.
4. **Shrinking.** If a word does not fit in a cloud, all four clouds of the chain shrink together (never below
   9 pixels) and the layout starts again, so the sizes stay comparable within the chain.

**Why one scale per chain.** The explorer is for following a theme across the bins, so sizes are comparable
within a box: a word that grows from one column to the next has a higher probability in the later bin. A common
scale for all chains would make the clouds of small or mixed topics, which spread their probability over many
words, almost unreadable, and the chains with dominant words would force every cloud to shrink. The cost is that
sizes are not comparable between boxes; the exact probabilities are in `word_clouds.csv`.

The colour shows the word's persistence: in how many of the chain's four bins the word is among the words shown
(key at the top of the page).

### The explorer's data as CSV

The explorer's data are also published as two CSV files (the first line of each describes the columns). The page is
built from these two files only, so it shows exactly the data published here. Each row
is a cell of the explorer, or a word in a cell, and the files are linked to the page through the chain and the bin:

- A **chain** is a box with a heading, for example *Förskola (Preschool)*.
- A **bin** is one of the four columns in a box: 1 = 1985/86–1993/94, 2 = 1994/95–2005/06,
  3 = 2006/07–2013/14, 4 = 2014/15–2025/26.

**`chains.csv`: one row per chain and bin**

| Column | In the explorer |
|---|---|
| `chain_name` | the heading of the box |
| `bin` | the column, 1–4 from left to right |
| `sessions` / `motions` | the bin's sessions and number of modeled motions, as at the top of the page |
| `topic_name` | the bold name above the word cloud |
| `share` | the percentage in the column header (0.0699 = 7.0%): the topic's mean proportion over the bin's motions |
| `found` / `of` | the stability chip, e.g. *stable (4/4)* or *unstable (0/4)*: in how many of 4 other seed models the topic is found again (cosine of at least 0.70 at two decimals); stable = at least 3 of 4 |
| `link_to_next` | the cosine of the link to the next column; below 0.50 (at two decimals) it is a weak link, shown as *Alignment uncertain: similarity …* along the dashed line before the next column |

Example: Preschool, bin 1 has `link_to_next` = 0.1340, the note *similarity 0.13* on the dashed line between
columns 1 and 2 of the Preschool box.

**`word_clouds.csv`: one row per word shown.** The 20 rows with the same `chain_name` and `bin` are the words of
that cloud:

| Column | In the explorer |
|---|---|
| `rank` | 1 = the most relevant word (relevance with λ = 0.6); not shown on the page |
| `probability` | the word's probability in the topic: the word size |
| `persistence` | in how many of the chain's bins the word is among the words shown: the word colour (4 dark blue, 3 mid blue, 2 light blue, 1 grey, as in the key at the top of the page) |

Two things to note:

- **Match on the name, not on the position.** The `chain` column numbers the chains as in the models (for
  example 1 = Preschool, 5 = Research), while the page orders the boxes by stable topics, strong links and seed
  models found.
- **`topic`** is the topic's number in that bin's model, shown on the page only in the tooltip of the percentage.

The two files can be joined on `chain_name` and `bin` (or `chain` and `bin`) to get each cloud's words together
with the topic's share, stability and links.

## Order of the steps

1. **Lemmatization** with Stanza's Swedish model (Qi et al., 2020).
2. **Boilerplate removal** (`boilerplate_phrases.txt`), matched on the original word forms of body text and title,
   and **lemma corrections** (`lemma_corrections.txt`); a wrong lemma marked with `*` is also corrected at the
   end of a compound.
3. **Normalization:** digits removed, punctuation inside words turned into spaces, single characters dropped.
4. **Stopword removal:** NLTK's Swedish list (`nltk.corpus.stopwords.words('swedish')`, 114 words, not copied
   here) plus `stopwords_supplementary.txt`, applied to the lemmatized, normalized text, so most entries are
   lemma forms.

Boilerplate is parliamentary and domain-specific language; stopwords are general Swedish words. Keeping them
apart lets the stopword list be reused for other Swedish texts.

## References

- Bird, S., Klein, E. and Loper, E. (2009). *Natural Language Processing with Python.* O'Reilly. (NLTK)
- Qi, P., Zhang, Y., Zhang, Y., Bolton, J. and Manning, C. D. (2020). Stanza: A Python Natural Language
  Processing Toolkit for Many Human Languages. *ACL 2020: System Demonstrations.*

## License

Licensed under the MIT License; see `LICENSE`.
