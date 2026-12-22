---
aliases:
  - Singularity paper
tags:
  - type/source
  - domain/computer-science
  - domain/scientific-practice
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Gregory M. Kurtzer
  - Vanessa Sochat
  - Michael W. Bauer
journal: PLoS ONE
year: 2017
url: "https://doi.org/10.1371/journal.pone.0177459"
access: free
---

# Kurtzer 2017 - Singularity - Scientific Containers for Mobility of Compute

> [!abstract]
> The paper that introduced Singularity (now developed as Apptainer), a container system designed for scientific computing and shared HPC centers, where users run containers as themselves.

## Why this source

It explains why the container systems built for web services did not fit shared clusters, and what a scientific container needs instead: portability of the user's software and environment between laptops, clusters and clouds ("mobility of compute"), reproducibility, and a security model acceptable to HPC centers. It is the primary reference for the container runtime most clusters offer.

## Coverage

Citation: Kurtzer GM, Sochat V, Bauer MW. "Singularity: Scientific containers for mobility of compute". *PLoS ONE* 12(5):e0177459 (2017). doi:10.1371/journal.pone.0177459. Free at PMC5426675.

| Part | Content | Vault notes |
|---|---|---|
| Motivation | Containers versus virtual machines; limits of Docker on shared HPC resources | [[Container]], [[High-Performance Computing]] |
| Design | Containers run as the invoking user, single-file images, import of Docker images | [[Container]] |
| Use cases | Moving the same environment between workstation, cluster and cloud | [[Container]], [[Cloud Computing]] |

## How to use it

- L2: read the introduction and the comparison with Docker before using Apptainer on a cluster.
- L3: read the design section with [[Pipeline Containerization]].

## Caveats

- Describes Singularity 2.x (2017); commands, the image format (SIF came later) and the project name (Apptainer) have changed: use [[Apptainer Documentation]] for current syntax.
- Verified in this pass: authors, title, journal, volume, issue, article number, DOI, PMC record, publication date (11 May 2017) and the paper's stated aim (portability for users and HPC centers, secure capture and distribution of software and environments).
