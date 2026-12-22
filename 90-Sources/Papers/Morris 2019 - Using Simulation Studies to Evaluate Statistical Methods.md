---
aliases:
  - ADEMP
tags:
  - type/source
  - domain/statistics
  - domain/scientific-practice
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Tim P. Morris
  - Ian R. White
  - Michael J. Crowther
journal: Statistics in Medicine
year: 2019
url: "https://doi.org/10.1002/sim.8086"
access: free
---

# Morris 2019 - Using Simulation Studies to Evaluate Statistical Methods

> [!abstract]
> A tutorial on planning, running, analysing and reporting simulation studies, organized around the ADEMP structure: aims, data-generating mechanisms, estimands, methods and performance measures.

## Why this source

Simulation studies are the standard way to check a statistical or computational method against a known truth, and they are often poorly designed and reported. This tutorial gives a structure that turns "I ran some simulations" into an experiment with stated aims and measured uncertainty, including the Monte Carlo standard error of every performance estimate.

## Coverage

Citation: Morris TP, White IR, Crowther MJ. "Using simulation studies to evaluate statistical methods". *Statistics in Medicine* 38(11):2074-2102 (2019). doi:10.1002/sim.8086. PMID 30652356, free at PMC6492164 (CC BY); preprint arXiv:1712.03198.

| Part | Content | Vault notes |
|---|---|---|
| Rationale | Some truth, usually a parameter of interest, is known from the process that generated the data, so properties such as bias can be measured | [[In Silico Experiment]], [[Monte Carlo Method]] |
| ADEMP | Aims, data-generating mechanisms, estimands, methods, performance measures | [[In Silico Experiment]] |
| Monte Carlo error | Estimating and reporting the Monte Carlo standard error, the uncertainty due to a finite number of repetitions | [[Monte Carlo Method]], [[In Silico Experiment]] |
| Practice review | Review of 100 articles from volume 34 of *Statistics in Medicine* containing at least one simulation study | [[Reproducibility]] |

Cited in [[In Silico Experiment]].

## How to use it

- L2: read the ADEMP structure and the section on performance measures before writing a first simulation study.
- L3: use its reporting recommendations and Monte Carlo standard error formulas when publishing a method comparison.

## Caveats

- Written for statistical methods in medical research; the structure transfers directly to bioinformatics benchmarks, the examples do not.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI, PMID, PMC record, licence, the ADEMP structure, the rationale of known truth, the emphasis on Monte Carlo standard errors and the review of 100 articles. Section titles and formulas were not checked.
