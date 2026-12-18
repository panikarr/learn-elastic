# Study Tracker (1 hour/day)

Revision of everything up to **term saturation** runs 6 Nov–18 Dec 2026 (re-planned on 13 Nov and again on 15 Dec after a break). New learning starts 19 Dec 2026 with the rest of Week 5–6 (scoring fundamentals). Dates are targets, not deadlines: if you miss days, shift everything after them.
The roadmap lives in [README.md](README.md). This file is the daily plan and the log.

---

## How every 1-hour session works

| Minutes | Step | What to do |
|---|---|---|
| 0–5 | Recall | Without looking at notes, answer yesterday's 3 questions out loud or on paper. Mark each right or wrong in the log. |
| 5–20 | Learn | Read the one topic of the day (your notes for revision days, the official docs for new topics). Stop at 15 minutes even if unfinished. |
| 20–50 | Hands-on | Kibana Dev Tools. **Predict first** (hits, order, rough score), then run, then explain any difference. Use `_analyze`, `_explain`, `_profile`. |
| 50–60 | Write and log | Save the practical as a `.txt` file in your existing style. Write 3 questions for tomorrow's recall. Fill in today's log row. |

Rules:
- Hands-on is at least half the hour. Reading alone doesn't count as done.
- If a prediction was wrong, that is the most valuable minute of the day. Write down why.
- Never start a new topic until yesterday's questions have been answered.
- If you miss a day, push every later day back by one day. Don't double up two topics in one hour.

## Done means

A topic is done only when all of these are true:
1. You wrote a practical file with queries you ran yourself.
2. You predicted at least one result before running it.
3. You can explain it in 3 sentences without notes.
4. Its README checkbox is ticked.

## Weekly review (last day of each 7-day block, replaces the hands-on step)

1. Count days done out of 7.
2. Tick the README items that meet "Done means".
3. Re-answer 5 random questions from earlier days. Anything missed goes back on the plan for next week.
4. Send me the log. I'll adjust the next block.

---

## Block 1: revision (6 Nov–18 Dec 2026, re-planned 13 Nov and 15 Dec)

Method: close your notes and write the answer from memory first, then open the notes to check. Re-run the practical queries cold.

| Day | Date | Topic | Notes to use | Hands-on |
|---|---|---|---|---|
| R1 | Fri 6 Nov | Document model and mapping: text vs keyword, arrays vs nested, multi-fields, dynamic mapping risks | note 1–4 | Redo the task mappings from note 4 from memory. Spot the errors yourself, since we found 3 in note 4. |
| R2 | Sat 7 Nov | Analyzers, tokenizers, filters, index vs query time | advanced/Tokenizers_*, TokenFilters_*, Analyzers_Practical, Index_Vs_Query_Analyzers | `_analyze` on emails, IDs, hyphenated words. Predict the tokens first. |
| R3 | Sun 8 Nov | Multi-fields, bool query, query vs filter context, filter caching | Multi-Fields*, Bool, Filter_Caching_And_Perf | Write a bool query with must, filter, should and must_not from memory. |
| R4 | Tue 15 Dec | Nested: why, false positives, filter pitfalls | why_nested, nested_facts, nested_filter_pitfalls | Reproduce the object-vs-nested false positive. |
| R5 | Wed 16 Dec | Nested scoring, sorting, inner_hits | nested_scoring*, nested_sort, sort*, multiple_nested_practical | Predict `score_mode` effects, then verify. |
| R6 | Thu 17 Dec | TF and IDF | term_frequency, idf | Hand-compute IDF for a 5-doc index, then compare with `_explain`. |
| R7 | Fri 18 Dec | BM25, field length normalization, term saturation. **Weekly review.** | BM25, BM25_calculations | Redo one score from the BM25 challenge by hand. |

---

## Block 2: Week 5–6 remaining, scoring fundamentals (19–28 Dec 2026)

Save practicals in `Phase 2/Week 5 and 6/` using the same naming style as `BM25.txt`.

