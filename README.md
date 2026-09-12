# spellcheck-nv

**Status: NOT IMPLEMENTED — interface only.**

Every public function below is published with its signature and its
effect row, and every body is `todo()`.  Installing this package works;
calling it panics with `not implemented`.

## What this is

SymSpell over a dictionary the caller loads: the deletes index built
once at a fixed edit distance, lookup ranked by distance then
frequency, compound-word and no-space segmentation, a scoped Hunspell
`.dic`/`.aff` reader, and a user dictionary that overlays.

**Every lookup is `[]`.**  Only reading a word list off disk is `[fs]`,
and a caller that has its list some other way never reaches that
module.

## Adding it, and checking it

```bash
novo pkg add spellcheck-nv    # into your novo.toml
novo pkg build                # type- and effect-check the package
novo test --isolate tests/spelllook_tests.nv
```

`novo test` is red today and that is the point of the release: every
assertion fails with `not implemented: spellcheck-nv.<module>.<fn>`.
They turn green one at a time as bodies land.

## The one example that will work

```novo
use std.list
use spelldict
use spellfault
use spelllook

// Correct one word.  No effect row at all — the dictionary is a value
// the caller already holds.
fn suggest(d: SpellDict, word: Str) -> Result<Str, SpellFault>
    let ss = spelllook.lookup(d, word, d.params.max_distance, SpellTop)!
    match list.first(ss)
        Some(s) => Ok(s.word)
        None    => Ok(word)
```

Building the dictionary is where `[fs]` appears, once:

```novo ignore
let d = spellload.dictionary(spelldict.language("en"),
                             spelldict.default_params(),
                             "frequency_dictionary_en_82_765.txt", " ")!
```

## The layer, and why

`host`, and five of the six modules declare nothing.

| module | row | why |
| --- | --- | --- |
| `spellfault` | `[]` throughout | a fault is a value |
| `spelldict` | `[]` throughout | the dictionary and the deletes index |
| `spelllook` | `[]` throughout | a correction is a hash probe and arithmetic |
| `spellseg` | `[]` throughout | segmentation is a dynamic program |
| `spellhun` | `[]` throughout | the `.dic` / `.aff` reader, over text |
| `spellload` | `[fs]` | the only module that performs anything |

**This package is one step from `core` and says which step.**
Everything a caller does at run time is `[]`; the only thing that is
not is the file.  A consumer that embeds its word list, reads it over a
socket, or takes it from a database calls `spelldict.of_lines` and
never reaches `spellload`.

`layer = "core"` with `host_modules = ["spellload"]` was considered and
rejected.  The narrower declaration is for a package whose *subject* is
the pure half; this package's subject is checking spelling on a machine
that has a dictionary on it, and a `core` package with a host module
advertises a `core` package that a `core` consumer cannot use for the
ordinary case.

## The load-bearing interface

**`SpellDict.params.max_distance`, and `lookup` refusing a bound above
it.**

SymSpell replaces Norvig's approach — generate every edit of the query
and look each up, about 114,000 candidates per word at distance 2 —
with deletes on both sides.  The dictionary's deletes are computed once
at build time, the query's at lookup, and a shared entry proves the two
words are within the distance.  Deletes alone suffice because an
insertion, a substitution and a transposition each become a deletion
when you look at the pair from the other side.  A query then produces a
few hundred deletes instead of a hundred thousand.

**The cost is the index, and it grows binomially with the distance.**
Every word of length n contributes C(n,1) + … + C(n,d) variants.  Over
the 82,765-word English frequency list, roughly:

| distance | index entries |
| --- | --- |
| 1 | ~0.6 million |
| 2 | ~2.7 million |
| 3 | ~15 million |

