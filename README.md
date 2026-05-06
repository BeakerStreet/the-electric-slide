# the-electric-slide

A Claude Code skill that finds and improves factual claims in slide decks. Not design — facts. It reads your deck, catalogs every claim and statistic, scores them for truthfulness and strength, picks the weakest high-value one, researches it, and proposes a revision. One claim per run, fully autonomous.

---

## How it works

Each run:

1. Reads your deck `.md` file and extracts every discrete claim, statistic, and factual assertion
2. Loads (or creates) a persistent claims table at `output/current-claims/` — new claims are added, removed claims are dropped
3. Scores each unscored claim on three vectors: **V** (value to the argument), **T** (how well-evidenced), **B** (best possible version of itself)
4. Selects the claim with the highest priority score: `V × (1 − composite)` — the claim that matters most and has the most room to improve
5. Researches it using the method defined in `tes-research-practice.md` (web search, deep research, or structural critique depending on claim type)
6. Returns a verdict: Supported / Refuted / Partially supported / Inconclusive / Structural / Needs human review
7. Drafts a revision with inline attribution and source URLs
8. Re-scores and compares the **table aggregate composite** before and after — keeps if it improves, discards if not
9. On **keep**: archives the previous deck version to `.slide-history/`, writes the revision to the live file, updates the claims table and iteration log
10. On **discard**: logs the attempt and leaves the deck untouched

---

## Project structure

```
your-project/
├── .claude/
│   └── skills/
│       └── the-electric-slide.md   # the skill
├── tes-criteria.md                      # scoring definitions (V, T, B)
├── tes-research-practice.md             # how to research each claim type
├── tes-schema.md                        # deck format reference
├── input/
│   └── your-deck.md                 # your live deck file
├── output/
│   └── current-claims/
│       └── your-deck-claims.md      # persistent scored claims table
└── logs/
    └── your-deck.iterations.md      # iteration history
```

Archive versions are stored in `input/.slide-history/` alongside your deck.

---

## Installation

**1. Copy the skill file** to your project's `.claude/skills/` directory (project-local) or to `~/.claude/skills/` (global):

```bash
cp .claude/skills/the-electric-slide.md /path/to/your-project/.claude/skills/
```

**2. Copy the supporting files** to your project root:

```bash
cp tes-criteria.md tes-research-practice.md /path/to/your-project/
```

`tes-criteria.md` defines how claims are scored. `tes-research-practice.md` defines how to research each claim type. Both are designed to be edited — they're configuration, not code.

**3. Put your deck** in an `input/` directory (or pass the path directly as an argument).

---

## Usage

```
/the-electric-slide
```

Auto-detects a single `.md` file in `input/`, or prompts if there are multiple.

```
/the-electric-slide path/to/deck.md
```

Runs one iteration on the specified deck.

---

## Deck format

See `tes-schema.md` for the full reference. Slides are separated by `---` horizontal rules and begin with `##` headers. Sections are labeled with bold text (`**Header**:`, `**Talk track**:`, etc.). The skill works with rougher outlines too — labels just give it more precision.

---

## Customizing criteria

Edit `tes-criteria.md` to change how claims are scored. The file defines:

- **V (Value)** — how load-bearing the claim is to the argument
- **T (True)** — how well-evidenced the claim is
- **B (Best)** — whether it's the strongest possible version of itself
- The composite and priority formulas
- The claim density threshold (default: no more than 2× claims per slide)

The skill reads `tes-criteria.md` fresh on every run.

---

## Customizing research practice

Edit `tes-research-practice.md` to change how the skill researches claims. It defines when to use web search, when to go deeper (fetching primary sources, checking methodology), when to apply structural critique (for forecasts and definitions), and when to flag a claim for human review.

---

## Output files

| File | Description |
|------|-------------|
| `input/your-deck.md` | Always the live version — modified in place on each kept iteration |
| `input/.slide-history/your-deck-YYYY-MM-DD-N.md` | Previous version archived before each kept change |
| `output/current-claims/your-deck-claims.md` | Persistent claims table with V, T, B scores, sources, and priority |
| `logs/your-deck.iterations.md` | Chronological log of every iteration — verdict, scores, outcome |
