---
aliases:
  - Arrow Docs
  - Arrow Columnar Format
  - arrow.apache.org
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: website
tier: A
authors:
  - Apache Arrow project
institution: Apache Software Foundation
year: 2026
url: "https://arrow.apache.org/docs/format/Columnar.html"
access: free
---

# Apache Arrow Documentation

> [!abstract]
> The official documentation of Apache Arrow, whose "Arrow Columnar Format" page specifies a language-independent in-memory layout for columnar data and the protocol to exchange it.

## Why this source

Arrow is the common in-memory table format behind pandas' Arrow-backed types, Polars and DuckDB's data exchange. The specification states exactly how each type is laid out in buffers, which is what lets two libraries share a table without converting it.

## Coverage

| Page | Content | Vault notes |
|---|---|---|
| "Arrow Columnar Format" | Arrays as buffers; validity bitmaps (one bit per slot, least significant bit first, may be omitted when there are no nulls); fixed-size primitive layout; variable-size binary and string layout with an offsets buffer of length $n + 1$; buffer alignment and padding; nested types (list, struct) | [[Columnar Storage]] |
| Serialization and IPC | Record batches, schema messages, streaming and file formats for exchange between processes | [[Columnar Storage]], [[Data Serialization]] |

Cited in [[Columnar Storage]].

## How to use it

- L2: read the introduction and the sections on validity bitmaps, primitive and variable-size layouts with [[Columnar Storage]]; check them with `pyarrow.Array.buffers()`.
- L3: read the IPC section when moving tables between processes or languages.

## Caveats

- The specification is versioned; older documentation versions differ in details such as padding rules and the ordering requirement on offsets.
- Verified in this pass: validity bitmap rules, offsets buffer length $n + 1$, contiguous allocation and the 64-byte alignment recommendation, from the current "Arrow Columnar Format" page.
