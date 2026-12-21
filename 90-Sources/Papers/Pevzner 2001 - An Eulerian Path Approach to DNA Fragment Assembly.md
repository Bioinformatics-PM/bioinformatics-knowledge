---
aliases:
  - EULER assembler paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Pavel A. Pevzner
  - Haixu Tang
  - Michael S. Waterman
journal: Proceedings of the National Academy of Sciences
year: 2001
url: "https://doi.org/10.1073/pnas.171285098"
access: free
---

# Pevzner 2001 - An Eulerian Path Approach to DNA Fragment Assembly

> [!abstract]
> The paper that recast fragment assembly as a variation of the classical Eulerian path problem in a de Bruijn graph, as an alternative to the overlap-layout-consensus paradigm.

## Why this source

The landmark argument for moving genome assembly from overlap graphs to de Bruijn graphs, with the EULER assembler as its implementation. Short-read assemblers build on this reformulation.

## Coverage

Citation: Pevzner PA, Tang H, Waterman MS. *PNAS* 98(17):9748-9753 (2001). doi:10.1073/pnas.171285098. Free full text in PubMed Central (PMC55524).

| Part | Content | Vault notes |
|---|---|---|
| Problem | Fragment assembly and the difficulty of repeats under overlap-layout-consensus | [[Genome Assembly]], [[Overlap-Layout-Consensus]] |
| Method | Reduction of assembly to a variation of the Eulerian path problem in a de Bruijn graph | [[Eulerian Path]], [[De Bruijn Graph]] |
| Result | EULER resolves repeats except long perfect repeats | [[Genome Assembly]], [[Hamiltonian Path]] |

## How to use it

- L2-L3: read the introduction after [[Eulerian Path]] and [[Hamiltonian Path]]; it states why the graph model matters.
- L3: compare with the assembly chapter of [[Bioinformatics Algorithms (Compeau)]], written partly by the same author.

## Caveats

- Written for Sanger reads in 2001; error handling and data scales of short-read and long-read sequencing came later.
- Only the abstract-level claims above were verified in this pass.
