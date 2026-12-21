---
aliases:
  - Violin plot paper
  - Hintze and Nelson 1998
tags:
  - type/source
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Jerry L. Hintze
  - Ray D. Nelson
journal: The American Statistician
year: 1998
url: "https://doi.org/10.1080/00031305.1998.10480559"
access: paid
---

# Hintze 1998 - Violin Plots - A Box Plot-Density Trace Synergism

> [!abstract]
> The short paper that introduced the violin plot: a box plot combined with a density trace drawn symmetrically on both sides, so that one figure shows the summary statistics and the shape of a distribution.

## Why this source

The violin plot is now the usual way to show the distribution of a variable across many groups, for example the expression of a gene across cell clusters. This paper is the original description of the idea and states its intent: add the shape information of a density estimate to the summaries of a box plot.

## Coverage

Citation: Hintze JL, Nelson RD. "Violin plots: a box plot-density trace synergism". *The American Statistician* 52(2):181-184 (1998). doi:10.1080/00031305.1998.10480559.

| Part | Content | Vault notes |
|---|---|---|
| Method | A box plot with a rotated density trace mirrored on each side | [[Box Plot]], [[Kernel Density Estimation]] |
| Use | Comparing the shape of distributions (modes, skewness) across batches of data | [[Data Visualization]] |

## How to use it

- L2: read it with [[Box Plot]] and [[Kernel Density Estimation]]; four pages.

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year and DOI (a JSTOR identifier, 10.2307/2685478, also circulates). The content summary rests on the title and on secondary descriptions; the density trace used in the paper is a smoothed density estimate, and modern software draws violins with kernel density estimates whose defaults (bandwidth, width scaling, trimming) differ between packages.
