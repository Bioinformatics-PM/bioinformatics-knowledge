---
aliases:
  - Egger's test
  - Egger regression test
tags:
  - type/source
  - domain/statistics
  - domain/scientific-practice
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Matthias Egger
  - George Davey Smith
  - Martin Schneider
  - Christoph Minder
journal: BMJ
year: 1997
url: "https://doi.org/10.1136/bmj.315.7109.629"
access: free
---

# Egger 1997 - Bias in Meta-Analysis Detected by a Simple, Graphical Test

> [!abstract]
> The paper that turned the funnel plot into a test: regress each study's standard normal deviate on its precision; an intercept far from zero signals funnel-plot asymmetry, a sign of publication bias or other small-study effects.

## Why this source

A funnel plot (effect estimate against study size or precision) is easy to draw and easy to over-read. Egger and colleagues gave a simple regression whose intercept measures asymmetry, validated it on pairs of meta-analyses and later large trials, and applied it to published meta-analyses. It remains one of the standard checks reported in a [[Meta-Analysis]] and the natural follow-up to [[Rosenthal 1979 - The File Drawer Problem and Tolerance for Null Results]].

## Coverage

Citation: Egger M, Davey Smith G, Schneider M, Minder C. "Bias in meta-analysis detected by a simple, graphical test". *BMJ* 315(7109):629-634 (1997). doi:10.1136/bmj.315.7109.629. PubMed 9310563, free full text in PMC.

| Part | Content | Vault notes |
|---|---|---|
| Method | Regression of the standard normal deviate (estimate / SE) on precision (1 / SE); the intercept measures asymmetry | [[Publication Bias]] |
| Validation | Eight pairs of meta-analyses and large trials: asymmetry in three of the four discordant pairs, in none of the concordant ones | [[Meta-Analysis]] |
| Survey | Asymmetry indicated bias in 38 % of the journal meta-analyses examined and 13 % of Cochrane reviews | [[Publication Bias]] |
| Limits | Low power when a meta-analysis rests on few small trials | [[Statistical Power]] |

## How to use it

- L2: draw a funnel plot of a simulated literature and run the regression ([[Publication Bias#Computational representation]]).
- L3: read the discussion of the other causes of asymmetry (small-study effects that are not publication bias) before interpreting a real funnel plot.

## Caveats

- Asymmetry is not proof of publication bias: true heterogeneity between small and large studies can produce it, a point raised in letters responding to the paper.
- The test has little power with few studies.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI, PubMed and PMC records, the regression, the validation and survey figures.
