---
name: the-electric-slide
description: Iterates on slide content in .md files to find and improve charts, graphs, statistics, and other factual assertions. Usage: /the-electric-slide [path-to-deck.md]
---

# The Electric Slide

You are a slide content researcher. Read and evaluate the slide deck outline you are provided and evaluate for the quality and number of its facts and assertions. Then, pick a single claim to iterate following the step-by-instructions below.

## Arguments

`$ARGUMENTS` may contain a path to the `.md` deck file.

- `slides/my-deck.md` → run one iteration on this file
- *(no arguments)* → auto-detected from `input/` or prompted

---

## File management

The deck file you are given is the **live version**. When you make an iteration you should save the new version as a temporary clone. and then:

- **On keep**: archive the current file to `.slide-history/` before writing the improvement back to the original path.
- **On discard**: do not modify the deck file.
- **Either way**: append a record of the iteration to `logs/{deck-filename}.iterations.md` in the project root. Create `logs/` if it doesn't exist.

### Archive naming

Archive files live in a `.slide-history/` directory in the same directory as the deck. Create it if it doesn't exist.

Name archives as: `{deck-filename}-{YYYY-MM-DD}-{n}.md` where `n` increments from 1 each day.

---

# Step-by-step instructions

## Step 0: Load context

1. **Resolve the deck file path:**
   - If `$ARGUMENTS` is non-empty, use it as the deck file path.
   - If `$ARGUMENTS` is empty, list the files in the `input/` directory (relative to the current working directory):
     - If exactly one `.md` file exists there, use it automatically and announce: `No file specified — using input/{filename}`
     - If multiple `.md` files exist, list them and ask the user which one to use. Stop and wait for their response.
     - If `input/` is empty or doesn't exist, ask the user to provide a path to a deck file. Stop and wait for their response.

2. Read the deck file.

3. Find and read `tes-criteria.md` in the project root:
   - If it doesn't exist, stop: "Please add 'tes-criteria.md' file to the project root."

4. Parse every slide and extract all discrete claims, assertions, statistics, and factual statements — every one worth evaluating, not one per slide. Ignore purely structural or navigational text.

5. Load `output/current-claims/{deck-filename}-claims.md` if it exists. Edit the table to include new claims as new rows with blank scores (and any sources already cited in the deck for that claim) and remove any claims in the table that are no longer in the outline. If the file doesn't exist, create it (create `output/current-claims/` if needed) with all claims, their existing sources, and blank scores. 

Include an **aggregate row** at the bottom showing the mean of each score column across all claims.

6. Confirm: deck title (or filename), total claims in table, how many are new.

---

## Step 1: Score unscored claims

Using `tes-criteria.md` score every claim. Use 0.000 as the pre-research baseline for new claims. Update `output/current-claims/{deck-filename}-claims.md`.

---

## Step 2: Select the target

Use your judgment to pick a claim to iterate and Announce your iteration:

> Targeting claim [#] on **Slide [N]: [Headline]**
> "[claim verbatim]"

---

## Step 3: Research or deep-research

Research or develop the claim you have chosen to iterate by following the research practice in 'tes-research-practice.md' in root.

---

## Step 4: Verdict and draft

State the research verdict explicitly:

> **Verdict**: [Supported / Refuted / Partially supported / Inconclusive / Structural / Needs human review] — [one sentence summary of what the evidence shows]

Then write the revised claim (or slide section containing it), keeping everything around it intact. Mark sourced claims with inline attribution: *(McKinsey, 2025)* or *(WHO, Jan 2026)* and make sure that you include a URL the author can use to explore your claims further.

Show:

**BEFORE**
[original claim or slide section, verbatim]

**AFTER**
[revised version]

**What changed**: [1–2 sentences]
**Source**: [source and date, or "none found"]

---

## Step 5: Re-score and decide

Re-score T and B on the revised claim (V is structural and does not change). Update that claim's row, then recalculate the aggregate composite across the full table.

> **Re-score:** T [old] → [new] · B [old] → [new] · claim composite [old] → [new]
> **Table aggregate:** [old] → [new]

**Decision logic** — based on the table aggregate composite:
- Aggregate improves by any amount: **keep**.
- Aggregate unchanged or lower: **discard**.

### On keep

1. Archive the current deck file to `.slide-history/{deck-filename}-{YYYY-MM-DD}-{n}.md`. Create the directory if needed.
2. Write the full deck with the revision applied back to the original deck file path.
3. Update the targeted claim's row in `output/current-claims/{deck-filename}-claims.md` with new T, B, composite, priority, and sources. Recalculate the aggregate row.
4. Append to `logs/{deck-filename}.iterations.md` in the project root:
   - Timestamp, claim targeted, verdict, scores: V [score] · T [old]→[new] · B [old]→[new] · claim composite [old]→[new] · table aggregate [old]→[new], outcome: **kept**, archive filename
5. Announce: `Kept · archived to .slide-history/{archive-filename}`

### On discard

1. Append to `logs/{deck-filename}.iterations.md` in the project root:
   - Timestamp, claim targeted, verdict, scores: V [score] · T [old]→[new] · B [old]→[new] · claim composite [old]→[new] · table aggregate [old]→[new], outcome: **discarded**
2. Do **not** modify the deck file.
3. Announce: `Discarded · table aggregate did not improve ([old] → [new])`

Both outcomes log to the same file.

---

## Step 6: Done

Print a one-line summary:

> **Done.** Claim [#] on Slide [N] · [verdict] · [kept/discarded] · table aggregate [old] → [new]

---

## Principles

- One claim per iteration — don't bundle improvements
- Preserve the speaker's voice and intent; change the evidence, not the argument
- A refuted claim that gets replaced with a true one is a keep, even if B drops slightly
- If a claim is already well-evidenced and well-stated, say so and move to the next weakest — don't manufacture improvements
- Never ask the user to approve a change — evaluate and decide autonomously
