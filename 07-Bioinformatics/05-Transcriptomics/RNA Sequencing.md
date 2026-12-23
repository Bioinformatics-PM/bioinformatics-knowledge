---
aliases:
  - RNA-seq
  - RNA-Seq
  - Bulk RNA-seq
  - Séquençage de l'ARN
tags:
  - type/technique
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Transcriptome]]"
  - "[[Reverse Transcription]]"
  - "[[Sequencing Library Preparation]]"
  - "[[Next-Generation Sequencing]]"
  - "[[Messenger RNA]]"
related:
  - "[[Microarray]]"
  - "[[Quantitative Polymerase Chain Reaction]]"
  - "[[Sequencing Read]]"
  - "[[Paired-End Read]]"
  - "[[Spliced Read Alignment]]"
  - "[[Count Matrix]]"
  - "[[Count Normalization]]"
  - "[[Read Quality Control]]"
  - "[[Duplicate Read]]"
  - "[[Sequencing Experiment Design]]"
  - "[[Biological Replicate]]"
  - "[[Single-Cell RNA Sequencing]]"
projects: []
sources:
  - "[[Wang 2009 - RNA-Seq - A Revolutionary Tool for Transcriptomics]]"
  - "[[Mortazavi 2008 - Mapping and Quantifying Mammalian Transcriptomes by RNA-Seq]]"
  - "[[Wang 2008 - Alternative Isoform Regulation in Human Tissue Transcriptomes]]"
  - "[[Conesa 2016 - A Survey of Best Practices for RNA-Seq Data Analysis]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Levin 2010 - Comprehensive Comparative Analysis of Strand-Specific RNA Sequencing Methods]]"
  - "[[Galaxy Training Network - Training Material]]"
  - "[[Schurch 2016 - How Many Biological Replicates Are Needed in an RNA-Seq Experiment]]"
  - "[[Young 2010 - Gene Ontology Analysis for RNA-Seq - Accounting for Selection Bias]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
  - "[[Luecken 2019 - Current Best Practices in Single-Cell RNA-Seq Analysis - A Tutorial]]"
---

# RNA Sequencing

> [!abstract]
> RNA sequencing turns the RNA of a sample into a library of cDNA fragments and reads millions of them, so that the number of reads from each transcript estimates its share of the transcriptome.

## Purpose

RNA-seq profiles a [[Transcriptome]] with deep sequencing: which transcripts are present and in what proportions, including isoforms, and with a more precise measurement of transcript levels than earlier methods.[^wang09] The usual questions are which genes change between conditions ([[Differential Expression Analysis]]), which isoforms and splice junctions are used ([[Alternative Splicing]]), and which transcripts are missing from the annotation.[^mortazavi][^wang08]

## Why it matters

- **The most common functional genomics dataset.** A typical project hands the bioinformatician one or two [[FASTQ Format|FASTQ]] files per sample and a sample sheet; everything downstream ([[Spliced Read Alignment]], [[Count Matrix]], [[Count Normalization]]) depends on knowing how the library was made.
- **Protocol parameters become analysis parameters.** Whether RNA was poly(A)-selected or rRNA-depleted changes the expected fraction of intronic and rRNA reads; whether the library is stranded is an option of every read counter; read length and pairing set the alignment mode ([[Read Quality Control]]).[^conesa][^levin][^gtn]
- **The design decides what can be concluded.** Replicate number matters more than any later choice of software ([[Biological Replicate]], [[Sequencing Experiment Design]]).[^schurch]

## Principle

Illumina instruments read DNA, so RNA is first copied into **cDNA** by [[Reverse Transcription]], then turned into a sequencing library and read by sequencing by synthesis ([[Sequencing Library Preparation]], [[Next-Generation Sequencing]]). Each read is a sample from the pool of cDNA fragments. If fragments are drawn uniformly along all molecules, a transcript with $m$ molecules of length $\ell$ contributes reads in proportion to $m\,\ell$: counting reads per gene gives a digital measure of the presence and prevalence of transcripts, the idea of the first mammalian RNA-seq transcriptomes.[^mortazavi] Counts are therefore **relative** (shares of the library) and **length-weighted** (Mathematical representation).

