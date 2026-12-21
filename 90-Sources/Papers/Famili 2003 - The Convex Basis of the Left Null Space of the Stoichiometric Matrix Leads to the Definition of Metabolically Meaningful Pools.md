---
aliases:
  - Famili and Palsson 2003
  - Metabolic pools paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/mathematics
  - domain/biology
  - level/L3
kind: paper
tier: A
authors:
  - Iman Famili
  - Bernhard Ø. Palsson
journal: Biophysical Journal
year: 2003
url: "https://doi.org/10.1016/S0006-3495(03)74450-6"
access: free
---

# Famili 2003 - The Convex Basis of the Left Null Space of the Stoichiometric Matrix Leads to the Definition of Metabolically Meaningful Pools

> [!abstract]
> The paper that reads the left null space of a stoichiometric matrix as the set of metabolite pools whose total stays constant in time, and uses a convex (nonnegative) basis of it to define pools that make biochemical sense.

## Why this source

Textbooks of linear algebra state that $\ell^\top S = 0$ defines the left null space; this paper is the landmark that turns that subspace into biology: conserved moieties and cofactor pools of a metabolic network, classified from a basis computed on the network itself.

## Coverage

Citation: Famili I, Palsson BØ. "The convex basis of the left null space of the stoichiometric matrix leads to the definition of metabolically meaningful pools". *Biophysical Journal* 85(1):16-26 (2003). doi:10.1016/S0006-3495(03)74450-6. PMID 12829460. Free full text: PubMed Central PMC1303061.

| Part | Content | Vault notes |
|---|---|---|
| Left null space | Vectors of the left null space of the stoichiometric matrix define pools (combinations of metabolite concentrations) that remain constant over time | [[Fundamental Theorem of Linear Algebra]], [[Stoichiometric Matrix]] |
| Convex basis | A nonnegative (convex) basis of the left null space gives biochemically interpretable pools | [[Fundamental Theorem of Linear Algebra]], [[Metabolic Network]] |
| Classification | Three types of pools: chemical elements and their moiety combinations (type A), such moieties together with internal cofactors that carry them (type B), and cofactors only (type C) | [[Cofactor]], [[Metabolism]] |

## How to use it

- L3: read the introduction and the definition of pools after computing the left null space of a toy network by hand ([[Fundamental Theorem of Linear Algebra]]).
- M1: reproduce the classification on a genome-scale model with a constraint-based modeling package.

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI, PMID, PMC identifier, the reading of left-null-space vectors as time-invariant pools, and the three pool types (from the abstract and a publisher summary). The full text was not read; methods and examples are not summarized here.
- One laboratory listing gives the journal as *PLoS Computational Biology*; PubMed Central and the DOI give *Biophysical Journal*, used here.
