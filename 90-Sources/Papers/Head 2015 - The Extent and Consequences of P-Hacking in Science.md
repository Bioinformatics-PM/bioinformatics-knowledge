---
aliases:
  - Head et al. 2015
tags:
  - type/source
  - domain/scientific-practice
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Megan L. Head
  - Luke Holman
  - Rob Lanfear
  - Andrew T. Kahn
  - Michael D. Jennions
journal: PLoS Biology
year: 2015
url: "https://doi.org/10.1371/journal.pbio.1002106"
access: free
---

# Head 2015 - The Extent and Consequences of P-Hacking in Science

> [!abstract]
> A text-mining study of p-values reported across the scientific literature, using the shape of p-curves to show that p-hacking is widespread but that its effect on meta-analytic conclusions seems weak relative to the real effect sizes measured.

## Why this source

It gives the standard definition of p-hacking (collecting or selecting data or statistical analyses until non-significant results become significant) and the main tool for detecting it in a literature, the p-curve: the distribution of significant p-values, which p-hacking bends toward an excess just below 0.05. Its data cover a broad range of disciplines, not only psychology, which makes it a better fit for this vault than psychology-only studies.

## Coverage

Citation: Head ML, Holman L, Lanfear R, Kahn AT, Jennions MD. "The extent and consequences of p-hacking in science". *PLoS Biology* 13(3):e1002106 (2015). doi:10.1371/journal.pbio.1002106. Free full text in PMC (PMC4359000).

| Part | Content | Vault notes |
|---|---|---|
| Definition | p-hacking as selection of data or analyses until results become significant | [[P-Hacking]] |
| p-curve | Shape of the distribution of significant p-values: right skew for true effects, excess just below 0.05 under p-hacking | [[P-Hacking]], [[Publication Bias]] |
| Text mining | Reported p-values extracted from papers in a broad range of disciplines | [[P-Hacking]] |
| Meta-analyses | p-curves built from the primary data of published meta-analyses | [[Meta-Analysis]] |
| Conclusion | p-hacking is widespread, but its effect seems weak relative to the real effect sizes measured | [[Reproducibility Crisis]] |

## How to use it

- L2: read the introduction for the definition and the logic of the p-curve.
- L3: simulate p-curves under true effects, the file drawer and p-hacking ([[P-Hacking#Computational representation]]) before reading the results.

## Caveats

- Text-mined p-values mix tests of main hypotheses with incidental ones; later commentaries proposed alternative explanations for the similarity of p-value distributions across disciplines.
- Verified in this pass (web search): authors, title, journal, volume, issue, article number, year, PMC record, the text-mining and meta-analysis approaches, the p-curve logic and the main conclusions.
