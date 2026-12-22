---
aliases:
  - Points of Significance - Analysis of variance and blocking
  - Krzywinski 2014 blocking
tags:
  - type/source
  - domain/statistics
  - domain/scientific-practice
  - level/L2
kind: paper
tier: A
authors:
  - Martin Krzywinski
  - Naomi Altman
journal: Nature Methods
year: 2014
url: "https://doi.org/10.1038/nmeth.3005"
access: partial
---

# Krzywinski 2014 - Analysis of Variance and Blocking

> [!abstract]
> A two-page column of the *Nature Methods* "Points of Significance" series that shows, on a simulated three-treatment experiment, how blocking on a nuisance factor removes variability from the error term and makes the ANOVA treatment test more sensitive.

## Why this source

Short, visual and written for bench biologists, it is the quickest rigorous introduction to why a block term belongs in the analysis of a blocked experiment. It also states the cost of blocking that textbooks often skip: estimating block effects uses degrees of freedom, so a block that explains little can reduce sensitivity.

## Coverage

Citation: Krzywinski M, Altman N. "Points of significance: Analysis of variance and blocking". *Nature Methods* 11(7):699-700 (2014). doi:10.1038/nmeth.3005.

| Part | Content | Vault notes |
|---|---|---|
| Design goal | Good designs reduce experimental error and the effect of factors not under study | [[Experimental Design]], [[Randomized Block Design]] |
| Blocking and ANOVA | A simulated experiment with three treatments where part of the variability comes from differences between cultures; blocking removes that variability so treatment differences stand out | [[Randomized Block Design]], [[Analysis of Variance]] |
| Paired test as blocking | The paired t-test as the everyday example of blocking | [[Paired Design]], [[Student's t-Test]] |
| Cost | A block variable does not guarantee more sensitivity: estimating block effects uses within-group degrees of freedom | [[Randomized Block Design]], [[Statistical Power]] |

## How to use it

- L2: read it with [[Randomized Block Design]] and the two-way section of [[Analysis of Variance]]; then read the companion column [[Krzywinski 2014 - Designing Comparative Experiments]] for paired designs.

## Caveats

- Paywalled on the journal site; copies circulate in course materials.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, DOI, and the content summarized above (from the abstract and article excerpts). Figures and numerical values of the simulation were not checked.
