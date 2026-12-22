---
aliases:
  - Velvet paper
  - Zerbino and Birney 2008
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Daniel R. Zerbino
  - Ewan Birney
journal: Genome Research
year: 2008
url: "https://doi.org/10.1101/gr.074492.107"
access: free
---

# Zerbino 2008 - Velvet - Algorithms for De Novo Short Read Assembly Using De Bruijn Graphs

> [!abstract]
> Velvet, a set of algorithms that build and manipulate de Bruijn graphs to assemble very short reads, with error removal and the use of read pairs.

## Why this source

One of the first assemblers designed for very short reads, and a clear description of how a de Bruijn graph is cleaned of sequencing errors before contigs are read from it.

## Coverage

Citation: Zerbino DR, Birney E. *Genome Research* 18(5):821-829 (May 2008). doi:10.1101/gr.074492.107. PMID 18349386; free full text PMC2336801.

| Part | Content | Vault notes |
|---|---|---|
| Graph | De Bruijn graph manipulation for short-read assembly | [[De Bruijn Graph]], [[Genome Assembly]] |
| Errors | Removal of tips, merging of bubbles (the "Tour Bus" algorithm) and removal of low-coverage connections | [[De Bruijn Graph]] |
| Results | Long contigs from very short paired reads alone; bacterial assemblies with N50 contig lengths up to 50 kb | [[Assembly Quality Assessment]] |

## How to use it

- L2-L3: read after [[De Bruijn Graph]]; focus on the error-correction section and its figures.

## Caveats

- Citation and abstract verified via web search of the publisher and PubMed records. The error-removal steps (tips, Tour Bus for bubbles, a coverage cutoff for erroneous connections) were cross-checked only in secondary descriptions and the author's thesis listing, not read in the paper itself.
- Velvet is no longer the reference short-read assembler; the algorithms remain didactic.
