---
aliases:
  - Hernán 2004
  - Structural approach to selection bias
tags:
  - type/source
  - domain/statistics
  - domain/scientific-practice
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Miguel A. Hernán
  - Sonia Hernández-Díaz
  - James M. Robins
journal: Epidemiology
year: 2004
url: "https://pubmed.ncbi.nlm.nih.gov/15308962/"
access: paid
---

# Hernán 2004 - A Structural Approach to Selection Bias

> [!abstract]
> An epidemiology methods paper that classifies biases by their causal structure: selection bias comes from conditioning on a common effect of exposure and outcome (a collider), confounding from their common causes.

## Why this source

Textbooks list many named selection biases (Berkson's bias, healthy worker effect, informative censoring, control selection in case-control studies). This paper shows with causal diagrams that they share one structure, which makes them recognizable in new settings such as quality filters in omics pipelines. It is the standard reference for the distinction between selection bias and confounding.

## Coverage

Citation: Hernán MA, Hernández-Díaz S, Robins JM. "A structural approach to selection bias". *Epidemiology* 15(5):615-625 (September 2004). PMID 15308962.

| Part | Content | Vault notes |
|---|---|---|
| Classification | Bias from conditioning on common effects ("selection bias") versus bias from common causes of exposure and outcome ("confounding") | [[Selection Bias]], [[Confounding]] |
| Causal diagrams | Selection as conditioning on a collider | [[Directed Acyclic Graph]], [[Causality]] |
| Examples | Selection of controls in case-control studies, informative censoring in cohorts | [[Selection Bias]], [[Observational Study]] |
| Adjustment | A unified approach to adjusting for selection bias | [[Selection Bias]] |

## How to use it

- L2: read the introduction and the diagrams for the main examples, after [[Causality]].
- L3: read the adjustment section with [[Sampling]] (weighting) in mind.

## Caveats

- Written for epidemiologists; examples are clinical and occupational, not genomic.
- Later work notes that the structural account mainly captures selection bias that can occur under the null hypothesis and without confounding; potential-outcome accounts extend it.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, month, PMID, and the structural classification stated in the abstract. The details of the adjustment method were not read; the publisher's access conditions were not checked.
