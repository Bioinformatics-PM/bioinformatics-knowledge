---
aliases:
  - gnomAD MNV paper
  - Multi-nucleotide variants
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Qingbo Wang
  - Emma Pierce-Hoffman
  - Beryl B. Cummings
journal: Nature Communications
year: 2020
url: "https://doi.org/10.1038/s41467-019-12438-5"
access: free
---

# Wang 2020 - Landscape of Multi-Nucleotide Variants in 125,748 Human Exomes and 15,708 Genomes

> [!abstract]
> A gnomAD study that defines multi-nucleotide variants as nearby variants on the same haplotype and shows, across 141,456 individuals, that they can change a protein differently from their component SNVs.

## Why this source

Variant pipelines annotate each single-nucleotide variant independently. This paper shows why that is wrong when two variants sit together on one haplotype, for example in the same codon, and quantifies how often it happens in a large human cohort.

## Coverage

Citation: Wang Q, Pierce-Hoffman E, Cummings BB, et al. (Genome Aggregation Database Production Team and Consortium). "Landscape of multi-nucleotide variants in 125,748 human exomes and 15,708 genomes". *Nature Communications* 11:2539 (2020). doi:10.1038/s41467-019-12438-5. Free at PMC7253413. Preprint: bioRxiv doi:10.1101/573378.

| Part | Content | Vault notes |
|---|---|---|
| Definition | An MNV is two or more nearby variants on the same haplotype in an individual | [[Genetic Variant]] |
| Data | gnomAD: 125,748 exomes and 15,708 genomes; phased SNV pairs within 2 bp | [[Genetic Variant]], [[Haplotype Phasing]] |
| Consequence | MNVs with a combined effect on the protein sequence, different from the effect of each SNV | [[Genetic Variant]], [[Variant Annotation]] |

## How to use it

- L2: read the definition and the codon examples with [[Genetic Variant]].
- L3: read the consequence analysis before annotating variants in [[06-mutation-lab]] or [[10-genomic-pipeline]].

## Caveats

- Counts differ between the bioRxiv preprint and the published version; cite figures from the published article only.
- Verified in this pass (web search): title, journal, volume, article number, year, DOI, PMC record, the MNV definition, the cohort sizes and the 2 bp window for SNV pairs. The full author list (a large consortium) and the individual counts were not checked.
