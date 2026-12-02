# Changelog

All notable changes to spellcheck-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.3 — 2026-12-02

### Changed

- `spelllook.find_key` and `spellseg.find_pair` search the sorted keys with `list.binary_search_by`; the loops are gone, 22 lines. The keys are distinct, so the answer is the same. This release requires novo 0.26.10 or later.

## 0.1.2 — 2026-11-29

### Changed

- Internal: `spelldict.has` and `spelldict.frequency` look a word up with `list.binary_search_by` in place of the private `find_sorted`. No public signature and no answer changed.

This release requires novo 0.26.3 or later.

## 0.1.1 — 2026-11-03

This release requires novo 0.23.0 or later.

## 0.1.0 — 2026-10-30

The **implementation**. Every body under `src/` lands, and
`tests/spellcheck_nv_edge_tests.nv` joins the three module suites as
the supplementary one over the boundaries they do not reach.
`stability` moves from `draft` to `experimental`, and the manifest's
`novo` floor is `>= 0.20.2`, the compiler every body here was built and
tested against. No signature, effect row or module name changed: the
interface release's own tests are the specification, and the only edits
to them are the release stamps and the sentences the bodies made false.

### Added

- Every body in `spelldict` — `of_lines`, `of_words`, `of_entries`,
  `language`, `with_word_chars`, `case_sensitive`, `entry`, `params`,
  `empty`, `add`, `has`, `frequency`, `word_count`, the fold and the
  normalisation, the deletes index at `max_distance`, `deletes`,
  `index_size` and `covers`.
- Every body in `spelllook` — `lookup` and `lookup_with` with the bound
  checked against the index, `verbosity_name`, the user dictionary
  (`user_dict`, `user_words`, `with_word`, `with_forbidden`),
  `is_known`, `unknown_words` carrying a `SpellSpan` per miss,
  `is_plausible`, `rerank` taking a named function, `distance` over the
  folded text, and `candidates`.
- Every body in `spellseg` — the sum-of-log-probabilities `segment` and
  `segment_with`, `no_bigrams`, `bigrams_of_lines`, `bigram_count`,
  `log_probability`, `correct_compound` and `correct_compound_with`,
  `naive_word_count` as the published wrong answer, `is_plausible` and
  `joined`.
- Every body in `spellhun` — `parse_aff` within the named scope,
  `empty_aff`, `parse_dic` with the four flag spellings, `split_flags`,
  `expand` and `expand_stem` through the affix tables,
  `nosuggest_words`, `language_of`, `supports`, `supported_options` and
  `unsupported_in`.
- Every body in `spellload` — the seven `[fs]` functions: `dictionary`,
  `bigrams`, `hunspell`, `hunspell_words`, `user_dictionary`,
  `save_user_dictionary` and `is_word_list`, over the `[]` halves
  (`spelldict.of_lines`, `spellseg.bigrams_of_lines` and the private
  word-list probe).
- `tests/spellcheck_nv_edge_tests.nv` — five cases over what the module
  suites do not reach: a combining mark riding with the letter it sits
  on, a Han run against a Katakana run, the language's own word
  characters (`don't`, `well-known`, the typographic apostrophe, the em
  dash that splits), the three case shapes a suggestion is recased to,
  and the two tiebreak keys that come after distance.
- Dependency ranges moved to `fuzzy-nv ^0.1.1` and `unicode-nv ^0.1.4`, whose releases build without warnings under 0.22.
- `tests/spellcheck_nv_oracle_tests.nv` — lookup (60 queries), distance
  (60 pairs) and segmentation (exhaustive search) checked against an
  independent Python reference; `tests/coverage.sh` merges the suites'
  coverage over `src/`.
- `tests/spellcheck_nv_surface_tests.nv` — the whole published surface,
  and the reader's options one at a time. It reaches the Hunspell reader and the segmenter's file-facing half: every public function of every module, the `.aff`
  option table and the four flag spellings over real fixtures, the files
  the loose calls never write, the compound split and the user-dictionary
  overlay asserted on their answers. Where it repeats a subject the
  module suites own it asserts different behaviour and says so.

