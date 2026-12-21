---
aliases:
  - Gerstung 2012
  - deepSNV
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Moritz Gerstung
  - Christian Beisel
  - Markus Rechsteiner
  - Peter Wild
  - Peter Schraml
  - Holger Moch
  - Niko Beerenwinkel
journal: Nature Communications
year: 2012
url: "https://doi.org/10.1038/ncomms1814"
access: free
---

# Gerstung 2012 - Reliable Detection of Subclonal Single-Nucleotide Variants in Tumour Cell Populations

> [!abstract]
> The deepSNV method: a beta-binomial model that separates sequencing errors from low-frequency subclonal variants in deeply sequenced tumour samples.

## Why this source

A variant present in a small fraction of tumour cells produces an allele fraction comparable to the sequencing error rate. This paper compares a test sample with a control sequenced at the same loci and models the counts with a beta-binomial distribution, which allows the error rate to vary more than a binomial model would. It is a standard example of overdispersed allele-fraction counts.

## Coverage

Citation: Gerstung M, Beisel C, Rechsteiner M, Wild P, Schraml P, Moch H, Beerenwinkel N. "Reliable detection of subclonal single-nucleotide variants in tumour cell populations". *Nature Communications* 3:811 (2012). doi:10.1038/ncomms1814.

| Part | Content | Vault notes |
|---|---|---|
| Method | Test sample compared with a control at the same loci; a beta-binomial model discriminates sequencing errors from subclonal SNVs; strand-wise tests combined into one p-value | [[Beta-Binomial Model]], [[Variant Calling]], [[Somatic Mutation]] |
| Performance | Variants detected at frequencies down to about 1 in 10,000 alleles in the authors' experiments | [[Variant Calling]] |
| Application | Renal cell carcinomas: genomic diversity within tumours, evidence for clonal evolution | [[Somatic Mutation]] |
| Software | The deepSNV package for R/Bioconductor | [[Bioconductor]] |

Cited in [[Beta-Binomial Model]].

## How to use it

- L3: read the statistical model after [[Beta-Binomial Model]], with the question: what varies between positions and samples that a binomial cannot absorb?
- M1: the 2014 follow-up by Gerstung, Papaemmanuil and Campbell (*Bioinformatics*) extends the approach to many samples with prior knowledge.

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, article number, year, DOI, and the descriptions above from the abstract and the package documentation (beta-binomial model, control experiment, detection limit, renal cell carcinoma application). The full text was not read.
