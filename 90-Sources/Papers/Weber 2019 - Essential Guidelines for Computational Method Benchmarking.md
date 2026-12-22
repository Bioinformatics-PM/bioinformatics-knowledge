---
aliases:
  - Benchmarking Guidelines (Weber)
tags:
  - type/source
  - domain/bioinformatics
  - domain/scientific-practice
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Lukas M. Weber
  - Wouter Saelens
  - Robrecht Cannoodt
  - et al.
journal: Genome Biology
year: 2019
url: "https://doi.org/10.1186/s13059-019-1738-8"
access: free
---

# Weber 2019 - Essential Guidelines for Computational Method Benchmarking

> [!abstract]
> A set of practical guidelines, written for computational biologists, covering the whole pipeline of a benchmarking study: purpose, choice of methods and datasets, simulated versus experimental data with ground truth, metrics and interpretation.

## Why this source

Benchmarks decide which tools a field uses, and many are designed in ways that favour one method. This review states, in one open-access article, what a fair comparison needs, with examples from genomics. Its discussion of datasets (simulated data with a planted truth, experimental data with a designed truth, and semi-simulated data mixing both) is the reference point for any [[In Silico Experiment]].

## Coverage

Citation: Weber LM, Saelens W, Cannoodt R, et al. "Essential guidelines for computational method benchmarking". *Genome Biology* 20:125 (2019). doi:10.1186/s13059-019-1738-8. PMID 31221194, free at PMC6584985; preprint arXiv:1812.00661.

| Part | Content | Vault notes |
|---|---|---|
| Purpose | Benchmarks by method developers versus neutral benchmarks, the latter especially valuable and meant to guide users | [[Bioinformatics Tool Benchmarking]] |
| Simulated data | A known true signal can be introduced, such as which genes are differentially expressed; simulations must be shown to reflect relevant properties of real data, by comparing empirical summaries | [[In Silico Experiment]], [[Benchmark Dataset]] |
| Experimental data | Real data often lack a ground truth; designed truths such as spiked-in material may not carry realistic variability | [[Benchmark Dataset]], [[Experimental Control]] |
| Semi-simulated data | Real data combined with an in silico spike-in signal, giving realistic variability together with a ground truth | [[In Silico Experiment]] |

Cited in [[In Silico Experiment]] and [[Hierarchy of Evidence]].

## How to use it

- L2: read the sections on datasets and ground truth before designing a first simulation study ([[In Silico Experiment]]).
- L3: use the whole set of guidelines as a checklist when comparing tools ([[Bioinformatics Tool Benchmarking]]).

## Caveats

- Guidelines from practice and experience, not a formal theory; they need adapting to each field.
- Verified in this pass (web search): first three authors, title, journal, volume, article number, year, DOI, PMID, PMC record, the value of neutral benchmarks, and the statements on simulated, experimental and semi-simulated data summarized above. The full author list and the numbering of the guidelines were not checked.
