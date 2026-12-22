# Learning path

A running record of what was studied, in order, with the note files and the key findings, so it can be revised later. The plan and dates are in `README.md`, and per-day scores and questions are in `STUDY-TRACKER.md`.

**How each topic is studied:** 1) theory in detail, 2) practical (predict first, then run), 3) write notes as a theory file plus a practical file in the same folder.

To find a note file by topic (with links), see [TOPIC-INDEX.md](TOPIC-INDEX.md).

Last updated: 22 Dec 2026.

---

## Followed so far

### Phase 1: core mental models

| When | Topic | Notes | Key findings to remember |
|---|---|---|---|
| Weeks 1–2 | Document model, mapping, text vs keyword, arrays vs nested, multi-fields, dynamic mapping risks | `Phase 1/Week 1 and 2/note 1–4.txt`, `Multi-Fields*.txt` | Note 4 had 3 errors, found while revising |
| Weeks 1–2 | Analyzers, tokenizers, token filters, index vs query analyzer, synonyms | `advanced/Tokenizers_*`, `TokenFilters_Practical`, `Analyzers_Practical`, `Index_Vs_Query_Analyzers` | Order: char filters, tokenizer, token filters. `synonym_graph` at search time, flat `synonym` at index time. Stemming applies to the query too, so `happy` and `happi` match |
| Weeks 1–2 | Bool query, query vs filter context | `advanced/Bool.txt` | Filter clauses add no score |
| 6–13 Nov | Filter caching (node query cache) | `advanced/Filter_Caching_And_Perf.txt` | Cached after 5 uses. `term` filters never cached. A segment needs >= 10k docs and >= 3% of the shard. Refresh does not invalidate older segments. `now` in a range gives a new key every time |
| Week 3 | Nested: why, false positives, filter pitfalls | `Phase 1/Week 3/why_nested`, `nested_filter_pitfalls`, `advanced/nested_facts` | Object fields lose item boundaries. Nested docs are hidden Lucene docs |
| 15 Dec | Nested scoring, sorting, `inner_hits` | `nested_scoring*`, `nested_sort`, `sort*` | `score_mode`: avg (default), max, min, sum, none. Sort default mode: asc uses min, desc uses max. Nested query picks parents, the sort filter picks which nested docs feed the sort value. `missing` defaults to `_last`. `inner_hits` gives each matching nested doc with `_score`, `_source` and `_nested.offset` |

### Phase 2: scoring (Weeks 5–6)

| When | Topic | Notes | Key findings to remember |
|---|---|---|---|
| 17–18 Dec | TF, IDF, BM25 | `Phase 2/Week 5 and 6/term_frequency`, `idf`, `BM25`, `challenge/BM25_calculations` | Think of BM25 as rarity (idf) x saturating tf x length penalty. IDF `ln(1 + (N - n + 0.5) / (n + 0.5))`. Denominator is `tf + k x (1 - b + b x dl/avgdl)`. `b = 0` turns off length normalisation. Elasticsearch shows `(k+1)` as `boost = 2.2` in `explain` |
| 18 Dec | `match` vs `match_phrase` scoring (first pass) | `advanced/phrase_scoring.txt`, `phrase_scoring_practical.txt` | `match` adds the term scores. Slop is a maximum, not an exact count. Sloppy phrase frequency = 1 / (1 + distance). Slop decides who matches, the real distance decides the score |
| 21 Dec | `index_options`, positions | `advanced/index_options/index_options.txt`, `index_options_practical.txt` | `docs < freqs < positions < offsets`. Phrase queries need positions (HTTP 400 without). `match` works on a docs-only field with tf always 1 and field length counted as unique terms. `_termvectors` re-analyzes `_source`, so trust only `doc_freq`, `ttf`, `sum_ttf`. A removed stopword leaves a gap in the positions. The standard analyzer has no stopwords by default |

---

## In progress: S1, `match_phrase` and slop in detail

The first pass at scoring came too early, so S1 is being redone in order:

| Part | What | State |
|---|---|---|
| 1 | Positions, `index_options`, `_analyze`, `_termvectors` | Done, notes written |
| 2 | `match_phrase` basics: case, stemming (standard vs `english`), stopword gaps on query and doc | Done, notes in `advanced/match_phrase/` (pushed). Predictions 5 of 6 (query d: a removed stopword still takes a seat) |
| 3 | Slop: offsets and distance, reversed terms, three-word phrases, stopword gaps, repeated terms, array gap | Done, notes in `advanced/slop/` (written, not pushed yet). Predictions: 5 of 6 on `slop_lab` (the miss was forgetting to subtract the query position), all right on `slop_lab2`. Only `fox quick` at slop 3 and 4 are derived, not run |
| 4 | Variations: `match` with `operator: and` vs `match_phrase`, `match_phrase_prefix` | Not started |
| 5 | Scoring | Done early, see `phrase_scoring*` |

---

## Upcoming

### Block 2: scoring fundamentals (plan dates will move back, see the tracker)

| Day | Topic |
|---|---|
| S2 | Why exact matches rank higher and long docs rank lower: norms, length normalisation, `b` 0 vs 0.75 |
| S3 | How bool queries affect scoring: `should`, `minimum_should_match`, `must` vs `filter` |
| S4 | Filters and scoring, `match_all` score 1.0, `constant_score`, score 0 cases |
| S5 | Shard-level scoring differences, `dfs_query_then_fetch` |
| S6 | Explain API deep dive: rebuild a score by hand |
| S7 | Profile API, weekly review |
| S8 | Identical scores and ranking instability |
| S9 | Pagination score drift, stable paging |
| S10 | Challenge: predict a full ranking before running it |

### Later (from `README.md`)

Weeks 7–8 multi-field ranking and boosting, Weeks 9–10 advanced ranking control, Phase 2.5 Lucene and distributed internals, then aggregations (core, nested, pipeline), indexing and ingest, templates and mapping evolution, performance internals, vector search and kNN, hybrid search, operations, reliability, and the capstone.

---

## Carry-over to re-ask in future recall slots

- Which synonym filter goes at search time and which at index time, and why.
- Which segments never get cached: under 10k docs or under 3% of the shard (a segment needs both).
- Why `happy` still matches after stemming: the query is stemmed too.
- The BM25 formula shape: rarity x saturating tf x length penalty.
- Slop is a maximum. `match` adds term scores, it does not pick the best one.
- Slop: distance = biggest offset - smallest offset, where offset = doc position - query position. Reversed = 2 + words between. Words before the phrase are free.
- Array values: the next value starts at last position + 101, so crossing needs slop >= 100.

## Notes where a claim is not verified yet

- `index_options` cannot change on an existing field, and `keyword` fields default to `docs` (from ES docs).
- The `docs` field length counts unique terms (the numbers fit, the mechanism is from memory of Lucene).
- Now verified (22 Dec): reversed neighbours need slop 2 (+1 for each word between), `fox fox` needs two foxes at any slop, and an array boundary needs slop 100 (positions 1 -> 102 in `_termvectors`).
- Still derived, not run: `fox quick` on `slop_lab` at slop 3 and 4.
- `Filter_Caching_And_Perf.txt` still lists items to verify: `must` vs `filter` caching, deletes and merges, the request cache, a second entry for another range.
- Open TODOs in `nested_scoring_practical.txt` (the `sum`/`avg`/`min` runs and the extra doc) and `nested_sort.txt` (the Gladiator sort with and without filter, the `_first` variant).
