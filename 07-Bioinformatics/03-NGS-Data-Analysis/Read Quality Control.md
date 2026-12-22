---
aliases:
  - Read QC
  - Sequencing Quality Control
  - FastQC Report
  - MultiQC Report
  - Contrôle qualité des reads
tags:
  - type/technique
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Sequencing Read]]"
  - "[[FASTQ Format]]"
  - "[[Phred Quality Score]]"
  - "[[Sequencing Library Preparation]]"
  - "[[Box Plot]]"
  - "[[GC Content]]"
related:
  - "[[Read Trimming]]"
  - "[[Duplicate Read]]"
  - "[[Library Complexity]]"
  - "[[Paired-End Read]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Galaxy Training Network - Training Material]]"
  - "[[Ewels 2016 - MultiQC - Summarize Analysis Results for Multiple Tools and Samples in a Single Report]]"
  - "[[Aird 2011 - Analyzing and Minimizing PCR Amplification Bias in Illumina Sequencing Libraries]]"
  - "[[Head 2014 - Library Construction for Next-Generation Sequencing - Overviews and Challenges]]"
  - "[[Nakamura 2011 - Sequence-Specific Error Profile of Illumina Sequencers]]"
  - "[[Kircher 2012 - Double Indexing Overcomes Inaccuracies in Multiplex Sequencing on the Illumina Platform]]"
---

# Read Quality Control

> [!abstract]
> Read quality control summarizes millions of raw reads into a handful of distributions (quality per position, GC per read, duplication, adapter content, overrepresented sequences), compares them with what a good library should look like, and turns each departure into a decision: trim, filter, investigate, or accept.

## Purpose

Is this sequencing run usable, and what must be done to the reads before mapping? Quality control answers it before any biological interpretation, with summary statistics computed over all reads of a sample (FastQC) and compared across samples (MultiQC).[^gtn][^ewels] It looks at two sources of problems: the instrument (quality decay, systematic miscalls) and the library (adapters, duplicates, composition bias, contamination), which together make the reads ([[Base Calling]], [[Sequencing Library Preparation]]).

## Why it matters

- **Cheap now, expensive later.** A contaminated or adapter-rich sample found at QC costs a trimming step; found after variant calling, it costs the analysis.
- **It decides the preprocessing.** Adapter content and 3' quality decide [[Read Trimming]]; duplication decides how to treat [[Duplicate Read|duplicates]] after mapping; a second GC peak sends you looking for a contaminant.[^gtn]
- **It catches the odd sample out.** A cross-sample report shows batch effects and outlier samples that each per-sample report hides.[^ewels]

## Principle

Each module of a QC report is a statistic whose expected shape follows from how reads are made. For a random, diverse DNA library sequenced by synthesis:

- quality is high and falls slowly toward the 3' end, because of dephasing ([[Next-Generation Sequencing#Why quality falls along the read: phasing]]);
- base composition is the same at every position, since fragment starts are random;
- the GC content per read is a single hump centred on the genome's GC content (binomial for reads of length $L$, widened by regional variation);
- few reads are identical, and none contains adapter unless the insert is shorter than the read.

A departure from the expected shape is a question, not a verdict: an amplicon library breaks the composition rule by design, an RNA-seq library breaks the duplication rule through highly expressed genes. The report's flags are heuristics to interpret with the protocol in hand.

## Protocol overview

```mermaid
flowchart LR
    F["raw FASTQ<br/>(per sample, R1 and R2)"] --> Q["per-sample report<br/>(FastQC)"]
    Q --> M["cross-sample report<br/>(MultiQC)"]
    M --> D{"departures from<br/>expected shapes?"}
    D -- adapters, 3' quality --> T["trim and filter<br/>(Read Trimming)"]
    D -- second GC peak,<br/>overrepresented --> C["identify contaminant<br/>or dimer, remove"]
    D -- high duplication --> P["keep reads; mark duplicates<br/>after mapping"]
    D -- none --> A["map reads"]
    T & C --> R["re-run QC on trimmed reads"]
    R --> A
```

## Core (L2)

### Reading the report, module by module

The Galaxy quality-control tutorial walks through the first four modules below with FastQC, and its detection of known adapters;[^gtn] the other rows are statistics defined in Mathematical representation.

