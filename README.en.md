# Oxford 5000 Anki Deck (Arabic)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Status](https://img.shields.io/badge/status-work%20in%20progress-orange.svg)](#status)

An [Anki](https://apps.ankiweb.net/) deck covering the 4,955 words of Oxford University Press's Oxford 3000/5000 lists (split into 6,188 cards by part of speech), with Arabic definitions and contextually translated examples. Built for Arabic-speaking English learners.

[العربية](./README.md)

## Contents

- [Features](#features)
- [Structure](#structure)
- [Stats](#stats)
- [Data](#data)
- [Versions](#versions)
- [Usage](#usage)
- [Status](#status)
- [Contributing](#contributing)
- [License](#license)

## Features

- Full Oxford 3000 (A1–B2) and Oxford 5000 (B2–C1) coverage, CEFR A1–C1.
- Organized by part of speech, then level.
- One Arabic meaning per sense, one translated example per meaning.
- Dark mode card styling.

## Structure

```
Oxford 5000
├── Nouns          → A1, A2, B1, B2, C1
├── Verbs          → A1, A2, B1, B2, C1
├── Adjectives     → A1, A2, B1, B2, C1
├── Adverbs        → A1, A2, B1, B2, C1
└── Function Words → A1, A2, B1, B2, C1
```

Each note has these fields:

| Field | Description |
|---|---|
| `Word` | English headword |
| `Level` | CEFR level (A1–C1) |
| `Category` | Part of speech |
| `POS` | Bilingual POS label, e.g. `اسم — n.` |
| `Content` | HTML meanings + examples |

## Stats (v1.0.0 baseline)

| Level | Count |
|---|---|
| Unique words | 4,955 |
| Cards (word × part of speech) | 6,188 |
| Meanings (senses) | 7,344 |
| Examples | 7,527 |

A word gets one card per part of speech it belongs to — e.g. "access" appears as both a noun card and a verb card, counted once in "unique words" but twice in "cards." Each card can hold multiple meanings, and each meaning can hold multiple examples, which is why the counts grow at each level.

Cards by part of speech and CEFR level:

| Category | A1 | A2 | B1 | B2 | C1 | Total |
|---|---|---|---|---|---|---|
| Nouns | 501 | 512 | 434 | 803 | 792 | 3,042 |
| Verbs | 188 | 206 | 219 | 408 | 375 | 1,396 |
| Adjectives | 144 | 172 | 182 | 323 | 292 | 1,113 |
| Adverbs | 90 | 70 | 67 | 99 | 38 | 364 |
| Function Words | 173 | 57 | 21 | 16 | 6 | 273 |
| **Total** | | | | | | **6,188** |

## Data

`decks/Oxford-5000-v1.1.0.apkg` is the complete Anki package for the improved `v1.1.0` deck. This is the file to import into Anki for studying.

`changelogs/v1.1.0.csv` is **not the deck or a replacement dataset**. It is a change log comparing `v1.1.0` with the `v1.0.0` data. It contains 1,896 change records with these columns: card number, word, level, part of speech, change description, meanings before, and meanings after. It documents added and revised meanings, translation and example edits, part-of-speech and label updates, and some card-level changes.

`data/oxford-5000-v1.0.0.csv` remains the complete data file available for `v1.0.0`; do not treat the change log as its replacement.

## Versions

| Version | Complete Anki package | Dataset / change log |
|---|---|---|
| `v1.1.0` (latest) | [Download improved deck](./decks/Oxford-5000-v1.1.0.apkg) | [Changes from v1.0.0](./changelogs/v1.1.0.csv) |
| `v1.0.0` | [Download deck](./decks/Oxford-5000-v1.0.0.apkg) | [Complete dataset](./data/oxford-5000-v1.0.0.csv) |

## Usage

1. Install [Anki](https://apps.ankiweb.net/).
2. Import [Oxford-5000-v1.1.0.apkg](./decks/Oxford-5000-v1.1.0.apkg) (File → Import).
3. Study by deck, e.g. `Oxford 5000::Nouns::A1`.

## Status

The content (meanings and examples) was generated with AI. Overall quality is generally good, with some entries being excellent and precise, but it hasn't gone through a full human review yet — so you may occasionally find an inaccurate or missing meaning, a thin example, or a phrasing issue. Review is ongoing — see [Contributing](#contributing).

Example translations are contextual, not word-for-word: the Arabic under each English sentence conveys the sentence's meaning rather than a literal mapping.

## Contributing

The content is still being reviewed, so corrections and improvements are welcome — better translations, missing meanings, clearer examples, or anything else you notice.

Standard workflow:

1. Fork the repo
2. Make your changes, keeping unrelated edits in separate commits
3. Open a Pull Request with a short description of what changed and why

PRs are reviewed before merging. For a quick note that doesn't need a full PR, open an [Issue](../../issues) instead.

## License

- Word lists (Oxford 3000/5000) are © Oxford University Press, used here for reference only.
- Original content (Arabic meanings, examples, styling, code) is [MIT licensed](./LICENSE).
