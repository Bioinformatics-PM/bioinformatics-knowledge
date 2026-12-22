---
aliases:
  - GenomeScope paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Gregory W. Vurture
  - et al. (including Michael C. Schatz)
journal: Bioinformatics
year: 2017
url: "https://doi.org/10.1093/bioinformatics/btx153"
access: free
---

# Vurture 2017 - GenomeScope - Fast Reference-Free Genome Profiling from Short Reads

> [!abstract]
> GenomeScope estimates genome size, heterozygosity and repeat content of a diploid genome from the k-mer spectrum of unprocessed short reads, by fitting a mixture model.

## Why this source

The standard reference for reading a k-mer spectrum quantitatively before assembly, and a compact example of a statistical model fitted to count data.

## Coverage

Citation: Vurture GW, et al. (including Schatz MC). *Bioinformatics* 33(14):2202-2204 (15 July 2017). doi:10.1093/bioinformatics/btx153. Free full text PMC5870704.

| Part | Content | Vault notes |
|---|---|---|
| Purpose | Open-source web tool estimating genome size, heterozygosity rate and repeat content from unprocessed short reads | [[K-mer Spectrum]] |
| Model | Four evenly spaced negative binomial terms fitted to the k-mer profile (unique heterozygous, unique homozygous, two-copy heterozygous, two-copy homozygous); negative binomial chosen because real data are overdispersed relative to Poisson; fit by minimizing the residual sum of squares; error k-mers not fitted directly | [[K-mer Spectrum]], [[Negative Binomial Distribution]], [[Mixture Model]] |
| Validation | 324 simulated and 16 real data sets with a wide range of genome sizes, heterozygosity levels and error rates | [[K-mer Spectrum]] |

## How to use it

- L2: read the abstract and the figure of a k-mer profile with [[K-mer Spectrum]].
- L3: re-derive the model's peak positions and weights, then fit a simplified version to simulated reads.

## Caveats

- Citation and abstract verified via web search; model details taken from the PMC full text as quoted in search results, not read in full.
- Designed for diploid genomes; a later version (GenomeScope 2.0) extends the approach to polyploids and is a separate paper.
