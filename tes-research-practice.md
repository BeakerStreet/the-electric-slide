# Research Practice

This file defines how to research a claim selected for iteration. Follow it in Step 3. Edit it to evolve the practice as the skill matures.

---

## Step 1: Classify the claim

Before searching, identify what kind of claim it is. This determines the right research mode.

| Claim type | Example | Right mode |
|---|---|---|
| **Statistical** | "47 million developers worldwide" | Web search → source verification |
| **Historical** | "Prussia introduced compulsory schooling in 1763" | Web search → primary/secondary source |
| **Causal** | "High-level languages caused the developer population to explode" | Deep research — causal claims need more than a stat |
| **Comparative** | "GPT-4 passed the bar exam at the 90th percentile" | Web search → find the original study |
| **Forecast** | "AI will replace entry-level knowledge work" | Structural critique — evidence cannot settle a forecast |
| **Definitional** | "Centaur assessment measures what you add" | Structural critique — no source will settle this |
| **Proprietary** | Internal platform data, unpublished research | Flag for human |

---

## Web search

**Use when**: the claim is statistical, historical, or comparative, and a credible source plausibly exists on the open web.

**How**:
1. Run 2–4 targeted searches. Vary the query — don't just rephrase the same search.
2. Prioritise finding the **original source**, not a secondhand summary. If a blog cites a Gartner report, find the Gartner report.
3. Evaluate source quality before accepting a number:
   - Prefer: institutional domains (.gov, .edu, named research firms), dated reports, named authors
   - Distrust: undated content, blog posts citing blog posts, PR releases presenting survey data as fact
4. Check scope: does the statistic actually say what the claim implies? (e.g. "US developers" ≠ "global developers"; "registered users" ≠ "active learners")

**Stop when**: you have a credible primary source, or three searches have returned only secondhand references with no clear origin.

---

## Deep research

**Use when**:
- Initial web searches return only secondhand references and you can't find the original study or report
- The claim is causal ("X caused Y") and needs more than a single stat to assess
- The source exists but you need to verify methodology, sample size, or scope before trusting the number
- The claim has high V and the surface result feels too convenient — check for contradicting evidence

**How**:
1. Use WebFetch to read the actual paper, report, or primary source — not the summary page.
2. Check: sample size, methodology, date of data collection (not just publication date), and geographic scope.
3. Run at least one search specifically looking for **contradicting evidence** or critiques of the source.
4. For causal claims: look for the mechanism, not just the correlation. If the mechanism isn't explained, the claim may need to be softened ("associated with" rather than "caused by").

**What deep research produces that web search doesn't**: a verdict on *how much* to trust the source, not just whether a source exists.

---

## Structural critique

**Use when**: the claim is a forecast, a definition, or a logical assertion that evidence cannot settle.

**How**:
- Ask: is this claim falsifiable? If no evidence could prove it wrong, it's a definitional or rhetorical claim — not a factual one.
- Evaluate internal consistency: does the claim follow from what precedes it? Does it contradict anything else in the deck?
- Assess specificity: is the claim vague enough that it's technically unfalsifiable ("AI is transforming everything")? If so, flag it as weak on B regardless of T.

**Output**: verdict of **Structural** rather than Supported/Refuted/Inconclusive. Recommend sharpening the claim into something falsifiable, or acknowledge it as intentionally rhetorical.

---

## Flag for human

**Use when**:
- Verifying the claim requires access to proprietary data, internal metrics, or unpublished research
- The domain requires expertise to interpret the source correctly (e.g. clinical trial methodology, financial filings)
- Three rounds of research have not produced a usable verdict

**Output**: verdict of **Needs human review**. Note specifically what source or expertise would be needed and why current tools can't reach it. Do not discard — leave the claim in the table with T scored at 0.000 until a human can assess it.
