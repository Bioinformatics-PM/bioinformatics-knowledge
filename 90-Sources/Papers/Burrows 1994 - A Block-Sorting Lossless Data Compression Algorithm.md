---
aliases:
  - Burrows-Wheeler report
  - SRC Research Report 124
tags:
  - type/source
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Michael Burrows
  - David J. Wheeler
institution: Digital Equipment Corporation, Systems Research Center (Palo Alto)
year: 1994
url: "https://www.cl.cam.ac.uk/teaching/0304/DSAlgs/SRC-124.pdf"
access: free
---

# Burrows 1994 - A Block-Sorting Lossless Data Compression Algorithm

> [!abstract]
> The technical report that introduced the Burrows-Wheeler transform: a reversible permutation of a block of text that groups similar contexts together, so that a simple coder such as move-to-front then compresses it well.

## Why this source

It is the origin of the transform at the heart of BWT-based compressors and of the FM-index read mappers ([[Langmead 2009 - Ultrafast and Memory-Efficient Alignment of Short DNA Sequences to the Human Genome|Bowtie]], [[Li 2009 - Fast and Accurate Short Read Alignment with Burrows-Wheeler Transform|BWA]]). It explains the transform, its inverse and why it helps compression, from the compression point of view.

## Coverage

Citation: Burrows M, Wheeler DJ. "A block-sorting lossless data compression algorithm". SRC Research Report 124, Digital Systems Research Center, Palo Alto, California, 10 May 1994.

| Part | Content | Vault notes |
|---|---|---|
| Transformation | A reversible transformation of a block of text that reorders it without compressing it; the report attributes the algorithm's discovery to Wheeler | [[Burrows-Wheeler Transform]] |
| Compression | Move-to-front coding of the transformed block, then an entropy coder; speed comparable to Lempel-Ziv compressors and compression close to the best statistical modelling techniques; blocks must be fairly large (a few kilobytes) | [[Data Compression]], [[Burrows-Wheeler Transform]] |

## How to use it

- L2: read the description of the transformation and its inverse with [[Burrows-Wheeler Transform]].
- L3: read the compression part with [[Data Compression]]; then see how the same transform became a search index in [[FM-Index]].

## Caveats

- A technical report, not a peer-reviewed paper (hence tier A), but the primary source of a landmark method.
- Verified in this pass: title, authors, report number and date, the summary of the method (reversible block transform, move-to-front, comparison with Lempel-Ziv and statistical coders, block-size requirement) and the attribution to Wheeler. The full text was not read in detail. The URL is a copy hosted by the University of Cambridge Computer Laboratory for teaching.
- Written for general text compression in 1994; the search-index use came later.