So `max_distance` is a property of the **dictionary**, fixed when the
index is built, and not an argument to `lookup`.  A caller that built
at 2 and looks up at 3 does not get an error from the algorithm: it
gets **fewer suggestions**, because the three-edit neighbours were
never indexed — and a word with no suggestion reads exactly like a word
that is spelled correctly.  `spelllook.lookup` refuses that bound and
names both numbers, and it is the one refusal this package exists to
make.

`spelldict.index_size` is published for the same reason: the table
above is one word list, and a caller with their own corpus measures the
ratio on their own data before choosing.

## The other decision: distance first, frequency second

**That order is the quality of a spell checker.**

- **Frequency alone** suggests `the` for almost everything, because
  `the` is two edits from a great many four-letter strings and is the
  commonest word in English by an order of magnitude.
- **Distance alone** suggests whichever one-edit neighbour happened to
  be indexed first, which for `hte` is as likely to be `ate` as `the`.

The pair is what makes the first suggestion usually right.
`SpellSuggestion` carries both halves so a caller can re-rank with
knowledge this package does not have — a keyboard layout, the
document's own vocabulary, the word the user chose last time — and
`spelllook.rerank` takes a **named function** for that, not a closure.

And the verification is a real edit distance.  The deletes index
answers *candidates*, not answers: two words sharing a delete variant
are within the bound in the deletes-only sense, which admits pairs a
person would not call close.  `fuzzydist.osa_within` is the check,
which is why fuzzy-nv is a dependency rather than a second
implementation of Damerau-Levenshtein in this package.

## The prefix length, and what it costs

Deletes are generated from the first `prefix_length` characters only —
7 in the reference implementation — which keeps a long word's
contribution constant instead of binomial.  The cost is stated rather
than hidden: two words that differ only *after* the prefix are not
candidates for each other, so at a prefix of 7 `member` and `membre`
are found and `internationalisation` and `internationalization` are
not.  `spelldict.covers` answers that for a pair, so it is checkable
rather than discovered from a missing suggestion.

## Segmentation: two problems that look like one

- **A compound with the spaces in the wrong places.**  `whereis th
  elove` is three tokens, none of them a word, and the correction is
  `where is the love` — which no per-word lookup can reach, because
  correcting `elove` in isolation gives `glove` and correcting `th`
  gives `the`, and the two are wrong together.
  `spellseg.correct_compound` splits tokens and joins the halves to
  their neighbours.
- **Text with no spaces at all.**  A hashtag, a concatenated
  identifier, a URL path segment.  `spellseg.segment` is a dynamic
  program over the string.

**And the cost function is where every naive segmenter goes wrong.**
Maximising the *number* of dictionary words splits `whereas` into
`where` + `as`; maximising the length of the longest word is greedy and
gets `together` from `to` + `get` + `her` wrong in the other direction.
What works is the product of the parts' word probabilities —
equivalently the sum of their logarithms, which is why `SpellSegment`
carries a `log_probability` and not a count: a dozen probabilities
around 1e-5 multiplied together underflows a float.

`spellseg.naive_word_count` is published **as the wrong answer**, so
the tests assert that the two rules disagree on exactly those cases.  A
cost function is only defensible against the ones it beats, and a
package that argued for its choice in prose alone would have no way to
notice an implementation that silently used the other.

The bigram dictionary is optional and makes the difference on real
text: unigram probabilities alone cannot tell `in put` from `input`,
and the pair's count can.  It is five megabytes, so it is a separate
value a caller loads or does not.

## Hunspell, and exactly how much of it

Why read it at all, given that SymSpell wants a frequency list: because
the word lists that exist are Hunspell's.  Every operating system,
browser and office suite ships them; they are maintained per language
by people who speak it.  A SymSpell frequency list exists for English
and a handful of others; a Hunspell dictionary exists for about a
hundred languages.  `spellhun.expand` turns a `.dic` plus an `.aff`
into the word list `spelldict.of_words` takes.