### Known

- **Two of the interface's assertions wanted a distance the named metric
  does not produce, and one fixture contradicted its own rule.**
  Measured against fuzzy-nv 0.1.0, `membre`→`member` and `hte`→`the` are
  one OSA (Damerau-Levenshtein) edit, which is the metric the artifact
  names throughout. The assertions in `spelllook_tests.nv` and
  `spellload_tests.nv` now say 1. The segmentation fixture's `whereas`
  count is raised to 500000000, so the whole word beats `where` + `as`
  under the sum of log probabilities, as the suite argues it should.
  All suites pass.
- **The three decisions the interface left in prose are pinned by the
  new suites**, so a later change to any of them breaks a test that says
  why it was that way: the tokenizer's policy for a combining mark, a
  Han run and a Katakana run; the recasing of a suggestion to the
  input's own shape; and the ranking's last key, which makes two
  candidates at one distance a total order rather than whatever order
  the deletes index happened to produce.
- **A forbidden word is forbidden wherever it came from.** The
  interface's own field doc on `SpellUserDict.forbidden` says "even when
  the base dictionary has them", so the base loop of `lookup_with` skips
  a word the user dictionary forbids exactly as the overlay loop does;
  without it a caller who banned a word still got it back as a
  suggestion. The module suite's case is `list.len(ss) >= 0` and cannot
  see the difference; the new suite's `quikc` case does.
- **An affix condition's character class is one unit.** `condition_units`
  counts a literal outside a class and the class itself as one unit
  each, which is what its doc says. Counting a class as none left the
  compared character empty, so a non-negated class never matched and a
  negated one matched everything: every rule conditioned on `[a-z]` or
  `[^aeiou]` silently produced nothing (`walking` from `walk/G` among
  them). The fixtures the three module suites use are conditioned on `.`
  and could not see it; the surface suite's class-condition case does.
- **Four instrumented lines are excused rather than covered**, each with
  a `// cov: skip` marker saying why: the `Err` arms of `spellhun.expand`
  and of the `hunspell_pair` call to it, the `Err` arm of `spellseg`'s
  `top_fix`, and the empty-piece guard of `spelllook.all_word_chars` —
  the first three because `expand_stem` and the bound check make them
  unreachable, the fourth because a UAX #29 segment is never empty.

### Changed

- The three module suites' release stamp — the "RED ON PURPOSE"
  paragraph at the head of each — deleted, because the bodies landed and
  the sentence had become false. Nothing else in those files changed.
- The same stamp deleted from the `src/` headers, and the manifest's
  description no longer ends "Interface only — every body is a `todo()`."
- The README's status block removed, rule 8 now states the total order
  (distance, then frequency, then the word itself), the run list carries
  the edge suite, and the paragraph on what is red points here.

## 0.0.3 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- fuzzy-nv: `^0.0.1` to `^0.1.0`.
- unicode-nv: `^0.0.1` to `^0.1.3`.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-12

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `spelldict` — the dictionary as a value, the deletes index built once
  at a fixed distance, `SpellLanguage` as the whole notion of language,
  and `index_size` and `covers` so the two costs are measurable.
- `spelllook` — lookup with the bound checked against the index,
  SymSpell's three verbosities, suggestions carrying distance and
  frequency both, a user dictionary with a forbidden list, and
  `rerank` taking a named function.
- `spellseg` — segmentation by the sum of log probabilities, with
  `naive_word_count` published as the wrong answer, compound
  correction, and an optional bigram dictionary.
- `spellhun` — the `.dic`/`.aff` reader with a named scope, four
  flag spellings, and `unsupported_in` listing every refused option at
  once.
- `spellload` — the `[fs]` half, seven functions, and the only module
  in the package that performs anything.