| Day | Date | Topic | Key question to answer | Hands-on |
|---|---|---|---|---|
| S1 | Sat 19 Dec | Phrase vs term scoring | Why does `match_phrase` score differently from `match`? What are positions and slop? | Same 5 docs, compare `match`, `match_phrase`, and slop 1 and 2. |
| S2 | Sun 20 Dec | Why exact matches rank higher, why long docs rank lower | How do norms and length normalization produce this? | Same term in a 3-word and a 60-word field. Read `_explain`. Try `b` set to 0 vs 0.75. |
| S3 | Mon 21 Dec | How bool queries affect scoring | Which clauses add to score and which don't? What does `minimum_should_match` change? | Predict the sum of two `should` clauses, then check. Move one clause to `filter` and compare. Optional 10 min: repeat the `cache_lab` must vs filter cache-stats test (see the "still to verify" list in `Filter_Caching_And_Perf.txt`). |
| S4 | Tue 22 Dec | How filters affect scoring; `match_all` scoring; score = 0 scenarios | Why is the `match_all` score 1.0? When can a hit have score 0? | `match_all`, `constant_score`, filter-only bool, `boost` of 0. |
| S5 | Wed 23 Dec | Shard-level scoring differences | Why can the same doc score differently with 3 shards than with 1? | Small index with 3 shards, then `search_type=dfs_query_then_fetch` and compare. |
| S6 | Thu 24 Dec | Explain API deep dive | Can you rebuild the number from the tree by hand? | `_explain` on 2 docs, reproduce both scores in a spreadsheet or on paper. |
| S7 | Fri 25 Dec | Profile API. **Weekly review.** | What does profile tell you about cost, and what does it not tell you about scoring? | `profile: true` on a bool query. Find the slowest clause. |
| S8 | Sat 26 Dec | Dark corners 1: identical scores, ranking instability | Why do ties reorder between requests? | Index docs with identical text, run the same query repeatedly, test with replicas. |
| S9 | Sun 27 Dec | Dark corners 2: pagination score drift, why results reorder | How do you make paging stable? | Page through ties with `from/size`, then add a tiebreaker sort, then `preference`. |
| S10 | Mon 28 Dec | Challenge | Can you predict a full ranking before running it? | 6 docs, 3 queries. Write predicted order and scores first. Verify and tick README items. |

After S10, Week 7–8 (multi-field ranking and boosting) starts on 29 Dec. I'll write that block when we get there.

---

## Daily log

Status: `✅` done, `½` partial, `❌` skipped. Recall is right answers out of 3.

| Day | Date | Status | Hands-on done? | Recall (x/3) | Prediction right? | What surprised me / open questions |
|---|---|---|---|---|---|---|
| R1 | 6 Nov | ✅ | Yes: practical file written, queries run | n/a | Yes | Meets all "Done means" checks (README Week 1 already ticked) |
| R2 | 7 Nov | ✅ (finished 9 Nov, synonym extension 10 Nov) | Tokenizers and analyzers practicals done, incl. log_store task; synonym vs synonym_graph practical added to TokenFilters_Practical.txt | | Yes | Pattern tokenizer `+` (split vs extract mode), char_filter order, stemmer turns happy into happi, tokenizer must keep accented letters (`\p{L}`) before `asciifolding` can fold them. 10 Nov: query-time synonyms via `search_analyzer`; flat `synonym` vs `synonym_graph` differ only by `positionLength`, which tells ES that `ny` covers the same span as `new york`; `operator: and` is needed to expose the flat problem (default `or` hides it); a query on a missing field returns 0 hits and no error |
| R3 | 8 Nov | ✅ (finished 13 Nov) | Filter caching run in Kibana (`cache_lab`), practical added to `Filter_Caching_And_Perf.txt` | | Partly: expected caching after ~2 uses, it was 5 | Filter cache = node query cache. Cached only after 5 uses. `term` filters never cached. Stats count clause lookups, not searches. A refresh adding a segment doesn't invalidate old entries |
| R4 | 15 Dec | ✅ (notes only) | No: read the notes, skipped the hands-on | R3 re-ask: 2/3 (Q1 ½, Q2 ✅, Q3 ½) | None made | Nested notes re-read. R4 spot-the-errors fixes in `nested_facts.txt` not applied |
| R5 | 15 Dec | ✅ (partly) | Yes, mostly (from the Dev Tools console): `score_mode: sum` run, nested sort on `movies` (min, max, with/without `missing`, nested filter), default sort mode on arrays (`marks`). Not seen in the console: `avg`/`min` runs, the extra doc to flip max vs sum, `"missing": "_first"` | 1.5/3 (Q1 ½, Q2 ❌, Q3 ✅) | None made | Default sort mode on arrays: `asc` uses min, `desc` uses max. `missing` defaults to `_last`. Inner score = 1.0 range + BM25. Long review with tf=2 scores lower than short one with tf=1. Nested query picks parents, sort filter picks which nested docs feed the sort value |
| R6 | 17 Dec | ✅ (finished 18 Dec) | Partly: revised TF/IDF/BM25 notes, skipped the `idf_lab` run. Reused the hand-computed `idf_test` challenge | R5 re-ask: 2.5/3 (Q1 ✅, Q2 ½, Q3 ✅) | None made | Saturation and length penalty are clearest with the `idf_test` numbers: doubling tf barely helps when the field is longer. Rarity (idf) decided the ranking |
| R7 | 18 Dec | ✅ (weekly review done 18 Dec: 3/5) | Reused the `idf_test` hand-computation. No new run | 1.5/3 (Q1 ½, Q2 ✅, Q3 ❌) | Partly: direction right (higher tf raises the score), size wrong | Slips in my own calc: 2 x (1.2+1) = 4.4 not 3.4; denominator is tf + k x (length factor), not tf x (k + ...); dl/avgdl = 7/5. b = 0 switches off length normalisation (both comparisons change). idf for the term using in `challenge/BM25_calculations.txt` uses n=4, should be n=0 (no effect on scores since tf=0). Formula is hard to recall: use rarity x saturating tf x length penalty |
| S1 | 19 Dec | | | | | |
| S2 | 20 Dec | | | | | |
| S3 | 21 Dec | | | | | |
| S4 | 22 Dec | | | | | |
| S5 | 23 Dec | | | | | |
| S6 | 24 Dec | | | | | |
| S7 | 25 Dec | | | | | |
| S8 | 26 Dec | | | | | |
| S9 | 27 Dec | | | | | |
| S10 | 28 Dec | | | | | |

