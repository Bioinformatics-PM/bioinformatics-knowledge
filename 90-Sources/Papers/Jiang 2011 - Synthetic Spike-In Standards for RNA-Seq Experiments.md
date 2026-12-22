---
aliases:
  - Jiang et al. 2011
  - ERCC spike-in paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/scientific-practice
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Lichun Jiang
  - Felix Schlesinger
  - Carrie A. Davis
  - Yu Zhang
  - Renhua Li
  - Marc Salit
  - Thomas R. Gingeras
  - Brian Oliver
journal: Genome Research
year: 2011
url: "https://doi.org/10.1101/gr.121095.111"
access: free
---

# Jiang 2011 - Synthetic Spike-In Standards for RNA-Seq Experiments

> [!abstract]
> The characterization of the External RNA Controls Consortium (ERCC) spike-ins: 96 synthetic RNAs of known concentration added to RNA samples to measure the sensitivity, accuracy and biases of RNA-seq.

## Why this source

It is the reference for what a spike-in control is and what it can rule out. The 96 RNAs, made with NIST by in vitro transcription of synthetic sequences or of DNA from *Bacillus subtilis* and the archaeon *Methanocaldococcus jannaschii*, vary in length and GC content, span a wide range of concentrations, and share minimal sequence homology with the transcripts of sequenced eukaryotes, so their reads can be told apart from the sample's. Read density was linear with input over the detection range, replicates agreed well, but imprecision exceeded what pure Poisson sampling predicts, and protocol-dependent biases with GC content and transcript length were measurable.

## Coverage

Citation: Jiang L, Schlesinger F, Davis CA, Zhang Y, Li R, Salit M, Gingeras TR, Oliver B. "Synthetic spike-in standards for RNA-seq experiments". *Genome Research* 21(9):1543-1551 (2011). doi:10.1101/gr.121095.111. Free full text at PMC3166838.

| Part | Content | Vault notes |
|---|---|---|
| Design of the controls | 96 synthetic RNAs, varied length and GC, known concentrations, minimal homology to eukaryotic transcripts | [[Experimental Control]] |
| Performance | Linearity of read density with input; replicate agreement; noise above Poisson | [[Technical Replicate]], [[Poisson Distribution]] |
| Biases | GC-content and length biases of library protocols | [[Sequencing Library Preparation]], [[Count Normalization]] |

## How to use it

- L2: read the abstract and the linearity figure with [[Experimental Control]].
- L3: use spike-in counts to fit a technical noise model ([[Brennecke 2013 - Accounting for Technical Noise in Single-Cell RNA-Seq Experiments]]).

## Caveats

- The concentration range is given in the abstract as a $2^{20}$-fold range (the superscript is often lost in web copies, which print "220").
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI, PMCID, the number of controls, their origin, their low homology to eukaryotic transcripts, linearity, replicate agreement, noise above Poisson, and the GC and length biases. The full sequence list is in the supplementary material, not checked here.
