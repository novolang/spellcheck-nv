# spellcheck-nv

A spell checker decides whether a word is in a dictionary and, when it
is not, offers the dictionary words closest to it. This package
implements [SymSpell](https://github.com/wolfgarbe/SymSpell), Wolf
Garbe's symmetric delete algorithm, together with word segmentation, a
reader for [Hunspell](https://github.com/hunspell/hunspell) dictionary
files, and a user dictionary that overlays the base one. It is built on
[fuzzy-nv](https://novo-lang.org/packages/fuzzy-nv) and
[unicode-nv](https://novo-lang.org/packages/unicode-nv).

**Status: NOT IMPLEMENTED — interface only.** Every function is declared
with its full signature, but every body is a `todo()` that panics when
called. The package is published so its design can be reviewed and
depended on before it is implemented. Version 0.1.0 will be the first
working release.

## What it is

The **edit distance** between two words is how many single-character
insertions, deletions, substitutions and adjacent transpositions turn
one into the other. A spell checker suggests the dictionary words
within a small distance of what was typed.

The naive way to find them, Peter Norvig's, is to generate every
possible edit of the query and look each one up. At distance 2 over the
English alphabet that is about 114 000 candidates for one word.

**SymSpell** generates only **deletes**, and on both sides. The
dictionary's deletes are computed once when the index is built, and the
query's are computed at lookup. A delete string that both produce
proves the two words are within the distance. Deletes alone suffice
because an insertion, a substitution and a transposition each look like
a deletion from the other side. A query then produces a few hundred
strings rather than a hundred thousand.

The cost is the **deletes index**, and it grows binomially with the
distance the index is built for. Because the index is built once, that
distance is a property of the dictionary rather than an argument to a
lookup.

A **prefix length** bounds that growth. Deletes are generated from the
first few characters of a word only, so a long word contributes a
constant number of entries rather than a binomial one.

**Frequency** is how often a word occurs in a reference corpus.
Suggestions are ranked by distance first and frequency second.

**Segmentation** is deciding where the word boundaries are in text that
has them wrong or has none at all. A **bigram** count is how often two
particular words occur next to each other, and it is what tells `input`
from `in put`.

A **Hunspell dictionary** is two files. The `.dic` file lists stems,
each tagged with **affix flags**. The `.aff` file defines what those
flags do: which prefixes and suffixes they add. Expanding the two
produces a flat word list.

## Install

```
novo pkg add spellcheck-nv
```

## Example

```novo
use std.list
use spelldict
use spelllook

fn main() [io]
    // A word list with counts, one `word count` line each. A real
    // program reads the frequency list off disk with `spellload`.
    let lines = "the 23135851162\nthere 1193962\nthree 1140406\n"

    // Building the dictionary also builds the deletes index, at the
    // maximum edit distance the parameters name.
    match spelldict.of_lines(spelldict.language("en"),
                             spelldict.default_params(), lines, " ")
        Err(f) => println(f.message())
        Ok(d)  =>
            // Look up a misspelling. The bound may not exceed the
            // distance the index was built at.
            match spelllook.lookup(d, "hte", d.params.max_distance, SpellTop)
                Err(f) => println(f.message())
                Ok(ss) =>
                    // An empty list means no suggestion within the
                    // bound, which is not an error.
                    match list.first(ss)
                        None    => println("no suggestion")
                        Some(s) => println(s.word)
```

Build and test with `novo pkg build` and `novo test`. Today `novo test`
fails on purpose: every test reaches a
`not implemented: spellcheck-nv.<module>.<fn>` panic. The tests are the
specification the implementation will have to satisfy.

## What the package contains

| Module | Contents | Effects |
| --- | --- | --- |
| `spellfault` | Every reason a call could not be answered, as a value. | none |
| `spelldict` | The language settings, the parameters, the dictionary and its deletes index. | none |
| `spelllook` | Lookup, the user dictionary overlay, re-ranking, and the real edit distance. | none |
| `spellseg` | Segmenting text with no spaces, correcting text whose spaces are wrong, and the bigram table. | none |
| `spellhun` | The Hunspell `.aff` and `.dic` readers, and the affix expansion. | none |
| `spellload` | Reading a word list, a bigram file, a Hunspell pair or a user dictionary off disk. | `[fs]` |

Everything a program does at run time performs nothing. The only
function in this package that touches a file is in `spellload`, and a
caller that embeds its word list, reads it over a socket or takes it
from a database calls `spelldict.of_lines` and never reaches that
module.

## How to choose an entry point

**`spelldict.of_lines` builds a dictionary from `word count` text.**
`of_words` builds one from a list with no counts, `of_entries` from
values, and `empty` from nothing. Each of them builds the deletes index
as part of the call.

**`spellload.dictionary` is the same thing with the file read for
you.** It is the only reason to depend on the `[fs]` module.

**`spelllook.lookup` corrects one word.** `lookup_with` also consults a
user dictionary, whose hits sort before the base dictionary's at the
same distance.

**`SpellVerbosity` chooses how much comes back.** `SpellTop` is the one
best suggestion, which is what an autocorrect wants and the only mode
that can stop early. `SpellClosest` is every suggestion at the smallest
distance found, which is what a menu wants. `SpellAll` is everything
within the bound, for a caller doing its own ranking.

**`spellseg.segment` splits text that has no spaces.**
`segment_with` is the same with a bigram table.
`spellseg.correct_compound` is the other problem: text whose spaces are
in the wrong places.

**`spellhun.parse_aff` and `parse_dic` read a Hunspell pair; `expand`
turns them into a word list.** `spellhun.unsupported_in` reports what a
given `.aff` file uses that this reader refuses.

**`spelllook.rerank` takes a named function.** Use it to apply
knowledge this package does not have: a keyboard layout, the document's
own vocabulary, the word the user chose last time.

## The rules a user needs

1. **A lookup bound above the dictionary's `max_distance` is
   refused.** This is the refusal the package exists to make. A larger
   bound does not fail in the algorithm; it finds fewer suggestions,
   because the further neighbours were never indexed. A word with no
   suggestion reads exactly like a word that is spelled correctly.
   `SpellBoundTooLarge` names both numbers.
2. **`max_distance` belongs to the dictionary, not the query.** It is
   fixed when the index is built. `spelldict.params` refuses a value
   outside 0 to 3, because above 3 the index is larger than the corpus
   it indexes.
3. **The index is much larger than the word list.** Over the
   82 765-word English frequency list the deletes index holds roughly
   the numbers below. `spelldict.index_size` reports the real figure
   for a caller's own corpus.

   | Distance | Index entries |
   | --- | --- |
   | 1 | 0.6 million |
   | 2 | 2.7 million |
   | 3 | 15 million |

4. **Suggestions are ranked by distance first and frequency second.**
   Frequency alone suggests `the` for almost everything, because `the`
   is two edits from a great many four-letter strings. Distance alone
   suggests whichever neighbour was indexed first, which for `hte` is
   as likely to be `ate` as `the`. `SpellSuggestion` carries both
   numbers so a caller can re-rank.
5. **The deletes index answers candidates, not answers.** Two words
   sharing a delete string are close in the deletes sense, which admits
   pairs a person would not call close. Every candidate is then checked
   with a real bounded Damerau-Levenshtein distance, which is
   fuzzy-nv's `fuzzydist.osa_within`. `spelllook.distance` exposes that
   check, and `spelllook.candidates` exposes the unchecked set.
6. **Words differing only after the prefix are not candidates for each
   other.** At the default prefix length of 7, `member` and `membre`
   are found and `internationalisation` and `internationalization` are
   not. `spelldict.covers` answers that for a pair, so it is checkable
   rather than discovered from a missing suggestion.
7. **Words shorter than `min_word_length` are indexed but generate no
   deletes.** Every delete of a two-letter word matches half the
   alphabet.
8. **A dictionary built from a word list with no counts ranks by
   distance alone.** `of_words` gives every word a frequency of 1, so
   two suggestions at the same distance come out in an arbitrary order.
   A Hunspell dictionary has no frequencies, so this applies to every
   expanded one.
9. **An empty suggestion list is not an error.** Most unknown words in
   a real document are names, code and jargon.
10. **An empty dictionary has its own fault variant.**
    `SpellEmptyDictionary`, because every lookup against one answers no
    suggestions, which reads exactly like a correctly spelled document.
11. **A zero frequency is refused as well as a negative one.** A
    zero-frequency entry sorts below every other suggestion and can
    never be chosen, so it is a word somebody meant to include and did
    not.
12. **Segmentation is scored by the sum of the parts' log
    probabilities.** Maximising the number of dictionary words splits
    `whereas` into `where` and `as`. Maximising the longest word gets
    `together` wrong in the other direction. `SpellSegment` carries a
    `log_probability` rather than a count, because a dozen
    probabilities near 1e-5 multiplied together underflow a float.
    `spellseg.naive_word_count` is published as the answer this package
    does not use, so the two can be compared.
13. **The bigram table is optional and makes the difference on real
    text.** Unigram probabilities alone cannot tell `input` from
    `in put`. `spellseg.no_bigrams()` is the empty one.
14. **A language is a value, not a table.** `SpellLanguage` carries the
    BCP 47 tag, whether to fold case, and which characters count as
    inside a word. An apostrophe is inside `don't` and a hyphen inside
    `well-known`, and a checker that split on them reports two unknown
    words for one correct one.
15. **Case folding is unicode-nv's, and the `UniData` is the
    caller's.** `spelldict.normalize` takes it as an argument, so
    `STRASSE` and `straße` are one entry. The table is 245 KB and this
    package does not decide whether a program pays for it.
16. **The Hunspell reader implements the options that produce words,
    and refuses the rest by name.** `SET`, `FLAG`, `PFX`, `SFX`,
    `NOSUGGEST`, `WORDCHARS`, `ICONV` and `OCONV` are read, and `TRY`
    is carried without being used. The compound family,
    `COMPOUNDRULE`, `CHECKCOMPOUND*`, `PHONE`, `REP`, `MAP`, `BREAK`,
    `AM` and `COMPLEXPREFIXES` are refused.
    `spellhun.unsupported_in` lists every one a file uses at once, and
    `spellhun.supported_options` lists what is read.
17. **A flag is not always one character.** `FLAG long`, `FLAG num`
    and `FLAG UTF-8` change how a `.dic` line's flag field is split.
    Assuming one character misreads every dictionary with more than
    about sixty affix rules, and the failure is a word list quietly
    missing most of its inflections. `spellhun.split_flags` is that
    split.
18. **`NOSUGGEST` words are recognised and never offered.**
    `spellhun.nosuggest_words` keeps them, which most ports of SymSpell
    drop.
19. **Only UTF-8 and ISO8859-1 are decoded.** A `.aff` whose `SET`
    names another encoding is refused by name rather than read as
    mojibake.

## What is not included

- **The word lists themselves.** They are downloaded once by the
  program that uses them. Three are worth naming.

  | File | Size | What it is |
  | --- | --- | --- |
  | `frequency_dictionary_en_82_765.txt` | 600 KB | 82 765 English words with counts, from the SymSpell repository under MIT. Every SymSpell benchmark is quoted against this list. |
  | `frequency_bigramdictionary_en_243_342.txt` | 5 MB | 243 342 word pairs. Only `spellseg.segment_with` wants it. |
  | A Hunspell `.dic` and `.aff` pair | 550 KB and 20 KB for `en_US` | From the LibreOffice or Mozilla collections. |

  Shipping them would put six megabytes of data in every consumer's
  dependency lock. Hunspell dictionaries also carry per-language
  licences, and a package shipping a hundred word lists would be
  shipping a hundred licences.
- **Downloading anything.** A library that fetched a file would be
  making a network request nobody asked for, and would need the
  network effect to do it.
- **Lookup-time Hunspell behaviour.** Compounding, phonetic
  suggestion and morphological analysis are what most of the seventy
  `.aff` options describe. This package expands affixes into a flat
  word list once, and everything after that is SymSpell.
- **Grammar, style and context.** One word at a time, or one run of
  words for segmentation.
- **Running on a microcontroller.** The package makes no such claim.
  The deletes index is millions of entries.
- **A `core` layer with `spellload` named as the one host module.**
  That declaration is for a package whose subject is the pure half.
  This package's subject is checking spelling on a machine that has a
  dictionary on it, so it declares `host` and the table above says
  which five modules perform nothing.

## Related packages

- [fuzzy-nv](https://novo-lang.org/packages/fuzzy-nv) supplies the
  bounded Damerau-Levenshtein distance that verifies every candidate.
  Its `fuzzyscore` half answers a different question: how well a short
  needle fits a longer candidate, which is what a completion menu
  wants.
- [unicode-nv](https://novo-lang.org/packages/unicode-nv) supplies the
  case folding and the grapheme boundaries the edit distance counts in.
- [diff-nv](https://novo-lang.org/packages/diff-nv) describes how one
  text becomes another. A spell checker suggests what one word should
  have been.
- `std.cli` in the standard library can offer a "did you mean" over
  subcommand names, which is fuzzy-nv's `fuzzydist.nearest` and needs
  no dictionary at all.

## Tests

The reference implementation is **SymSpell** itself, for the algorithm,
the default parameters and the benchmark corpus. **Hunspell**'s own
documentation is the reference for the `.aff` and `.dic` formats.
Peter Norvig's spelling corrector is the baseline the deletes approach
is measured against.

```bash
novo test --isolate tests/spelllook_tests.nv   # 15 tests: lookup, ranking, the refusal
novo test --isolate tests/spellseg_tests.nv    # 16 tests: segmentation and its cost rule
novo test --isolate tests/spellload_tests.nv   # 13 tests: word lists and Hunspell files
```

The suite asserts that a bound above the dictionary's is refused rather
than answered with fewer suggestions, that ranking by frequency alone
and by distance alone each give the wrong answer for `hte`, that a
candidate from the deletes index is rejected by the real distance
check, that two words differing after the prefix are not candidates,
that the log-probability rule and the word-count rule disagree on
`whereas` and `together`, that a user dictionary word outranks a
commoner base dictionary word at the same distance, that a long flag
field is split correctly, and that an unsupported `.aff` option is
named rather than skipped.

The tests compile today and fail at run, each on the
`not implemented: spellcheck-nv.<module>.<fn>` panic that is its body.
That is the expected state of an interface release. They turn green one
at a time as bodies land.

## Implementation status

Nothing is implemented. The table lists the surface an implementation
has to fill.

| Item | Implemented |
| --- | --- |
| `spellload.EN_FREQUENCY_FILE`, `.EN_BIGRAM_FILE`, `.EN_FREQUENCY_WORDS`, `.EN_BIGRAM_PAIRS` | yes (they are constants) |
| `spellfault.is_caller_error`, `.line_of`, `SpellFault.message` | no |
| `spelldict.language`, `.with_word_chars`, `.case_sensitive` | no |
| `spelldict.default_params`, `.params`, `.entry` | no |
| `spelldict.empty`, `.of_entries`, `.of_lines`, `.of_words`, `.add` | no |
| `spelldict.has`, `.frequency`, `.word_count`, `.index_size`, `.covers`, `.deletes`, `.normalize` | no |
| `spelllook.lookup`, `.lookup_with`, `.candidates`, `.distance` | no |
| `spelllook.verbosity_name`, `.is_plausible`, `.rerank` | no |
| `spelllook.user_dict`, `.user_words`, `.with_word`, `.with_forbidden` | no |
| `spelllook.is_known`, `.unknown_words` | no |
| `spellseg.segment`, `.segment_with`, `.joined`, `.is_plausible` | no |
| `spellseg.correct_compound`, `.correct_compound_with` | no |
| `spellseg.no_bigrams`, `.bigrams_of_lines`, `.bigram_count` | no |
| `spellseg.log_probability`, `.naive_word_count` | no |
| `spellhun.parse_aff`, `.empty_aff`, `.parse_dic`, `.expand`, `.expand_stem` | no |
| `spellhun.nosuggest_words`, `.language_of`, `.split_flags` | no |
| `spellhun.supports`, `.supported_options`, `.unsupported_in` | no |
| `spellload.dictionary`, `.bigrams`, `.hunspell`, `.hunspell_words`, `.is_word_list` | no |
| `spellload.user_dictionary`, `.save_user_dictionary` | no |

## Licence

Apache-2.0. See `LICENSE`.

<!-- docs/writing-a-readme.md is the style guide for this page. -->
