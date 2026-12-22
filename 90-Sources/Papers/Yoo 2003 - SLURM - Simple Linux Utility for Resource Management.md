---
aliases:
  - SLURM paper
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Andy B. Yoo
  - Morris A. Jette
  - Mark Grondona
journal: "Job Scheduling Strategies for Parallel Processing (JSSPP 2003), Lecture Notes in Computer Science 2862"
year: 2003
url: "https://doi.org/10.1007/10968987_3"
access: partial
---

# Yoo 2003 - SLURM - Simple Linux Utility for Resource Management

> [!abstract]
> The paper from Lawrence Livermore National Laboratory that presents SLURM, an open-source, fault-tolerant cluster manager and job scheduler, now the Slurm workload manager used by many clusters.

## Why this source

It is the primary reference for the scheduler that most academic clusters run: it explains what a resource manager does (allocate nodes to jobs, start and monitor them, manage a queue of pending work) and the design goals behind it (simplicity, robustness, scalability to thousands of processors).

## Coverage

Citation: Yoo AB, Jette MA, Grondona M. "SLURM: Simple Linux Utility for Resource Management". In: Feitelson D, Rudolph L, Schwiegelshohn U (eds), *Job Scheduling Strategies for Parallel Processing* (JSSPP 2003), Lecture Notes in Computer Science, vol. 2862, Springer, 2003. doi:10.1007/10968987_3.

| Part | Content | Vault notes |
|---|---|---|
| Design and architecture | Cluster manager and job scheduler for Linux clusters; scalability and fault tolerance | [[Job Scheduler]], [[High-Performance Computing]] |

## How to use it

- L2: read the introduction for the role of a resource manager, then use [[Slurm Documentation]] for the commands.
- L3: compare its design with later scheduling features (backfill, fair share) in the current documentation.

## Caveats

- Describes the 2003 system; options, plugins and commands have grown since. A 2002 LLNL technical report with a different author list (Jette, Dunlap, Garlick, Grondona) describes the same system; do not confuse the two.
- Verified in this pass: authors, title, book series and volume, editors, DOI and the abstract's description (open source, fault tolerant, scalable). Page range not verified.
