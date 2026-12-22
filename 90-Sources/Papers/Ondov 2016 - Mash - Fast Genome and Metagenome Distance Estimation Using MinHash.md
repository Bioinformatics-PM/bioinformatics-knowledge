---
aliases:
  - Mash paper
  - Mash
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L3
  - level/M1
kind: paper
tier: S
authors:
  - Brian D. Ondov
  - Todd J. Treangen
  - Páll Melsted
  - Adam B. Mallonee
  - Nicholas H. Bergman
  - Sergey Koren
  - Adam M. Phillippy
journal: Genome Biology
year: 2016
url: "https://doi.org/10.1186/s13059-016-0997-x"
access: free
---

# Ondov 2016 - Mash - Fast Genome and Metagenome Distance Estimation Using MinHash

> [!abstract]
> The paper that brought MinHash sketches to genomics: Mash reduces each genome or metagenome to a small sketch of k-mer hashes, estimates the Jaccard index between sketches and converts it into a distance that approximates 1 - ANI.

## Why this source

The reference for alignment-free genome comparison at database scale: it gives the sketching procedure, the Mash distance formula derived from a mutation model, and an evaluation against average nucleotide identity on RefSeq genomes.

## Coverage

Citation: Ondov BD, Treangen TJ, Melsted P, Mallonee AB, Bergman NH, Koren S, Phillippy AM. "Mash: fast genome and metagenome distance estimation using MinHash". *Genome Biology* 17:132 (2016). doi:10.1186/s13059-016-0997-x. Free at PMC4915045.

| Part | Content | Vault notes |
|---|---|---|
| Method | MinHash (bottom-s) sketches of k-mer sets; `sketch` and `dist` commands; Jaccard estimate from sketches | [[Jaccard Index]], [[MinHash]], [[K-mer]] |
| Mash distance | $D = -\frac1k \ln \frac{2j}{1+j}$ from the Jaccard estimate $j$ under a random-mutation model | [[Jaccard Index]], [[Evolutionary Distance]] |
| Evaluation | $D \approx 1 - \text{ANI}$; root-mean-square error 0.00274 at default sketch size 1000 and $k = 21$ on RefSeq; agreement degrades for divergent genomes | [[Jaccard Index]], [[Microbial Taxonomy]] |
| Applications | RefSeq genomes clustered at Mash distance $\le 0.05$ (about ANI $\ge 95\%$) approximate species; sketches added incrementally (about 0.9 CPU s per 5 Mb genome) | [[Metagenomics]], [[Distance Matrix]] |

Cited in [[Jaccard Index]].

## How to use it

- L3: read the Background and the definition of the Mash distance after [[Jaccard Index]] and [[MinHash]].
- M1: the evaluation against ANI and the metagenome comparisons, with the tool on real genomes.

## Caveats

- Verified in this pass: authors, title, journal, volume, article number, DOI, PMC record, and the figures quoted above (default sketch size and k, RMSE, 0.05 threshold, timing).
- The Mash distance assumes random substitutions between genomes of similar content; gene gain and loss also lower the Jaccard index.
