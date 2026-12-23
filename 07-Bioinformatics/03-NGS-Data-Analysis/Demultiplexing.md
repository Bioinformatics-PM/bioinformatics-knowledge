---
aliases:
  - Demux
  - Sample Demultiplexing
  - Démultiplexage
tags:
  - type/algorithm
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Sequencing Read]]"
  - "[[Sequencing Library Preparation]]"
  - "[[Hamming Distance]]"
  - "[[Hash Table]]"
  - "[[Phred Quality Score]]"
related:
  - "[[Paired-End Read]]"
  - "[[Read Quality Control]]"
  - "[[Binomial Distribution]]"
  - "[[Unique Molecular Identifier]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Kircher 2012 - Double Indexing Overcomes Inaccuracies in Multiplex Sequencing on the Illumina Platform]]"
  - "[[Costello 2018 - Characterization and Remediation of Sample Index Swaps by Non-Redundant Dual Indexing]]"
  - "[[Hamady 2008 - Error-Correcting Barcoded Primers for Pyrosequencing Hundreds of Samples in Multiplex]]"
---

# Demultiplexing

> [!abstract]
> Demultiplexing sorts the reads of a pooled sequencing run back into samples by matching each read's index sequence(s) against the known sample barcodes, tolerating as many sequencing errors as the barcode set's minimum Hamming distance allows, and setting aside reads whose indexes are unreadable or form unexpected pairs.

## Problem

- **Input**: for every read (or read pair), its index read(s), one (i7) or two (i7 and i5), optionally with qualities; a sample sheet giving the index or index pair of each sample; a mismatch tolerance $k$.
- **Output**: one [[FASTQ Format|FASTQ]] file (or pair of files) per sample, a bin of **undetermined** reads, and counts per sample and per observed index.
- **Biological use**: many indexed libraries are pooled and sequenced together in one run, then separated by their index reads ([[Sequencing Library Preparation]]).[^kircher] With error-correcting barcodes, one pyrosequencing run carried up to 1,544 samples.[^hamady]

## Why it matters

