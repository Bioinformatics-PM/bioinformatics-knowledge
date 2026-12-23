---
aliases:
  - NGS
  - Massively Parallel Sequencing
  - Second-Generation Sequencing
  - Short-Read Sequencing
  - Illumina Sequencing
  - Séquençage de nouvelle génération
tags:
  - type/technique
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[DNA Sequencing]]"
  - "[[Sanger Sequencing]]"
  - "[[DNA Replication]]"
  - "[[Polymerase Chain Reaction]]"
  - "[[Sequencing Library Preparation]]"
  - "[[Fluorescence]]"
related:
  - "[[FASTQ Format]]"
  - "[[SAM Format]]"
  - "[[Sequencing Read]]"
  - "[[Base Calling]]"
  - "[[Phred Quality Score]]"
  - "[[Paired-End Read]]"
  - "[[Demultiplexing]]"
  - "[[Read Quality Control]]"
  - "[[Sequencing Coverage]]"
  - "[[Long-Read Sequencing]]"
  - "[[Whole-Genome Sequencing]]"
  - "[[RNA Sequencing]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Shendure 2008 - Next-Generation DNA Sequencing]]"
  - "[[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]]"
  - "[[Goodwin 2016 - Coming of Age - Ten Years of Next-Generation Sequencing Technologies]]"
  - "[[Nakamura 2011 - Sequence-Specific Error Profile of Illumina Sequencers]]"
  - "[[Cock 2010 - The Sanger FASTQ File Format]]"
  - "[[Galaxy Training Network - Training Material]]"
  - "[[NHGRI DNA Sequencing Costs]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
---

# Next-Generation Sequencing

> [!abstract]
> Next-generation sequencing reads a whole library of short DNA fragments at once: each fragment is copied into a cluster on a glass surface, and a polymerase adds one fluorescent, reversibly blocked nucleotide per cycle to every cluster while a camera records the colours.

## Purpose

It answers "what is the sequence of every molecule in this sample?" for millions of molecules in one run. Instead of one read per reaction ([[Sanger Sequencing]]), immobilized fragments are sequenced in parallel by cycles of enzymatic extension and imaging.[^shendure] Because reads are cheap and numerous, sequencing also becomes a **counting** device: how many reads come from a gene, a binding site or a variant allele ([[RNA Sequencing]], [[Whole-Genome Sequencing]]).

## Why it matters

- **It makes most of the data.** Short reads are cheaper and more accurate per base than long reads, which is why they dominate resequencing and counting assays.[^goodwin] They arrive as [[FASTQ Format]] files, are aligned into [[SAM Format]] files, and feed [[10-genomic-pipeline]].
- **The error model shapes the pipeline.** Errors are mostly substitutions, quality falls along the read,[^shendure] and some errors depend on the sequence context;[^nakamura] [[Read Quality Control]], [[Read Trimming]] and [[Base Quality Score Recalibration]] exist because of these properties.
- **Pairs carry geometry.** Two reads from the two ends of one fragment, at a roughly known distance, make mapping in repeats more reliable and reveal structural variants: the first human genome sequenced this way used paired reads to report about four hundred thousand structural variants.[^bentley]

## Principle

Three ideas, shared by the platforms of the "cyclic array" family and realized in the Illumina chemistry:[^shendure][^bentley]

1. **Clonal clusters.** Single library molecules ([[Sequencing Library Preparation]]) are captured on a flat surface (the flow cell) and amplified in place, so that each spot holds many copies of one fragment. A single dye molecule is too faint for standard imaging; a cluster of identical copies gives a measurable signal.[^shendure]
2. **One base per cycle.** A [[DNA Replication|DNA polymerase]] extends a primer on every cluster with nucleotides that carry a fluorescent dye ([[Fluorescence]]) and a removable block on the 3' end. The block stops extension after one base; the surface is imaged; dye and block are then cleaved, and the next cycle starts.[^bentley]
3. **Position replaces separation.** In [[Sanger Sequencing]] fragments are separated by size; here each cluster keeps its position on the surface, so the sequence of colours seen at one position over the cycles is one read.[^bentley][^shendure]

