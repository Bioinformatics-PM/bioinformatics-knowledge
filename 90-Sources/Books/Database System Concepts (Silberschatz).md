---
aliases:
  - Silberschatz Korth Sudarshan
  - db-book
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: book
tier: S
authors:
  - Abraham Silberschatz
  - Henry F. Korth
  - S. Sudarshan
institution: McGraw Hill
year: 2019
edition: "7th"
url: "https://www.db-book.com/"
access: paid
---

# Database System Concepts (Silberschatz)

> [!abstract]
> A standard university textbook on database systems, 7th edition: the relational model and SQL, database design, storage and indexing, query processing, transactions, concurrency control and recovery.

## Why this source

[[CMU 15-445 - Database Systems]] teaches how a database works through lectures and projects; this book is the written reference that covers the same ground plus database design (entity-relationship modeling, functional dependencies and normal forms), which systems courses treat briefly. Its precise definitions make it the right citation for the formal parts of the Stage 2 notes of [[Databases]].

## Coverage

ISBN 9780078022159 (McGraw Hill listing of the 7th edition). Chapter numbers are given only where verified.

| Part | Content | Vault notes |
|---|---|---|
| Relational languages | Relational model, relational algebra, SQL (including multiset semantics and recursive queries) | [[Relational Database]], [[SQL]], [[Relational Algebra]] |
| Database design | Entity-relationship model and its reduction to relational schemas; functional dependencies, normal forms (BCNF, 3NF), decomposition | [[Entity-Relationship Model]], [[Database Normalization]] |
| Data analytics | Data warehousing and analytical schemas | [[Database Normalization]], [[Columnar Storage]] |
| Storage and indexing | Physical storage, ordered indexes, B+ trees, hash indexes | [[Database Index]] |
| Query processing and optimization | Translation of queries to relational algebra, evaluation plans, equivalence rules | [[Relational Algebra]], [[Query Processing]] |
| Transaction management | Ch. 17 "Transactions" (ACID properties, schedules, serializability, isolation levels); ch. 18 "Concurrency Control"; ch. 19 "Recovery System" | [[Database Transaction]] |

## How to use it

- L2: read the design chapters with [[Entity-Relationship Model]] and [[Database Normalization]], and chapter 17 with [[Database Transaction]].
- L3: read the indexing, query processing and concurrency control chapters with [[Database Index]] and [[Query Processing]].

## Caveats

- Paid textbook; earlier editions number chapters differently, so cite the 7th edition's chapter numbers only where verified.
- Verified in this pass: authors, 7th edition, publisher listing with ISBN 9780078022159, the db-book.com companion site, and chapters 17 "Transactions", 18 "Concurrency Control" and 19 "Recovery System". Other chapter numbers were not verified.
