# Changelog

All notable changes to spellcheck-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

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