## Protocol overview

```mermaid
flowchart LR
    A["Library: fragments<br/>with adapters"] --> B["Flow cell: single molecules<br/>captured on the surface"]
    B --> C["In situ amplification<br/>into clonal clusters"]
    C --> D["Read 1: n cycles of<br/>add one base, image, cleave"]
    D --> E["Regenerate the other strand<br/>read 2 from the opposite end"]
    E --> F["Base calling and<br/>per-base qualities"]
    F --> G["FASTQ files<br/>R1 and R2"]
```

## Core (L2)

### A read is a series of images

Each cycle produces one image per dye channel. For each cluster, the base called at cycle $i$ is the channel with the brightest signal, and the confidence of that call becomes a per-base quality, written as a Phred score $Q = -10 \log_{10} p$, where $p$ is the estimated probability that the call is wrong ([[Base Calling]], [[Phred Quality Score]]).[^cock] Read length is the number of cycles, short by design: tens to a few hundred bases.[^shendure][^goodwin]

Because the block allows a single addition per cycle, a homopolymer such as `AAAA` takes four cycles, each read separately. Length errors in homopolymers are therefore rare, and the dominant error type is substitution.[^shendure]

### Why quality falls along the read: phasing

The strands of one cluster should advance in lockstep, but in each cycle a few fail to extend (they **lag**) and a few extend twice, when a block is missing (they **lead**). Lagging and leading strands emit the colour of the previous or next base, so the cluster's signal becomes a mixture of neighbouring positions and the correct colour fades relative to the others.[^shendure] If a fraction $p$ lags and $q$ leads at each cycle, the fraction still in phase after $n$ cycles is $(1 - p - q)^n$ (Mathematical representation): small rates add up over 150 cycles. Some sequence contexts slow extension and favour this dephasing, which produces errors that recur at the same motifs in many reads.[^nakamura] Per-position quality plots in [[Read Quality Control]] show the result: high quality early in the read, decreasing toward its 3' end.

### Paired-end reads

After read 1, the cluster's strands are regenerated and a second read is primed from the other end of the same fragment, on the opposite strand.[^bentley] Each fragment then yields two reads that point toward each other, separated by an unread gap or overlapping, depending on the insert size (the length of the fragment between the adapters).

![[paired-end-read-geometry.svg]]

The two reads of each pair are written to two FASTQ files with the records in the same order (often named R1 and R2), in the Phred+33 encoding used by Illumina pipelines since version 1.8.[^gtn][^cock] Mappers use the expected orientation and distance to place a pair even when one read falls in a repeat, and pairs mapped too far apart, too close or in the wrong orientation point to structural variants ([[Paired-End Read]], [[SAM Format]] flags and `TLEN`). Bentley and colleagues resequenced a human genome at more than 30-fold average depth from paired 35-base reads.[^bentley]

## Advanced (L3)

- **Two-colour chemistry and patterned flow cells.** Later Illumina instruments read four bases with two dyes (one base carries both, two carry one each, one carries none and is called from the absence of signal, G), and grow clusters in nanowells at fixed positions instead of random spots.[^goodwin] A consequence of a dark base: a cluster whose signal dies is read as a run of G (Exercise 3).
- **Base calling is unmixing.** The signal of one cluster at one cycle mixes two things: the dye emission spectra overlap, so each channel sees part of the other dyes ([[Fluorescence]]), and phasing mixes neighbouring cycles. A base caller has to undo both mixings before choosing a base, then turn its uncertainty into a quality ([[Base Calling]]). These qualities are model estimates, not measured error rates, and can be recalibrated against known data ([[Base Quality Score Recalibration]]).
- **Systematic errors do not average out.** Errors triggered by sequence context (GGC motifs, inverted repeats on the Genome Analyzer) recur in many reads covering the same position, and they contribute to coverage variability and bias in RNA-seq and ChIP-seq.[^nakamura] Extra depth reduces random error, not this one: variant callers look at strand balance and context for that reason ([[Variant Calling]]).

## Data produced

