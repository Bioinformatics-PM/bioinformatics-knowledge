---
aliases:
  - SQLite Docs
  - sqlite.org
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: website
tier: A
authors:
  - SQLite developers
institution: SQLite project
year: 2026
url: "https://www.sqlite.org/docs.html"
access: free
---

# SQLite Documentation

> [!abstract]
> The official documentation of SQLite, the embedded SQL database engine bundled with Python's `sqlite3` module: SQL dialect, query planner, file format, transactions and isolation.

## Why this source

SQLite's behaviour differs from the SQL standard and from server databases on points that matter in practice (type affinity, foreign key enforcement, locking, plan output). Its documentation is written by the developers and describes the engine as implemented, which makes it the authority for every claim about what SQLite does; general principles are cited from [[Database System Concepts (Silberschatz)]] or [[CMU 15-445 - Database Systems]] instead.

## Coverage

| Page | Content | Vault notes |
|---|---|---|
| "EXPLAIN QUERY PLAN" (`eqp.html`) | SCAN versus SEARCH records, index and covering index use, temporary B-trees for ORDER BY, GROUP BY and DISTINCT; output format may change between versions | [[Database Index]], [[Relational Algebra]] |
| "Query Planning" (`queryplanner.html`) and optimizer overview (`optoverview.html`) | Tables and indexes as B-trees, lookup by rowid, index use for equality and range constraints, covering indexes | [[Database Index]] |
| "Isolation In SQLite" (`isolation.html`) | Serializable transactions by serializing writes (a single writer at a time); in WAL mode, readers see a snapshot and a stale read transaction cannot become a write transaction (SQLITE_BUSY_SNAPSHOT); BEGIN IMMEDIATE | [[Database Transaction]] |
| File format (`fileformat2.html`) | B-tree pages of the database file | [[Database Index]] |

## How to use it

- L2: read "Query Planning" with [[Database Index]] and "Isolation In SQLite" with [[Database Transaction]].
- Check the version: the documentation describes the current release, and Python bundles whichever SQLite it was built with (`sqlite3.sqlite_version`).

## Caveats

- Describes one engine: SQLite's locking and isolation are not those of client-server databases.
- Verified in this pass: the pages listed in Coverage and the statements summarized there. The EXPLAIN QUERY PLAN page warns that its output format is not stable across versions.