| Module | What it shows | Common causes of a departure | Typical decision |
|---|---|---|---|
| Per-base sequence quality | distribution of $Q$ at each position, as box plots[^gtn] | 3' decay (dephasing), a bad cycle, a failing run | trim low-quality 3' ends; whole run bad: ask the facility |
| Per-sequence quality scores | distribution of mean $Q$ per read[^gtn] | a subset of uniformly poor reads | filter reads (by expected errors, [[FASTQ Format#Advanced (L3)]]) |
| Per-base sequence content | % A, C, G, T at each position[^gtn] | non-random starts (primers, biased fragmentation or priming), adapter at read ends | usually none; do not trim starts blindly |
| Per-sequence GC content | distribution of GC % per read, against a single-hump expectation[^gtn] | contamination, adapter dimers (extra peak); PCR bias against GC-rich or AT-rich fragments (narrowed or shifted)[^aird] | identify the extra population; review the library protocol |
| Per-base N content | % of no-calls per position | an instrument problem at some cycles | trim or filter those positions |
| Sequence duplication levels | how often identical sequences recur | PCR duplicates, low library complexity, highly expressed genes, very high depth on a small genome | no action on FASTQ; mark duplicates after mapping ([[Duplicate Read]], [[Library Complexity]]) |
| Overrepresented sequences | sequences above a small fraction of all reads | adapter dimers, primers, rRNA, a contaminant | identify (search a database), then remove |
| Adapter content | reads containing known adapter sequence,[^gtn] as a cumulative curve along the read | inserts shorter than the reads, adapter dimers[^head] | adapter trimming ([[Read Trimming]]) |

![[per-position-base-quality-boxplot.svg]]

The per-base quality module draws one box per position; its conventions (box from the 25th to the 75th percentile, whiskers at the 10th and 90th) are explained in [[Box Plot]].[^gtn] Look at the lower whisker and the lower quartile, not only the median: trimming acts on the bases in the tail, with thresholds set on the Phred scale (Q20 is a 1 % error, [[Phred Quality Score]], [[Read Trimming]]).

A cross-sample report collects the outputs of QC tools, aligners and other processing tools from all samples into one HTML page.[^ewels] Read it before the per-sample reports: a metric that is normal in absolute terms but far from the other samples (duplication, GC, read count) is the first sign of a failed library or a sample swap, and a group of samples shifted together is a batch effect.[^ewels]

## Data produced

- One report per sample, computed from all its reads, and one cross-sample HTML report.[^gtn][^ewels] No new reads: QC only measures. Trimming produces new FASTQ files, which are checked again.
- The numbers to record per sample: read count, % bases ≥ Q30 or median quality at the last cycles, GC mean, duplication rate, % reads with adapter, top overrepresented sequences.

## Analysis

The decisions of the table, in order: (1) check the read count and the encoding ([[FASTQ Format]]); (2) adapters and 3' quality → trim, then re-run QC; (3) extra GC peak or overrepresented sequences → identify before deciding (a contaminant is removed, adapter dimers are trimmed away, rRNA in RNA-seq is a library-quality issue); (4) duplication → interpret with the depth, the genome size and the assay (Advanced), and handle after mapping; (5) compare across samples and investigate outliers. Post-mapping metrics (mapping rate, insert size, coverage) continue the same logic ([[Read Mapping]], [[Paired-End Read]], [[Sequencing Coverage]]).

## Mathematical representation

- **Per-position quality.** For reads $r = 1..N$ and positions $i = 1..L$, the module summarizes the multiset $\{Q_{r,i}\}_r$ at each $i$ by its median and quartiles ([[Quantile]]).
- **Per-read GC.** $g_r = (\#G + \#C)/L$. If all reads came from one source of GC fraction $p$, the GC count of a read is $\mathrm{Binomial}(L, p)$ at best (wider in a real genome, whose GC varies by region), so the expected number of reads with GC count $\ge c$ is $N \sum_{k \ge c} \binom{L}{k} p^k (1 - p)^{L - k}$ ([[Binomial Distribution]]). A large excess in one tail points to a second population.
- **Duplication.** With $D$ distinct sequences among $N$ reads, the duplicate fraction is $1 - D/N$. If $N$ reads start uniformly at $K$ possible (position, strand) pairs, the expected number of distinct starts is $K(1 - e^{-N/K})$ ([[Poisson Distribution]]), so duplicates appear **by chance** when $N$ approaches $K$.
- **Adapter content.** A read of length $L$ from an insert of size $I < L$ contains adapter from position $I + 1$. The adapter-content curve $A(i)$, the fraction of reads with adapter starting at or before position $i$, is therefore the cumulative distribution of insert sizes, $A(i) = P(I < i)$, plus the adapter dimers ($I = 0$) at $i = 1$ ([[Sequencing Library Preparation]]).
- **Overrepresentation.** A sequence $s$ is flagged when its count $c_s$ exceeds a fraction $\tau$ of all reads, $c_s / N > \tau$.

## Computational representation

The core statistics of a QC report, computed by hand on an invented FASTQ built with known defects: quality decay after position 25, 8 % reads from a GC-rich contaminant, 6 % short inserts, 1 % adapter dimers and 12 % duplicate copies. Nothing here is a real FastQC output; the numbers are computed from the toy reads.

```python
import math
import random
import statistics
from collections import Counter

ADAPTER = "GGGCCCAAATTTGGGCCCAA"           # invented adapter (same toy as in Sequencing Read)
L = 50


def make_toy_fastq(n, rng):
    """Invented run: 50-bp reads from a 40 % GC genome, quality falling to the 3' end,
    8 % reads from a 65 % GC contaminant, 6 % short inserts, 1 % adapter dimers, 12 % PCR copies."""
    genome = "".join(rng.choices("ACGT", weights=[3, 2, 2, 3], k=2_000_000))
    contaminant = "".join(rng.choices("ACGT", weights=[35, 65, 65, 35], k=5_000))
    records = []
    while len(records) < n:
        if records and rng.random() < 0.12:
            records.append(rng.choice(records))                        # duplicate of an earlier read
            continue
        source = contaminant if rng.random() < 0.08 else genome
        u = rng.random()
        insert = 0 if u < 0.01 else rng.randint(20, 45) if u < 0.07 else rng.randint(200, 400)
        start = rng.randrange(len(source) - insert)
        seq = (source[start:start + insert] + ADAPTER * 3)[:L]
        qual = "".join(chr(33 + max(2, min(40, round(rng.gauss(38 - 0.25 * max(0, i - 25) ** 1.3, 3)))))
                       for i in range(L))
        records.append((f"r{len(records)}", seq, qual))
    return [f"@{t}\n{s}\n+\n{q}" for t, s, q in records]


rng = random.Random(6)
fastq = "\n".join(make_toy_fastq(5_000, rng)).split("\n")
reads = [(fastq[i + 1], fastq[i + 3]) for i in range(0, len(fastq), 4)]    # (sequence, quality)
print(len(reads), "reads")

# 1. Per-base quality: median and lower quartile per position.
for pos in (1, 10, 25, 35, 40, 45, 50):
    qs = sorted(ord(q[pos - 1]) - 33 for _, q in reads)
    print(f"pos {pos:>2}: median Q{statistics.median(qs):.0f}, lower quartile Q{qs[len(qs) // 4]}")

# 2. Per-read GC content: histogram in 10 % bins.
gc = [round(100 * (s.count("G") + s.count("C")) / L) for s, _ in reads]
hist = Counter(10 * (g // 10) for g in gc)
print("GC %:", {b: hist[b] for b in sorted(hist)})
p_gc = statistics.mean(gc) / 100
expected = len(reads) * sum(math.comb(L, k) * p_gc ** k * (1 - p_gc) ** (L - k) for k in range(30, L + 1))
print(f"mean GC {p_gc:.1%}; reads with GC >= 60 %: observed {sum(g >= 60 for g in gc)}, "
      f"expected {expected:.0f} if all reads came from one {p_gc:.1%} GC source")

# 3. Duplication: share of reads whose exact sequence occurs more than once.
counts = Counter(s for s, _ in reads)
dup = sum(c for c in counts.values() if c > 1) / len(reads)
distinct = len(counts) / len(reads)
print(f"reads in duplicated sequences {dup:.1%}, distinct sequences {distinct:.1%}")

# 4. Adapter content: % of reads where the first 12 adapter bases start at or before each position.
probe = ADAPTER[:12]
first_hit = [s.find(probe) for s, _ in reads]
for pos in (1, 20, 30, 39):
    share = sum(0 <= h < pos for h in first_hit) / len(reads)
    print(f"adapter by position {pos}: {share:.1%}")

# 5. Overrepresented sequences: any read sequence above 0.1 % of all reads.
top = [(s, c) for s, c in counts.most_common(3) if c / len(reads) > 0.001]
print(top)
```

```text
5000 reads
pos  1: median Q38, lower quartile Q36
pos 10: median Q38, lower quartile Q36
pos 25: median Q38, lower quartile Q36
pos 35: median Q34, lower quartile Q32
pos 40: median Q30, lower quartile Q28
pos 45: median Q26, lower quartile Q24
pos 50: median Q22, lower quartile Q20
GC %: {10: 7, 20: 231, 30: 1712, 40: 2035, 50: 646, 60: 280, 70: 83, 80: 6}
mean GC 42.5%; reads with GC >= 60 %: observed 369, expected 48 if all reads came from one 42.5% GC source
reads in duplicated sequences 23.0%, distinct sequences 86.8%
adapter by position 1: 1.0%
adapter by position 20: 1.0%
adapter by position 30: 3.4%
adapter by position 39: 5.3%
[('GGGCCCAAATTTGGGCCCAAGGGCCCAAATTTGGGCCCAAGGGCCCAAAT', 52), ('ACCTTTTCTCTCTCATTCGAGTATAATTAATTCCTCAGGGTGATTGGAAC', 8), ('GTCCGCTCTCCACCTTCCGGAACCCAAGGAAAGTTTAATTTACTAACATC', 7)]
```

Every defect built into the toy is visible: quality decay from position 35, a GC tail eight times larger than one source allows, 13 % of reads that are copies, adapter from position 1 (the dimers) and then from position 21 onward (the short inserts), and the dimer as the top overrepresented sequence. The 12-base probe cannot detect adapters starting after position 39: the last bases of the curve are blind to short adapter fragments, which trimming tools handle with partial matches ([[Read Trimming]]).

## Worked example

> [!example] From the toy report to decisions
> 1. **Read count and encoding**: 5,000 reads of 50 bases, Phred+33 (characters below `;` present, [[FASTQ Format]]).
> 2. **Per-base quality**: medians stay at Q38 to position 25, then fall to Q22 at position 50, lower quartile Q20. Decision: quality-trim the 3' ends (a Q20 threshold would cut a minority of reads by a few bases), keep the reads.
> 3. **Adapter content**: 1 % of reads are adapter from position 1, a pure adapter sequence that is also the top overrepresented sequence (52 copies, 1.0 %): adapter dimers.[^head] Another 4.3 % gain adapter between positions 21 and 39: inserts shorter than 50 bp. Decision: adapter-trim, discard reads left too short, re-run QC.
> 4. **GC**: 369 reads at ≥ 60 % GC against 48 expected from one source. 52 of them are the dimers (the toy adapter is 60 % GC); the other 317 form a GC-rich population. Decision: extract them and search a sequence database to identify the contaminant before mapping.
> 5. **Duplication**: 86.8 % distinct sequences. At 5,000 reads on a 2-Mb toy genome, chance duplicates are negligible (Advanced), so the copies point to amplification. Decision: no action on FASTQ; mark duplicates after mapping and note low complexity if the rate grows with depth.

## Limitations and biases

> [!warning] What a QC report cannot tell
> - **Flags assume a random DNA library.** Amplicon, RNA-seq or other targeted libraries fail composition or duplication modules by design; read the module, not the colour.
> - **Exact-sequence duplication is not molecule duplication.** Identical sequences can be two molecules (expected at high depth on a small genome, or for a highly expressed transcript), and copies of one molecule can differ by sequencing errors. Duplicates are better defined after mapping, by coordinates, or with molecule tags ([[Duplicate Read]], [[Unique Molecular Identifier]]).
> - **Quality is the base caller's estimate.** A report of high $Q$ does not prove calibrated qualities, nor the absence of context-specific errors ([[Phred Quality Score]]).[^nakamura]
> - **A clean report does not prove the right sample.** Reads misassigned between pooled samples look perfectly normal ([[Demultiplexing]]).[^kircher]
> - **Composition bias may be invisible here.** GC bias from PCR depletes GC-rich fragments;[^aird] the per-read GC curve may look narrow but plausible, and the bias only shows as coverage against GC after mapping ([[Sequencing Coverage]]).

## Common misconceptions

> [!warning] "Every red flag must be fixed"
> A fail in per-base sequence content for an amplicon library or in duplication for RNA-seq is the expected shape of that assay. "Fixing" it (trimming read starts, removing duplicates from FASTQ) destroys information.

> [!warning] "High duplication means PCR problems"
> At high depth on a small genome, reads coincide by chance: with $10^7$ single-end reads on a 5-Mb genome, about 37 % of reads repeat a start position although every molecule is distinct (Exercise 3).

> [!warning] "Trim everything below Q30"
> Aggressive trimming shortens reads, which lowers mapping specificity and can bias coverage; base qualities are carried into mapping and variant calling ([[Phred Quality Score]]). Trim adapters always, and low-quality ends moderately ([[Read Trimming]]).

## History and variants

- **Per-sample reports**: FastQC is the per-sample tool of the Galaxy quality-control tutorial; for long reads, which raise other questions (length distribution, N50, quality per read rather than per position, [[Sequencing Read#Length]]), the tutorial uses NanoPlot and PycoQC.[^gtn]
- **Cross-sample reports (2016)**: MultiQC aggregates the logs of many tools and samples into one report, with 22 supported tools at publication.[^ewels]
- **Beyond the reads**: post-mapping QC (mapping rate, insert size, duplication by coordinates, coverage uniformity) extends the same idea once a reference is available ([[Read Mapping]], [[Sequencing Coverage]]).

## Advanced (L3)

- **Natural duplication.** Under uniform sampling of $N$ read starts among $K$ positions-and-strands, the expected duplicate fraction is $1 - \frac{K}{N}(1 - e^{-N/K})$: about $N / 2K$ when $N \ll K$, and $1 - 1/e = 0.37$ when $N = K$. A duplication module therefore cannot separate PCR duplicates from chance coincidences without the depth and the genome size; for paired reads, whose identity uses both ends, chance coincidences are far rarer. Library complexity models start from this ([[Library Complexity]]).
- **Composition as a mixture.** The per-read GC distribution of a contaminated sample is a mixture of two humps; fitting a two-component binomial mixture estimates the contaminant fraction (8 % in the toy), and the reads of the second component can be extracted for identification.
- **QC across samples is outlier detection.** With metrics for many samples, robust standardization (median and median absolute deviation) flags the sample that differs from the others, a basic form of the batch-effect and outlier checks that cross-sample reports aim at (Exercise 4).[^ewels]

## Exercises

> [!question] Exercise 1 (L2)
> The toy adapter curve is 1.0 % at position 1, still 1.0 % at position 20, then 3.4 % at 30 and 5.3 % at 39. What does each part tell about the library? Why does the curve stop rising at 39 even though inserts go down to 20 bp only?

> [!success]- Solution
> The step at position 1 is adapter dimers: reads with no insert.[^head] The flat part means no insert shorter than 20 bp. The rise from position 21 is the cumulative distribution of short inserts, $A(i) = P(I < i)$. The curve is computed with a 12-base probe, which must fit in the read: an adapter starting after position 39 cannot be detected this way, although inserts of 39 to 45 bp do carry adapter: of the 6 % short inserts built into the toy, only about 4.3 % (5.3 % minus the 1 % of dimers) are detected.

> [!question] Exercise 2 (L2, Python)
> Of the 369 reads with GC ≥ 60 % in the toy, how many are adapter dimers? Compute it, and say what the remaining excess means.

> [!success]- Solution
> ```python
> dimer = [s.startswith(probe) for s, _ in reads]
> print(sum(1 for d, g in zip(dimer, gc) if d and g >= 60), sum(1 for d, g in zip(dimer, gc) if not d and g >= 60))
> # 52 317
> ```
> The 52 dimers all fall in the tail (the toy adapter is 60 % GC); 317 other reads remain, against about 48 expected from one source. A second, GC-rich population is present: the contaminant built into the toy. Removing adapters would not remove it.

> [!question] Exercise 3 (L3, Python)
> Derive the expected duplicate fraction under uniform sampling of $N$ starts among $K$ positions, check it by simulation for $N = K = 200{,}000$, then evaluate it for $10^6$, $10^7$ and $3 \times 10^7$ single-end reads on a 5-Mb bacterial genome and on a 3.1-Gb genome (two strands each).

> [!success]- Solution
> Each position is hit by a Poisson($N/K$) number of reads, so it is hit at least once with probability $1 - e^{-N/K}$: the expected number of distinct starts is $K(1 - e^{-N/K})$ and the duplicate fraction $1 - $ distinct$/N$.
> ```python
> def expected_duplication(n_reads, n_positions):
>     """Fraction of reads that repeat an already-seen start (position, strand), uniform sampling."""
>     distinct = n_positions * (1 - math.exp(-n_reads / n_positions))
>     return 1 - distinct / n_reads
>
> sim_rng = random.Random(2)
> K, N = 200_000, 200_000
> starts = Counter(sim_rng.randrange(K) for _ in range(N))
> print(round(expected_duplication(N, K), 4), round(1 - len(starts) / N, 4))
> for n in (1e6, 1e7, 3e7):
>     print(f"{n:.0e}", round(expected_duplication(n, 2 * 5e6), 3), round(expected_duplication(n, 2 * 3.1e9), 5))
> ```
> Output: `0.3679 0.3685`, then `1e+06 0.048 8e-05`, `1e+07 0.368 0.00081`, `3e+07 0.683 0.00242`. On the bacterial genome, 30 million single-end reads give 68 % "duplicates" with no PCR at all; on a human-sized genome the same reads give 0.2 %. Interpret duplication rates with depth and genome size, and use pairs or molecule tags when depth is high.

> [!question] Exercise 4 (L3, Python)
> A cross-sample report gives these invented duplication rates (%): S1 12.1, S2 10.8, S3 13.0, S4 11.5, S5 31.7, S6 12.4, S7 9.9, S8 11.9. Flag outliers with a robust z-score $(x - \text{median})/(1.4826 \times \text{MAD})$ and propose causes for the outlier.

> [!success]- Solution
> ```python
> dup_rates = {"S1": 12.1, "S2": 10.8, "S3": 13.0, "S4": 11.5, "S5": 31.7, "S6": 12.4, "S7": 9.9, "S8": 11.9}
> med = statistics.median(dup_rates.values())
> mad = 1.4826 * statistics.median(abs(v - med) for v in dup_rates.values())
> print(round(med, 2), round(mad, 2), {k: round((v - med) / mad, 1) for k, v in dup_rates.items()})
> # 12.0 1.11 {'S1': 0.1, 'S2': -1.1, 'S3': 0.9, 'S4': -0.4, 'S5': 17.7, 'S6': 0.4, 'S7': -1.9, 'S8': -0.1}
> ```
> S5 is 17.7 robust standard deviations above the median; all others are within 2. Candidate causes: low input DNA (fewer distinct molecules, more PCR cycles), a library sequenced much deeper than the others, or a different sample type. Check its read count and input amount before trusting its variant calls ([[Library Complexity]]).[^ewels]

## Mastery checklist

- [ ] 1 Recognized: I can name the modules of a FastQC report and what a MultiQC report adds.
- [ ] 2 Understood: I can explain the expected shape of each module for a random DNA library and what each departure means.
- [ ] 3 Practiced: I can compute per-position quality, GC, duplication and adapter curves from a FASTQ file in Python, and relate the adapter curve to the insert sizes.
- [ ] 4 Applied: in [[10-genomic-pipeline]], I ran FastQC and MultiQC on real samples, wrote down a decision for each departure, and re-checked after trimming.
- [ ] 5 Explained: I can explain which departures are expected for amplicon and RNA-seq libraries, and why duplication depends on depth and genome size.

## References

[^gtn]: [[Galaxy Training Network - Training Material]], topic "Sequence analysis", tutorial "Quality Control": FastQC run on all reads of a sample; modules per base sequence quality (box plot), per sequence quality scores, per base sequence content, per sequence GC content; detection of known adapters; MultiQC aggregation; NanoPlot and PycoQC for long reads.
[^ewels]: [[Ewels 2016 - MultiQC - Summarize Analysis Results for Multiple Tools and Samples in a Single Report]], *Bioinformatics* 32(19):3047-3048 (one HTML report across samples and tools; batch effects and outliers; 22 tools at publication).
[^aird]: [[Aird 2011 - Analyzing and Minimizing PCR Amplification Bias in Illumina Sequencing Libraries]], *Genome Biology* 12(2):R18 (PCR as the main source of base-composition bias; depletion of GC-rich and very AT-rich loci).
[^head]: [[Head 2014 - Library Construction for Next-Generation Sequencing - Overviews and Challenges]], *BioTechniques* 56(2):61-77 (adapter dimers; insert size and its selection).
[^nakamura]: [[Nakamura 2011 - Sequence-Specific Error Profile of Illumina Sequencers]], *Nucleic Acids Research* 39:e90 (sequence-specific miscalls).
[^kircher]: [[Kircher 2012 - Double Indexing Overcomes Inaccuracies in Multiplex Sequencing on the Illumina Platform]], *Nucleic Acids Research* 40(1):e3 (sample misidentification in pooled runs).