## Protocol overview

```mermaid
flowchart LR
    T["tissue or cells"] --> X["RNA extraction<br/>⚠ integrity (RIN)"]
    X --> E{"enrichment"}
    E -->|"poly(A) selection<br/>oligo(dT) beads"| M["polyadenylated RNA"]
    E -->|"rRNA depletion<br/>probes against rRNA"| D["rRNA-depleted RNA<br/>(+ pre-mRNA, non-poly(A))"]
    M --> F["fragmentation"]
    D --> F
    F --> R["reverse transcription:<br/>first strand, second strand<br/>(dUTP marks it if stranded)"]
    R --> L["end repair, adapters,<br/>indexes, PCR"]
    L --> S["sequencing: read 1<br/>(and read 2)"]
    S --> Q["FASTQ per sample"]
```

## Core (L2)

### Choosing the RNA: poly(A) selection or rRNA depletion

Ribosomal RNA typically makes up more than 90 % of a cell's total RNA and mRNA 1 to 2 %, so a library made from total RNA would spend nearly all its reads on rRNA.[^conesa] For eukaryotic samples, the choice is between two strategies:[^conesa]

| | Poly(A) selection | rRNA depletion |
|---|---|---|
| How | capture of the poly(A) tail on oligo(dT) | removal of rRNA, the rest is kept |
| What is sequenced | mature polyadenylated RNA | mRNA, non-polyadenylated RNA, much pre-mRNA |
| Needs | a high proportion of intact mRNA (high RNA integrity number) | works on degraded or small samples, such as biopsies[^conesa] |
| Reads | usually a higher fraction on known exons[^conesa] | more intronic reads ([[Transcriptome#Advanced (L3)]]) |
| Bacteria | not applicable: bacterial mRNAs have no protective poly(A) tail ([[Messenger RNA]])[^alberts] | the usual choice |

With degraded RNA, oligo(dT) capture keeps only the 3' piece of each broken molecule, which produces coverage biased toward 3' ends ([[Reverse Transcription#Drop-off and 3' bias (model)]]).

### Strandedness

In an **unstranded** library both cDNA strands are sequenced, so a read does not tell which genomic strand was transcribed. **Stranded** protocols keep that information; in a comparison of seven protocols on yeast RNA, the dUTP second-strand method and Illumina RNA ligation came out best.[^levin] In a dUTP library, read 1 is antisense to the transcript ("reverse" strandedness for counting tools).[^levin][^gtn] The setting must be checked on the data, from the orientation of reads on annotated genes (Computational representation), because counting with the wrong one discards or misassigns reads ([[Count Matrix]]).

### Read layout, depth and replicates

- **Single or paired-end.** Paired reads give two anchors per fragment and an insert size, which helps across junctions and repeats ([[Paired-End Read]]).
- **Depth.** The first mouse tissue transcriptomes had 41 to 52 million mapped 25-bp reads per tissue;[^mortazavi] today's reads are longer, but the logic is the same: depth buys precision on weakly expressed genes.
- **Replicates.** In an experiment with 48 biological replicates per condition, three replicates let most tools recover only 20 to 40 % of the differentially expressed genes; the authors recommend at least six, and at least twelve to find changes at all fold changes.[^schurch] Extra depth does not replace a replicate ([[Statistical Power]]).

## Data produced

- One FASTQ file per sample (two for paired-end, `_R1` and `_R2`), tens of millions of reads, with per-base qualities ([[FASTQ Format]], [[Phred Quality Score]]).
- Metadata the analysis needs: organism and annotation release, enrichment method, strandedness, read length and pairing, batch and sample groups.
- Error profile: that of the sequencer (mostly substitutions, quality falling along the read; [[Next-Generation Sequencing]]), plus RNA-specific features: very uneven depth across genes, reads spanning splice junctions, duplicates that are partly real (highly expressed genes) and partly PCR copies ([[Duplicate Read]], [[Sequencing Library Preparation#Common misconceptions]]).

## Analysis

```mermaid
flowchart LR
    A["FASTQ"] --> B["QC and trimming"]
    B --> C["spliced alignment<br/>(STAR, HISAT2)"]
    B --> P["pseudoalignment<br/>(kallisto, salmon)"]
    C --> D["count matrix<br/>(featureCounts, HTSeq)"]
    P --> T["transcript<br/>abundances"]
    T --> D
    D --> N["normalization<br/>(CPM, TPM, size factors)"]
    N --> E["log fold changes,<br/>differential expression"]
```

The Stage 2 path follows the reads-to-counts and counts-to-genes tutorials of the Galaxy training material:[^gtn] [[Read Quality Control]], [[Spliced Read Alignment]], [[Count Matrix]], [[Count Normalization]], [[Log Fold Change]]; Stage 3 adds [[Pseudoalignment]], [[Transcript Quantification]], [[Size Factor Estimation]] and [[Differential Expression Analysis]].

## Mathematical representation

- **Sampling.** Let transcript $t$ have $m_t$ molecules and length $\ell_t$, and let $N$ be the number of reads. Under uniform fragmentation, a read comes from $t$ with probability $p_t = m_t \ell_t / \sum_k m_k \ell_k$, and the counts $(K_t)$ are multinomial with $\mathbb{E}[K_t] = N p_t$. Doubling $\ell_t$ doubles $\mathbb{E}[K_t]$ at constant $m_t$; doubling $N$ doubles every count. Hence the need for [[Count Normalization]].
- **Depletion.** If rRNA is a fraction $f$ of the input RNA and a fraction $d$ of it is removed, the rRNA share of the library is
$$r(d) = \frac{f (1 - d)}{f (1 - d) + (1 - f)}.$$
With $f = 0.9$, $r < 0.1$ requires $d > 1 - \frac{0.01}{0.81} \approx 0.988$.
  > [!tip] In plain words
  > What remains of the rRNA, divided by everything that remains. With 90 % of rRNA at the start and 90 % of it removed, 9 parts of rRNA are left next to 10 parts of the rest: still 47 % of the library.
- **Strand.** With $s$ the fraction of reads whose read 1 is sense to the gene, an unstranded library has $s \approx 1/2$, a dUTP library $s \approx 0$ ([[Reverse Transcription#Mathematical representation]]).

## Computational representation

Three planning and checking computations, standard-library Python, on invented numbers:

```python
def expected_reads(n_reads: int, molecules: dict, lengths: dict) -> dict:
    """Expected reads per transcript when fragments are drawn uniformly along all RNA."""
    weight = {t: molecules[t] * lengths[t] for t in molecules}
    total = sum(weight.values())
    return {t: round(n_reads * w / total) for t, w in weight.items()}


def rrna_share_after_depletion(efficiency: float, rrna_fraction: float = 0.9) -> float:
    """Share of rRNA in the library when a fraction `efficiency` of rRNA is removed."""
    left = rrna_fraction * (1 - efficiency)
    return left / (left + (1 - rrna_fraction))


def library_strandedness(sense: int, antisense: int) -> str:
    """Classify a library from read-1 orientations on annotated single-strand genes."""
    f = sense / (sense + antisense)
    if f > 0.9:
        return f"forward-stranded (read 1 sense, {f:.1%})"
    if f < 0.1:
        return f"reverse-stranded (read 1 antisense, {1 - f:.1%})"
    if 0.4 < f < 0.6:
        return f"unstranded ({f:.1%} sense)"
    return f"unclear ({f:.1%} sense): check the protocol"


# Invented transcripts: same number of molecules, different lengths, and one abundant short one.
molecules = {"t_short": 100, "t_long": 100, "t_abundant": 1000}
lengths = {"t_short": 1000, "t_long": 4000, "t_abundant": 500}
print(expected_reads(1_000_000, molecules, lengths))

for d in (0.0, 0.9, 0.99, 0.999):
    print(f"depletion {d:.3f}: rRNA share {rrna_share_after_depletion(d):.3f}")

for sense, anti in ((2_430, 97_570), (50_210, 49_790), (96_800, 3_200), (30_000, 70_000)):
    print(sense, anti, "->", library_strandedness(sense, anti))
```

```text
{'t_short': 100000, 't_long': 400000, 't_abundant': 500000}
depletion 0.000: rRNA share 0.900
depletion 0.900: rRNA share 0.474
depletion 0.990: rRNA share 0.083
depletion 0.999: rRNA share 0.009
2430 97570 -> reverse-stranded (read 1 antisense, 97.6%)
50210 49790 -> unstranded (50.2% sense)
96800 3200 -> forward-stranded (read 1 sense, 96.8%)
30000 70000 -> unclear (30.0% sense): check the protocol
```

`t_long` gets four times the reads of `t_short` with the same number of molecules, and `t_abundant`, ten times more molecules but half the length, gets half of the library. Real pipelines run the strandedness check by aligning a subsample of reads and comparing orientations with the annotation.[^gtn]

## Worked example

> [!example] Planning reads for one sample
> A sample is sequenced to 25 million reads. Compare three libraries, with the proportions of total RNA from the Core section (rRNA about 90 %, mRNA 1 to 2 %).
> 1. **Total RNA, no enrichment:** mRNA reads $= 25 \times 10^6 \times 0.01$ to $0.02$, i.e. 0.25 to 0.50 million. Too few for a transcriptome.
> 2. **rRNA depletion at 99 % efficiency:** $r(0.99) = 0.009 / (0.009 + 0.1) = 0.083$, so $0.917 \times 25 = 22.9$ million non-rRNA reads. These include pre-mRNA and non-coding RNA, so expect many intronic reads.
> 3. **Poly(A) selection** on intact RNA: most reads on mature mRNA, a higher fraction on known exons.[^conesa]
> 4. **Strand check after sequencing:** 97.6 % of read 1 antisense to annotated genes means a reverse-stranded (dUTP-type) library; counting must use the reverse setting ([[Count Matrix]]).
> 5. **Budget:** with a fixed number of reads per run, six replicates at 25 M reads give more power than three at 50 M ([[Statistical Power]]).[^schurch]

## Limitations and biases

> [!warning] What RNA-seq does not measure directly
> - **Relative, not absolute.** Counts are shares of a library; a global change in RNA content, or a few transcripts taking a larger share, shifts all others ([[Count Normalization]]). Absolute levels need spike-in standards.[^mortazavi]
> - **Length bias.** Long transcripts yield more reads per molecule, so differential expression is detected more easily in long and highly expressed genes, which biases gene set analyses unless corrected.[^young]
> - **3' bias** with degraded RNA and oligo(dT) priming ([[Reverse Transcription]]).[^conesa]
> - **Library artifacts:** PCR duplicates and base-composition bias ([[Sequencing Library Preparation#Limitations and biases]]); loss of strand in unstranded protocols.[^levin]
> - **Short reads, long transcripts.** A read of 100 to 150 bases covers a small part of a transcript of several kilobases, so isoform abundances are inferred from junction and exon reads rather than observed ([[Transcript Quantification]]).
> - **Batch effects.** Processing date, kit lot or sequencing run can dominate the signal, and they are confounded with biology when groups are processed separately ([[Batch Effect]]).[^leek]

## Common misconceptions

> [!warning] "A read count is the number of RNA molecules"
> It is the number of sequenced fragments, proportional to molecules times length times the sampling depth (Principle). Two genes with the same count can differ fourfold in molecules (`t_short` and `t_long` above).

> [!warning] "rRNA depletion and poly(A) selection give the same data"
> They sequence different RNA populations: depletion keeps pre-mRNA and non-polyadenylated transcripts, so intronic read fractions, gene detection and even fold changes of some genes differ. Never mix the two in one comparison without modeling the protocol.[^conesa]

> [!warning] "Deeper sequencing fixes a small experiment"
> Depth reduces counting noise; it does not measure biological variation between individuals. Replicates do.[^schurch]

> [!warning] "Strandedness is a detail of the kit"
> It changes which gene a read can be assigned to where genes overlap on opposite strands, and a wrong setting can discard most reads at the counting step ([[Count Matrix]]).[^levin]

## History and variants

- **Before RNA-seq:** expression was measured on predefined probes ([[Microarray]]) or a few genes at a time ([[Quantitative Polymerase Chain Reaction]]).
- **2008:** the first mammalian RNA-seq transcriptomes, poly(A) RNA from mouse brain, liver and muscle, introduced read counts as a digital expression measure (and RPKM);[^mortazavi] deep sequencing of 15 human tissues and cell lines showed alternative splicing in 92 to 94 % of genes.[^wang08] A 2009 review presented the method as a revolutionary tool for transcriptomics.[^wang09]
- **2010:** systematic comparison of strand-specific protocols.[^levin]
- **Variants:** single-cell RNA-seq, with its own pre-processing ([[Single-Cell RNA Sequencing]]);[^luecken] long reads that cover whole transcripts ([[Long-Read Sequencing]]); expression in tissue coordinates ([[Spatial Transcriptomics]]).

## Advanced (L3)

- **Library complexity.** A library contains a finite number of distinct molecules; beyond some depth, extra reads mostly resample them. In RNA-seq this saturation starts with the most expressed genes ([[Library Complexity]]).
- **Composition of a depleted library.** In the depletion model, the non-rRNA share $1 - r(d)$ is not all mRNA: with $f = 0.9$ and $d = 0.99$, the 91.7 % left contains every non-rRNA class of the input, in its own proportions ([[Transcriptome#Core (L2)]]).
- **Design before sequencing.** Balance conditions across processing batches and lanes, randomize, and record every technical variable, so that batches can be modeled rather than confounded ([[Sequencing Experiment Design]], [[Batch Effect Correction]]).[^leek]

## Exercises

> [!question] Exercise 1 (L2)
> Choose poly(A) selection or rRNA depletion for: (a) fresh mouse liver, to compare two diets; (b) a partly degraded tumor biopsy; (c) an *E. coli* culture; (d) a study of non-polyadenylated nuclear RNAs. Justify each.

> [!success]- Solution
> (a) Poly(A): intact RNA, interest in mRNA, more reads on known exons. (b) Depletion: degraded RNA would give strong 3' bias with oligo(dT) capture.[^conesa] (c) Depletion: bacterial mRNAs lack the poly(A) tail used for capture.[^alberts] (d) Depletion: poly(A) selection would remove the RNAs of interest.

> [!question] Exercise 2 (L2)
> Two transcripts have 200 molecules each, of lengths 800 bp and 3,200 bp, in a sample with no other RNA, sequenced to 10,000 reads. Give the expected counts and the ratio a naive count comparison would report.

> [!success]- Solution
> Weights $200 \times 800$ and $200 \times 3200$, i.e. shares $1/5$ and $4/5$: 2,000 and 8,000 reads. A naive ratio says "fourfold more expressed"; the molecules are equal. Comparing genes within a sample needs a length correction ([[Count Normalization]]).

> [!question] Exercise 3 (L2, Python)
> With $f = 0.9$, what depletion efficiency keeps rRNA below 5 % of the library? Check numerically with `rrna_share_after_depletion`.

> [!success]- Solution
> Solve $x / (x + 0.1) = 0.05$ with $x = 0.9 (1 - d)$: $x = 0.005 / 0.95 = 0.00526$, so $d > 1 - 0.00526 / 0.9 = 0.9942$.
> ```python
> for d in (0.994, 0.9942, 0.995):
>     print(d, round(rrna_share_after_depletion(d), 4))
> ```
> ```text
> 0.994 0.0512
> 0.9942 0.0496
> 0.995 0.0431
> ```
> Halving the rRNA share from 10 % to 5 % requires removing about half of the rRNA that was left, from 1.2 % to 0.6 % of the input rRNA.

> [!question] Exercise 4 (L3)
> On 100,000 reads overlapping single-strand genes, 30,000 have read 1 sense and 70,000 antisense. List possible explanations and what you would check.

> [!success]- Solution
> Neither stranded ($\le 10\,\%$ or $\ge 90\,\%$) nor unstranded ($\approx 50\,\%$). Possible causes: a stranded protocol with poor second-strand removal; a mixture of libraries made with different kits; genomic DNA contamination, which gives reads on both strands and inside introns; an annotation with wrong strands. Check the protocol, the intronic and intergenic read fraction, and the result per sample: one aberrant sample points to a library problem.[^levin]

> [!question] Exercise 5 (L3)
> Your collaborator proposes 2 replicates per condition at 100 million reads instead of 6 at 33 million, "because depth gives power". Argue with numbers from the literature.

> [!success]- Solution
> Depth reduces Poisson noise, which is already small for moderately expressed genes, but does not estimate biological variation. With three replicates per condition, most tools recovered only 20 to 40 % of the differentially expressed genes found with 48 replicates, and the authors recommend at least six.[^schurch] Two replicates also leave almost no degrees of freedom to estimate variance ([[Biological Replicate]], [[Statistical Power]]).

## Mastery checklist

- [ ] 1 Recognized: I can say what RNA-seq measures and name its main library choices.
- [ ] 2 Understood: I can explain poly(A) selection versus rRNA depletion, strandedness, pairing and depth, and why counts are relative and length-weighted.
- [ ] 3 Practiced: I can compute expected counts, depletion efficiencies and the strandedness of a library from orientation counts.
- [ ] 4 Applied: on a public dataset, I recovered the library type from its metadata, checked strandedness on the reads, and ran the reads-to-counts pipeline.
- [ ] 5 Explained: I can explain its biases (length, 3', composition, batch) and when to choose single-cell, long-read or targeted assays instead.

## References

[^wang09]: [[Wang 2009 - RNA-Seq - A Revolutionary Tool for Transcriptomics]], *Nature Reviews Genetics* 10:57-63.
[^mortazavi]: [[Mortazavi 2008 - Mapping and Quantifying Mammalian Transcriptomes by RNA-Seq]], *Nature Methods* 5:621-628 (poly(A) RNA of three mouse tissues, 41 to 52 million mapped 25-bp reads, digital counts, RNA standards).
[^wang08]: [[Wang 2008 - Alternative Isoform Regulation in Human Tissue Transcriptomes]], *Nature* 456:470-476.
[^conesa]: [[Conesa 2016 - A Survey of Best Practices for RNA-Seq Data Analysis]], *Genome Biology* 17:13 (RNA composition; poly(A) selection versus rRNA depletion, RNA integrity).
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of mRNA in bacteria and eukaryotes (5' cap and poly(A) tail).
[^levin]: [[Levin 2010 - Comprehensive Comparative Analysis of Strand-Specific RNA Sequencing Methods]], *Nature Methods* 7:709-715.
[^gtn]: [[Galaxy Training Network - Training Material]], topic "Transcriptomics" ("Reference-based RNA-Seq data analysis": library strandedness and its estimation; "1: RNA-Seq reads to counts", "2: RNA-seq counts to genes").
[^schurch]: [[Schurch 2016 - How Many Biological Replicates Are Needed in an RNA-Seq Experiment]], *RNA* 22:839-851.
[^young]: [[Young 2010 - Gene Ontology Analysis for RNA-Seq - Accounting for Selection Bias]], *Genome Biology* 11:R14.
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], *Nature Reviews Genetics* 11:733-739.
[^luecken]: [[Luecken 2019 - Current Best Practices in Single-Cell RNA-Seq Analysis - A Tutorial]], *Molecular Systems Biology* 15:e8746.
