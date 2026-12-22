---
aliases:
  - MUSCLE paper
  - Edgar 2004
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Robert C. Edgar
journal: Nucleic Acids Research
year: 2004
url: "https://doi.org/10.1093/nar/gkh340"
access: free
---

# Edgar 2004 - MUSCLE - Multiple Sequence Alignment with High Accuracy and High Throughput

> [!abstract]
> The MUSCLE paper: fast k-mer distances for the guide tree, progressive alignment with a log-expectation profile score, then refinement by tree-dependent restricted partitioning.

## Why this source

It shows how a modern aligner combines a cheap first tree, a progressive pass and iterative refinement, and it reported top accuracy on the benchmarks of the time.

## Coverage

Citation: Edgar RC. "MUSCLE: multiple sequence alignment with high accuracy and high throughput". *Nucleic Acids Research* 32(5):1792-1797 (2004). doi:10.1093/nar/gkh340.

| Part | Content | Vault notes |
|---|---|---|
| Stage 1 | Distance estimation by k-mer counting, guide tree | [[Progressive Alignment]], [[K-mer]] |
| Stage 2 | Progressive alignment with the log-expectation profile function | [[Progressive Alignment]] |
| Stage 3 | Refinement by tree-dependent restricted partitioning | [[Progressive Alignment]] |
| Evaluation | Highest or joint highest accuracy rank on four benchmark sets | [[Multiple Sequence Alignment]] |

## How to use it

- L2: read the abstract and the overview figure with [[Progressive Alignment]].
- L3: implement a leave-one-out refinement (the simplest case of restricted partitioning).

## Caveats

- A separate, longer paper by the same author (BMC Bioinformatics, 2004) describes the algorithm in more detail; it is not this note.
- Verified in this pass (web search): citation, the three stages and the benchmark ranking stated in the abstract. Full text not read.
