---
aliases:
  - Gotoh 1982
  - Gotoh algorithm paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Osamu Gotoh
journal: Journal of Molecular Biology
year: 1982
url: "https://doi.org/10.1016/0022-2836(82)90398-9"
access: paid
---

# Gotoh 1982 - An Improved Algorithm for Matching Biological Sequences

> [!abstract]
> The short paper that brought alignment with affine gap weights down to a number of steps proportional to the product of the sequence lengths, by keeping separate running scores for alignments that end in a gap.

## Why this source

It is the original of the [[Gotoh Algorithm]], the standard way every modern aligner handles gap-open and gap-extension costs. The general gap-weight method it improves on needs a number of steps that grows as the cube of the sequence length; for the affine family of gap weights, Gotoh's recurrence needs only two passes of $MN$ steps.

## Coverage

Citation: Gotoh O. "An improved algorithm for matching biological sequences". *Journal of Molecular Biology* 162(3):705-708 (15 December 1982). doi:10.1016/0022-2836(82)90398-9.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Optimal alignment of two sequences with a gap weight that is linear in the gap length (affine: opening plus extension) | [[Gap Penalty]], [[Sequence Alignment]] |
| Method | Separate recurrences for alignments ending in a gap in either sequence, so that a gap can be extended without scanning all its possible lengths | [[Gotoh Algorithm]], [[Dynamic Programming]] |
| Cost | Two passes of $MN$ steps for sequences of lengths $M$ and $N$, against $M^2N$ for the earlier general method | [[Big O Notation]], [[Needleman-Wunsch Algorithm]] |

## How to use it

- L2: read after [[Gap Penalty]] and [[Needleman-Wunsch Algorithm]]; then implement the three-matrix recurrence of [[Gotoh Algorithm]] and test it against brute force.
- L3: compare with the probabilistic three-state formulation of [[Biological Sequence Analysis (Durbin)]], ch. 2 and 4.

## Caveats

- Verified in this pass: author, title, journal, volume, issue, pages, date and DOI, and the abstract-level content (affine gap weights, $MN$-step passes, comparison with the $M^2N$ method).
- A later preprint reported mistakes in the paper's equations that can lead to sub-optimal alignments in implementations that follow it literally; test any implementation against brute force on small inputs.
- Paid access at the publisher.
