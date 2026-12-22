---
aliases:
  - File drawer problem
  - Fail-safe N
tags:
  - type/source
  - domain/scientific-practice
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Robert Rosenthal
journal: Psychological Bulletin
year: 1979
url: "https://doi.org/10.1037/0033-2909.86.3.638"
access: paid
---

# Rosenthal 1979 - The File Drawer Problem and Tolerance for Null Results

> [!abstract]
> The short paper that named the "file drawer problem", unpublished non-significant studies that bias any summary of a literature, and proposed the fail-safe number of null studies needed to cancel a combined result.

## Why this source

It is the origin of the term used throughout the [[Publication Bias]] literature and of the first quantitative answer to it: given $k$ published studies with standard normal deviates $Z_i$, how many unpublished studies averaging $Z = 0$ would bring the combined (Stouffer) result back above $p = 0.05$? The calculation is still reported in meta-analyses, so a learner must know both what it computes and why it reassures too easily.

## Coverage

Citation: Rosenthal R. "The file drawer problem and tolerance for null results". *Psychological Bulletin* 86(3):638-641 (1979). doi:10.1037/0033-2909.86.3.638.

| Part | Content | Vault notes |
|---|---|---|
| The problem | Studies conducted but never reported; the extreme view in which journals hold the false positives and file drawers the non-significant results | [[Publication Bias]] |
| Fail-safe number | Number of filed studies averaging null results needed to raise the combined probability above a chosen level, usually 0.05 | [[Publication Bias]], [[Meta-Analysis]] |
| Tolerance | Guidelines on how large the fail-safe number should be before a combined result is considered robust | [[Meta-Analysis]] |

## How to use it

- L2: learn the term and the formula from this paper, then see their limits in [[Publication Bias#Advanced (L3)]].

## Caveats

- The fail-safe calculation assumes that filed studies average $Z = 0$; a selection on significance leaves filed studies with a mean below zero, so the number can be misleading. It was later criticized on these grounds, and modern meta-analysis prefers funnel-plot methods ([[Egger 1997 - Bias in Meta-Analysis Detected by a Simple, Graphical Test]]).
- Verified in this pass (web search): author, title, journal, volume, pages, year, DOI, the coinage of "file drawer problem" and the principle of the fail-safe number. The often-quoted 5 % / 95 % description of the extreme view is reported by secondary sources; its exact wording in the paper was not checked.
