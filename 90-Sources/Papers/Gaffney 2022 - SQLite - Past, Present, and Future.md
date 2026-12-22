---
aliases:
  - Gaffney 2022
  - SQLite paper
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Kevin P. Gaffney
  - Martin Prammer
  - Larry Brasfield
  - D. Richard Hipp
  - Dan Kennedy
  - Jignesh M. Patel
journal: Proceedings of the VLDB Endowment
year: 2022
url: "https://doi.org/10.14778/3554821.3554842"
access: free
---

# Gaffney 2022 - SQLite - Past, Present, and Future

> [!abstract]
> A peer-reviewed account of SQLite, co-written by its creator, that explains its in-process design and benchmarks it against DuckDB on transactional, analytical and blob workloads.

## Why this source

It is the reference description of SQLite's architecture and design goals in the research literature, written by academic database researchers together with the SQLite developers, and it frames the embedded-database landscape as transactional (SQLite) versus analytical (DuckDB) in-process engines. Readable after [[SQL]] and [[Embedded Database]].

## Coverage

Citation: Gaffney KP, Prammer M, Brasfield L, Hipp DR, Kennedy D, Patel JM. "SQLite: Past, Present, and Future". *Proceedings of the VLDB Endowment* 15(12):3535-3547, 2022. doi:10.14778/3554821.3554842.

| Part | Content | Vault notes |
|---|---|---|
| History and design | SQLite as the most widely deployed database engine; in-process design, standalone code base, test suite, cross-platform file format; row-oriented execution and B-tree storage, designed mainly for transactional processing | [[Embedded Database]] |
| Benchmarks | SQLite versus DuckDB on transactional, analytical (Star Schema Benchmark) and blob workloads | [[Embedded Database]], [[Columnar Storage]] |
| Analytical bottlenecks | Causes of SQLite's analytical performance, optimizations making it up to 4.2 times faster on SSB | [[Embedded Database]], [[Query Processing]] |

Cited in [[Embedded Database]].

## How to use it

- L2: read the introduction and the design section with [[Embedded Database]].
- L3: read the benchmark and optimization sections with [[Columnar Storage]] and [[Query Processing]].

## Caveats

- Benchmarks reflect the 2022 versions of SQLite and DuckDB; both have changed since.
- Verified in this pass: authors, journal, volume, issue, pages, DOI, and the abstract's claims (DuckDB comparison, up to 4.2 times faster on SSB after optimization). Artifacts are published by the authors on GitHub.
