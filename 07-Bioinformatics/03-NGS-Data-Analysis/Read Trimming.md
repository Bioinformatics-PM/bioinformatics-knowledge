---
aliases:
  - Adapter Trimming
  - Quality Trimming
  - Read Clipping
  - Trimming
  - Nettoyage des lectures
tags:
  - type/technique
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[FASTQ Format]]"
  - "[[Phred Quality Score]]"
  - "[[Sequencing Library Preparation]]"
  - "[[Read Quality Control]]"
related:
  - "[[Paired-End Read]]"
  - "[[Read Mapping]]"
  - "[[Semi-Global Alignment]]"
  - "[[Sequencing Read]]"
  - "[[Sequencing Coverage]]"
  - "[[Mapping Quality]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Martin 2011 - Cutadapt Removes Adapter Sequences from High-Throughput Sequencing Reads]]"
  - "[[Bolger 2014 - Trimmomatic - A Flexible Trimmer for Illumina Sequence Data]]"
  - "[[Head 2014 - Library Construction for Next-Generation Sequencing - Overviews and Challenges]]"
  - "[[Langmead 2012 - Fast Gapped-Read Alignment with Bowtie 2]]"
  - "[[GA4GH hts-specs]]"
---

# Read Trimming

> [!abstract]
> Read trimming cuts from each read what is not trustworthy sample sequence (adapter at the 3' end, low-quality tails) and drops reads that become too short; its benefit is not assumed but measured on the next steps, mapping rate, mismatches and lost coverage.

## Purpose

Which part of each read is sequence of the sample, read well enough to be used? A read starts at one end of the library **insert** (the fragment between the two adapters) and, when the insert is shorter than the read, continues into the adapter.[^head] Its base qualities also fall along the read ([[Phred Quality Score]]). Trimming removes the adapter part and the worst tail before [[Read Mapping]] or assembly.

## Why it matters

- **Unmapped reads.** An end-to-end aligner must align every base, so 20 adapter bases at a read end are about 15 mismatches (3 in 4 random bases differ). In the simulation below, 12.6 % of reads fail to map untrimmed, 1 % after adapter trimming.
- **Short-insert libraries.** In small-RNA sequencing the reads are longer than the RNA, so nearly every read runs into the 3' adapter: trimming is not optional.[^martin]
- **Decided by QC, checked downstream.** The adapter sequence comes from the library kit ([[Sequencing Library Preparation]]); whether to trim, and how hard, comes from the adapter-content and per-base-quality panels of the QC report ([[Read Quality Control]]). It is a stage of [[10-genomic-pipeline]], checked by re-running QC and comparing mapping statistics.

## Principle

### Adapter read-through

```text
library molecule  [adapter 1]======== insert (I bp) ========[adapter 2]
read 1, L > I                ======== insert ========>222222
                             |<---------- I -------->|<L-I>|   adapter bases at the 3' end
```

The read contains $\max(0, L - I)$ adapter bases ([[Sequencing Library Preparation#Mathematical representation|read-through formula]]). Finding them means aligning the adapter to the 3' end of the read with an allowed error rate, where the adapter may lie entirely inside the read or run off its end, so that only a prefix of it is visible.[^martin] This is a [[Semi-Global Alignment]] (adapter prefix against read suffix); real trimmers allow indels, the code below only mismatches. A very short overlap (3 bases) matches adapter by chance in about 2 % of reads, which is why a minimum overlap is set (Mathematical representation).

**Pairs.** When $I < L$, both reads contain the whole insert, and read 2 is the reverse complement of read 1 over it: read-through can be detected from the overlap of the two mates, as in Trimmomatic's "palindrome" mode.[^bolger] **Adapter dimers** (two adapters with no insert)[^head] give reads of pure adapter, removed entirely by the length filter.

### Quality trimming

A base of quality $Q$ is wrong with probability $p = 10^{-Q/10}$.[^hts] Three rules are common:

- **Running sum (BWA rule, used by cutadapt).** Subtract the cutoff $t$ from every quality, sum from the 3' end towards the 5' end, stop once the sum becomes positive, and cut where it was minimal.[^cutdoc] Isolated good bases inside a bad tail do not stop the trimming, and an isolated bad base inside good sequence does not trigger it.
- **Sliding window (Trimmomatic).** Scan from the 5' end with a window of $w$ bases and cut when the window's mean quality falls below $t$.[^bolger] A single local dip ends the read.
- **Cropping** a fixed number of bases, when the QC report shows a problem at fixed cycles.

### Filtering

Reads shorter than a minimum length after trimming are discarded: a short read has more chance matches in the genome ([[Read Mapping#Mathematical representation]]). The two files of a pair are matched by record order ([[FASTQ Format]]), so the two mates must be processed together; when one mate is discarded, the other is kept as an unpaired read.[^bolger]

## Protocol overview

```mermaid
flowchart LR
    A["FASTQ<br/>R1 + R2"] --> B["QC report<br/>adapter content,<br/>per-base quality"]
    B --> C["Adapter trimming<br/>3' read-through,<br/>mate overlap"]
    C --> D["Quality trimming<br/>running sum or<br/>sliding window"]
    D --> E["Length filter<br/>pairs kept in sync"]
    E --> F["Trimmed pairs<br/>+ unpaired reads"]
    F --> G["QC report again"]
    F --> H["Mapping: rate,<br/>mismatches (NM),<br/>soft clips"]
```

## Data produced

- **Trimmed FASTQ**: the same records with shorter `SEQ` and `QUAL`, so reads now have variable lengths.
- **For pairs**: two synchronized files of surviving pairs, plus reads whose mate was discarded.
- **A log**: reads with adapter, bases removed, reads discarded. Compare it with the QC report it was meant to fix.

## Analysis

The effect is measured on the next steps, not assumed: reads and bases kept, mapping rate, mismatches per aligned base (`NM` in [[SAM Format]]), adapter content in a second QC report, and the final depth ([[Sequencing Coverage]]). A local-mode aligner soft-clips read ends when that raises the alignment score,[^bowtie2] so it tolerates untrimmed adapter: the mapping rate then changes little, but the clipped bases stay in the BAM and the alignment score is lower.

## Mathematical representation

**Chance adapter matches.** For a read without adapter, its last $j$ bases equal the first $j$ adapter bases with probability $4^{-j}$ (independent uniform bases). With a minimum overlap $k$, the probability that some overlap of length $j \ge k$ matches is at most

$$\sum_{j=k}^{L} 4^{-j} \approx \tfrac{4}{3}\, 4^{-k}, \qquad k = 3: 2.1\,\%, \quad k = 6: 0.033\,\%.$$

> [!tip] In plain words
> Add up the chances of an accidental match of $k$ letters, $k + 1$ letters, and so on. Each is 4 times smaller than the one before, so the first dominates and all the others together add at most a third of it.

Each such false trim removes only $j$ bases, most often exactly $k$.

**Running-sum trimming.** For qualities $q_1, \dots, q_n$ and cutoff $t$, let $S_j = \sum_{i=j}^{n} (q_i - t)$, computed for $j = n, n-1, \dots$ until the first $S_j > 0$. The read is cut before $j^* = \arg\min S_j$ over the scanned positions (nothing is cut if no $S_j < 0$): the removed tail is the 3' block with the largest total deficit below the cutoff.[^cutdoc]

**Sliding window.** Cut at $c = \min\{\, i : \frac{1}{w}\sum_{k=i}^{i+w-1} q_k < t \,\}$, keeping bases $1, \dots, c - 1$.

**Expected errors.** A read with error probabilities $p_i$ carries $E = \sum_i p_i$ errors on average; trimming trades bases (coverage) for fewer expected errors.

## Computational representation

The three operations, then their downstream effect on simulated reads: an invented 50 kb reference and an invented adapter, inserts of $150 \pm 50$ bp, 100 bp reads whose quality falls towards the 3' end, errors drawn with probability $10^{-Q/10}$, and a toy end-to-end mapper (forward strand, accepts at most 5 % mismatches).

```python
import random

def quality_trim(quals: list[int], cutoff: int) -> int:
    """3' quality trimming as documented for BWA and cutadapt; returns the number of bases kept.
    Scan from the 3' end summing (q - cutoff); stop once the sum turns positive; cut at its minimum."""
    s, min_s, cut = 0, 0, len(quals)
    for i in range(len(quals) - 1, -1, -1):
        s += quals[i] - cutoff
        if s > 0:
            break
        if s < min_s:
            min_s, cut = s, i
    return cut

def sliding_window_trim(quals: list[int], window: int, cutoff: float) -> int:
    """Keep the bases before the first window (scanning from 5') whose mean quality is below cutoff."""
    for i in range(len(quals) - window + 1):
        if sum(quals[i:i + window]) / window < cutoff:
            return i
    return len(quals)

def find_3prime_adapter(read: str, adapter: str, max_error_rate: float = 0.1, min_overlap: int = 3) -> int:
    """Leftmost start where the adapter (or its prefix, if it runs off the read end) matches with at most
    max_error_rate mismatches; len(read) if none. Ungapped: real trimmers align semi-globally, with indels."""
    n = len(read)
    for i in range(n - min_overlap + 1):
        overlap = min(len(adapter), n - i)
        mismatches = sum(a != b for a, b in zip(read[i:i + overlap], adapter))
        if mismatches <= max_error_rate * overlap:
            return i
    return n

print(quality_trim([42, 40, 26, 27, 8, 7, 11, 4, 2, 3], 10))          # cutadapt documentation example
print(find_3prime_adapter("ACGTTGCAAGTCAGTCGGTAC", "AGTCGGTACCTGAGTTCAGC"))  # invented read and adapter

# ---- downstream effect on an invented reference ----
rng = random.Random(42)
BASES = "ACGT"
ref = "".join(rng.choice(BASES) for _ in range(50_000))           # invented reference
ADAPTER = "".join(rng.choice(BASES) for _ in range(64))           # invented adapter
L, K = 100, 16

def simulate_read():
    insert = max(40, min(400, round(rng.gauss(150, 50))))          # insert size (bp)
    start = rng.randrange(len(ref) - insert)
    template = (ref[start:start + insert] + ADAPTER)[:L]           # read-through when insert < L
    quals, seq = [], []
    for i, b in enumerate(template):
        q = max(2, min(41, round(rng.gauss(37 - 25 * (i / (L - 1)) ** 4, 3))))
        if rng.random() < 10 ** (-q / 10):                         # error with the stated probability
            b = rng.choice([x for x in BASES if x != b])
        quals.append(q)
        seq.append(b)
    return "".join(seq), quals, start, insert

index = {}
for p in range(len(ref) - K + 1):
    index.setdefault(ref[p:p + K], []).append(p)

def map_end_to_end(seq):
    """Toy end-to-end mapper (forward strand): seed with the first K bases, count mismatches over the whole read."""
    best = None
    for p in index.get(seq[:K], []):
        mm = sum(a != b for a, b in zip(seq, ref[p:p + len(seq)]))
        if len(ref[p:p + len(seq)]) == len(seq) and (best is None or mm < best[0]):
            best = (mm, p)
    if best and best[0] <= max(2, len(seq) // 20):
        return best
    return None

reads = [simulate_read() for _ in range(5000)]

def evaluate(name, adapter=True, cutoff=None, min_len=30):
    kept_reads = kept_bases = mapped = mism = aligned = left_adapter = 0
    for seq, quals, start, insert in reads:
        n = len(seq)
        if adapter:
            n = find_3prime_adapter(seq, ADAPTER)
        if cutoff is not None:
            n = min(n, quality_trim(quals[:n], cutoff))
        if n < min_len:
            continue
        kept_reads += 1
        kept_bases += n
        left_adapter += max(0, n - insert)
        hit = map_end_to_end(seq[:n])
        if hit:
            mapped += 1
            mism += hit[0]
            aligned += n
    print(f"{name:<22} reads kept {kept_reads / len(reads):6.1%}  bases kept {kept_bases / (L * len(reads)):6.1%}  "
          f"adapter bases left {left_adapter:6d}  mapped {mapped / len(reads):6.1%}  "
          f"mismatches/100 bp {100 * mism / aligned:5.2f}")

print("reads with insert < 100 bp:", sum(r[3] < L for r in reads))
evaluate("no trimming", adapter=False, min_len=0)
evaluate("quality Q20 only", adapter=False, cutoff=20)
evaluate("adapter only", adapter=True)
evaluate("adapter + Q20", adapter=True, cutoff=20)
evaluate("adapter + Q35", adapter=True, cutoff=35)
```

Output:

```text
4
12
reads with insert < 100 bp: 766
no trimming            reads kept 100.0%  bases kept 100.0%  adapter bases left  19131  mapped  87.4%  mismatches/100 bp  0.55
quality Q20 only       reads kept 100.0%  bases kept  90.6%  adapter bases left  12940  mapped  90.4%  mismatches/100 bp  0.17
adapter only           reads kept 100.0%  bases kept  96.2%  adapter bases left    473  mapped  99.0%  mismatches/100 bp  0.45
adapter + Q20          reads kept 100.0%  bases kept  88.1%  adapter bases left     54  mapped  99.5%  mismatches/100 bp  0.11
adapter + Q35          reads kept  99.8%  bases kept  52.1%  adapter bases left      0  mapped  99.3%  mismatches/100 bp  0.02
```

Reading the table: 766 reads (15 %) have inserts shorter than 100 bp. Quality trimming alone removes adapter only where it happens to sit in a bad tail (12 940 adapter bases left). Adapter trimming recovers almost all unmapped reads; adding Q20 trimming divides the mismatch rate by four for 8 % fewer bases. Q35 trimming removes the last errors but **half of the data**: the same sequencing run then gives half the depth. The 473 adapter bases left by adapter-only trimming are overlaps shorter than 3 bases or adapter copies too damaged by errors to pass the 10 % error rate.

## Worked example

> [!example] Trimming one read by hand
> **Quality.** The cutadapt documentation's example:[^cutdoc] qualities `42 40 26 27 8 7 11 4 2 3`, cutoff 10.
>
> | position (from 3') | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 |
> |---|---:|---:|---:|---:|---:|---:|---:|---:|
> | $q$ | 3 | 2 | 4 | 11 | 7 | 8 | 27 | 26 |
> | $q - 10$ | −7 | −8 | −6 | +1 | −3 | −2 | +17 | +16 |
> | running sum | −7 | −15 | −21 | −20 | −23 | **−25** | −8 | +8 (stop) |
>
> The minimum −25 is reached when position 5 is included: cut before it and keep 4 bases. The Q11 base at position 7 is removed with its neighbours. Expected errors: 0.0047 in the 4 kept bases, 1.97 in the 6 removed ones.
>
> **Adapter.** Invented read `ACGTTGCAAGTCAGTCGGTAC` (21 nt) and adapter `AGTCGGTACCTGAGTTCAGC`. At offset 8, `AGTCAGTCGGTAC` starts like the adapter but differs at 2 of 13 positions (above 10 %); at offset 12, `AGTCGGTAC` equals the first 9 adapter bases. The function returns 12: the insert was `ACGTTGCAAGTC`, 12 bp, and 9 adapter bases are removed.

## Limitations and biases

> [!warning] What trimming cannot do, and what it costs
> - **Over-trimming** removes real data: in the simulation, Q35 halved the bases for a gain of 0.09 mismatches per 100 bp. Shorter reads also map more ambiguously ([[Mapping Quality]]).
> - **Unknown adapter**: the wrong adapter sequence trims nothing; the mate overlap of pairs still reveals read-through.[^bolger]
> - **Chance matches**: with a 3-base minimum overlap, about 2 % of reads without adapter lose 3 or more real bases (Mathematical representation).
> - **Qualities are estimates**: a cutoff on $Q$ is a cutoff on the base caller's estimate, which can be miscalibrated ([[Base Quality Score Recalibration]]).
> - **Library artifacts stay**: duplicates and GC bias are not fixed by trimming ([[Duplicate Read]], [[Sequencing Library Preparation]]).

## Common misconceptions

> [!warning] "Trimming always improves the analysis"
> It removes errors and data together. The only way to know is to measure the next steps: mapping rate, mismatches, depth. With a local-mode aligner, adapter tails are soft-clipped anyway,[^bowtie2] and aggressive quality trimming mostly loses coverage.

> [!warning] "Adapters are at the start of the read"
> Reading starts at the insert boundary, so adapter appears at the **3'** end, and only when the insert is shorter than the read.[^head] A read that starts with adapter comes from an adapter dimer or a very short insert.

> [!warning] "After Q20 trimming, every kept base has Q ≥ 20"
> The running sum keeps a low-quality dip followed by good bases (Exercise 3) and is computed on estimated qualities. Trimming bounds the 3' tail, not every base.

> [!warning] "Each file of a pair can be trimmed separately"
> If a tool drops a read from one file only, the record order of the two files no longer matches and every later pair is wrong. Trim pairs together.[^bolger]

## History and variants

- **2011**: cutadapt, written for small-RNA reads longer than their RNA.[^martin]
- **2014**: Trimmomatic, a pipeline of steps for Illumina single and paired reads, with mate-overlap ("palindrome") adapter detection and sliding-window quality trimming.[^bolger]
- **Alignment instead of trimming**: local-mode aligners soft-clip ends that lower the score.[^bowtie2]

## Advanced (L3)

- **Trimming as optimization.** Without the early stop, keeping the prefix that maximizes $\sum_{i \le c} (q_i - t)$ is a one-pass maximum-prefix computation; the early stop restricts the cut to the 3' end, which the global version could move far into the read. Trimmomatic's newer information-based mode (MAXINFO) scores the trade-off between read length and errors explicitly.[^bolger]
- **Measuring on the right endpoint.** For variant calling, the measure is false positives near read ends and depth; for RNA-seq counting, assigned reads; for assembly, contiguity. One trimming setting does not fit all ([[Read Quality Control]]).

## Exercises

> [!question] Exercise 1 (L2)
> A library has 120 bp inserts and is sequenced 2 × 150. How many adapter bases does each read contain, and over how many bases do the two mates overlap? Why does the formula $2L - I$ for the overlap fail here?

> [!success]- Solution
> Each read contains $150 - 120 = 30$ adapter bases. Both reads cover the whole insert, so they overlap over all 120 insert bases (read 1 bases 1-120 are the reverse complement of read 2 bases 1-120). $2L - I = 180$ counts the adapter as if it were insert: it is valid only when $I \ge L$; in general the insert overlap is $\min(I, \max(0, 2L - I))$. This full overlap is what mate-based adapter detection exploits.

> [!question] Exercise 2 (L2)
> Trim the qualities `35 35 30 22 14 25 18 9 5 2` with the running-sum rule and cutoff 20, by hand.

> [!success]- Solution
> From the 3' end, $q - 20$: −18, −15, −11, −2, +5, −6, +2, +10, +15, +15; running sums −18, −33, −44, −46, −41, **−47**, −45, −35, −20, −5. The sum never turns positive, so the whole read is scanned; the minimum −47 includes position 5: keep 4 bases (`35 35 30 22`). The Q25 at position 6 goes with its bad neighbours. `quality_trim(..., 20)` returns 4.

> [!question] Exercise 3 (L2, Python)
> An invented read has 30 bases at Q38, a dip `8 6 9`, 30 bases at Q37 and a tail `12 9 7 5 3`. Compare the running sum (cutoff 20) with a sliding window of 4 (cutoff 20). Which is right?

> [!success]- Solution
> ```python
> dip = [38] * 30 + [8, 6, 9] + [37] * 30 + [12, 9, 7, 5, 3]
> print(quality_trim(dip, 20), sliding_window_trim(dip, 4, 20))   # 63 29
> ```
>
> The running sum removes only the 5-base tail; the sliding window cuts at the dip and throws away 30 good bases. Neither is "right": a dip can be a transient instrument problem (keep, the aligner tolerates 3 mismatches) or the start of a failing read. The QC report's per-tile and per-base panels ([[Read Quality Control]]) tell which.

> [!question] Exercise 4 (L3, Python)
> Choose the minimum adapter overlap $k$ so that fewer than 0.1 % of reads without adapter are trimmed by chance. What do you lose by setting $k$ that high?

> [!success]- Solution
> ```python
> for k in range(3, 9):
>     p = sum(4.0 ** -j for j in range(k, L + 1))
>     print(k, f"{p:.5f}", f"{p * 1e7:.0f} of 10 million reads")
> # 3 0.02083 208333 of 10 million reads
> # 4 0.00521 52083 of 10 million reads
> # 5 0.00130 13021 of 10 million reads
> # 6 0.00033 3255 of 10 million reads
> # 7 0.00008 814 of 10 million reads
> # 8 0.00002 203 of 10 million reads
> ```
>
> $k = 6$. The price: reads whose insert is $L - 5$ to $L - 1$ bp keep 1 to 5 adapter bases, about 0.75 mismatches each at the read end. A false trim costs about $k$ real bases; a missed true overlap costs mismatches. With $k = 3$, 2 % of reads lose about 3 bases, about 0.06 % of all bases: cheap, which is why small minimum overlaps are acceptable.

> [!question] Exercise 5 (L3)
> In the simulation, "quality Q20 only" raised the mapping rate from 87.4 % to 90.4 % although it does not look for adapter. Explain, then choose a setting for (a) germline variant calling and (b) a genome assembly whose coverage is already marginal.

> [!success]- Solution
> The adapter part of a read lies at its 3' end, where the simulated qualities are lowest, so quality trimming sometimes removes it as a side effect, but 12 940 adapter bases remain. (a) Adapter + moderate quality trimming (Q20 here): almost all reads map and the mismatch rate falls four-fold, which is what reduces false candidate alleles at read ends. (b) Adapter trimming and only light quality trimming: every base counts towards depth ([[Sequencing Coverage]]), and assemblers tolerate scattered errors better than gaps; Q35 would halve the data.

## Mastery checklist

- [ ] 1 Recognized: I can say why reads contain adapter and why their 3' ends are worse, and name what trimming removes.
- [ ] 2 Understood: I can explain read-through from insert size, the running-sum and sliding-window rules, minimum overlap and pair synchronization.
- [ ] 3 Practiced: I can trim qualities by hand and in Python, and reproduce the before/after table of mapping rate, mismatches and bases kept.
- [ ] 4 Applied: in [[10-genomic-pipeline]], I choose trimming settings from a real QC report and justify them with QC and mapping statistics before and after.
- [ ] 5 Explained: I can teach when trimming helps, when a local aligner makes it unnecessary, and what over-trimming costs in coverage.

## References

[^head]: [[Head 2014 - Library Construction for Next-Generation Sequencing - Overviews and Challenges]], *BioTechniques* 56(2):61-77 (insert as the part between the adapters; adapter dimers).
[^martin]: [[Martin 2011 - Cutadapt Removes Adapter Sequences from High-Throughput Sequencing Reads]], *EMBnet.journal* 17(1):10-12 (small-RNA reads longer than the RNA contain 3' adapter; adapter found by alignment with an allowed error rate).
[^cutdoc]: [[Martin 2011 - Cutadapt Removes Adapter Sequences from High-Throughput Sequencing Reads]], cutadapt documentation, "Algorithm details", quality trimming (BWA algorithm, early stop, worked example with cutoff 10).
[^bolger]: [[Bolger 2014 - Trimmomatic - A Flexible Trimmer for Illumina Sequence Data]], *Bioinformatics* 30(15):2114-2120 (processing steps for single and paired reads, palindrome adapter mode, sliding-window and MAXINFO quality trimming).
[^bowtie2]: [[Langmead 2012 - Fast Gapped-Read Alignment with Bowtie 2]], Bowtie 2 manual, end-to-end and local alignment modes (soft clipping of read ends in local mode).
[^hts]: [[GA4GH hts-specs]], `SAMv1`, Phred scale definition.
