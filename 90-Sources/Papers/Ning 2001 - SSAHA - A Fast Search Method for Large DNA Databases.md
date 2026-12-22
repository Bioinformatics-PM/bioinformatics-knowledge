---
aliases:
  - SSAHA paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Zemin Ning
  - Anthony J. Cox
  - James C. Mullikin
journal: Genome Research
year: 2001
url: "https://genome.cshlp.org/content/11/10/1725"
access: free
---

# Ning 2001 - SSAHA - A Fast Search Method for Large DNA Databases

> [!abstract]
> SSAHA (Sequence Search and Alignment by Hashing Algorithm) organizes a DNA database into a hash table that stores the positions of its k-tuples, so that a query is answered by looking up its own k-tuples instead of scanning the database.

## Why this source

A landmark, early example of a genome-scale **k-mer inverted index**: the database is preprocessed once into a table from each k-tuple to its positions, and queries become lookups. It makes the trade-off of index-based search concrete: a large memory footprint paid once, then searches that the authors report as three to four orders of magnitude faster than BLAST-like scanning tools.

## Coverage

Citation: Ning Z, Cox AJ, Mullikin JC. "SSAHA: a fast search method for large DNA databases". *Genome Research* 11(10):1725-1729 (2001). Free at PMC311141. From the Informatics Division of the Sanger Centre.

| Part | Content | Vault notes |
|---|---|---|
| Method | A k-tuple is a contiguous run of k bases; the database is organized into a hash table of k-tuple positions (offset of the first base) | [[Inverted Index]], [[K-mer]], [[Hash Table]] |
| Search | Query k-tuples looked up in the table, hits combined into matches | [[Seed and Extend]] |
| Performance | Reported speed-up of three to four orders of magnitude over BLAST-like tools | [[BLAST]] |

Cited in [[Inverted Index]].

## How to use it

- L2: read the method with [[Inverted Index]]: identify what is stored per k-tuple and how a query hit is turned into a position in the database.
- L3: compare its memory with compressed indexes ([[FM-Index]]) and sampled ones ([[Minimizer]]).

## Caveats

- Verified in this pass: authors, title, journal, volume, issue, pages, PMC identifier, affiliation, the hash table of k-tuple positions and the reported speed-up. The sampling of database k-tuples (non-overlapping) and the minimum match length that guarantees a hit come from secondary descriptions and were not checked against the full text.
- 2001: designed for capillary-era databases and reads; modern mappers use compressed or minimizer-based indexes.
