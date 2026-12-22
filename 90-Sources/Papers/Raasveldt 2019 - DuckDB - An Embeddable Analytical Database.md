---
aliases:
  - Raasveldt 2019
  - DuckDB paper
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Mark Raasveldt
  - Hannes Mühleisen
journal: Proceedings of the 2019 International Conference on Management of Data (SIGMOD '19)
year: 2019
url: "https://doi.org/10.1145/3299869.3320212"
access: free
---

# Raasveldt 2019 - DuckDB - An Embeddable Analytical Database

> [!abstract]
> The demonstration paper that introduced DuckDB, an open-source database engine that runs analytical SQL queries inside the host process, as SQLite does for transactional workloads.

## Why this source

It is the primary source for what DuckDB was designed to be and why: the success of SQLite showed a need for in-process data management, and no such system targeted analytical workloads. It is four pages long and states the design requirements and architecture in one place.

## Coverage

Citation: Raasveldt M, Mühleisen H. "DuckDB: an Embeddable Analytical Database". In *Proceedings of the 2019 International Conference on Management of Data (SIGMOD '19)*, Amsterdam, pp. 1981-1984. ACM, 2019. doi:10.1145/3299869.3320212.

| Part | Content | Vault notes |
|---|---|---|
| Motivation | In-process data management for analytics, after SQLite's success | [[Embedded Database]] |
| Architecture | Vectorized query execution over columnar storage, multi-version concurrency control, single-file storage | [[Embedded Database]], [[Columnar Storage]], [[Query Processing]] |
| Availability | Open source under a permissive license | [[Embedded Database]] |

Cited in [[Embedded Database]] and [[Columnar Storage]].

## How to use it

- L2: read it whole with [[Embedded Database]]; it is short.
- L3: compare its architecture with the storage models of [[CMU 15-445 - Database Systems]].

## Caveats

- A demonstration paper describing the 2019 prototype; current DuckDB features (file formats, extensions) are documented elsewhere.
- Verified in this pass: authors, venue, pages, DOI, and the summary (analytical SQL while embedded in another process, motivated by SQLite); the architecture row is summarized from the paper's own description.
