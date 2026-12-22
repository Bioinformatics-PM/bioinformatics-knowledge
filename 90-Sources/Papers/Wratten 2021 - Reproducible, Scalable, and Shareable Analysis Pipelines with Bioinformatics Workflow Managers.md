---
aliases:
  - Wratten 2021
  - Workflow managers review
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Laura Wratten
  - Andreas Wilm
  - Jonathan Göke
journal: Nature Methods
year: 2021
url: "https://doi.org/10.1038/s41592-021-01254-9"
access: paid
---

# Wratten 2021 - Reproducible, Scalable, and Shareable Analysis Pipelines with Bioinformatics Workflow Managers

> [!abstract]
> A Perspective reviewing the key features of bioinformatics workflow managers and comparing the common approaches (rule-based, dataflow, graphical, standards) for building pipelines.

## Why this source

The most cited recent comparison of workflow managers for life scientists, written for both computational and non-computational readers. It frames the choice of an engine by the properties a pipeline needs rather than by tool loyalty.

## Coverage

Citation: Wratten L, Wilm A, Göke J. "Reproducible, scalable, and shareable analysis pipelines with bioinformatics workflow managers". *Nature Methods* 18:1161-1168 (2021), published 23 September 2021. doi:10.1038/s41592-021-01254-9. PMID 34556866.

| Part | Content | Vault notes |
|---|---|---|
| Motivation | Scalability and reproducibility now matter for computational analyses as much as for experiments | [[Bioinformatics Pipeline]], [[Workflow Management System]] |
| Features | Key workflow-manager features; the authors' institute summary names data provenance, portability, scalability and re-entrancy (resuming a run) | [[Workflow Management System]] |
| Comparison | Common approaches for bioinformatics pipelines, with guidance for computational and non-computational users | [[Workflow Management System]], [[Graphical Workflow Platform]], [[Snakemake Workflow]] |

## How to use it

- L2: read it once after writing a first pipeline by hand, to name the features an engine adds.
- L3: use its comparison when choosing between [[Snakemake Workflow|Snakemake]], [[Nextflow Workflow|Nextflow]], [[Galaxy]] and [[Common Workflow Language|CWL]] for a project.

## Caveats

- Paywalled; only the abstract, front matter and the Genome Institute of Singapore summary were read in this pass, so it is cited at paper level.
- Tool features evolve quickly; check each engine's documentation for current capabilities.
