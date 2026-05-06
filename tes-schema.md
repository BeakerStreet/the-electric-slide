# Deck schema

Reference format for slide deck `.md` files used with the `the-electric-slide` skill. The format is intentionally flexible — the skill can work with rough outlines — but labeled sections give it more to work with when extracting and evaluating claims.

---

## File structure

A deck is a single `.md` file. Slides are separated by `---` horizontal rules and begin with a `##` header containing the slide number and working title.

```markdown
# Deck Title

---

## Slide 1 — Working Title

...slide content...

---

## Slide 2 — Working Title

...slide content...
```

---

## Slide components

Each slide may contain any combination of the following. Use bold labels to mark each section:

| Component | Label | Description |
|-----------|-------|-------------|
| Header | `**Header:**` | The slide title — usually a claim or question |
| Sub-header | `**Sub-header:**` | A short framing line beneath the header |
| Key message bullets | `**Key message bullets:**` | Concise on-slide copy (not speaker notes) |
| Chart / graph | `**Chart / graph:**` | Data visualisation description — title, axes, key data points |
| Hero image | `**Hero image:**` | A single visual concept (describe the idea, not a stock photo brief) |
| Talk track | `**Talk track:**` | The spoken delivery for this slide |
| Sources | `**Sources:**` | Citations for claims on this slide — the skill uses these to pre-populate the claims table |

---

## Claims

The skill extracts claims from all sections — headers, bullets, charts, and talk tracks. To make a claim easy to source, cite it inline in the text:

```
GPT-4 passed the Uniform Bar Exam at the 90th percentile. *(Katz et al., 2024)*
```

Or list sources in a `**Sources:**` block at the bottom of the slide. Either format is recognized.

---

## Example slide

```markdown
## Slide 5 — AI Can Complete Any Test You Set

**Header:** AI Can Complete Any Test You Set

**Key message bullets:**
- GPT-4 passed the Uniform Bar Exam — at the 90th percentile of human test-takers
- OpenAI built a tool to detect AI-written text. Then withdrew it. Because it didn't work.

**Sources:**
- Katz et al. (2024), "GPT-4 Passes the Bar Exam"
- OpenAI classifier withdrawal (January → July 2023)

**Talk track:**
In 2023, researchers fed GPT-4 the Uniform Bar Exam...
```

---

## Versioning

The skill never creates parallel versioned files. The deck file you give it is always the live version. Previous versions are archived automatically to `.slide-history/` on each kept iteration:

```
input/
├── your-deck.md                          ← always the live version
└── .slide-history/
    ├── your-deck-2026-05-06-1.md         ← archived before iteration 1
    ├── your-deck-2026-05-06-2.md         ← archived before iteration 2
    └── your-deck-2026-05-07-1.md         ← archived before the first iteration on a new day
```
