---
aliases:
  - Library Preparation
  - Library Prep
  - NGS Library Construction
  - Préparation de librairie
tags:
  - type/technique
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Polymerase Chain Reaction]]"
  - "[[DNA Sequencing]]"
  - "[[Gel Electrophoresis]]"
  - "[[Reverse Transcription]]"
  - "[[Base Pairing]]"
related:
  - "[[Next-Generation Sequencing]]"
  - "[[Paired-End Read]]"
  - "[[Demultiplexing]]"
  - "[[Duplicate Read]]"
  - "[[Library Complexity]]"
  - "[[Read Trimming]]"
  - "[[Read Quality Control]]"
  - "[[GC Content]]"
  - "[[Unique Molecular Identifier]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Head 2014 - Library Construction for Next-Generation Sequencing - Overviews and Challenges]]"
  - "[[Aird 2011 - Analyzing and Minimizing PCR Amplification Bias in Illumina Sequencing Libraries]]"
  - "[[Kircher 2012 - Double Indexing Overcomes Inaccuracies in Multiplex Sequencing on the Illumina Platform]]"
  - "[[Levin 2010 - Comprehensive Comparative Analysis of Strand-Specific RNA Sequencing Methods]]"
  - "[[Buenrostro 2013 - Transposition of Native Chromatin for Fast and Sensitive Epigenomic Profiling]]"
  - "[[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]]"
  - "[[Nakamura 2011 - Sequence-Specific Error Profile of Illumina Sequencers]]"
---

# Sequencing Library Preparation

> [!abstract]
> Library preparation turns a DNA or RNA sample into millions of short fragments carrying known adapter sequences, a sample index and enough copies to be sequenced; each step leaves a signature in the reads (duplicates, size and GC bias, adapters, misassigned reads).

## Purpose

How to make any nucleic acid sample readable by a sequencer: fragments of a chosen size, each flanked by adapters whose sequences the platform recognizes, labelled with a sample index so that many samples can share one run, and amplified when the input is small.[^head][^kircher] The sequencer captures single library molecules on its surface, so whatever the library contains, and in what proportions, is what gets read ([[Next-Generation Sequencing]]).[^bentley]

## Why it matters

- **The reads inherit the library.** Duplicate reads, uneven coverage of GC-rich and AT-rich regions, adapter sequence at read ends, short inserts and reads from the wrong sample are made here, not by the sequencer. Read QC reports (duplication level, GC content, adapter content) mostly describe the library ([[Read Quality Control]]).[^aird][^kircher]
- **Analysis parameters come from the protocol.** Adapter sequences for [[Read Trimming]], index sequences for [[Demultiplexing]], expected insert size for [[Paired-End Read|paired-end]] mapping, strandedness for RNA-seq counting ([[Reverse Transcription]]).[^levin]
- **Complexity sets the useful depth.** A library holds a finite number of distinct molecules; beyond a point, more reads mostly re-read the same molecules ([[Library Complexity]], Worked example).
- **Lab project.** [[10-genomic-pipeline]] starts from reads whose QC, trimming and duplicate marking undo the artifacts described here.

## Principle

![[sequencing-library-molecule-anatomy.svg]]

