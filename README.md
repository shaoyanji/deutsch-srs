# deutsch-srs

A keyboard-first terminal app for learning German with spaced repetition.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Go](https://img.shields.io/badge/go-1.23.0+-blue.svg)
![Platform](https://img.shields.io/badge/platform-linux%20%7C%20macos%20%7C%20windows-lightgrey.svg)

## Features

- **Terminal UI**: Fast, keyboard-driven interface built with [Bubble Tea](https://github.com/charmbracelet/bubbletea)
- **Spaced Repetition**: Schedules reviews using per-card stability and difficulty
- **Local-First**: SQLite database stored locally; no account or internet required
- **Import/Export**: Import YAML, CSV and TSV; export CSV from the TUI
- **AnkiConnect Compatible**: Optional backend for Anki integration (read-only scheduling)

## Installation

The TUI seeds the starter German deck when the local database has no cards.
It reads `./decks/starter.yaml` relative to the working directory, not the
binary. The file is not built in: if the database has no cards and the file
is missing, startup fails. Run from the checkout root, save
[`decks/starter.yaml`](https://raw.githubusercontent.com/shaoyanji/deutsch-srs/main/decks/starter.yaml)
under `decks/` in your working directory, or pass `-starter` the path to the
file, as shown in Quick Start below. Use `-starter=""` to start without
seeding. A local database that already contains cards and the Anki backends
do not need the starter file.

### From GitHub Releases

Download the latest binary for your platform from the [releases page](https://github.com/shaoyanji/deutsch-srs/releases):

| Platform | Binary |
|----------|--------|
| Linux (amd64) | `deutsch-srs-linux-amd64` |
| macOS (Intel) | `deutsch-srs-darwin-amd64` |
| macOS (Apple Silicon) | `deutsch-srs-darwin-arm64` |
| Windows (amd64) | `deutsch-srs-windows-amd64.exe` |

With the starter file in place, run the downloaded binary. For example, on
Linux (amd64):

```bash
chmod +x deutsch-srs-linux-amd64
./deutsch-srs-linux-amd64
```

**Windows:**
```powershell
.\deutsch-srs-windows-amd64.exe
```

### From Source

Requires Go 1.23.0 or later:

```bash
git clone https://github.com/shaoyanji/deutsch-srs.git
cd deutsch-srs
go build -o deutsch-srs ./cmd/deutsch-srs
./deutsch-srs
```

### Using Go Install

With Go 1.23.0 or later, install the TUI and make sure Go's binary directory
(`go env GOBIN`, or `$(go env GOPATH)/bin` if unset) is on your `PATH`:

```bash
go install github.com/shaoyanji/deutsch-srs/cmd/deutsch-srs@latest
```

Run `deutsch-srs` from the checkout root or provide the starter file as shown
below.

## Quick Start

These examples assume `deutsch-srs` is on your `PATH`. For a binary you built
in the checkout, use `./deutsch-srs` instead.

```bash
# Start from the checkout root (creates deutsch-srs.db in that directory)
deutsch-srs

# From outside the checkout, point to the starter file explicitly
deutsch-srs -starter /path/to/deutsch-srs/decks/starter.yaml \
  -db "$HOME/.deutsch-srs/my-decks.db"

# Use with Anki desktop running the AnkiConnect add-on (optional)
deutsch-srs -backend anki -anki-url http://127.0.0.1:8765

# Pull from a self-hosted anki-sync-server (read-only)
DEUTSCH_SRS_SYNC_PASS=… deutsch-srs -backend anki-sync \
  -sync-url http://anki.frieren.lan -sync-user devji
```

## Headless CLI

The local-management CLI is built separately. From the checkout root, build
it as `deutsch-srs-cli` (`make build` and `make install` only build or install
the TUI):

```bash
go build -o deutsch-srs-cli ./cmd/cli
./deutsch-srs-cli decks
```

On Windows, build with `-o deutsch-srs-cli.exe` and run `.\deutsch-srs-cli.exe`.
To use the commands below as written, put the binary in a directory on your
`PATH`; otherwise invoke it by path. `go install ./cmd/cli` would name the
binary `cli`, not `deutsch-srs-cli`.

The CLI defaults to `~/.local/share/deutsch-srs/deutsch-srs.db`, which is
different from the TUI default. To work on your TUI database, set
`DEUTSCH_SRS_DB` to the same path you pass to the TUI's `-db`:

```bash
export DEUTSCH_SRS_DB="$HOME/.deutsch-srs/my-decks.db"
deutsch-srs-cli decks
```

The CLI does not seed by default. Set `DEUTSCH_SRS_STARTER` to a starter YAML
path if you want to seed a database with no cards. `fetch` does not open a
database at all.

```text
deutsch-srs-cli
├── due [--deck NAME] [--limit N]
├── show CARD_ID
├── answer CARD_ID GRADE
├── add --deck NAME --front F --back B [--tags t1,t2]
├── stats
├── decks
├── search QUERY
├── import FILE... [--deck NAME] [--format auto|csv|tsv|yaml]
│   [--dry-run] [--allow-duplicates]
├── limit [--deck NAME] [--new-per-day N]
└── fetch [--out DIR] [--only a1,a2] [--force] [--check]
```

For scripted reviews, `due` lists due cards, `show` displays the front of a
due card, and `answer` records a grade (`1` again, `2` hard, `3` good,
`4` easy). The TUI's daily new-card cap applies to its review queue, not
the CLI's `due` command.

## Usage

### Modes

| Mode | Description |
|------|-------------|
| **Browse** | Select a deck to review |
| **Review** | Study cards with spaced repetition |
| **Add** | Create new cards manually |
| **Search** | Find cards by word prefix, translation, tag or deck name |
| **Stats** | View learning statistics |

### Keybindings

#### Navigation
| Key | Action |
|-----|--------|
| `j` / `↓` | Move down |
| `k` / `↑` | Move up |
| `Enter` | Select / Confirm |
| `Tab` | Switch mode outside Add and Search |
| `s` / `a` / `t` | Open Search / Add / Stats when not typing in a field |
| `Esc` | Go back |

#### Review
| Key | Action |
|-----|--------|
| `Space` | Reveal answer |
| `1` | Again (reduce stability and show again in the session) |
| `2` | Hard |
| `3` | Good |
| `4` | Easy |
| `b` | Bury — remove from the session and set due time to 24 hours from now (local mode) |
| `x` | Suspend — hidden until unsuspended |
| `u` | Undo the last grade, bury or suspend |
| `r` | Read the rule this card tests |

In local mode, bury and suspend are deliberately not grades: they do not
change the interval, ease or repetition count. `u` undoes any of these three
actions: it restores the card's stored state and puts it back in its slot. If
you undo a grade, it is also removed from the review log and no longer counts
toward today's new-card allowance. You can undo up to 50 actions in the
current batch; loading a new batch clears the undo history.

`r` opens the card a drill points at: authored decks tag a drill with
`req-<key>` and the rule it tests with `id-<key>`, so the pair is resolved by tag
and the rule is shown read-only. The drill stays where it was, and `Esc` closes
the panel before it leaves the deck.

#### Global
| Key | Action |
|-----|--------|
| `?` | Toggle help when not typing in a field |
| `q` | Quit when not typing in a field |
| `Ctrl+C` | Force quit |

### Adding Cards

In **Add** mode, fill in the fields:
1. Deck name
2. Front (German)
3. Back (English)
4. Tags (comma-separated)
5. IO command (optional, for import/export)

Press `Enter` on the Tags field to submit. Use `Tab` and `Shift+Tab` to
navigate between fields.

### Import/Export

Import accepts YAML, CSV and TSV, and works out which one it is looking at:

- **Format** comes from the file extension, or is sniffed from the content
  (`.yaml`/`.yml`, `.csv`, `.tsv`, `.txt`, anything else).
- **Delimiter** is sniffed for CSV (comma, semicolon or tab), and TSV uses tabs.
  `Hund;dog` is a valid two-column deck.
- **Header rows** are recognised by name (`front`/`wort`/`vorderseite`, `back`/
  `übersetzung`/`bedeutung`, `deck`, `tags`, `note_type`), so the columns may
  appear in any order. With no header, the layout is
  `deck,front,back,note_type,tags`, and a two-column file becomes `front,back`.
- **Re-importing is safe**: a card already in the deck (same deck, same front,
  case-insensitive) is skipped rather than duplicated.

In the local TUI, type one of these commands in the IO command field in
**Add** mode and press `Enter`:

```text
import csv ./meine-liste.csv
import yaml ./my-deck.yaml
export csv ./export.csv
```

From the CLI, for bulk loads and scripting:

```bash
# Import one or more files; already-present cards are skipped
deutsch-srs-cli import ./meine-liste.csv ./redemittel.tsv

# Set the default deck and preview without committing imported cards
deutsch-srs-cli import ./liste.txt --deck "B2 Wortschatz" --dry-run

# Allow cards already in the database (duplicates within one file are still skipped)
deutsch-srs-cli import ./liste.csv --allow-duplicates
```

The CLI prints a summary (`added`, `skipped`, `invalid`) instead of every card
ID, and writes each file in its own transaction. `--deck` overrides the YAML
deck name or supplies a default for delimited rows without a deck name.

### Search

Local search uses an SQLite FTS5 index over the card front, back, tags and deck
name instead of scanning every card. Every query word matches as a prefix:
`hund` finds `Hund` and `Hundehütte`, but not `Dachshund`.

Whole words rank above prefixes, so `haus` puts `Haus` before `Hausschlüssel`
rather than leaving the order to bm25, which scores both the same. Umlauts are
folded, so `uber` finds `über` and `schon` also finds `schön`.

The index is maintained by triggers on `cards`, and a database created before it
existed is backfilled once on open (about 2 s for 77k cards). Re-importing a deck
does not rebuild it.

## Bundled decks

| File | Cards | Contents | In git |
|------|-------|----------|--------|
| `decks/starter.yaml` | 6 | First sentences, seeded by default in the TUI when the local database has no cards | yes |
| `decks/wortschatz-a1.yaml` | 214 | Vocabulary, frequency ranks 1-600 | fetched |
| `decks/wortschatz-a2.yaml` | 467 | Vocabulary, frequency ranks 601-1500 | fetched |
| `decks/wortschatz-b1.yaml` | 762 | Vocabulary, frequency ranks 1501-3000 | fetched |
| `decks/wortschatz-b2.yaml` | 1418 | Vocabulary, frequency ranks 3001-6000 | fetched |
| `decks/b2-schreiben.yaml` | 44 | B2 telc writing preparation | yes |

The four word decks are bands, not nesting levels: each one starts where the
previous ended, so importing all four studies every word exactly once — 2,861
cards, no word in two levels. They hold nouns, verbs and adjectives only:
grammar belongs in a grammar reference, not in a vocabulary deck, so articles,
pronouns, prepositions, conjunctions and adverbs are filtered out by part of
speech, and the handful of function words Wiktionary files as nouns (`Ja` = "a
yes", `Habe` = "belongings", `Würde` = "dignity") are excluded by spelling.

### Fetching the word decks

Those 2,861 cards are the output of `cmd/wordlist`, not source: they are
published as a [gist](https://gist.github.com/shaoyanji/4e0e42be411144351d8fb1f2b574795f)
pinned to one revision, and `internal/deckfetch/manifest.json` holds that
revision plus a SHA-256 per file. Keeping them out of the tree stops every
regeneration from rewriting ~290 KiB in history, and the checksums mean a
mutated or truncated download is refused instead of imported.

```bash
deutsch-srs-cli fetch                  # all four, into ~/.local/share/deutsch-srs/decks
deutsch-srs-cli fetch --only a1,a2     # just the beginner levels
deutsch-srs-cli fetch --out ./decks    # anywhere else (decks/wortschatz-*.yaml is gitignored)
deutsch-srs-cli fetch --check          # verify the local copies, no network

deutsch-srs-cli import ~/.local/share/deutsch-srs/decks/wortschatz-a1.yaml
```

A set `XDG_DATA_HOME` changes the default download directory to
`$XDG_DATA_HOME/deutsch-srs/decks`. `--check` verifies all four files.
A copy that already matches its checksum is skipped, so re-running is free;
`--force` re-downloads. The starter deck is checked into the repository as a
YAML file, so a fresh checkout needs no fetch to use it.

`decks/b2-schreiben.yaml` covers the writing subtest (30 minutes, at least 150
words, 45 points): the exam facts and the three rating criteria, the four
task types with a worked prompt each, a letter/email skeleton, Redemittel
grouped by task and function, a grammar card on connector word order, a
four-item error checklist, and one full model answer per task type.

```bash
# Load it in one transaction; safe to re-run, existing cards are skipped
deutsch-srs-cli import ./decks/b2-schreiben.yaml
```

## Generating a word deck

`cmd/wordlist` builds a frequency-ordered vocabulary deck from two public
sources, which is how the A1-B2 word lists are regenerated:

| Source | What it contributes |
|--------|---------------------|
| [kaikki.org](https://kaikki.org/dictionary/German/) German Wiktionary extract | headwords, part of speech, English translations |
| [FrequencyWords](https://github.com/hermitdave/FrequencyWords) `de_full.txt` | OpenSubtitles token ranks, so the deck leads with words people use |

```bash
curl -L -o kaikki-de.jsonl https://kaikki.org/dictionary/German/kaikki.org-dictionary-German.jsonl
curl -L -o de_full.txt \
  https://raw.githubusercontent.com/hermitdave/FrequencyWords/master/content/2018/de/de_full.txt

# A1 to B2: each level is its own frequency band (a1=1-600, a2=601-1500,
# b1=1501-3000, b2=3001-6000), so the decks do not repeat each other.
# -pos keeps nouns, verbs and adjectives only; -exclude drops the function words
# Wiktionary files as nouns; -content-only drops cards whose rank belongs to
# another word with the same spelling.
for lvl in a1 a2 b1 b2; do
  go run ./cmd/wordlist -kaikki kaikki-de.jsonl -freq de_full.txt \
    -out decks/wortschatz-$lvl.yaml -deck "Wortschatz ${lvl^^}" -level $lvl \
    -pos noun,verb,adj -content-only -exclude decks/grammar-words.txt
done

# Load it; re-running is safe
deutsch-srs-cli import ./decks/wortschatz-b1.yaml
```

Regenerating publishes a new deck, so the gist needs the new file and the
manifest needs a new `revision`, `sha256` and `bytes` for it — `fetch` refuses
a file whose checksum disagrees with the manifest, which is the point.

| Flag | Meaning |
|------|---------|
| `-level` | that level's frequency band: `a1`, `a2`, `b1`, `b2` (a proxy, not an exam syllabus) |
| `-cumulative` | with `-level`, keep every word up to the level instead of only its own band |
| `-min-rank` | drop lemmas more frequent than this rank (0 = none) |
| `-pos` | parts of speech to keep; default `noun,verb,adj,adv` |
| `-limit` | hard cap on cards, applied after ordering |
| `-max-rank` | drop lemmas rarer than this rank (overrides `-level` when smaller) |
| `-max-gloss` | trim translations to this many characters (default 120) |
| `-allow-unranked` | keep lemmas the frequency list never saw, ordered last |
| `-exclude` | file of spellings to drop whatever their part of speech (case-insensitive), one per line |
| `-content-only` | drop cards whose rank belongs to another word with the same spelling, instead of keeping them at the end |

The build reports what it dropped, so a deck can be audited instead of trusted.
Entries are rejected when they are inflected forms (`ist`, `Häuser`), when a
sense only describes another lemma (`plural of Haus`, `obsolete form of freien`),
when a sense is tagged as existing only inside compounds (`ein-` as "motion into
something"), or when a sense is the auxiliary use of a verb (`haben` as "forms
the perfect aspect" - the card is "to have; to own"). A card whose frequency
came from a different word with the same spelling keeps its place in the deck but
ranks last: `Ich` (the ego) inherits the rank of the pronoun `ich`, `einen` (to
unite) inherits the rank of the article form `einen` <- `ein`, and `auf` (open)
inherits the rank of the preposition. Two limits keep that from over-reaching: a
reading that Wiktionary marks rare, slang or archaic does not shadow anything
(`Frau` outranks the rare pronoun `frau`), and an ordinary adjective does not lose
its rank to a preposition it happens to be spelled like (`lang`).

Adverbs are worth knowing about: they are in the default part-of-speech set
because `gestern` and `immer` are vocabulary, but `mit`, `aber` and `so` are filed
as adverbs in Wiktionary too, and their cards are grammar. The bundled decks
leave adverbs out entirely and add `-content-only -exclude decks/grammar-words.txt`,
which is the combination that keeps `Ja`, `Habe` and `Würde` out: Wiktionary
files them as nouns, and the rank they would inherit belongs to the particle.

## Configuration

### Command-Line Flags

| Flag | Default | Description |
|------|---------|-------------|
| `-backend` | `local` | Backend mode: `local`, `anki` or `anki-sync` |
| `-db` | `./deutsch-srs.db` | Path to SQLite database |
| `-starter` | `./decks/starter.yaml` | Starter deck YAML for a local database with no cards (empty string disables seeding) |
| `-anki-url` | `http://127.0.0.1:8765` | AnkiConnect URL (anki mode only) |
| `-sync-url` | - | anki-sync-server base URL, e.g. `http://anki.frieren.lan` |
| `-sync-user` | - | sync server username |
| `-sync-pass-file` | - | file holding the sync password (`DEUTSCH_SRS_SYNC_PASS` otherwise) |
| `-sync-cache` | `deutsch-srs/<host>.anki2` under the user cache directory | Path to the downloaded collection file |
| `-new-per-day` | `20` | Default number of unseen cards a local deck introduces per day (`0` = none) |
| `-version` | - | Print version info and exit |

### Anki sync server (read-only)

`-backend anki-sync` logs into a self-hosted `anki-sync-server` with the
protocol Anki itself speaks (sync version 11: an `anki-sync` JSON header and a
zstd body), downloads the collection once, and reviews that snapshot.

The write half is deliberately absent: no merge, no upload. Grading, burying
and suspending return `ErrReadOnly` instead of writing to the local copy,
because a review that the next download would erase is worse than a refusal.

```bash
DEUTSCH_SRS_SYNC_PASS="$(cat ~/.config/deutsch-srs/sync-pass)" \
  deutsch-srs -backend anki-sync \
    -sync-url http://anki.frieren.lan \
    -sync-user devji
```

`DEUTSCH_SRS_SYNC_URL`, `DEUTSCH_SRS_SYNC_USER` and `DEUTSCH_SRS_SYNC_PASS`
also drive the live test: `go test ./internal/anksync -run Live -v` is skipped
when the URL is unset.

### Daily new cards

A local review session is due reviews first, then unseen cards - but only as many
new ones as the deck allows per day. That is what keeps a 70,000-card word
list usable: you get the backlog you have actually learned plus a fixed dose
of new material, not 70,000 cards at once.

The TUI defaults to 20 new cards per deck per day, or the value passed to
`-new-per-day`. The CLI uses 20 when reporting a deck with no saved limit.
Per-deck settings override these defaults and survive a restart:

```bash
# What is each deck set to, and how much of today's allowance is used?
deutsch-srs-cli limit

# Give one deck its own pace; 0 pauses new cards entirely
deutsch-srs-cli limit --deck "Wortschatz B2" --new-per-day 8
```

When a batch of up to 50 cards is finished, `enter` loads the next one instead of
sending you back to the deck list. Once reviews are done and the day's new
cards are used, the review screen says so.

### Deck YAML Format

```yaml
deck: basics
cards:
  - front: Guten Morgen
    back: Good morning
    tags: [greeting, basics]
  - front: Danke
    back: Thank you
    tags: [basics]
```

## Architecture

```
deutsch-srs
├── cmd/deutsch-srs/      # Main entry point
├── cmd/cli/              # Headless CLI (see command tree above)
├── cmd/wordlist/         # Builds A1-B2 decks from kaikki + a frequency list
├── internal/
│   ├── app/              # App lifecycle
│   ├── ui/               # Bubble Tea TUI
│   ├── backend/          # Backend interface and local backend
│   ├── store/            # SQLite persistence and the FTS5 search index
│   ├── srs/              # Spaced repetition scheduler
│   ├── anki/             # AnkiConnect client and backend
│   ├── anksync/          # anki-sync-server client (pull only) + collection reader
│   ├── wordlist/         # kaikki/frequency join, sense cleaning
│   ├── deckfetch/        # Fetches and verifies generated decks
│   ├── importexport/     # YAML and delimited file helpers
│   └── version/          # Version and build metadata
└── decks/                # Bundled decks (starter vocabulary, B2 telc writing)
```

## Development

```bash
# Format code
make fmt

# Tidy dependencies
make tidy

# Run tests
make test

# Build
make build
./bin/deutsch-srs --version

# Run directly
make run
```

### Building for Release

```bash
# Build for current platform
make build VERSION=v0.1.0

# Cross-compile (see Makefile for targets)
make build-linux
make build-macos
make build-windows
```

### Checking the documentation site

GitHub Pages renders this README using `scripts/render-readme.py`. To run the
same render and artifact check locally:

```bash
python -m pip install markdown==3.7
python scripts/render-readme.py
test -s dist/index.html
```

## Limitations

- **AnkiConnect Mode**: Does not support grading; adding cards, burying and suspending use AnkiConnect
- **anki-sync Mode**: Pull only; downloads the server's collection and never pushes reviews back
- **Scheduler**: Uses per-card stability/difficulty model; not exact Anki algorithm parity
- **Import/Export**: Local backend only; imports YAML, CSV and TSV and exports CSV

## Project Status

- ✅ Local mode: Fully functional
- ✅ AnkiConnect mode: Secondary compatibility layer
- ✅ anki-sync mode: Read-only pull from a self-hosted sync server
- 🚧 Active development

## License

MIT License - see [LICENSE](https://github.com/shaoyanji/deutsch-srs/blob/main/LICENSE) for details.

## Acknowledgments

- [Bubble Tea](https://github.com/charmbracelet/bubbletea) - Terminal UI framework
- [SQLite](https://sqlite.org/) - Embedded database
- SM-2 algorithm inspiration from [SuperMemo](https://www.super-memory.com/)
