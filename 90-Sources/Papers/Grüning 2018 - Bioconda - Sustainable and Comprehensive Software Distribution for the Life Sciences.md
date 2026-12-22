---
aliases:
  - Grüning 2018
  - Bioconda paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Björn Grüning
  - Ryan Dale
  - Johannes Köster
  - The Bioconda Team
journal: Nature Methods
year: 2018
url: "https://doi.org/10.1038/s41592-018-0046-7"
access: free
---

# Grüning 2018 - Bioconda - Sustainable and Comprehensive Software Distribution for the Life Sciences

> [!abstract]
> The correspondence that introduced Bioconda, a distribution of bioinformatics software built on the conda package manager.

## Why this source

The citable description of Bioconda, the channel through which most command-line bioinformatics tools are installed, and the reference for why a common distribution with pinned, isolated environments matters for reproducibility.

## Coverage

Citation: Grüning B, Dale R, Sjödin A, Chapman BA, Rowe J, Tomkins-Tinch CH, Valieris R, Köster J, The Bioconda Team. "Bioconda: sustainable and comprehensive software distribution for the life sciences". *Nature Methods* 15(7):475-476 (2018). doi:10.1038/s41592-018-0046-7. PMID 29967506; free at PMC11070151; preprint bioRxiv doi:10.1101/207092.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Heterogeneous installation methods make bioinformatics software stacks hard to install and manage | [[Software Release]], [[Software Environment Management]] |
| Bioconda | A software distribution for the life sciences built on the conda package manager, maintained by a community of contributors; users define isolated environments with pinned software versions, which supports reproducibility | [[Software Release]], [[Software Environment Management]] |

Cited in [[Software Release]].

## How to use it

Read it (two pages) before publishing a tool to Bioconda or building conda environments for a pipeline; the practical steps are in the Bioconda documentation.

## Caveats

- A short correspondence: it describes the project and its scale in 2018 (the preprint reports over 2,900 tools and more than 200 contributors); check the Bioconda site for current figures.
- Databases disagree on the author order (some list Ryan Dale first); the order above follows the Harvard repository record of the same DOI.
- Verified in this pass (web search): journal, volume, issue, pages, DOI, PMID, PMC and preprint records, the names of Grüning, Dale and Köster and the Bioconda Team, and the content summarized above (from the preprint abstract and the published record). The other author names in the citation were not re-checked.
