---
aliases:
  - QUAST
  - QUAST paper
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Alexey Gurevich
  - Vladislav Saveliev
  - Nikolay Vyahhi
  - Glenn Tesler
journal: Bioinformatics
year: 2013
url: "https://doi.org/10.1093/bioinformatics/btt086"
access: free
---

# Gurevich 2013 - QUAST - Quality Assessment Tool for Genome Assemblies

> [!abstract]
> The applications note that introduced QUAST, the standard tool for computing contiguity and reference-based correctness metrics of genome assemblies, together with its maintained manual, which defines each metric.

## Why this source

QUAST gathered in one report the numbers that assembly papers quote (N50 and its relatives, misassemblies, genome fraction, error rates), with and without a reference genome. Its manual gives operational definitions of every metric, which makes it the reference for what "NGA50" or "a relocation" means.

## Coverage

Citation: Gurevich A, Saveliev V, Vyahhi N, Tesler G. "QUAST: quality assessment tool for genome assemblies". *Bioinformatics* 29(8):1072-1075 (2013). doi:10.1093/bioinformatics/btt086. Free at PMC3624806. Software and manual: github.com/ablab/quast, quast.sourceforge.net.

| Part | Content | Vault notes |
|---|---|---|
| Paper | Evaluation with and without a reference; alignments with Nucmer (MUMmer 3.23); useful for previously unsequenced species | [[Assembly Quality Assessment]] |
| Manual 5.3.0, §3.1.1 | Total length, Nx, NGx, Lx, LGx, misassemblies, local misassemblies, scaffold gap misassemblies, structural variations and possible TEs, unaligned and ambiguous contigs, genome fraction, duplication ratio, mismatches and indels per 100 kbp, NAx and NGAx (aligned blocks), auN, k-mer metrics, BUSCO and gene-finding counts | [[Assembly Quality Assessment]], [[Quantile]] |
| Manual 5.3.0, §3.1.2 | Relocation, translocation, interspecies translocation, inversion; scaffold versus contig misassemblies | [[Assembly Quality Assessment]], [[Structural Variant]] |
| Manual, options | Minimap2 as default aligner; GeneMarkS, GeneMark-ES, MetaGeneMark or GlimmerHMM for gene finding; QUAST-LG threshold of 7 kbp | [[Assembly Quality Assessment]], [[Gene Annotation]] |

## How to use it

- L2: read the metric descriptions of §3.1.1 next to [[Assembly Quality Assessment]], then run QUAST on two assemblies of the same genome.
- L3: read §3.1.2 before interpreting misassemblies against a reference from another strain.

## Caveats

- The paper describes version 2.x; the manual (5.3.0, released November 2024) is the current definition of the metrics, and the aligner, thresholds and metric list changed between versions. Cite the version used.
- The original design targeted genomes shorter than about a hundred megabases; QUAST-LG handles large genomes.
- Verified in this pass: citation (authors, journal, volume, issue, pages, DOI, PMC record) and the paper's scope and aligner by web search; the 5.3.0 manual (`manual.html` in the ablab/quast GitHub repository) read directly for all metric definitions listed above.
