# Topic index

Find the right note file by topic. Topics keep their hierarchy: a topic lists its sub-topics, and each sub-topic lists its **theory** and **practical** files.

Other records: [LEARNING-PATH.md](LEARNING-PATH.md) (what was studied, in order, with key findings), [STUDY-TRACKER.md](STUDY-TRACKER.md) (daily scores and questions), [README.md](README.md) (the roadmap and calendar).

Last updated: 22 Dec 2026.

---

## Phase 1: core mental models

### Document model and mapping
- Basics: [note 1](Phase%201/Week%201%20and%202/note%201.txt) (what Elasticsearch is and is not)
- Storage: [note 2](Phase%201/Week%201%20and%202/note%202.txt) (`_source` and `doc_values`)
- Query vs filter context, aggregations: [note 3](Phase%201/Week%201%20and%202/note%203.txt)
- `term` vs full-text queries: [note 4](Phase%201/Week%201%20and%202/note%204.txt) (had 3 errors, found while revising)
- Multi-fields
  - Theory: [Multi-Fields](Phase%201/Week%201%20and%202/advanced/Multi-Fields.txt)
  - Practical: [Multi-Fields_Practical](Phase%201/Week%201%20and%202/advanced/Multi-Fields_Practical.txt)

### Text analysis
- Analyzers and tokenizers
  - Theory: [Tokenizers_And_Analyzers](Phase%201/Week%201%20and%202/advanced/Tokenizers_And_Analyzers.txt)
  - Practical, tokenizers: [Tokenizers_Practical](Phase%201/Week%201%20and%202/advanced/Tokenizers_Practical.txt)
  - Practical, analyzers: [Analyzers_Practical](Phase%201/Week%201%20and%202/advanced/Analyzers_Practical.txt)
- Token filters (stemming, stop words, `synonym` vs `synonym_graph`)
  - Practical: [TokenFilters_Practical](Phase%201/Week%201%20and%202/advanced/TokenFilters_Practical.txt)
- Index-time vs query-time analyzer
  - [Index_Vs_Query_Analyzers](Phase%201/Week%201%20and%202/advanced/Index_Vs_Query_Analyzers.txt)

### Query DSL
- Bool query: [Bool](Phase%201/Week%201%20and%202/advanced/Bool.txt)
- Filter caching and performance: [Filter_Caching_And_Perf](Phase%201/Week%201%20and%202/advanced/Filter_Caching_And_Perf.txt)
- Design challenge (streaming platform search): [Challenge_1](Phase%201/Week%201%20and%202/advanced/Challenge/Challenge_1.txt)

### Nested documents
- Why nested: [why_nested](Phase%201/Week%203/why_nested.txt) (object fields lose item boundaries)
  - Pitfalls with nested filters: [nested_filter_pitfalls](Phase%201/Week%203/nested_filter_pitfalls.txt)
    - Practical for pitfall 3 (several nested fields): [multiple_nested_practical](Phase%201/Week%203/multiple_nested_practical.txt)
  - Facts and costs: [nested_facts](Phase%201/Week%201%20and%202/advanced/nested_facts.txt)
- Nested scoring
  - Theory: [nested_scoring](Phase%201/Week%203/nested_scoring.txt)
  - Practical (`score_mode`, `inner_hits`): [nested_scoring_practical](Phase%201/Week%203/nested_scoring_practical.txt)
- Sorting
  - Theory: [sort](Phase%201/Week%203/sort.txt)
  - Practical: [sort_practical](Phase%201/Week%203/sort_practical.txt)
  - Sorting on nested fields (nested sort filter): [nested_sort](Phase%201/Week%203/nested_sort.txt)

---

## Phase 2: ranking and relevance

### BM25 scoring
- Term frequency: [term_frequency](Phase%202/Week%205%20and%206/term_frequency.txt)
- IDF: [idf](Phase%202/Week%205%20and%206/idf.txt)
- BM25 (rarity x saturating tf x length penalty): [BM25](Phase%202/Week%205%20and%206/BM25.txt)
  - Hand-calculation exercise: [BM25_calculations](Phase%202/Week%205%20and%206/challenge/BM25_calculations.txt)

### Phrase search
The study order is: positions, then `match_phrase`, then slop, then scoring.

- Positions and `index_options` (what is stored per term, and why phrases need positions)
  - Theory: [index_options](Phase%202/Week%205%20and%206/advanced/index_options/index_options.txt)
  - Practical (`opts_lab`): [index_options_practical](Phase%202/Week%205%20and%206/advanced/index_options/index_options_practical.txt)
- `match_phrase` (analyzer, stemming, stop word gaps)
  - Theory: [match_phrase](Phase%202/Week%205%20and%206/advanced/match_phrase/match_phrase.txt)
  - Practical (`phrase_basics`): [match_phrase_practical](Phase%202/Week%205%20and%206/advanced/match_phrase/match_phrase_practical.txt)
- Slop (distance, offsets, reversed words, gaps, repeated words, arrays)
  - Theory: [slop](Phase%202/Week%205%20and%206/advanced/slop/slop.txt)
  - Practical (`slop_lab`, `slop_lab2`): [slop_practical](Phase%202/Week%205%20and%206/advanced/slop/slop_practical.txt)
- Phrase scoring (`match` vs `match_phrase` scores, sloppy frequency)
  - Theory: [phrase_scoring](Phase%202/Week%205%20and%206/advanced/phrase_scoring.txt)
  - Practical (`phrase_lab`): [phrase_scoring_practical](Phase%202/Week%205%20and%206/advanced/phrase_scoring_practical.txt)
- Not written yet: `match` with `operator: and` vs `match_phrase`, `match_phrase_prefix`

---

## Practice tasks (books index)

- [Task 1](Start%20and%20Aggregations/Task%201.txt): design the index mapping for book records
- [Task 2](Start%20and%20Aggregations/Task%202.txt): nested reviews
- [Task 3](Start%20and%20Aggregations/Task%203.txt): query Science books with a nested condition
- [Task 4](Start%20and%20Aggregations/Task%204.txt): statistics for Science books (nested aggregations)
- [Task 5](Start%20and%20Aggregations/Task%205.txt): pipeline aggregation challenge
- [Task 6](Start%20and%20Aggregations/Task%206.txt): advanced nested plus business logic
- [Task 7](Start%20and%20Aggregations/Task%207.txt): reviewers with high-rated reviews

---

## Setup

- [PODMAN-ELASTIC-SETUP.md](PODMAN-ELASTIC-SETUP.md): running Elasticsearch and Kibana on Podman behind Zscaler
- [docker-compose.yml](docker-compose.yml)

---

## How to keep this up to date

After each new notes file, add it under its topic. If it starts a new topic, add a heading. If it is a sub-topic of an existing one (as `slop` is under Phrase search), nest it there.