**The scope is named rather than discovered.**  Hunspell's `.aff`
format has some seventy options and most describe *lookup-time*
behaviour — compounding, phonetic suggestion, morphological analysis.
This package expands affixes into a flat word list once and everything
after that is SymSpell, so the reader implements exactly the options
that produce words:

| read | refused by name |
| --- | --- |
| `SET`, `FLAG`, `PFX`, `SFX` | `COMPOUNDRULE` and the compound family |
| `TRY` (carried, not used) | `PHONE`, `REP`, `MAP`, `BREAK` |
| `NOSUGGEST`, `WORDCHARS` | `CHECKCOMPOUND*`, `AM`, `COMPLEXPREFIXES` |
| `ICONV`, `OCONV` | everything else |

A `.dic` that needs a refused option produces a word list missing its
compounds, and a silent partial expansion is worse than a refusal that
names the option.  `spellhun.unsupported_in` lists them all at once,
because a person deciding whether a dictionary is usable wants all of
them rather than a loop of edits.

Two details most readers get wrong, both published as functions:
`spellhun.split_flags` — assuming one character per flag misreads every
dictionary with more than about sixty affix rules, and the failure is a
word list quietly missing most of its inflections — and
`spellhun.nosuggest_words`, which most SymSpell ports drop, throwing
away a dictionary's deliberate "recognised but never offered".

**And a Hunspell dictionary has no frequencies.**  Every expanded word
gets a count of 1, so ranking falls back to edit distance alone.  That
is a real quality loss and is why the English frequency list is still
preferred where one exists.

## The word lists are not in this package

What a caller downloads, once, and what to expect:

| file | size | what |
| --- | --- | --- |
| `frequency_dictionary_en_82_765.txt` | ~600 KB | 82,765 English words with counts, from the SymSpell repository (MIT).  Counts are Google Books Ngram crossed with SCOWL.  **Every SymSpell benchmark is quoted against this list**, so a port measured on anything else is not comparable. |
| `frequency_bigramdictionary_en_243_342.txt` | ~5 MB | 243,342 word pairs.  Only `spellseg.segment_with` wants it. |
| a Hunspell `.dic` + `.aff` | ~550 KB + 20 KB for `en_US` | From the LibreOffice or Mozilla collections.  German, Hungarian and Polish are larger and use options this package refuses. |

**And the index is larger than any of them**: 600 KB of word list
becomes roughly 2.7 million delete entries at distance 2.
`spelldict.index_size` is the number, and a program on a small machine
should measure it before choosing a distance.

None of this is vendored here, for two reasons.  The first is size: a
package that shipped them would be six megabytes of data in every
consumer's lock file, most of which most consumers do not want.  The
second is licensing: Hunspell dictionaries carry per-language licences
— LGPL, MPL, BSD and a few with their own terms — and a package
shipping a hundred word lists would be a package shipping a hundred
licences.

There is no fetch in this package either.  A library that downloaded a
file would be a library making a network request nobody asked for, and
it would need `[net]` to do it.

## Language is a value

There is no table of languages here and no per-language logic.  What
actually differs between languages in a SymSpell checker is the word
list and the case-folding rules, and both arrive as arguments:
`SpellLanguage` carries a BCP 47 tag, whether to fold case, and which
characters are inside a word — an apostrophe is inside `don't` and a
hyphen inside `well-known`, and a checker that split on them reports
two unknown words for one correct one.

The folding is unicode-nv's `ucase.fold` rather than an ASCII
lowercase, so `STRASSE` and `straße` are one entry, and the `UniData`
is the caller's — that table is 245 KB and this package does not decide
whether a program pays for it.

## Dependencies

Two, both `core`:

- **fuzzy-nv** — `fuzzydist.osa_within`, the bounded
  Damerau-Levenshtein that verifies every candidate.  Writing a second
  one here would be a second original that drifts.
- **unicode-nv** — case folding and the grapheme boundaries the edit
  distance counts in.

## Licence

Apache-2.0.