- **Every downstream file trusts it.** A read in a sample's FASTQ is assumed to come from that sample. With single indexing, about 0.3 % of reads were assigned to the wrong sample, far more than expected, mostly because of mixed clusters on the flow cell;[^kircher] on instruments with patterned flow cells, index swapping reached 0.2 % to 6 % of reads in pooled libraries.[^costello] At those levels, reads from another sample look like low-frequency variants, which matters for cancer, circulating tumour DNA, single-cell and clinical work ([[Somatic Variant Calling]], [[Single-Cell RNA Sequencing]]).[^kircher][^costello]
- **Lost reads are lost yield.** An index read with one sequencing error matches no barcode exactly; without tolerance the read is discarded (about 15 % of reads in the simulation below).
- **Design and analysis are coupled.** How many errors can safely be tolerated is fixed by the barcode set, chosen before the run ([[Hamming Distance#Deeper (L2)]]).[^hamady]

## Intuition

The barcodes are codewords of a code; reading an index is sending a codeword through a noisy channel. A read is assigned to the barcode it is closest to, provided it lies within radius $k$ of it and of no other barcode. If the barcodes are at least $2k + 1$ substitutions apart, the balls of radius $k$ around them never overlap, so every assignment is unique.[^hamady] Two indexes per read give two independent checks; with **unique** index pairs, the pair itself must also be one that the sample sheet expects, which catches reads whose indexes were swapped.[^kircher][^costello]

## Mathematical formulation

- **Barcode set.** $B \subset \Sigma^{\ell}$, $\Sigma = \{A, C, G, T\}$, with minimum distance $d_{\min}(B) = \min_{b \ne b'} d_H(b, b')$ ([[Hamming Distance]]).
- **Assignment with tolerance $k$.** For an observed index $x \in \Sigma^{\ell}$:
$$f_k(x) = \begin{cases} b & \text{if } d_H(x, b) \le k \text{ and } d_H(x, b') > k \text{ for all } b' \ne b \\ \text{undetermined} & \text{otherwise.} \end{cases}$$
If $2k < d_{\min}$, the balls are disjoint and the second condition is automatic; if $2k \ge d_{\min}$, some $x$ lie in two balls (**collisions**) and must be left undetermined.
  > [!tip] In plain words
  > Give the read to a barcode only if it is the single one within $k$ differences. If no barcode is close enough, or if two are, leave the read undetermined: no answer is better than a wrong one.
- **Recovery under random errors.** With independent substitutions of probability $e$ per base, an index of length $\ell$ is recovered with probability
$$P(\le k \text{ errors}) = \sum_{j=0}^{k} \binom{\ell}{j} e^{j} (1 - e)^{\ell - j},$$
squared for two indexes of the same length ([[Binomial Distribution]]). A wrong assignment needs at least $d_{\min} - k$ errors placed toward another barcode, so its probability is of order $e^{d_{\min} - k}$.
  > [!tip] In plain words
  > Add up the chances of 0 errors, 1 error, and so on up to $k$. With 8 bases, 1 % of error per base and $k = 1$: 92.27 % without any error, plus 7.46 % with exactly one, makes 99.73 %.
- **Index swaps.** If a read's i5 is replaced by another library's i5 with probability $h$: with unique dual indexes $(a_s, b_s)$, the swapped pair $(a_s, b_t)$ is not in the sheet and is detected; with combinatorial indexes, where every $(a, b)$ combination is a sample, it is another valid sample, so about a fraction $h$ of reads is misassigned silently.[^costello]

## Algorithm

```text
build(B, k):
    T <- empty hash table;  C <- empty set
    for each barcode b in B:
        for each sequence x with d_H(x, b) <= k:      # enumerate substitutions of b
            if x in T and T[x] != b: add x to C       # reachable from two barcodes
            T[x] <- b
    delete every x of C from T                        # ambiguous: never assign
    return T

assign(read, T7, T5, sheet):
    a <- T7.get(i7(read));  b <- T5.get(i5(read))
    if a or b is missing:        return UNDETERMINED
    if (a, b) not in sheet:      return UNEXPECTED_PAIR
    return sheet[(a, b)]
```

```mermaid
flowchart LR
    R["read: i7, i5"] --> L7{"i7 within k of<br/>exactly one barcode?"}
    L7 -- no --> U["undetermined"]
    L7 -- yes --> L5{"i5 within k of<br/>exactly one barcode?"}
    L5 -- no --> U
    L5 -- yes --> P{"(i7, i5) pair<br/>in the sample sheet?"}
    P -- no --> X["unexpected pair<br/>(swapped indexes)"]
    P -- yes --> S["sample FASTQ"]
```

## Complexity

With $N$ reads, $|B|$ barcodes of length $\ell$ and $M = \sum_{j \le k} \binom{\ell}{j} 3^j$ neighbours per barcode:

| | Time | Space |
|---|---|---|
| Precomputed neighbourhood table (this algorithm) | build $O(\lvert B \rvert M \ell)$, then $O(\ell)$ per read: $O(N \ell)$ | $O(\lvert B \rvert M \ell)$ |
| Compare each index with each barcode | $O(N \lvert B \rvert \ell)$ | $O(\lvert B \rvert \ell)$ |

For $\ell = 8$: $M = 25$ at $k = 1$ and $M = 277$ at $k = 2$. Even 96 barcodes give only $2{,}400$ entries at $k = 1$, so the table is tiny and the run time is dominated by reading and writing FASTQ ([[Hash Table]]).

## Implementation

Invented barcode sets (16 i7 and 16 i5 of length 8, minimum distance 3), the lookup tables, and a simulated pool with 1 % sequencing error per index base and 1 % of reads whose i5 is swapped with another library's, under a unique dual design and a combinatorial design:

```python
import itertools
import random
from collections import Counter


def hamming(a, b):
    return sum(x != y for x, y in zip(a, b))


def design(n, length, d_min, rng):
    """Greedy random barcode set with pairwise Hamming distance >= d_min (invented sequences)."""
    chosen = []
    while len(chosen) < n:
        cand = "".join(rng.choice("ACGT") for _ in range(length))
        if all(hamming(cand, c) >= d_min for c in chosen):
            chosen.append(cand)
    return chosen


def neighbourhood_table(barcodes, max_mismatch):
    """Map every sequence within max_mismatch substitutions of a barcode to that barcode.
    A sequence reachable from two barcodes is a collision: it is left out (ambiguous)."""
    table, clash = {}, set()
    for bc in barcodes:
        for positions in itertools.chain.from_iterable(
                itertools.combinations(range(len(bc)), k) for k in range(max_mismatch + 1)):
            choices = [[b for b in "ACGT" if b != bc[i]] for i in positions]
            for subs in itertools.product(*choices):
                seq = list(bc)
                for i, b in zip(positions, subs):
                    seq[i] = b
                seq = "".join(seq)
                if table.get(seq, bc) != bc:
                    clash.add(seq)
                table[seq] = bc
    for seq in clash:
        del table[seq]
    return table, len(clash)


def demultiplex(i7, i5, t7, t5, samples):
    """Return a sample name, 'undetermined' or 'unexpected pair' for one read's two index reads."""
    a, b = t7.get(i7), t5.get(i5)
    if a is None or b is None:
        return "undetermined"
    return samples.get((a, b), "unexpected pair")


rng = random.Random(84)
i7s, i5s = design(16, 8, 3, rng), design(16, 8, 3, rng)
print(i7s[:4], i5s[:4], min(hamming(x, y) for x, y in itertools.combinations(i7s, 2)))
for mm in (0, 1, 2):
    table, clashes = neighbourhood_table(i7s, mm)
    print(f"max mismatch {mm}: {len(table)} accepted sequences, {clashes} collisions")

designs = {
    "unique dual (16 i7 + 16 i5)": {(i7s[k], i5s[k]): f"S{k + 1}" for k in range(16)},
    "combinatorial (4 i7 x 4 i5)": {(i7s[a], i5s[b]): f"S{4 * a + b + 1}" for a in range(4) for b in range(4)},
}


def sequencing_errors(seq, p, rng):
    return "".join(rng.choice([c for c in "ACGT" if c != b]) if rng.random() < p else b for b in seq)


def simulate(samples, n_reads, p_base, p_hop, max_mismatch, rng):
    """Invented pool: equal samples, substitution errors in index reads, i5 swaps between libraries."""
    t7, _ = neighbourhood_table(sorted({a for a, _ in samples}), max_mismatch)
    t5, _ = neighbourhood_table(sorted({b for _, b in samples}), max_mismatch)
    keys, outcome = list(samples), Counter()
    for _ in range(n_reads):
        i7, i5 = truth = rng.choice(keys)
        if rng.random() < p_hop:
            i5 = rng.choice([k for k in keys if k[1] != i5])[1]
        got = demultiplex(sequencing_errors(i7, p_base, rng), sequencing_errors(i5, p_base, rng),
                          t7, t5, samples)
        outcome["correct" if got == samples[truth] else
                got if got in ("undetermined", "unexpected pair") else "wrong sample"] += 1
    return dict(outcome)


for name, samples in designs.items():
    for mm in (0, 1):
        print(name, mm, simulate(samples, 100_000, 0.01, 0.01, mm, random.Random(1)))
```

```text
['GATAGCTT', 'GCGTTGCC', 'TAACATGA', 'ACCTCGAG'] ['TGGAGGCG', 'GCTCTTAT', 'GGTGTTGA', 'AAAAATGA'] 3
max mismatch 0: 16 accepted sequences, 0 collisions
max mismatch 1: 400 accepted sequences, 0 collisions
max mismatch 2: 4267 accepted sequences, 82 collisions
unique dual (16 i7 + 16 i5) 0 {'correct': 84399, 'undetermined': 14746, 'unexpected pair': 855}
unique dual (16 i7 + 16 i5) 1 {'correct': 98434, 'unexpected pair': 992, 'undetermined': 574}
combinatorial (4 i7 x 4 i5) 0 {'correct': 84428, 'undetermined': 14722, 'wrong sample': 850}
combinatorial (4 i7 x 4 i5) 1 {'correct': 98442, 'wrong sample': 985, 'undetermined': 573}
```

Reading the output: with $d_{\min} = 3$, tolerance 1 gives $16 \times 25 = 400$ disjoint entries, while tolerance 2 creates 82 collisions, sequences that would be claimed by two barcodes. Allowing one mismatch raises the correctly assigned reads from 84 % to 98 %. The 1 % of swapped reads end as "unexpected pair" (detected, discarded) with unique dual indexes, but as "wrong sample" with combinatorial indexes: same data, same algorithm, different design.

## Worked example

> [!example] Two barcodes at distance 3 (invented)
> Barcodes $b_1$ = `ACGTAC`, $b_2$ = `ACTTGG`: they differ at positions 3, 5 and 6, so $d_{\min} = 3$.
> 1. **Read index `ACGTAG`.** $d_H(x, b_1) = 1$ (position 6), $d_H(x, b_2) = 2$ (positions 3 and 5). With $k = 0$: undetermined. With $k = 1$: $b_1$, the only barcode within 1. With $k = 2$: within 2 of both, a collision: undetermined.
> 2. **Read index `ACTTAG`.** $d_H(x, b_1) = 2$, $d_H(x, b_2) = 1$: assigned to $b_2$ at $k = 1$.
> 3. **Rule.** $k = 1 \le (d_{\min} - 1)/2$ is safe; $k = 2$ is not, since $2k \ge d_{\min}$. A read with 2 errors is usually undetermined at $k = 1$; it is misassigned only if both errors fall at positions where the barcodes differ and turn it into a neighbour of the other barcode.

## Limitations

> [!warning] What demultiplexing cannot fix
> - **Hamming distance counts substitutions only.** An insertion or deletion in an index read shifts every later base; such reads end undetermined. Barcode sets designed for indel-prone platforms need other codes ([[Hamming Distance]]).[^hamady]
> - **A correct index is not a correct sample.** Mixed clusters, contaminated index oligonucleotides and amplification of pooled libraries produce reads that carry a valid index of the wrong sample;[^kircher] index swaps do the same on patterned flow cells.[^costello] Only unique index pairs make these events detectable, and only the swapped ones.
> - **Tolerance trades recovery for risk.** Each extra mismatch allowed recovers reads but shrinks the margin to the other barcodes; past $(d_{\min} - 1)/2$ assignments become ambiguous.

## Common misconceptions

> [!warning] "Allowing more mismatches always recovers more reads"
> Beyond $(d_{\min} - 1)/2$, the extra sequences accepted collide with other barcodes, and misassignment becomes possible. The tolerance is a property of the barcode set, not a free parameter. Counting the most frequent sequences in the undetermined bin is a routine check ([[Read Quality Control]]).

> [!warning] "Dual indexing removes sample cross-talk"
> Only if every sample has its own unique pair. With combinatorial dual indexes, a swapped index produces another valid combination and the read is misassigned silently.[^costello]

> [!warning] "Undetermined reads come from no sample"
> Most are reads of real samples whose index reads carry errors (about 15 % of reads in the simulation without tolerance). A large undetermined fraction dominated by one index sequence usually means the sample sheet does not match the library, for example an index typed wrongly or in the wrong orientation.

## Variants and successors

- **Single index → double indexing**: an index in each adapter makes misassignment measurable and removable.[^kircher]
- **Combinatorial → unique (non-redundant) dual indexes**: needed on instruments where indexes swap between libraries; a published set has 96 unique i7 and 96 unique i5 indexes.[^costello]
- **Error-correcting barcode sets**: barcodes chosen as a Hamming code so that errors are corrected, not only detected.[^hamady]
- **Barcodes inside reads**: the same assignment problem reappears for cell barcodes and molecule tags in single-cell protocols ([[Single-Cell RNA Sequencing]], [[Unique Molecular Identifier]]).

## Advanced (L3)

- **Assignment as inference.** Hamming matching ignores qualities and treats every mismatch alike. With the Phred qualities of the index bases ([[Phred Quality Score]]), the likelihood of an observed index $x$ given barcode $b$ is $P(x \mid b) = \prod_i \big[(1 - p_i)\,\mathbb{1}(x_i = b_i) + \tfrac{p_i}{3}\,\mathbb{1}(x_i \ne b_i)\big]$, and the posterior over the barcodes of the sheet decides, with a threshold. A mismatch at a Q3 base costs almost nothing; one at Q35 is strong evidence against the barcode. This can overturn the Hamming choice (Exercise 5).
- **Contamination budget.** If a fraction $h$ of the reads assigned to sample $A$ really come from other samples of the pool, a variant present only in another sample can appear in $A$ at a frequency up to $h$ ([[Sequencing Library Preparation#Mathematical representation]]). For low-frequency calling, $h$ must be measured (unexpected pairs estimate it under unique dual indexing) and kept well below the variant frequencies sought ([[Somatic Variant Calling]]).[^kircher][^costello]

## Exercises

> [!question] Exercise 1 (L2)
> With the barcodes `ACGTAC` and `ACTTGG` of the worked example, assign the index `ACGTGC` with $k = 0$, $1$ and $2$.

> [!success]- Solution
> $d_H$(`ACGTGC`, `ACGTAC`) = 1 (position 5); $d_H$(`ACGTGC`, `ACTTGG`) = 2 (positions 3 and 6). $k = 0$: undetermined. $k = 1$: `ACGTAC`. $k = 2$: within 2 of both, a collision: undetermined.

> [!question] Exercise 2 (L2)
> A barcode set has $d_{\min} = 4$. How many errors can be corrected, and how many detected without risk of misassignment when $k = 1$? What $d_{\min}$ would let you correct 2 errors?

> [!success]- Solution
> Correct $\lfloor (4 - 1)/2 \rfloor = 1$. With $k = 1$, a read carrying $j$ errors from $b$ can lie within 1 of another barcode $b'$ only if $d_H(b, b') \le j + 1$ (triangle inequality), that is $j \ge 3$. So reads with 2 errors are always detected (undetermined), and only reads with 3 or more errors can be misassigned. Correcting 2 errors needs $d_{\min} \ge 5$ ([[Hamming Distance#Deeper (L2)]]).

> [!question] Exercise 3 (L2, Python)
> Compute the fraction of reads recovered with $k = 0$ and $k = 1$ for two 8-base indexes at a 1 % error rate per base, then multiply by the 99 % of reads not swapped. Compare with the simulation.

> [!success]- Solution
> ```python
> import math
>
> e = 0.01
> p0 = (1 - e) ** 16
> p1 = ((1 - e) ** 8 + 8 * e * (1 - e) ** 7) ** 2
> print(round(p0, 4), round(p1, 4), round(p0 * 0.99, 4), round(p1 * 0.99, 4))
> # 0.8515 0.9946 0.8429 0.9847
> ```
> Prediction 84.3 % and 98.5 % correct; the simulation gave 84,399 and 98,434 of 100,000. Tolerating one error per index recovers almost all reads lost to random errors.

> [!question] Exercise 4 (L3)
> In the simulation, why does the unique dual design end with about 1 % "unexpected pair" while the combinatorial one ends with about 1 % "wrong sample"? You must pool 16 cell-free DNA samples to look for variants at 0.5 % allele frequency: which design, and what else would you measure?

> [!success]- Solution
> In both designs 1 % of reads get another library's i5. Under unique dual indexing the swapped pair matches no sample and is flagged; under combinatorial indexing it is another sample's valid pair. For 0.5 % variants, a 1 % misassignment rate exceeds the signal: use unique dual indexes, discard unexpected pairs,[^costello] and use their count to estimate the residual swap rate; also check the undetermined bin and consider fewer samples per pool.

> [!question] Exercise 5 (L3, Python)
> Write a quality-aware assignment that returns the posterior of each barcode. Apply it to the index `ACGTGC` with qualities `[35, 35, 3, 35, 35, 3]`, then with all qualities 35. Explain why the first result contradicts Hamming matching.

> [!success]- Solution
> ```python
> def index_likelihood(observed, quals, barcode):
>     """P(observed index read | true barcode), errors independent, each wrong base equally likely."""
>     like = 1.0
>     for o, q, b in zip(observed, quals, barcode):
>         p = 10 ** (-q / 10)
>         like *= (1 - p) if o == b else p / 3
>     return like
>
>
> def assign(observed, quals, barcodes):
>     likes = {b: index_likelihood(observed, quals, b) for b in barcodes}
>     total = sum(likes.values())
>     return {b: round(v / total, 4) for b, v in likes.items()}
>
>
> b1, b2 = "ACGTAC", "ACTTGG"
> print(assign("ACGTGC", [35, 35, 3, 35, 35, 3], [b1, b2]))
> print(assign("ACGTGC", [35] * 6, [b1, b2]))
> ```
> Output: `{'ACGTAC': 0.0009, 'ACTTGG': 0.9991}`, then `{'ACGTAC': 0.9999, 'ACTTGG': 0.0001}`. Hamming picks `ACGTAC` (distance 1 against 2). But its single mismatch is at a confident Q35 base, while the two mismatches with `ACTTGG` are at Q3 bases, which are wrong half the time: the likelihood favours `ACTTGG`. With uniform qualities the two methods agree.

## Mastery checklist

- [ ] 1 Recognized: I can state what demultiplexing takes as input and produces, and what an undetermined read is.
- [ ] 2 Understood: I can explain the link between $d_{\min}$ and the mismatch tolerance, and why unique dual indexes detect swaps that combinatorial ones miss.
- [ ] 3 Practiced: I can implement table-based demultiplexing with collision handling and compute recovery rates in Python.
- [ ] 4 Applied: in [[10-genomic-pipeline]], I demultiplexed a real pooled run (or checked the vendor output), inspected the undetermined indexes and the per-sample counts.
- [ ] 5 Explained: I can explain sources of sample misassignment, how to measure them, and when they matter for variant calling.

## References

[^kircher]: [[Kircher 2012 - Double Indexing Overcomes Inaccuracies in Multiplex Sequencing on the Illumina Platform]], *Nucleic Acids Research* 40(1):e3 (pooling indexed libraries; about 0.3 % misidentification with single indexing; mixed clusters and other causes; double indexing as remedy; risk for rare variants).
[^costello]: [[Costello 2018 - Characterization and Remediation of Sample Index Swaps by Non-Redundant Dual Indexing]], *BMC Genomics* 19:332 (index swapping at 0.2 % to 6 % on patterned flow cells; non-redundant dual indexes, 96 i7 and 96 i5; sensitive applications).
[^hamady]: [[Hamady 2008 - Error-Correcting Barcoded Primers for Pyrosequencing Hundreds of Samples in Multiplex]], *Nature Methods* 5(3):235-237 (Hamming-code barcodes; up to 1,544 samples per run; 92 % of assignment errors corrected).
