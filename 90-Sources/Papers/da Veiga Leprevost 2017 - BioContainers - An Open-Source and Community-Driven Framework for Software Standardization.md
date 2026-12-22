---
aliases:
  - BioContainers paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Felipe da Veiga Leprevost
journal: Bioinformatics
year: 2017
url: "https://doi.org/10.1093/bioinformatics/btx192"
access: free
---

# da Veiga Leprevost 2017 - BioContainers - An Open-Source and Community-Driven Framework for Software Standardization

> [!abstract]
> The applications note that presents BioContainers, a community project that builds, manages and distributes standardized container images of bioinformatics tools.

## Why this source

Instead of every lab writing its own Dockerfile for samtools or BLAST, BioContainers provides one image per tool version, with shared guidelines and infrastructure. It is the source behind the community images that pipelines pull by default.

## Coverage

Citation: da Veiga Leprevost F, et al. "BioContainers: an open-source and community-driven framework for software standardization". *Bioinformatics* 33(16):2580-2582 (2017). doi:10.1093/bioinformatics/btx192. Free at PMC5870671.

| Part | Content | Vault notes |
|---|---|---|
| Framework | Infrastructure and guidelines to build, manage and distribute bioinformatics containers | [[Container]] |
| Registry | More than 2,000 containers listed at the time of writing | [[Container]], [[Pipeline Containerization]] |

## How to use it

- L2: read it before pulling a community image, then find the tool and its exact version tag in the registry.
- L3: use it with [[Pipeline Containerization]] to choose one image per pipeline step.

## Caveats

- Counts and hosting details date from 2017; check the current registry.
- Only the first author is listed here; the full author list is in the DOI record. Verified in this pass: title, journal, volume, issue, pages, DOI, PMC record, first author, the project's aim and the 2017 container count.
