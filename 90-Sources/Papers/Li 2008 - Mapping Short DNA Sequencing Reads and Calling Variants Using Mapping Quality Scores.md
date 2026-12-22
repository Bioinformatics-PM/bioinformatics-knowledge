---
aliases:
  - MAQ paper
  - MAQ
tags:
  - type/source
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Heng Li
  - Jue Ruan
  - Richard Durbin
journal: Genome Research
year: 2008
url: "https://doi.org/10.1101/gr.078212.108"
access: free
---

# Li 2008 - Mapping Short DNA Sequencing Reads and Calling Variants Using Mapping Quality Scores

> [!abstract]
> The MAQ paper: it introduced the mapping quality, a Phred-scaled confidence that a read really comes from the position it is aligned to, and used it to call SNPs and short indels from short reads.

## Why this source

Before MAQ, aligners reported where a read went but not how sure they were. The paper defines mapping quality from the posterior probability of the reported position, keeps repetitive reads instead of discarding them, and shows how the score feeds variant calling. The `MAPQ` field of the SAM format descends from it.

## Coverage

Citation: Li H, Ruan J, Durbin R. "Mapping short DNA sequencing reads and calling variants using mapping quality scores". *Genome Research* 18(11):1851-1858 (November 2008). doi:10.1101/gr.078212.108. PMID 18714091. Free at PMC2577856.

| Part | Content | Vault notes |
|---|---|---|
| Mapping quality | Confidence that the read comes from the aligned position, Phred-scaled; computed from the probability of the read given each candidate position | [[Mapping Quality]], [[Phred Quality Score]] |
| Repeats | Repetitive reads are kept; a read aligning equally well to several positions is placed at one of them at random with mapping quality 0 | [[Mapping Quality]], [[Read Mapping]] |
| Calling | SNP and short-indel calling that uses mapping qualities | [[Variant Calling]], [[Genotype Likelihood]] |

## How to use it

- L2: read the abstract and the definition of mapping quality with [[Mapping Quality]].
- L3: read the derivation of the posterior and its approximations, then the calling model, with [[Genotype Likelihood]].

## Caveats

- Verified in this pass (web search): authors and their order, title, journal, volume, issue, pages, month, DOI, PubMed and PMC records, the definition of mapping quality, the retention of repetitive reads and the random placement with quality 0 for equally good hits. The exact formulas and approximations of the methods section were not re-read.
- MAQ itself was superseded by BWA ([[Li 2009 - Fast and Accurate Short Read Alignment with Burrows-Wheeler Transform]]); the concept of mapping quality is what lasted.
