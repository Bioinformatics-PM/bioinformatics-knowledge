---
aliases:
  - Aird et al. 2011
  - PCR bias in Illumina libraries
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Daniel Aird
  - et al.
journal: Genome Biology
year: 2011
url: "https://doi.org/10.1186/gb-2011-12-2-r18"
access: free
---

# Aird 2011 - Analyzing and Minimizing PCR Amplification Bias in Illumina Sequencing Libraries

> [!abstract]
> A step-by-step dissection of where base-composition bias enters an Illumina library: tracing loci from 6 % to 90 % GC by qPCR, the authors found PCR amplification to be the main source, and showed how enzyme, additives and thermocycling reduce it.

## Why this source

Uneven coverage of GC-rich and AT-rich regions is visible in almost every sequencing dataset. This paper measured each step of library preparation separately instead of inferring bias from reads, which makes it the reference for the claim that library PCR, not the sequencer, is the dominant cause, and for practical ways to reduce it.

## Coverage

Citation: Aird D, et al. "Analyzing and minimizing PCR amplification bias in Illumina sequencing libraries". *Genome Biology* 12(2):R18 (2011). doi:10.1186/gb-2011-12-2-r18. Free at PMC3188800.

| Part | Content | Vault notes |
|---|---|---|
| Method | qPCR assays of loci spanning 6 % to 90 % GC, measured after each library preparation step; validated by Illumina sequencing | [[Sequencing Library Preparation]], [[Quantitative Polymerase Chain Reaction]] |
| Main finding | PCR during library preparation is the main source of base-composition bias; with the standard enzyme and thermocycling, ten cycles heavily depleted loci above 65 % GC, and loci below 12 % GC also dropped | [[Sequencing Library Preparation]], [[GC Content]] |
| Proposed cause | Too steep a thermal profile, leaving too little time above the denaturation temperature for GC-rich templates | [[Polymerase Chain Reaction]] |
| Other artifact | Polymerase slippage in poly(A) runs and AT dinucleotide repeats, giving mixed sequencing ladders and poor read quality | [[Sequencing Library Preparation]] |
| Remedies | Alternative enzymes, betaine, DMSO, thermocycling changes; the PCR instrument and ramp rate mattered; an optimized protocol amplified more evenly | [[Sequencing Library Preparation]] |

## How to use it

- L2: read the abstract and the GC-profile figure with [[Sequencing Library Preparation]].
- L3: read the remedies before designing or choosing a library protocol for an extreme-GC genome.

## Caveats

- Verified in this pass (web search): journal, volume, issue, article number, year, DOI, PMC record, and the findings in the table (from the abstract and full-text snippets). The full author list was not checked.
- 2011 enzymes and instruments: newer high-fidelity polymerases and PCR-free protocols changed the size of the effect, not its mechanism.