- **Reads:** one FASTQ record per read (title, bases, `+`, qualities), two files per sample for paired-end runs.[^cock][^gtn] Bases are `A`, `C`, `G`, `T` or `N` (no call).
- **Error profile:** mostly substitutions, increasing toward the 3' end;[^shendure] context-dependent errors;[^nakamura] artifacts from amplification, such as duplicates and GC bias, inherited from the library ([[Sequencing Library Preparation]], [[Duplicate Read]]).
- **Size:** a 30-fold human genome is $30 \times 3.055 \times 10^9 \approx 9.2 \times 10^{10}$ bases;[^nurk] with one sequence and one quality character per base, the uncompressed FASTQ is about 180 GB before headers, which is why reads are stored compressed and mapped reads as BAM ([[SAM Format]]).

## Analysis

Reads go to [[Demultiplexing]] (one set of files per sample), [[Read Quality Control]] and [[Read Trimming]] (adapters, low-quality 3' ends), then [[Read Mapping]] onto a reference, [[Duplicate Read]] marking, [[Sequencing Coverage]] checks and [[Variant Calling]], or quantification for counting assays ([[Transcript Quantification]]). The NGS-specific statistics (Phred, insert size, coverage) are developed in [[NGS Data Analysis]].

## Mathematical representation

- **Read pair.** A fragment insert $t \in \{A, C, G, T\}^I$ of size $I$ gives read 1 $r_1 = t_1 \dots t_{L_1}$ and read 2 $r_2 = \mathrm{rc}(t)_1 \dots \mathrm{rc}(t)_{L_2}$, with $\mathrm{rc}$ the [[Reverse Complement]]. Each base $j$ carries a quality $Q_j$ and an error probability $p_j = 10^{-Q_j/10}$.[^cock]
- **Pair geometry.** The inner distance is $d = I - L_1 - L_2$; if $d < 0$ the reads overlap by $-d$ bases and can be merged into one longer read.
- **Phasing model.** At each cycle a strand of the cluster adds 0 bases (probability $p$), 1 base ($1 - p - q$) or 2 bases ($q$). Let $\pi_n(k)$ be the fraction of strands with $k$ bases added after $n$ cycles and $e(b) \in \mathbb{R}^4$ the dye vector of base $b$ (one-hot in a four-colour system). The expected signal at cycle $n$ is
$$s_n = \sum_{k} \pi_{n-1}(k)\big[(1-p-q)\,e(t_{k+1}) + q\,e(t_{k+2})\big],$$
the call is $\arg\max_b s_n(b)$, and the fraction of strands that never lagged nor led is $(1 - p - q)^n$ (a lower bound on $\pi_n(n)$, which also counts strands whose lags and leads cancelled).
  > [!tip] In plain words
  > The strands of a cluster do not all advance in step. Group them by how far they have gone, weight each group by its share, and add up the colors they emit. Strands behind or ahead can mix wrong colors into the signal.
- **Yield and depth.** $C$ read pairs of lengths $L_1, L_2$ give $Y = C(L_1 + L_2)$ bases; on a genome of $G$ bp the mean depth is $c = Y/G$ ([[Sequencing Coverage]]).

## Computational representation

A toy simulation of one cluster: invented template, phasing rates and noise. It implements the model above and calls each cycle from the brightest channel, with a "purity" score (brightest over brightest plus second) standing in for a quality.

```python
import random

BASES = "ACGT"


def cluster_intensities(template, cycles, p_lag, q_lead, noise, rng):
    """Toy four-channel intensities (A, C, G, T), one row per cycle, for one cluster.

    Each cycle a strand adds one base (probability 1 - p - q), none (lag, p)
    or two (lead, q); the dye imaged is that of the last base added."""
    frac = {0: 1.0}                                  # bases added -> fraction of strands
    rows = []
    for _ in range(cycles):
        signal, new = [0.0] * 4, {}
        for k, f in frac.items():
            for step, w in ((0, p_lag), (1, 1 - p_lag - q_lead), (2, q_lead)):
                new[k + step] = new.get(k + step, 0.0) + f * w
                if step:
                    signal[BASES.index(template[k + step - 1])] += f * w
        frac = new
        rows.append([s + rng.gauss(0, noise) for s in signal])
    return rows


def call_bases(rows):
    """Brightest channel wins; purity = brightest / (brightest + second)."""
    calls, purity = [], []
    for r in rows:
        top, second = sorted(r, reverse=True)[:2]
        calls.append(BASES[r.index(top)])
        purity.append(top / (top + second))
    return "".join(calls), purity


rng = random.Random(7)
template = "".join(rng.choice(BASES) for _ in range(400))   # invented insert
for p in (0.002, 0.006):
    read, purity = call_bases(cluster_intensities(template, 150, p, p, 0.03, rng))
    errors = [i + 1 for i in range(150) if read[i] != template[i]]
    print(f"p = q = {p}: in phase at cycle 150: {(1 - 2 * p) ** 150:.2f}, "
          f"mean purity 1-50: {sum(purity[:50]) / 50:.2f}, 101-150: {sum(purity[100:]) / 50:.2f}, "
          f"errors at cycles {errors}")
```

```text
p = q = 0.002: in phase at cycle 150: 0.55, mean purity 1-50: 0.94, 101-150: 0.79, errors at cycles []
p = q = 0.006: in phase at cycle 150: 0.16, mean purity 1-50: 0.86, 101-150: 0.67, errors at cycles [90, 109, 114, 131, 136, 138, 141, 145, 147]
```

Tripling the phasing rates leaves the first 89 calls correct but puts every error in the last third of the read: the shape of a real per-position quality plot. The geometry of a pair is string slicing on the insert:

```python
COMPLEMENT = str.maketrans("ACGT", "TGCA")


def reverse_complement(seq):
    return seq.translate(COMPLEMENT)[::-1]


def read_pair(insert, length):
    """Read 1 starts at one end of the insert, read 2 at the other end, on the opposite strand."""
    return insert[:length], reverse_complement(insert)[:length]


def pair_geometry(insert_size, len1, len2):
    """Overlap of the two reads (> 0) or unread gap between them (inner distance)."""
    d = insert_size - len1 - len2
    return f"inner distance {d}" if d >= 0 else f"overlap {-d}"


insert = "ATGGCGTACGTTAGCCGATCAAGTCCATGA"          # invented 30 bp insert
r1, r2 = read_pair(insert, 20)
print(r1, r2, pair_geometry(len(insert), 20, 20))
print(reverse_complement(r2) == insert[-20:], r1[10:] == reverse_complement(r2)[:10])
for size in (250, 300, 500):
    print(size, pair_geometry(size, 150, 150))
```

```text
ATGGCGTACGTTAGCCGATC TCATGGACTTGATCGGCTAA overlap 10
True True
250 overlap 50
300 inner distance 0
500 inner distance 200
```

Read 2 is not the reverse complement of read 1: it is the reverse complement of the *other end* of the insert, and the two share sequence only where they overlap (`r1[10:]`).

## Worked example

> [!example] Calling five cycles of one cluster
> Invented, background-corrected intensities of one cluster in the four channels:
>
> | Cycle | A | C | G | T | Call | Purity |
> |---:|---:|---:|---:|---:|:---:|---:|
> | 1 | 0.95 | 0.02 | 0.03 | 0.01 | A | 0.97 |
> | 2 | 0.05 | 0.03 | 0.04 | 0.90 | T | 0.95 |
> | 3 | 0.08 | 0.80 | 0.10 | 0.03 | C | 0.89 |
> | 4 | 0.12 | 0.05 | 0.70 | 0.15 | G | 0.82 |
> | 5 | 0.20 | 0.38 | 0.30 | 0.10 | C | 0.56 |
>
> 1. **Call:** the brightest channel each cycle gives `ATCGC`.
> 2. **Purity:** cycle 3, $0.80/(0.80 + 0.10) = 0.89$; cycle 5, $0.38/(0.38 + 0.30) = 0.56$, barely above the 0.5 of a coin toss between C and G.
> 3. **Diagnosis:** in cycle 4 the leftover signal is in T (the previous base, lagging strands) and A; in cycle 5 the G of cycle 4 is still bright. This is phasing: the cluster's strands are spread over several positions.
> 4. **Consequence:** the base caller should give cycle 5 a low quality. With a calibrated $Q = 10$ the call is wrong with probability 0.1; trimming or a variant caller will then discount it ([[Phred Quality Score]]).

## Limitations and biases

> [!warning] What short reads cannot do well
> - **Repeats longer than the reads** (or than the insert, for pairs) cannot be placed or assembled uniquely: the domain of [[Long-Read Sequencing]].[^goodwin]
> - **Amplification bias:** clusters and most libraries are made by amplification, so duplicates and GC-dependent coverage come with the data ([[Sequencing Library Preparation]], [[Duplicate Read]]).
> - **Quality decay and context errors:** phasing limits read length;[^shendure] context-specific errors bias coverage and can mimic variants.[^nakamura]

## Common misconceptions

> [!warning] "A Phred quality is the measured error rate of that base"
> It is the base caller's *estimate* of the error probability.[^cock] It can be systematically off for some cycles or contexts, which is why qualities are checked and recalibrated ([[Base Quality Score Recalibration]]).

> [!warning] "Read 2 is the reverse complement of read 1"
> Read 2 starts at the other end of the fragment, on the other strand.[^bentley] It overlaps the reverse complement of read 1 only when the insert is shorter than the two reads together (Computational representation).

> [!warning] "Doubling the depth halves every error"
> Random errors average out with depth; errors triggered by the sequence context recur in many reads at the same position and do not.[^nakamura]

## History and variants

- **2005-2008, cyclic array platforms.** Several commercial systems (pyrosequencing by Roche/454, reversible terminators by Illumina/Solexa, ligation by ABI SOLiD) shared the principle of sequencing amplified, immobilized fragments in cycles, and differed in chemistry, read length and error type.[^shendure]
- **2008, a human genome from short reads.** Bentley and colleagues described the reversible terminator chemistry and resequenced a Yoruba male genome at more than 30-fold depth of paired 35-base reads, finding about four million SNPs.[^bentley]
- **2016, maturity.** Short-read sequencing by synthesis became the dominant low-cost, high-accuracy technology, with two-colour chemistry and patterned flow cells; long-read single-molecule technologies became its complement.[^goodwin] Meanwhile the cost per base fell sharply from around 2008 ([[Sequencing Cost Trend]]).[^nhgri]

## Exercises

> [!question] Exercise 1 (L2)
> Pyrosequencing (Roche/454) adds unblocked natural nucleotides one type at a time and measures the light released. Predict what happens on the template `AAAAAAG`, and explain why its dominant errors are insertions and deletions in homopolymers, while reversible-terminator reads are dominated by substitutions.

> [!success]- Solution
> With no block, the polymerase adds all six A in the same flow; the light is about six times that of one A, and distinguishing 6 from 5 or 7 from an intensity is unreliable, so homopolymer lengths are miscounted: insertions and deletions.[^shendure] A reversible terminator allows one base per cycle, so `AAAAAA` takes six cycles, each a separate call; errors become wrong colours, that is, substitutions.

> [!question] Exercise 2 (L2)
> A library is sequenced 2 × 150. For inserts of 250, 300 and 500 bp, give the overlap or inner distance. Which pairs could be merged into a single read? Below which insert size does each read run past the insert into the adapter?

> [!success]- Solution
> $d = I - 300$: overlap 50 bp (250), $d = 0$ (300), inner distance 200 bp (500), as the second code block prints. Only the 250 bp pairs overlap and can be merged into one 250 bp sequence. A read passes the end of the insert when $I < 150$: its last $150 - I$ bases are adapter, to be removed before mapping ([[Read Trimming]]).

> [!question] Exercise 3 (L2)
> On a two-colour instrument, suppose A appears in both channels, C in red only, T in green only and G in neither.[^goodwin] Decode the cycles (red, green) = (on, on), (off, on), (on, off), (off, off), (off, off). Then predict what a cluster whose signal has died reads as, and what pattern this leaves at the end of short-insert reads.

> [!success]- Solution
> `ATCGG`. A cluster with no signal looks like (off, off) in every cycle, so it is called `GGGG...`. On two-colour data, a run of G where the signal fades (typically toward read ends) is suspect and is trimmed rather than trusted ([[Read Trimming]]): absence of signal is not evidence of G.

> [!question] Exercise 4 (L3)
> Bentley and colleagues reached more than 30-fold depth of a human genome with paired 35-base reads.[^bentley] Taking $G = 3.055 \times 10^9$ bp,[^nurk] how many read pairs is that at least? How many pairs of 2 × 150 reads give the same depth?

> [!success]- Solution
> $C = cG/(L_1 + L_2) = 30 \times 3.055 \times 10^9 / 70 \approx 1.31 \times 10^9$ pairs; with 2 × 150, $30 \times 3.055 \times 10^9 / 300 \approx 3.06 \times 10^8$ pairs. Longer reads cut the number of clusters needed fourfold, and also place more reads uniquely in repeats.

> [!question] Exercise 5 (L3, Python)
> In the phasing model, how many cycles keep at least 50 % (then 80 %) of a cluster's strands in phase when $p + q = 0.002$, $0.004$ and $0.01$? Derive the formula first.

> [!success]- Solution
> $(1 - p - q)^n \ge f \iff n \le \ln f / \ln(1 - p - q)$ (the logarithm of a number below 1 is negative, which flips the inequality).
> ```python
> import math
>
>
> def max_cycles(p_plus_q, keep=0.5):
>     """Largest n with (1 - p - q)^n >= keep."""
>     return math.floor(math.log(keep) / math.log(1 - p_plus_q))
>
>
> for r in (0.002, 0.004, 0.01):
>     print(r, max_cycles(r), max_cycles(r, 0.8))
> ```
> Output: `0.002 346 111`, `0.004 172 55`, `0.01 68 22`. Read length is limited by per-cycle chemistry efficiency: halving the out-of-phase rate roughly doubles the usable read length, since $\ln(1 - x) \approx -x$ for small $x$.

## Mastery checklist

- [ ] 1 Recognized: I can say what NGS produces (millions of short reads with per-base qualities) and how it differs from Sanger sequencing.
- [ ] 2 Understood: I can explain clusters, reversible terminators, phasing and the paired-end layout step by step.
- [ ] 3 Practiced: I can decode intensities into calls, compute pair geometry, yield and depth, and simulate phasing in Python.
- [ ] 4 Applied: I processed real paired FASTQ files from a public run in [[10-genomic-pipeline]] and related their quality profile and insert sizes to the chemistry.
- [ ] 5 Explained: I can explain which errors and biases come from the instrument, which from the library, and when long reads should replace short reads.

## References

[^shendure]: [[Shendure 2008 - Next-Generation DNA Sequencing]], *Nature Biotechnology* 26(10):1135-1145 (cyclic array sequencing of amplified, immobilized fragments; platforms of 2008; error types; dephasing; new bottlenecks).
[^bentley]: [[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]], *Nature* 456:53-59 (clusters, reversible terminators, paired 35-base reads, >30x human genome, SNPs and structural variants).
[^goodwin]: [[Goodwin 2016 - Coming of Age - Ten Years of Next-Generation Sequencing Technologies]], *Nature Reviews Genetics* 17:333-351 (short versus long reads, Illumina platforms, two-colour chemistry, patterned flow cells).
[^nakamura]: [[Nakamura 2011 - Sequence-Specific Error Profile of Illumina Sequencers]], *Nucleic Acids Research* 39:e90.
[^cock]: [[Cock 2010 - The Sanger FASTQ File Format]], *Nucleic Acids Research* 38(6):1767-1771 (record layout, Phred quality as estimated error probability, offsets).
[^gtn]: [[Galaxy Training Network - Training Material]], topic "Sequence analysis", tutorial "Quality Control" (FASTQ reads, Illumina 1.8+ Phred+33, paired-end data as two files).
[^nhgri]: [[NHGRI DNA Sequencing Costs]], cost per megabase and per genome since 2001.
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], *Science* (T2T-CHM13, about 3.055 Gb).
