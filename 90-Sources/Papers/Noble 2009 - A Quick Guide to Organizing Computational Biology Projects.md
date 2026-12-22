---
aliases:
  - Noble 2009
tags:
  - type/source
  - domain/scientific-practice
  - domain/bioinformatics
  - level/L2
kind: paper
tier: S
authors:
  - William Stafford Noble
journal: PLoS Computational Biology
year: 2009
url: "https://doi.org/10.1371/journal.pcbi.1000424"
access: free
---

# Noble 2009 - A Quick Guide to Organizing Computational Biology Projects

> [!abstract]
> A short, practical guide to laying out the files and directories of a computational biology project and documenting the work, so that someone unfamiliar with the project can understand what was done and why.

## Why this source

Written by a computational biologist from twelve years of his own practice, it is the classic reference for the "dated directories" style of project organization still taught in bioinformatics courses. Its test is concrete: could an outsider open the project and reconstruct the work? It complements [[Wilson 2017 - Good Enough Practices in Scientific Computing]], which gives a similar layout as a checklist.

## Coverage

Citation: Noble WS. "A Quick Guide to Organizing Computational Biology Projects". *PLoS Computational Biology* 5(7):e1000424 (2009), published 31 July 2009. doi:10.1371/journal.pcbi.1000424. Free at PMC2709440.

| Part | Content | Vault notes |
|---|---|---|
| Guiding principle | Someone unfamiliar with the project should be able to look at the files and understand in detail what was done and why; projects are redone (data corrections, new parameters), so build them to be rerun | [[Computational Project Organization]], [[Electronic Lab Notebook]] |
| File and directory organization | A project root with a data area for fixed datasets, a results area that tracks computational experiments, and a doc area with one subdirectory per manuscript; data and results organized chronologically | [[Computational Project Organization]] |

Cited in [[Computational Project Organization]] and [[Electronic Lab Notebook]].

## How to use it

- L2: read it before creating the directory of a new Lab project, and compare its layout with the one in [[Computational Project Organization]].
- L3: reread it when packaging a project as a [[Research Compendium]].

## Caveats

- Predates workflow managers and containers: the paper's own driver scripts are now often replaced by a [[Workflow Management System]].
- Verified in this pass (web search): author, journal, volume, issue, article number, publication date, DOI, PMC record, the guiding principle (outsider test, projects are redone) and the top-level data, results and doc organization with chronological ordering. The paper's sections on the lab notebook and driver scripts were not verified and are not cited.
