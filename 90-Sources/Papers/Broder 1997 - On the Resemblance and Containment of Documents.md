---
aliases:
  - Broder resemblance paper
  - MinHash original paper
tags:
  - type/source
  - domain/computer-science
  - domain/bioinformatics
  - level/L3
kind: paper
tier: S
authors:
  - Andrei Z. Broder
journal: "Proceedings of Compression and Complexity of SEQUENCES 1997 (IEEE Computer Society)"
year: 1997
url: "https://www.cs.princeton.edu/courses/archive/spring13/cos598C/broder97resemblance.pdf"
access: free
---

# Broder 1997 - On the Resemblance and Containment of Documents

> [!abstract]
> The origin of min-wise sketching: two documents are compared through the resemblance (Jaccard index) and containment of their sets of overlapping word sequences, estimated by random sampling from small sketches.

## Why this source

The primary reference for estimating set similarity from random minima, the idea that genomics later reused as MinHash for k-mer sets.

## Coverage

Citation: Broder AZ. "On the resemblance and containment of documents". In *Compression and Complexity of SEQUENCES 1997*, pp. 21-29. IEEE Computer Society, 1997.

| Part | Content | Vault notes |
|---|---|---|
| Definitions | Resemblance (intersection over union of the two sets) and containment (intersection over the size of one set) | [[Jaccard Index]] |
| Estimation | Both reduced to set intersection problems, evaluated by random sampling | [[MinHash]], [[Randomized Algorithm]] |
| Sketch sizes | A fixed-size sketch suffices for resemblance; containment needs a sketch proportional to the document size | [[Jaccard Index]] |

Cited in [[Jaccard Index]].

## How to use it

- L3: read the definitions and the sampling argument after [[Set]] and [[Hash Function]].

## Caveats

- Verified in this pass: author, title, proceedings, year, pages and the abstract-level content above, from bibliographic records and the course-archive copy linked in `url`. The IEEE DOI was not checked; the URL is a university course copy, not the publisher page.
- Some later citations give the venue as "SEQUENCES '98"; the bibliographic records consulted say 1997.