- `spellfault` — nine variants, each naming a line or a number.

### Known

- **`SpellDict.params.max_distance` is the load-bearing interface.**
  The deletes index is the dictionary's deletes at ONE distance, so a
  lookup bound above it silently finds fewer suggestions rather than
  failing — and a word with no suggestion reads exactly like a word
  that is spelled right.  `lookup` refuses it, naming both numbers.
- **The index grows binomially with the distance**: roughly 0.6, 2.7
  and 15 million entries at 1, 2 and 3 over the 82,765-word English
  list.  `index_size` is published so a caller measures their own
  corpus rather than trusting the table.
- **The index is sorted keys with a binary search, not a
  `HashMap<Str, [Str]>`.**  A list-valued `HashMap` is the obvious shape
  for a key-to-words index, and it leaks its values on this toolchain
  when a loop fills it from a `match` arm on the map's own `get` and the
  key is read again after the loop — 2 objects per list value, and the
  run exits 23.  Filed as
  `novo/memory-perceus/a-set-inside-a-match-arm-on-a-get-in-a-loop-leaks-the-value`;
  sorted keys plus `find_sorted` is the same lookup with no map and no
  leak.
- **Distance first, frequency second.**  Frequency alone suggests `the`
  for almost everything; distance alone picks whichever neighbour was
  indexed first.
- **The deletes index answers candidates, not answers.**
  `fuzzydist.osa_within` verifies each one, which is why fuzzy-nv is a
  dependency rather than a second Damerau-Levenshtein here.
- **The prefix length's cost is checkable**: at 7, `member` and
  `membre` are candidates and `internationalisation` and
  `internationalization` are not, and `covers` says so.
- **Segmentation maximises a sum of log probabilities**, because a
  product of a dozen small probabilities underflows and because the two
  obvious rules — most words, longest word — get `whereas` and
  `together` wrong in opposite directions.  `naive_word_count` is
  published as the wrong answer so the tests can assert the
  disagreement.
- **The Hunspell scope is named**: `SET`, `FLAG`, `PFX`, `SFX`, `TRY`,
  `NOSUGGEST`, `WORDCHARS`, `ICONV` and `OCONV` are read; the compound
  family, `PHONE`, `REP`, `MAP`, `BREAK` and the morphological fields
  are refused by name, because a silent partial expansion is worse than
  a refusal.
- **A Hunspell dictionary has no frequencies**, so ranking falls back
  to edit distance alone — a real quality loss, and why the English
  frequency list is preferred where one exists.
- **The word lists are not in this package.**  ~600 KB for the English
  frequency list, ~5 MB for the bigrams, ~570 KB for a Hunspell pair —
  and the index is larger than any of them.  Not vendored, for size and
  for the hundred per-language licences; and there is no fetch here
  either.
- **Every lookup is `[]`** and only `spellload` is `[fs]`.  A consumer
  that has its word list some other way never reaches that module.
  `layer = "core"` with `host_modules` was considered and rejected, and
  the manifest says why.
- **Two `core` dependencies**: fuzzy-nv and unicode-nv.
- **No device claim.**  The package is `host`.

### Design notes

`layer = "core"` with `host_modules = ["spellload"]` was considered and
rejected. The narrower declaration is for a package whose subject is
the pure half. This package's subject is checking spelling on a machine
that has a dictionary on it, and a `core` package with a host module
advertises something a `core` consumer cannot use for the ordinary
case. The README's module table carries the same information without
the misleading declaration.

Why read Hunspell at all, given that SymSpell wants a frequency list: a
SymSpell frequency list exists for English and a handful of other
languages, and a Hunspell dictionary exists for about a hundred. Every
operating system, browser and office suite ships them, maintained per
language by people who speak it. The cost is that an expanded Hunspell
word list has no frequencies, so ranking falls back to edit distance
alone, which is why the English frequency list is still preferred where
one exists.