## Question bank

Add the 3 questions you write each day here, with the answer you gave. Re-ask them 1 day and 7 days later.

| Day | Question | My answer | Right? |
|---|---|---|---|
| R2 | In what order do char filters, the tokenizer and token filters run? | | |
| R2 | With the `pattern` tokenizer, what does `group: 0` change, and when does `+` alter the tokens? | | |
| R2 | Why did `happy` become `happi`, and why does a search for `happy` still match? | | |
| R2 (10 Nov) | What is the only difference between the flat `synonym` and `synonym_graph` output for `ny`, and what does it tell Elasticsearch? | | |
| R2 (10 Nov) | Why do you need `operator: and` (or `match_phrase`) to see flat synonyms break? | | |
| R2 (10 Nov) | Which synonym filter goes at search time, and which at index time? Why? | | |
| R3 (13 Nov) | After how many uses does a filter clause get cached, and which kind of filter is never cached? | After 5 uses. `term` filter is never cached. | ✅ |
| R3 (13 Nov) | Why is `now-5m` a poor cache candidate? | `now` changes per request, so the cache key never repeats. | ✅ |
| R3 (13 Nov) | Does a refresh that adds a segment invalidate older segments' entries, and which segments never get cached? | No, the old segment stayed. Segments under 3% are not cached. | ½ (a segment needs >= 10k docs AND >= 3% of the whole shard, not 3% of the previous segment) |
| R5 (15 Dec) | What does `score_mode` control, which values exist, and what is the default? | Default `avg`. Values max, min, avg, sum, none. | ½ (values and default right; did not say it controls how matching nested docs' scores combine into the parent's) |
| R5 (15 Dec) | How does a nested query differ from the `filter` inside a nested sort, and why should they usually match? | Did not remember the concept. | ❌ (query picks which parents match; sort filter picks which nested docs feed the sort value; without a matching filter you can rank by a review unrelated to why it matched) |
| R5 (15 Dec) | What does `inner_hits` give you that a normal hit does not? | It tells you which nested doc matched. | ✅ (also its own `_score`, `_source` and `_nested.offset`) |
| R7 (18 Dec) | If doc 4 had chatgpt twice in `idf_test`, would its contribution roughly double? Why? | It increases (computed 1.17). | ½ (about 1.48 vs 1.11, +34%: saturation and the longer field; calc slips: 2(1.2+1) is 4.4, denominator is tf + k x length factor) |
| R7 (18 Dec) | Which query term adds nothing to any doc's score, and why? | using. | ✅ (tf = 0 in every doc) |
| R7 (18 Dec) | What does b = 0 change, in the elastic doc 3 vs 4 and learning doc 1 vs 3 comparisons? | Did not understand the question. | ❌ (length normalisation off: elastic docs tie, doc 3 beats doc 1 on learning) |

## Carry-over (missed in weekly reviews)

Fold these into the next block's recall slots.

| From | Missed | What to remember |
|---|---|---|
| Review 1 (18 Dec) | Which synonym filter at search time vs index time | `synonym_graph` at search time (keeps multi-word synonyms as a graph via position length), flat `synonym` at index time. Search-time lists also change without a reindex |
| Review 1 (18 Dec) | Which segments never get cached (repeat miss, also ½ in R3) | Segments under 10k docs or under 3% of the shard. A segment needs both |
| Review 1 (18 Dec) | Why `happy` still matches after stemming | The same analyzer runs on the query at search time, so the query also becomes `happi` |
| R7 (18 Dec) | BM25 formula shape | tf + k x (1 - b + b x dl/avgdl) in the denominator, tf x (k+1) in the numerator, times idf |
