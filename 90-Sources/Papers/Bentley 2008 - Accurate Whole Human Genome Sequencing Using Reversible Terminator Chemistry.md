---
aliases:
  - Bentley et al. 2008
tags:
  - type/source
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Bentley DR
  - et al.
journal: Nature
year: 2008
url: "https://doi.org/10.1038/nature07517"
access: free
---

# Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry

> [!abstract]
> The paper that described the Illumina (Solexa) chemistry, clonal clusters read by fluorescent reversible terminators, and used it to resequence a human genome from paired short reads.

## Why this source

It is the primary description of the short-read chemistry behind most sequencing data a bioinformatician handles. Reviews summarize it; this paper shows the design choices (immobilized single molecules, in situ amplification, one base per cycle, paired reads) together with a full-scale test on a human genome.

## Coverage

Citation: Bentley DR, et al. "Accurate whole human genome sequencing using reversible terminator chemistry". *Nature* 456(7218):53-59 (2008). doi:10.1038/nature07517. Free at PMC2581791.

| Part | Content | Vault notes |
|---|---|---|
| Chemistry | Single DNA molecules attached to a flat surface, amplified in situ into clonal clusters, sequenced by synthesis with fluorescent reversible terminator nucleotides; images analysed into sequence | [[Next-Generation Sequencing]] |
| Design | Resequencing: short reads compared to a reference to find variation | [[Next-Generation Sequencing]], [[Read Mapping]] |
| Application | An African male genome (Yoruba, Ibadan) after a pilot on flow-sorted X chromosomes; consensus from more than 30-fold average depth of paired 35-base reads | [[Paired-End Read]], [[Sequencing Coverage]] |
| Results | About four million SNPs and four hundred thousand structural variants, many previously unknown | [[Single Nucleotide Polymorphism]], [[Structural Variant Calling]] |

## How to use it

- L2: read the abstract and the figure on the chemistry after [[Sanger Sequencing]]; compare one base per cycle with chain termination.
- L3: read how paired reads and depth were used to call SNPs and structural variants.

## Caveats

- 2008 instrument (Genome Analyzer): read lengths, throughput, flow cells and dye chemistry have changed since (two-colour chemistry, patterned flow cells; see [[Goodwin 2016 - Coming of Age - Ten Years of Next-Generation Sequencing Technologies]]).
- Verified in this pass: journal, volume, issue, pages, year, DOI, PMC record, and the abstract's statements (approach, sample, >30x paired 35-base reads, variant counts). The full author list was not re-checked: cite as "Bentley et al.".
