---
aliases:
  - Parquet Docs
  - Parquet format specification
  - parquet.apache.org
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: website
tier: A
authors:
  - Apache Parquet project
institution: Apache Software Foundation
year: 2026
url: "https://parquet.apache.org/docs/file-format/"
access: free
---

# Apache Parquet Documentation

> [!abstract]
> The official documentation and specification of Apache Parquet, the open columnar file format: file layout, metadata, encodings and compression.

## Why this source

Parquet is defined by its specification, maintained by the Apache Software Foundation in the `parquet-format` repository and rendered on the project site; every reader and writer (pyarrow, DuckDB, Spark, Polars) implements it. It is the authority for what a Parquet file contains, independently of any library's defaults.

## Coverage

| Page | Content | Vault notes |
|---|---|---|
| Concepts and "File Format" | Row groups (horizontal partitions), one column chunk per column per row group, contiguous in the file, made of pages; `PAR1` magic at both ends; footer with file metadata and its 4-byte length; metadata separate from data, Thrift-encoded | [[Columnar Storage]] |
| Metadata | Schema, column chunk locations, encodings, compression and optional statistics (min, max, null count); page index | [[Columnar Storage]] |
| Encodings | Plain, dictionary, run-length/bit-packing hybrid, delta encodings, byte stream split | [[Columnar Storage]] |
| Nested data | Repetition and definition levels, after the record shredding of Google's Dremel | [[Columnar Storage]] |

Cited in [[Columnar Storage]].

## How to use it

- L2: read the "File Format" page with [[Columnar Storage]], then inspect a real file's metadata with pyarrow or DuckDB.
- L3: read the Encodings page and the page index design when tuning files for region queries.

## Caveats

- A specification, not a tutorial: writer defaults (row-group size, dictionary use, codec) belong to each library and differ between them.
- Verified in this pass: the file layout (row groups, column chunks, pages, `PAR1` magic, footer metadata and length, Thrift compact encoding) from the official File Format pages; statistics and encodings summarized from the specification's metadata and encodings pages.