1. **Fragmentation.** Long DNA is broken into pieces by physical methods (acoustic shearing, sonication), enzymes (non-specific endonuclease cocktails, transposases) or chemistry. The choice matters: an enzymatic fragmentation reagent produced more artifactual indels than physical shearing.[^head]
2. **End repair, A-tailing, adapter ligation.** Ragged fragment ends are repaired and phosphorylated, a single A is added to the 3' ends, and adapters with a matching T overhang are ligated.[^head] The overhangs follow from [[Base Pairing]]: an A-tailed fragment cannot ligate to another A-tailed fragment, and a T-tailed adapter cannot pair with another adapter, so the favoured product is adapter-fragment-adapter.
3. **Tagmentation (alternative to 1-2).** A transposase fragments the DNA and inserts adapter sequences in the same reaction.[^head] Tn5 does this on native chromatin too, preferring accessible regions, which ATAC-seq turns into a measurement ([[ATAC-Seq]]).[^buenrostro]
4. **Size selection.** The **insert** is the part between the adapters; since adapters have a constant length, choosing the library size chooses the insert size. A second sizing step refines the size and removes **adapter dimers** (two adapters ligated with no insert).[^head]
5. **Indexing.** A short known sequence in the adapter labels each sample; libraries are pooled and sequenced together, and reads are assigned back to samples by their index reads ([[Demultiplexing]]). With an index in **both** adapters (double indexing), misassignment becomes detectable.[^kircher]
6. **Amplification.** PCR enriches molecules carrying adapters on both ends and gives enough material when the input is small ([[Polymerase Chain Reaction]]). It is the main source of base-composition bias in Illumina libraries,[^aird] and it multiplies every molecule into copies that can each be sequenced: **duplicates**.
7. **For RNA.** RNA is first reverse-transcribed into cDNA; strand-specific protocols keep track of which genomic strand was transcribed ([[Reverse Transcription#Stranded and unstranded libraries]]).[^levin]

## Protocol overview

```mermaid
flowchart LR
    A["DNA (or cDNA)"] --> B["Fragmentation<br/>⚠ size spread,<br/>enzyme artifacts"]
    B --> C["End repair, A-tail,<br/>adapter + index ligation<br/>⚠ adapter dimers"]
    C --> D["Size selection<br/>⚠ insert-size bias"]
    D --> E["PCR (few cycles)<br/>⚠ duplicates, GC bias"]
    E --> F["QC and pooling<br/>⚠ index misassignment"]
    F --> G["Sequencing"]
```

## Data produced

- **Before sequencing**: a tube of library, characterized by its size distribution and concentration, then pooled with other indexed libraries.[^head]
- **In the reads**: index reads (one or two per fragment), read 1 and read 2 starting at the insert boundaries. Paired reads measure each fragment's **insert size**; short inserts leave adapter sequence at the 3' end of reads.
- **QC metrics that describe the library**: duplication rate, insert-size distribution, adapter content, coverage against GC content, strand orientation of RNA reads ([[Read Quality Control]]).

## Analysis

- [[Demultiplexing]]: assign reads to samples by index; with double indexing, discard reads whose index pair is not an expected combination.[^kircher]
- [[Read Trimming]]: remove adapter read-through and low-quality ends.
- [[Duplicate Read]] marking after [[Read Mapping]]: pairs with identical outer coordinates are likely copies of one molecule; [[Unique Molecular Identifier|UMIs]] added before amplification identify molecules directly.
- [[Library Complexity]]: from the duplication pattern, estimate the number of distinct molecules and the return of deeper sequencing (L3).
- **GC bias**: compare coverage with the GC content of windows; flag or correct before calling copy number ([[GC Content]], [[Sequencing Coverage]]).

## Mathematical representation

- **Read-through.** For insert size $I$ and read length $L$, a read contains $\min(I, L)$ insert bases and $\max(0, L - I)$ adapter bases. The two reads of a pair overlap over $\max(0, 2L - I)$ bases.
- **Duplicates under uniform sampling.** A library of $M$ distinct molecules, each equally represented after PCR, is read $N$ times at random. The number of reads from one molecule is approximately $\mathrm{Poisson}(N/M)$ ([[Poisson Distribution]]), so the expected number of distinct molecules seen is $D(N) = M\,(1 - e^{-N/M})$ and the duplicate fraction is $1 - D(N)/N$. Unequal amplification makes some molecules more likely than others, which only increases duplicates at the same $N$.
- **PCR composition bias.** If molecules of class $g$ (for example a GC bin) amplify with efficiency $e_g$, after $n$ cycles their share relative to a reference class is $\rho_g(n) = \big((1 + e_g)/(1 + e_{\text{ref}})\big)^n$: the bias is **exponential in the number of cycles**.
- **Index misassignment.** If a fraction $p$ of the reads assigned to sample $A$ actually come from other samples of the pool, an allele present only in another sample appears in $A$ at an apparent frequency up to $p$. Double indexing with unique index pairs turns most such events into invalid pairs that can be discarded.[^kircher]

## Computational representation

A toy library (invented GC distribution and GC-dependent PCR efficiency, standard library only): amplify, sequence by sampling reads in proportion to copy number, then measure duplicates and representation by GC bin.

```python
import math
import random


def pcr_efficiency(gc: float) -> float:
    """Invented GC dependence: 0.95 in the middle, falling for GC-rich and AT-rich molecules."""
    return max(0.3, 0.95 - 1.4 * max(0.0, gc - 0.55) - 1.4 * max(0.0, 0.25 - gc))


def simulate_library(n_molecules: int, cycles: int, n_reads: int, seed: int = 1):
    """Unique molecules with random GC, amplified (expected copies (1 + e)^cycles), then
    sequenced by drawing reads in proportion to copy number."""
    rng = random.Random(seed)
    gc = [min(0.85, max(0.15, rng.gauss(0.45, 0.10))) for _ in range(n_molecules)]
    copies = [(1 + pcr_efficiency(g)) ** cycles for g in gc]
    reads = rng.choices(range(n_molecules), weights=copies, k=n_reads)
    distinct = len(set(reads))
    bins = [(0.2, 0.3), (0.3, 0.5), (0.5, 0.6), (0.6, 0.7), (0.7, 0.8)]
    representation = []
    for lo, hi in bins:
        share_in = sum(lo <= g < hi for g in gc) / n_molecules
        share_out = sum(lo <= gc[r] < hi for r in reads) / n_reads
        representation.append(round(share_out / share_in, 2))
    return 1 - distinct / n_reads, representation


def expected_duplicate_fraction(n_reads: float, n_molecules: float) -> float:
    """Uniform amplification: distinct molecules seen D = M (1 - exp(-N/M)); duplicates 1 - D/N."""
    return 1 - n_molecules * (1 - math.exp(-n_reads / n_molecules)) / n_reads


M = 200_000
print("GC bins: 0.2-0.3, 0.3-0.5, 0.5-0.6, 0.6-0.7, 0.7-0.8 (read share / input share)")
for cycles in (4, 12):
    for n_reads in (100_000, 400_000):
        dup, rep = simulate_library(M, cycles, n_reads)
        print(f"{cycles:2d} cycles, {n_reads:>7} reads: duplicates {dup:.3f} "
              f"(uniform model {expected_duplicate_fraction(n_reads, M):.3f}); representation {rep}")
```

```text
GC bins: 0.2-0.3, 0.3-0.5, 0.5-0.6, 0.6-0.7, 0.7-0.8 (read share / input share)
 4 cycles,  100000 reads: duplicates 0.213 (uniform model 0.213); representation [1.0, 1.03, 0.99, 0.82, 0.62]
 4 cycles,  400000 reads: duplicates 0.569 (uniform model 0.568); representation [1.01, 1.02, 1.0, 0.81, 0.59]
12 cycles,  100000 reads: duplicates 0.216 (uniform model 0.213); representation [1.01, 1.06, 0.99, 0.5, 0.24]
12 cycles,  400000 reads: duplicates 0.573 (uniform model 0.568); representation [1.01, 1.06, 0.99, 0.51, 0.21]
```

Two separate effects. The **duplicate fraction** is set by reads per distinct molecule ($N/M$): it jumps from 21 % to 57 % when $N$ goes from half to twice $M$, whatever the number of cycles, and the uniform formula predicts it. The **GC bias** is set by the cycles: going from 4 to 12 cycles cuts the 70-80 % GC bin from 0.62 to 0.24 of its fair share. In real experiments the two are linked, because low input means small $M$ and more cycles.

## Worked example

> [!example] Planning depth and read length for one library (invented numbers)
> A library is estimated to hold $M = 20$ million distinct molecules, with inserts around 250 bp; the plan is 30 million read pairs of 2 × 150.
> 1. **Duplicates.** $N/M = 1.5$: $D = 20 (1 - e^{-1.5}) = 15.5$ million distinct molecules, so 48 % of the pairs are duplicates.
> 2. **Deeper?** At 60 million pairs, $D = 19.0$ million: twice the reads for 23 % more distinct molecules (68 % duplicates). A library ten times as complex (200 million molecules) would give 27.9 million distinct molecules from the original 30 million pairs (7 % duplicates): complexity, not depth, is the limit.
> 3. **Read length.** At 250 bp inserts, 2 × 150 reads contain no adapter and overlap by 50 bases; the 80 bp inserts of the size distribution's tail carry 70 adapter bases per read and must be trimmed.
> 4. **Check**, continuing the code of the Computational representation:
> ```python
> for n, m in ((30e6, 20e6), (60e6, 20e6), (30e6, 200e6)):
>     print(f"N = {n:.0e}, M = {m:.0e}: duplicate fraction {expected_duplicate_fraction(n, m):.3f}, "
>           f"distinct {m * (1 - math.exp(-n / m)) / 1e6:.1f} M")
>
>
> def read_contents(insert: int, read_length: int) -> tuple[int, int]:
>     """Bases of insert and of adapter in one read of a fragment with this insert size."""
>     return min(insert, read_length), max(0, read_length - insert)
>
> for insert in (80, 150, 250, 400):
>     print(insert, read_contents(insert, 150), "pair overlap", max(0, 2 * 150 - insert))
> ```
> ```text
> N = 3e+07, M = 2e+07: duplicate fraction 0.482, distinct 15.5 M
> N = 6e+07, M = 2e+07: duplicate fraction 0.683, distinct 19.0 M
> N = 3e+07, M = 2e+08: duplicate fraction 0.071, distinct 27.9 M
> 80 (80, 70) pair overlap 220
> 150 (150, 0) pair overlap 150
> 250 (150, 0) pair overlap 50
> 400 (150, 0) pair overlap 0
> ```

## Limitations and biases

> [!warning] What each step adds to the data
> - **Fragmentation**: a spread of insert sizes; enzyme-specific sequence preferences and artifacts (more artifactual indels with an enzymatic reagent in one comparison).[^head]
> - **Ligation and sizing**: adapter dimers, which yield reads of pure adapter if not removed; short inserts, which yield adapter read-through.[^head]
> - **PCR**: depletion of GC-rich (above about 65 % GC after ten cycles of the standard protocol) and very AT-rich loci; polymerase slippage in poly(A) runs and AT dinucleotide repeats; duplicates.[^aird] Fewer cycles, better enzymes and adjusted thermocycling reduce the GC bias.[^aird]
> - **Pooling**: about 0.3 % of reads misidentified with single indexing, mostly from mixed clusters on the flow cell; a serious problem for rare variants.[^kircher]
> - **RNA**: loss of strand information in unstranded protocols, and the priming and coverage biases of reverse transcription ([[Reverse Transcription]]).[^levin]
> - **Not the library**: some coverage bias and errors are sequence-specific errors of the sequencer itself (for example after GGC motifs on the Genome Analyzer).[^nakamura] Separating the two needs the right control, such as Aird's qPCR measurements at each step.[^aird]

## Common misconceptions

> [!warning] "Duplicates come from too many PCR cycles"
> In the uniform model, the duplicate fraction depends only on $N/M$ (Computational representation): 4 and 12 cycles gave the same 21 %. Cycles matter because they are usually a symptom of low input, i.e. small $M$, and because uneven amplification adds a few more duplicates.

> [!warning] "Always remove duplicates"
> Duplicates inflate the apparent support of a variant (one molecule counted many times, errors included), so variant callers mark them ([[Duplicate Read]]). But two identical fragments can be two real molecules: in RNA-seq of a highly expressed gene, many independent fragments share coordinates by chance. Marking by coordinates then throws away real signal; UMIs tell the two cases apart ([[Unique Molecular Identifier]]).

> [!warning] "Uneven GC coverage is a sequencer problem"
> The qPCR dissection of each library step identified library PCR as the main source of base-composition bias.[^aird] The fix is in the protocol (fewer cycles, PCR conditions) or in the analysis, not in re-sequencing the same library.

> [!warning] "The index guarantees the sample"
> With single indexing, a fraction of reads carry the index of another sample of the pool.[^kircher] For low-frequency variants, contamination from another sample at that level is indistinguishable from biology.

## History and variants

- **Clonal clusters from single library molecules** made massively parallel short-read sequencing possible (2008); the library is what was captured on the surface.[^bentley]
- **Strand-specific RNA-seq libraries** were compared systematically in 2010; dUTP second-strand marking and Illumina RNA ligation led.[^levin]
- **Measured PCR bias** (2011)[^aird] and **double indexing** (2012)[^kircher] turned two common artifacts into quantified, correctable problems.
- **Transposase-based libraries**: tagmentation fragments and tags DNA in one step;[^head] applied to native chromatin, it became ATAC-seq (2013).[^buenrostro]
- **Targeted libraries**: PCR amplicons ([[Amplicon Sequencing]]) and hybrid capture of exons ([[Exome Sequencing]]) add their own biases on top of these steps.

## Advanced (L3)

- **Complexity estimation.** The uniform formula assumes equal amplification. Real libraries have heterogeneous copy numbers, so the number of molecules seen once, twice, three times… is used to extrapolate how many new molecules deeper sequencing would reveal ([[Library Complexity]]).
- **GC-bias correction.** Group genomic windows by GC content, compare their mean coverage with the overall mean, and divide each window's coverage by its bin's ratio; essential before reading copy number from depth ([[Copy Number Variation]]). It corrects proportions, not the information lost in windows with almost no reads.
- **Insert size as a measurement.** The insert-size distribution of mapped pairs is a library QC (adapter dimers, over-fragmentation) and, through pairs whose distance or orientation deviates from it, the signal used to find structural variants ([[Structural Variant Calling]]).
- **Contamination budgets.** For tumour samples at low variant fractions, the misassignment rate of the pool sets a floor below which variants cannot be trusted without double indexing and controls ([[Somatic Variant Calling]]).[^kircher]

## Exercises

> [!question] Exercise 1 (L2)
> For each observation in a QC report or an analysis, name the library step responsible and what to do: (a) many reads that are pure adapter; (b) adapter sequence in the last 40 bases of 20 % of reads; (c) 60 % duplicates; (d) coverage of 75 % GC windows at a third of the mean; (e) a variant at 0.2 % in a sample sequenced in a pool; (f) RNA-seq reads equally on both strands of every gene.

> [!success]- Solution
> (a) Adapter dimers not removed by size selection:[^head] stricter sizing; filter them out. (b) Inserts shorter than the read length (here about $150 - 40 = 110$ bp): trim adapters ([[Read Trimming]]). (c) Low complexity relative to depth ($N \gg M$): mark duplicates; more input or less depth, not more sequencing. (d) PCR GC bias:[^aird] fewer cycles or optimized PCR; correct coverage by GC before copy-number analysis. (e) Possibly index misassignment from another sample:[^kircher] check whether another sample of the pool carries it; use double indexing. (f) Unstranded library (or wrong strandedness setting): check the protocol ([[Reverse Transcription]]).[^levin]

> [!question] Exercise 2 (L2)
> A fragment has a 100 bp insert and is read 2 × 150. What does each read contain, how much do the two reads overlap, and what do read 1 and read 2 look like after adapter trimming?

> [!success]- Solution
> Each read: 100 insert bases, then 50 adapter bases. Overlap $\max(0, 300 - 100) = 200$: the reads cover the whole insert from both ends. After trimming, read 1 is the insert and read 2 is its [[Reverse Complement]], so the pair adds no new sequence; overlapping pairs can be merged into one consensus to correct errors.

> [!question] Exercise 3 (L2)
> A library is estimated at 50 million distinct molecules. With 40 million reads you observe 30 % duplicates. Is this consistent with uniform sampling? How many distinct molecules would 80 million reads reveal?

> [!success]- Solution
> $1 - \frac{50}{40}(1 - e^{-0.8}) = 1 - 1.25 \times 0.551 = 0.312$: 31 % expected, consistent. Distinct molecules: $50(1 - e^{-0.8}) = 27.5$ million now, $50(1 - e^{-1.6}) = 39.9$ million at 80 million reads, with a duplicate fraction of 50 % (`expected_duplicate_fraction(80e6, 50e6)` gives `0.501`). Doubling the reads adds 45 % more distinct molecules.

> [!question] Exercise 4 (L3, Python)
> With the invented `pcr_efficiency`, compute the share of 70 % GC molecules relative to 45 % GC molecules after 4, 8, 12 and 16 cycles. Derive the trend and state the design rule.

> [!success]- Solution
> ```python
> for cycles in (4, 8, 12, 16):
>     ratio = ((1 + pcr_efficiency(0.70)) / (1 + pcr_efficiency(0.45))) ** cycles
>     print(cycles, round(ratio, 3))
> ```
> ```text
> 4 0.634
> 8 0.402
> 12 0.255
> 16 0.162
> ```
> $\rho(n) = (1.74/1.95)^n$: each cycle multiplies the share by 0.89, so the loss compounds geometrically (0.634² = 0.402). Rule: use the fewest cycles that give enough material, and an amplification protocol tested on extreme-GC templates.[^aird]

> [!question] Exercise 5 (L3)
> Twenty-four libraries are pooled; one is a tumour in which you look for variants at 0.5 % allele frequency, another is a cell line homozygous for many alleles absent from the tumour. With single indexing at 0.3 % misidentification, what is the risk? How does double indexing change it?

> [!success]- Solution
> If a fraction $p$ of the tumour's reads come from other samples, an allele homozygous in another sample appears in the tumour at up to about $p$, here 0.3 %, in the same range as the 0.5 % variants sought: false positives, and real variants cannot be told from contamination.[^kircher] The realistic contribution of one sample is smaller, since misassigned reads come from the whole pool, but the worst case sets the detection floor. With an index in both adapters and unique pairs per sample, a read with one wrong index carries an invalid combination and is discarded; misassignment then requires both indexes to switch consistently, which double indexing was shown to overcome.[^kircher]

## Mastery checklist

- [ ] 1 Recognized: I can list the steps of a library preparation and the parts of a library molecule (adapters, indexes, insert).
- [ ] 2 Understood: I can explain what each step is for and which artifact it adds: size spread, adapter dimers, read-through, duplicates, GC bias, index misassignment, strand loss.
- [ ] 3 Practiced: I can compute read-through, pair overlap, expected duplicates and PCR composition bias, and simulate a toy library.
- [ ] 4 Applied: in [[10-genomic-pipeline]], I traced the duplication, adapter, insert-size and GC sections of a real QC report back to the library protocol.
- [ ] 5 Explained: I can explain why complexity rather than depth limits a library, how to choose cycles, indexing and read length for a design, and what can and cannot be corrected computationally.

## References

[^head]: [[Head 2014 - Library Construction for Next-Generation Sequencing - Overviews and Challenges]], *BioTechniques* 56(2):61-77 (fragmentation methods; end repair, A-tailing, adapter ligation; insert size and size selection; adapter dimers).
[^aird]: [[Aird 2011 - Analyzing and Minimizing PCR Amplification Bias in Illumina Sequencing Libraries]], *Genome Biology* 12(2):R18 (library PCR as the main source of base-composition bias; depletion above 65 % and below 12 % GC; slippage in poly(A) and AT repeats; remedies).
[^kircher]: [[Kircher 2012 - Double Indexing Overcomes Inaccuracies in Multiplex Sequencing on the Illumina Platform]], *Nucleic Acids Research* 40(1):e3 (about 0.3 % misidentification, mixed clusters, double indexing).
[^levin]: [[Levin 2010 - Comprehensive Comparative Analysis of Strand-Specific RNA Sequencing Methods]], *Nature Methods* 7(9):709-715.
[^buenrostro]: [[Buenrostro 2013 - Transposition of Native Chromatin for Fast and Sensitive Epigenomic Profiling]], *Nature Methods* 10(12):1213-1218 (Tn5 insertion of sequencing adaptors into accessible chromatin).
[^bentley]: [[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]], *Nature* 456(7218):53-59 (single molecules captured and amplified into clonal clusters).
[^nakamura]: [[Nakamura 2011 - Sequence-Specific Error Profile of Illumina Sequencers]], *Nucleic Acids Research* 39:e90.
