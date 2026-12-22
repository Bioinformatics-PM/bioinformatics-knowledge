---
aliases:
  - Chang 2006
  - Bigtable paper
tags:
  - type/source
  - domain/computer-science
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Fay Chang
  - Jeffrey Dean
  - Sanjay Ghemawat
  - Wilson C. Hsieh
  - Deborah A. Wallach
  - Mike Burrows
  - Tushar Chandra
  - Andrew Fikes
  - Robert E. Gruber
journal: Proceedings of the 7th USENIX Symposium on Operating Systems Design and Implementation (OSDI '06)
year: 2006
url: "https://www.usenix.org/legacy/event/osdi06/tech/chang/chang_html/index.html"
access: free
---

# Chang 2006 - Bigtable - A Distributed Storage System for Structured Data

> [!abstract]
> The paper describing Bigtable, Google's distributed storage system for structured data, whose data model, a sparse sorted map of rows, column families and timestamps, defined the wide-column store.

## Why this source

Bigtable is the origin of the wide-column (extensible record) model adopted by HBase and Cassandra. The paper states the data model precisely and explains how a sorted, range-partitioned map is served by many machines (tablets, commit log, memtable, SSTables), which is the reference for log-structured storage in NoSQL systems.

## Coverage

Citation: Chang F, Dean J, Ghemawat S, Hsieh WC, Wallach DA, Burrows M, Chandra T, Fikes A, Gruber RE. "Bigtable: A Distributed Storage System for Structured Data". In *Proceedings of the 7th USENIX Symposium on Operating Systems Design and Implementation (OSDI '06)*, 2006, pp. 205-218.

| Part | Content | Vault notes |
|---|---|---|
| Data model | "A sparse, distributed, persistent multi-dimensional sorted map" indexed by row key, column key and timestamp; values as uninterpreted bytes; lexicographic row order; tablets; column families; versions with 64-bit timestamps and garbage collection | [[NoSQL Database]] |
| Implementation | Tablet location and assignment; commit log, memtable and SSTables; compactions | [[NoSQL Database]] |
| Scale and use | Petabytes on thousands of commodity servers; used by more than sixty Google products and projects | [[NoSQL Database]] |

Cited in [[NoSQL Database]].

## How to use it

- L3: read the data model section with [[NoSQL Database]] and design a row key for a genomic range query.
- M1: read the implementation section for log-structured storage.

## Caveats

- Describes Google's internal system of 2006; the public Cloud Bigtable service and HBase differ in details.
- Verified in this pass: authors, venue, pages, the data-model definition, row ordering and tablets, the statement that Bigtable does not support a full relational model, and the scale figures, from the USENIX HTML version.
