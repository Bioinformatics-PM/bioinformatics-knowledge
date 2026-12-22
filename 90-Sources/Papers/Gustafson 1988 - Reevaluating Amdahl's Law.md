---
aliases:
  - Gustafson 1988
  - Gustafson's law paper
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - John L. Gustafson
journal: Communications of the ACM
year: 1988
url: "https://doi.org/10.1145/42411.42415"
access: paid
---

# Gustafson 1988 - Reevaluating Amdahl's Law

> [!abstract]
> A two-page technical note arguing that Amdahl's fixed-size model misjudges massively parallel machines, because in practice the problem grows with the machine: the origin of scaled speed-up, known as Gustafson's law.

## Why this source

Amdahl's law answers "how much faster does this fixed job run on $p$ processors?"; Gustafson's note asks "how much more work can $p$ processors do in the same time?", which is the question behind running more samples, more bootstrap replicates or a larger reference on a bigger cluster. It is the primary reference for weak scaling in [[Parallel Computing]].

## Coverage

Citation: Gustafson JL. "Reevaluating Amdahl's law". *Communications of the ACM* 31(5):532-533 (May 1988). doi:10.1145/42411.42415.

| Part | Content | Vault notes |
|---|---|---|
| Critique | The assumptions behind Amdahl's 1967 argument do not fit massive ensemble parallelism, where problem size is scaled with the number of processors | [[Parallel Computing]] |
| Scaled speed-up | Speed-up measured for a problem that grows with the machine (fixed time rather than fixed size) | [[Parallel Computing]] |

## How to use it

- L2 to L3: read it right after [[Amdahl 1967 - Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities]] and the strong and weak scaling sections of [[Parallel Computing]].

## Caveats

- Verified in this pass (web search): author, title, journal, volume, issue, pages, date, DOI and the main argument summarized above. The full text was not read.
- Later analyses argue that Amdahl's and Gustafson's laws are two formulations of one relation once the serial fraction is defined consistently; the vault presents them that way, as derivations.
