---
aliases:
  - Cattell 2010
  - Cattell 2011
  - NoSQL survey
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Rick Cattell
journal: ACM SIGMOD Record
year: 2010
url: "https://doi.org/10.1145/1978915.1978919"
access: free
---

# Cattell 2010 - Scalable SQL and NoSQL Data Stores

> [!abstract]
> A survey, published in the SIGMOD Record, that defines the NoSQL family, classifies its data stores into key-value, document and extensible record stores (plus scalable relational systems), and compares their data models, consistency, storage and durability.

## Why this source

It is the most cited early survey of NoSQL systems, written by a database researcher for a database audience, and it gives the vocabulary used in courses: what NoSQL systems share, how their data models differ, and what they trade away (joins, ACID transactions) for horizontal scaling of simple operations. Products have changed since; the categories and trade-offs have not.

## Coverage

Citation: Cattell R. "Scalable SQL and NoSQL Data Stores". *ACM SIGMOD Record* 39(4):12-27, December 2010 (issue published 2011). doi:10.1145/1978915.1978919.

| Part | Content | Vault notes |
|---|---|---|
| Introduction | NoSQL ("Not Only SQL" or "Not Relational"); shared features: horizontal scaling of simple operations, replication and partitioning, call-level interface, weaker concurrency than ACID, dynamic attributes; CAP and BASE versus ACID | [[NoSQL Database]] |
| Data store categories | Key-value stores, document stores, extensible record stores (motivated by Bigtable), scalable relational systems, with example systems in each | [[NoSQL Database]] |
| Comparison | Data model, consistency, storage and durability across systems; use cases | [[NoSQL Database]], [[Database Transaction]] |

Cited in [[NoSQL Database]].

## How to use it

- L2: read the introduction and the definitions of the categories with [[NoSQL Database]].
- L3: read the comparison sections next to [[DeCandia 2007 - Dynamo - Amazon's Highly Available Key-Value Store]] and [[Chang 2006 - Bigtable - A Distributed Storage System for Structured Data]].

## Caveats

- A 2010 snapshot: individual systems have since added indexes, query languages and transactions, and some listed systems no longer exist.
- Verified in this pass: author, journal, volume, issue, pages, DOI, issue date, scope (scaling simple OLTP-style operations over many servers) and the meaning given to NoSQL; the four categories were confirmed from course material summarizing the paper.
