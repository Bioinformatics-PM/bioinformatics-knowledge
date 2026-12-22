---
aliases:
  - Kabsch 1976
  - Kabsch algorithm paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/mathematics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Wolfgang Kabsch
journal: Acta Crystallographica Section A
year: 1976
url: "https://doi.org/10.1107/S0567739476001873"
access: partial
---

# Kabsch 1976 - A Solution for the Best Rotation to Relate Two Sets of Vectors

> [!abstract]
> The two-page paper that gave a closed-form solution for the rotation that best superposes one set of vectors onto another in the least-squares sense: the origin of the Kabsch algorithm.

## Why this source

It is the primary reference for optimal rigid superposition of two matched coordinate sets, the step behind every reported RMSD between two structures. Papers in structural biology cite it, usually together with its 1978 follow-up ([[Kabsch 1978 - A Discussion of the Solution for the Best Rotation to Relate Two Sets of Vectors]]).

## Coverage

Citation: Kabsch W. "A solution for the best rotation to relate two sets of vectors". *Acta Crystallographica* A32(5):922-923 (1976). doi:10.1107/S0567739476001873.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Best rotation relating two sets of corresponding vectors, by least squares | [[Kabsch Algorithm]], [[Root-Mean-Square Deviation]] |
| Solution | Closed form, no iterative search | [[Kabsch Algorithm]] |

Cited in [[Kabsch Algorithm]] and [[Root-Mean-Square Deviation]].

## How to use it

- L2: read the problem statement after [[Kabsch Algorithm#Problem]], then compare the derivation with the SVD form of the note.
- L3: read it with the 1978 discussion to see why an unconstrained solution can be a reflection.

## Caveats

- Publisher access (IUCr) not checked; the abstract page is open.
- Verified in this pass (web search): author, title, journal, volume 32, issue 5, pages 922-923, DOI. The internal derivation (Lagrange multipliers, eigenvectors) was not read line by line here; the vault's note presents the modern SVD form as its own derivation.
