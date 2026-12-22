---
aliases:
  - Mölder 2021
  - Snakemake 2021 paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Felix Mölder
  - Kim Philipp Jablonski
  - Brice Letcher
  - Michael B. Hall
  - Christopher H. Tomkins-Tinch
  - Vanessa Sochat
  - Jan Forster
  - Soohyun Lee
  - Sven O. Twardziok
  - Alexander Kanitz
  - Andreas Wilm
  - Manuel Holtgrewe
  - Sven Rahmann
  - Sven Nahnsen
  - Johannes Köster
journal: F1000Research
year: 2021
url: "https://doi.org/10.12688/f1000research.29032.1"
access: free
---

# Mölder 2021 - Sustainable Data Analysis with Snakemake

> [!abstract]
> The peer-reviewed overview of modern Snakemake, arguing that a data analysis must be sustainable (reproducible, transparent and adaptable) and showing how the workflow language supports each property.

## Why this source

It replaces the 2012 application note ([[Köster 2012 - Snakemake - A Scalable Bioinformatics Workflow Engine]]) as the reference description of Snakemake: open access, written by the developers, and organized around the goals a bioinformatics pipeline must meet rather than around syntax alone.

## Coverage

Citation: Mölder F, Jablonski KP, Letcher B, Hall MB, Tomkins-Tinch CH, Sochat V, Forster J, Lee S, Twardziok SO, Kanitz A, Wilm A, Holtgrewe M, Rahmann S, Nahnsen S, Köster J. "Sustainable data analysis with Snakemake". *F1000Research* 10:33 (2021). Version 1 published 18 January 2021, doi:10.12688/f1000research.29032.1; later versions 2 and 3. Free at PMC8114187.

| Part | Content | Vault notes |
|---|---|---|
| Thesis | Reproducibility alone does not make an analysis sustainable; it must also be transparent and adaptable | [[Bioinformatics Pipeline]], [[Workflow Management System]] |
| Snakemake features | How the workflow language and engine support reproducibility, transparency and adaptability | [[Snakemake Workflow]], [[Pipeline Configuration]] |

## How to use it

- L2: read the introduction for the three properties, then use it as the conceptual companion of [[Snakemake Documentation]], which has the exact syntax.
- L3: read the sections on scheduling and modules (expanded in version 2) before structuring a large workflow.

## Caveats

- Three versions exist with distinct DOIs; version 2 clarified readability claims and expanded scheduling and module sections, version 3 updated statistics and figures. Cite the version you read.
- Verified in this pass (web search): title, journal, article number, year, version 1 DOI and date, PMC record, the full author list (repository record) and the thesis summarized above. Section-level content was not verified.
