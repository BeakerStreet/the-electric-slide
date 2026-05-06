# Assessment criteria

This file defines how slide outlines and claims are scored by the-electric-slide. 

Everything is scored with a three-digit decimal between 0.000 and 1.000, like a batting avg. 

## Deck attributes

A "good" slide outline has the right Number of claims (N), claims with high Value (V), claims that are provably True (T), and it has the Best claims for making its major arguments (B). 

It can be measured by Number of claims (N) and the average V, T, and B values of all its claims.

## Claim attributes

A "good" claim has high Value to the overall argument (V), is provably and defensibly True (T), and is the Best way to make the argument it belongs to (B).

More details:
--- 

## N - Number

**Definition**: A healthy deck has about 1-2x its slide count in total claims. Excess claims signal a lack of editorial discipline, dilute research focus, and make the deck harder to understand and less persuasive. 

**High score (0.800–1.000)**: The deck has 1-2 claims max per slide, no more claims / facts than it needs to make its main arguments, and enough facts to convey deep credibility and confidence in its main assertions. 

**Low score (0.000–0.300)**: The deck has no claims really, or way too many. Its arguments are cluttered and don't make sense, or are entirely spurious as a result.

---

## V — Value

**Definition**: How important is this claim to the deck's argument? A high-value claim is load-bearing — the slide or deck's point weakens materially if the claim is wrong, missing, or poorly stated. A low-value claim is decorative or illustrative; removing it changes little.

**High score (0.800–1.000)**: The claim is central to a slide's headline or the deck's thesis. If it were shown to be false or significantly weaker, the argument would need restructuring.

**Low score (0.000–0.300)**: The claim is supporting colour or a secondary example. The argument holds without it, or it could be swapped for something equally illustrative.

---

## T — True

**Definition**: How well-evidenced is this claim? Assessed before research as a credibility estimate, and again after research as a verified score.

**High score (0.800–1.000)**: The claim is verified, sourced, and accurate. A skeptical audience member could look it up. Data is recent, attributed, and correctly contextualised.

**Low score (0.000–0.300)**: The claim is fabricated, flat-out wrong, or directly contradicted by available evidence.

*Pre-research baseline*: score 0.500 for any claim that is plausible but unsourced.

---

## B — Best

**Definition**: Is this the strongest possible version of the claim given the available evidence? A high-B claim is specific, vivid, and maximally persuasive. A low-B claim is vague, generic, or a missed opportunity.

**High score (0.800–1.000)**: The claim is precise, uses the most compelling available framing, and would be difficult to improve without changing the underlying evidence.

**Low score (0.000–0.300)**: The claim is vague ("growing fast," "most companies"), uses a weak or round number where a precise one exists, or misses an angle that would make it significantly more persuasive.

---

## Composite and Priority

**Composite** (truthfulness + quality of statement):
```
composite = (T + B) / 2
```

**Priority** (what to work on next — value times room for improvement):
```
priority = V × (1 − composite)
```

Select the claim with the **highest priority score**. If tied, prefer the claim where a single targeted change would most strengthen the deck's central thesis.

**Table aggregate composite** — the mean composite across all claims in the table. This is the primary deck-level health score. Keep/discard decisions are made by comparing the aggregate composite before and after an iteration.

---
