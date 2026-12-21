# Spelling Coach for Claude Code

A personal spelling coach that runs as a [Claude Code](https://docs.anthropic.com/en/docs/claude-code) `UserPromptSubmit` hook. It watches the prompts you type, tracks words you repeatedly misspell, and has Claude show a short mnemonic once a pattern emerges. It is a learning tool, not a spell checker: it will not correct every typo.

- **Users:** one developer running Claude Code on their own machine (macOS or any system with Node.js).
- **Status:** active, small, no known open work. Last change 2026-07-06.
- **Where it runs:** locally, as a hook installed under `~/.claude/hooks/spelling-coach/`. There is no server or deployment.

## How it works

Language: plain Node.js (CommonJS, no npm dependencies, no `package.json`). Developed on Node 26; the code uses only `node:` built-ins and `node --test`.

1. Claude Code runs `spelling-coach.js` on every prompt and passes the prompt as JSON on stdin.
2. The script strips code blocks, file paths, URLs, CLI flags, camelCase and acronyms, then checks each remaining word against the bundled `words.txt` (a SCOWL word list; `/usr/share/dict/words` is the fallback) plus your ignore list and `custom-dictionary.txt`.
3. An unknown word gets matched to the closest dictionary word within Levenshtein distance 2, so "infrustructure" and "infastructure" both count toward "infrastructure". Repeat variants are looked up from a cache.
4. Counts are saved in `data.json`. When a word crosses the threshold, the hook prints JSON with a `systemMessage` (always shown in the terminal) and an `additionalContext` that tells Claude to write a mnemonic and run `save-hint.js` to store it.
5. Later reminders reuse the saved mnemonic. The hook has a rotation path that asks Claude for a new style once every mnemonic is marked retired (up to `maxMnemonics`), but nothing marks one retired automatically (see Gotchas).

```mermaid
flowchart LR
  P[Your prompt] --> H[spelling-coach.js]
  H <--> D[(data.json)]
  H --> W[words.txt + custom-dictionary.txt]
  H -->|systemMessage + additionalContext| C[Claude]
  S[session-init.sh] -->|rendering rules at SessionStart| C
  C -->|word, mnemonic, type| SH[save-hint.js] --> D
```

Files:

| File | Purpose |
|------|---------|
| `spelling-coach.js` | The `UserPromptSubmit` hook: tokenising, matching, thresholds, output. Exports its functions for tests. |
| `session-init.sh` | `SessionStart` hook; tells Claude how to render the `[Spelling Coach]` marker as an insight block. |
| `save-hint.js` | Stores a mnemonic Claude generated (reads `word|mnemonic|type` on stdin; types: decomposition, rhyme, visual, acronym, story). |
| `add-ignore.js` | Adds words to the ignore list in `data.json`. |
| `stats.js` | Prints progress: counts, active, learned and dismissed words. |
| `words.txt` | Bundled SCOWL word list (about 89,500 words). |
| `custom-dictionary.example.txt` | Template for your own accepted words. |
| `spelling-coach.test.js` | Tests (`node --test`). |

Behaviour worth knowing: it fails open (any error prints `{}` and exits 0, so your prompt is never blocked), has a hard 1.8 s timeout, shows at most one hint per session by default, and uses an advisory lock file so concurrent sessions are safe.

## Setup

Prerequisites: Node.js 18 or newer, Claude Code.

```bash
mkdir -p ~/.claude/hooks/spelling-coach
cp spelling-coach.js save-hint.js add-ignore.js stats.js session-init.sh words.txt ~/.claude/hooks/spelling-coach/
cp custom-dictionary.example.txt ~/.claude/hooks/spelling-coach/custom-dictionary.txt   # then edit it
chmod +x ~/.claude/hooks/spelling-coach/session-init.sh
```

Register both hooks in `~/.claude/settings.json` under `hooks`:

```json
"UserPromptSubmit": [
  { "hooks": [ { "type": "command", "command": "node ~/.claude/hooks/spelling-coach/spelling-coach.js", "timeout": 5 } ] }
],
"SessionStart": [
  { "hooks": [ { "type": "command", "command": "bash ~/.claude/hooks/spelling-coach/session-init.sh" } ] }
]
```

The scripts read their paths from `~/.claude/hooks/spelling-coach/`, so the files must be installed there (the repo copy is the source, not the running copy). Re-copy after changing code.

Daily use:

```bash
node ~/.claude/hooks/spelling-coach/stats.js                      # progress
node ~/.claude/hooks/spelling-coach/add-ignore.js kubernetes      # ignore words
export SPELLING_COACH_DISABLED=1                                  # disable, set before starting Claude Code
```

## Config and secrets

There are no secrets or credentials. Settings:

| Setting | Where | Default |
|---------|-------|---------|
| `threshold` | `config` in `data.json` | 3 occurrences before the first hint |
| `cooldownInterval` | `config` in `data.json` | 10 more occurrences between hints |
| `minDaysBetweenHints` | `config` in `data.json` | 3 days |
| `maxHintsPerSession` | `config` in `data.json` | 1 |
| `maxMnemonics` | `config` in `data.json` | 3 attempts per word |
| `SPELLING_COACH_DISABLED` | environment | unset; any value turns the hook off |
| `SPELLING_COACH_DATA_DIR` | environment | the hook directory; moves `data.json` and its lock (used by `spelling-coach.js` only; the helper scripts always use the hook directory) |

`data.json` is created on first run with defaults; edit its `config` block to tune. `data.json` and `custom-dictionary.txt` are gitignored. The ignore list is capped at 2000 entries: the hook appends new entries and drops the oldest, but once `add-ignore.js` has rewritten the list in alphabetical order, the alphabetically first entries are dropped instead.

## Tests and CI

```bash
node --test spelling-coach.test.js
```

59 tests, all passing at the time of writing. Some integration tests take several seconds. There is no CI workflow in this repo.

## Deploy or release

No release process: copy the files into `~/.claude/hooks/spelling-coach/` as shown in Setup. No `DEPLOY.md`.

## Gotchas and history

- 2026-03-17: initial release, then switched from the macOS dictionary to the bundled SCOWL list so it works off macOS.
- 2026-03-17: default `minDaysBetweenHints` lowered from 7 to 3 days.
- 2026-03-27: hints moved to `systemMessage` plus a `SessionStart` hook, because `additionalContext` alone was not reliably visible. Without `session-init.sh` registered, Claude will not format hints as a block.
- 2026-07-06: `ignoreList` capped at 2000 entries to bound `data.json` growth.
- `data.json` has a `learned` flag and `stats.js` reports it, but nothing in the code currently sets it, so no word is auto-marked as learned.
- `save-hint.js` and `add-ignore.js` fail if `data.json` does not exist yet; use Claude Code once first. `stats.js` just prints a "no data yet" message.
- Mnemonic rotation is only reachable by hand: `save-hint.js` skips when an active mnemonic exists, and no code retires one, so a word is rotated only after you set `retired: true` on its mnemonic in `data.json`.

## Where to read more

The code is small: start with `checkThresholds` and `buildOutput` in `spelling-coach.js`, and the test file for expected behaviour. License: MIT (`LICENSE`).
