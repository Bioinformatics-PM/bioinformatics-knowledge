---
aliases:
  - String graph paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L3
kind: paper
tier: A
authors:
  - Eugene W. Myers
journal: Bioinformatics
year: 2005
url: "https://doi.org/10.1093/bioinformatics/bti1114"
access: free
---

# Myers 2005 - The Fragment Assembly String Graph

> [!abstract]
> Introduces the string graph: the overlap graph of reads simplified by removing transitive edges, with an expected linear-time transitive reduction.

## Why this source

The reference for overlap-based assembly graphs after the Eulerian turn: it keeps reads as the units of the graph but removes the redundancy that makes raw overlap graphs large.

## Coverage

Citation: Myers EW. *Bioinformatics* 21(Suppl 2):ii79-ii85 (2005). doi:10.1093/bioinformatics/bti1114.

| Part | Content | Vault notes |
|---|---|---|
| String graph | Graph built from the overlaps between reads; transitive edges removed | [[Overlap-Layout-Consensus]], [[Hamiltonian Path]] |
| Algorithms | Constructing the string graph from a collection of overlaps; expected linear-time transitive reduction | [[Genome Assembly]] |

## How to use it

- L3: after [[Hamiltonian Path]] and [[Overlap-Layout-Consensus]], read the definitions and the transitive-reduction argument.

## Caveats

- Only the title, citation and abstract-level content were verified in this pass; algorithmic details should be read in the paper itself.
- A preprint version circulates under a slightly different title.
