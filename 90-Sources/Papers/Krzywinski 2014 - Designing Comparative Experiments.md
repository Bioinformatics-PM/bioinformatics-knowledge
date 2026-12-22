---
aliases:
  - Points of Significance - Designing comparative experiments
  - Krzywinski 2014 paired design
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
url: "https://doi.org/10.1038/nmeth.2974"
access: partial
---

# Krzywinski 2014 - Designing Comparative Experiments

> [!abstract]
> A two-page *Nature Methods* "Points of Significance" column on how the design of a two-condition comparison (paired or unpaired) limits the effect of variability and reduces the sample size needed.

## Why this source

It makes the paired versus unpaired choice quantitative with a single parameter, the correlation between the two measurements of a unit, and says plainly when pairing helps and when it can hurt. It is written for experimental biologists, with figures instead of derivations.

## Coverage

Citation: Krzywinski M, Altman N. "Points of significance: Designing comparative experiments". *Nature Methods* 11(6):597-598 (2014). doi:10.1038/nmeth.2974.

| Part | Content | Vault notes |
|---|---|---|
| Aim | Good design limits the effect of variability and reduces sample-size requirements | [[Experimental Design]], [[Statistical Power]] |
| Unpaired design | Different aliquots or subjects per condition: the measured difference carries both biological and technical variation | [[Biological Replicate]], [[Technical Replicate]] |
| Paired design | The same subject or sample in both conditions: between-subject variation drops out of the difference; the gain depends on the correlation $\rho$ between paired measurements | [[Paired Design]], [[Student's t-Test]] |
| When pairing hurts | If within-subject variation dominates ($\rho$ small), the paired test can have less power than the two-sample test | [[Paired Design]] |
| Blocking | The paired t-test implements blocking by using the same subject or biological sample; blocking is developed in the companion column | [[Randomized Block Design]], [[Krzywinski 2014 - Analysis of Variance and Blocking]] |

## How to use it

- L2: read it before [[Paired Design]]; reproduce its power comparison with the simulation in that note.

## Caveats

- Paywalled on the journal site; copies circulate in course materials.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, DOI, and the content summarized above (from the article page and excerpts). Figures and numerical values were not checked.
