---
aliases:
  - Read Alignment
  - Short-Read Mapping
  - Short-Read Alignment
  - Mapping
  - Alignement des lectures
tags:
  - type/concept
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Sequencing Read]]"
  - "[[FASTQ Format]]"
  - "[[SAM Format]]"
  - "[[Reference Genome]]"
  - "[[Burrows-Wheeler Transform]]"
  - "[[Suffix Array]]"
  - "[[FM-Index]]"
  - "[[Semi-Global Alignment]]"
  - "[[Reverse Complement]]"
related:
  - "[[Seed and Extend]]"
  - "[[Mapping Quality]]"
  - "[[Paired-End Read]]"
  - "[[Read Trimming]]"
  - "[[Duplicate Read]]"
  - "[[Sequencing Coverage]]"
  - "[[Spliced Read Alignment]]"
  - "[[Long-Read Alignment]]"
  - "[[Minimizer]]"
  - "[[Genomic File Indexing]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Li 2009 - Fast and Accurate Short Read Alignment with Burrows-Wheeler Transform]]"
  - "[[Langmead 2009 - Ultrafast and Memory-Efficient Alignment of Short DNA Sequences to the Human Genome]]"
  - "[[Langmead 2012 - Fast Gapped-Read Alignment with Bowtie 2]]"
  - "[[Li 2008 - Mapping Short DNA Sequencing Reads and Calling Variants Using Mapping Quality Scores]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]]"
  - "[[GA4GH hts-specs]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
---

# Read Mapping

> [!abstract]
> Read mapping places each of millions of short reads at the position and strand of a reference genome where it aligns best, despite sequencing errors and real differences, by indexing the reference once (an FM-index) and searching it with short exact seeds that are then extended into full alignments.

## Definition

**Read mapping** (short-read alignment) is the task of finding, for every read of a sequencing run, the location and strand in a reference sequence from which the read most likely comes, together with an alignment of the read to that location that tolerates mismatches and small gaps.[^li09][^compeau] The output is one alignment record per read in [[SAM Format|SAM/BAM]], with position, strand, [[SAM Format#CIGAR|CIGAR]] and a confidence ([[Mapping Quality]]).[^sam]

## Why it matters

- **Resequencing is built on it.** Short-read genome sequencing reads a new sample and compares the reads with a reference to find variation;[^bentley] every variant call, coverage track or count of RNA-seq reads starts from where the reads were placed ([[Variant Calling]], [[Sequencing Coverage]]).
- **Errors propagate.** A read placed in the wrong copy of a repeat produces false variants at one place and missing ones at the other; read ends of adapter or poor quality lower alignment scores ([[Read Trimming]]).
- **It is a stage of [[10-genomic-pipeline]]**, and the textbook application of string indexes: suffix arrays and the Burrows-Wheeler transform are taught for exactly this problem.[^compeau]

## Core (L2)

### The scale of the problem

A human genome run gives about $N = 10^8$ to $10^9$ reads of $L = 100$-$150$ bp against a reference of $G \approx 3.1 \times 10^9$ bp.[^nurk] Comparing each read with every reference position costs about $N \cdot G \cdot L$: $3 \times 10^{19}$ base comparisons for $10^8$ reads (computed below). The answer is to **index the reference once** and query it with each read.

### Indexing the reference: the FM-index

Early short-read aligners used hash tables of the reads or of short words; BWA and Bowtie (2009) instead searched a Burrows-Wheeler index of the reference.[^li09][^bowtie] The [[FM-Index]] built on the [[Burrows-Wheeler Transform]] counts the occurrences of a pattern by backward search in time proportional to the pattern length, independent of $G$, and returns them as an interval of the [[Suffix Array]]. It is also compressed: Bowtie's human index used about 1.3 GB of memory,[^bowtie] where a plain suffix array with 4-byte positions would need about $4 \times 3.1 \times 10^9 \approx 12$ GB.

### From exact to approximate matches

A read rarely matches the reference exactly: it carries sequencing errors and the sample's own variants ([[Single Nucleotide Polymorphism]], [[Indel]]). Two strategies extend exact search:

1. **Backtracking in the index.** BWA explores the backward search with mismatches and gaps allowed, for reads of the 2009 era.[^li09] The number of strings within $d$ mismatches of a read grows quickly with $d$ (Advanced (L3)).
2. **[[Seed and Extend]].** Find short exact (or ungapped) **seeds** in the index, then **extend** each candidate into a full gapped alignment by dynamic programming. Bowtie 2 does exactly this, with SIMD-accelerated dynamic programming.[^bowtie2] The **pigeonhole principle** makes seeds safe: if a read aligns with at most $d$ differences, then splitting it into $d + 1$ non-overlapping pieces leaves at least one piece without any difference, which occurs exactly in the reference.[^compeau]

### Strand, mode, choice and output

- **Both strands.** A read may come from either strand, so the read and its [[Reverse Complement|reverse complement]] are both searched. SAM stores the sequence as on the forward strand and sets FLAG bit 16 for a reverse-strand alignment.[^sam]
- **End-to-end or local.** In end-to-end mode every read base must be aligned (a [[Semi-Global Alignment]]: the read globally, the reference locally); in local mode, read ends may be **soft-clipped** if that raises the score.[^bowtie2] Local mode absorbs adapter tails and poor ends; end-to-end mode penalizes them ([[Read Trimming]]).
- **Choosing.** The best-scoring placement is reported. When several are equally good (a read inside a repeat), the read is **multi-mapping**: MAQ placed such reads at one of the positions at random with mapping quality 0,[^maq] and SAM marks extra placements as secondary ([[Mapping Quality]]).
- **Pairs.** The two reads of a fragment must map close together, in the expected orientation; a mate in unique sequence can anchor a mate in a repeat ([[Paired-End Read]]).
- **Output.** SAM records, then BAM sorted by coordinate and indexed for region queries ([[SAM Format]], [[Genomic File Indexing]]).

```mermaid
flowchart LR
    R["Reference FASTA"] -->|"once"| I["FM-index<br/>(BWT + sampled SA)"]
    Q["Reads (FASTQ)<br/>read + reverse complement"] --> S["Seeds:<br/>exact lookups<br/>in the index"]
    I --> S
    S --> C["Candidate<br/>positions"]
    C --> E["Extension:<br/>DP alignment,<br/>end-to-end or local"]
    E --> B["Best hit, ties,<br/>MAPQ, mate check"]
    B --> O["SAM → sorted,<br/>indexed BAM"]
```

## Advanced (L3)

- **Why backtracking explodes.** A read of length $L$ has $\sum_{i=0}^{d} \binom{L}{i} 3^i$ neighbours within $d$ mismatches: 301 for $L = 100, d = 1$; 44 851 for $d = 2$; 4 410 751 for $d = 3$. Searching all of them in the index is hopeless beyond a few differences, which is why gapped alignment of longer reads moved to seed and extend.[^bowtie2]
- **Seed length is a trade-off.** Long seeds have few chance hits (Mathematical representation) but survive fewer errors; short seeds are sensitive but return thousands of candidates to verify. The sensitivity curve is computed in Exercise 4.
- **Reference bias.** A read carrying a non-reference allele has one more difference than the same read with the reference allele; near other variants or errors this can push it below the seed guarantee or the score threshold, so the alternative allele is under-counted (Exercise 5). Variant callers inherit this bias ([[Variant Calling]]).
- **Beyond short DNA reads.** RNA reads span exon junctions and need spliced alignment ([[Spliced Read Alignment]]); long, error-prone reads are mapped with [[Minimizer|minimizer]] seeds and chaining ([[Long-Read Alignment]]).

## Mathematical representation

Let $R \in \Sigma^G$ be the reference ($\Sigma = \{A, C, G, T\}$), $r \in \Sigma^L$ a read and $\bar r$ its reverse complement. For a strand $s \in \{+, -\}$ and a position $i$, let $\sigma(r_s, R, i)$ be the score of the best alignment of the whole read ($r_+ = r$, $r_- = \bar r$) to a substring of $R$ starting near $i$ (semi-global). Mapping returns

$$(\hat\imath, \hat s) = \arg\max_{i, s} \sigma(r_s, R, i),$$

with the best score $S_1$ and the second-best $S_2$; $S_1 = S_2$ means a multi-mapping read, and the gap $S_1 - S_2$ drives [[Mapping Quality]].

> [!tip] In plain words
> Try every position on both strands, score how well the read fits there, and return the place with the highest score. $\arg\max$ means "where the maximum is", not how high it is.

**Chance hits of a seed.** In a random genome with independent uniform bases, a given $k$-mer occurs at a given position and strand with probability $4^{-k}$, so the expected number of chance occurrences over both strands is

$$E[\text{hits}] \approx \frac{2G}{4^k}.$$

> [!tip] In plain words
> The number of places to try, $G$ positions on 2 strands, times the chance that $k$ random letters are the right ones. Each extra letter in the seed divides the number of accidental hits by 4.

For $G = 3.1 \times 10^9$, this is 370 for $k = 12$, 1.4 for $k = 16$ and 0.0056 for $k = 20$ (code output below): seeds must be about 16-20 bp before a random hit becomes rare. Real genomes are repetitive, so real seed hit counts are larger.

**Pigeonhole.** If $r$ aligns to $R[i..i+L)$ with at most $d$ mismatches, cut $r$ into $d + 1$ pieces of length $\lfloor L/(d+1) \rfloor$: at most $d$ pieces contain a mismatch, so at least one matches exactly, at offset $j$, and the lookup of piece $j$ returns position $i + j$, hence the candidate $i$.[^compeau]

## Computational representation

A toy mapper on an invented 29.8 kb reference containing an exact 400 bp duplication. For readability, a suffix array searched by binary search stands in for the FM-index: both return the same interval of sorted suffixes. Reads are simulated from a sample with 30 invented SNPs, with 0.5 % sequencing errors, on random strands.

```python
import random

COMPLEMENT = str.maketrans("ACGT", "TGCA")

def reverse_complement(s: str) -> str:
    return s.translate(COMPLEMENT)[::-1]

def suffix_array(text: str, depth: int = 32) -> list[int]:
    """Suffix starts sorted by their first `depth` characters (enough for seeds up to `depth` bases)."""
    return sorted(range(len(text)), key=lambda i: text[i:i + depth])

def sa_interval(text: str, sa: list[int], pattern: str) -> tuple[int, int]:
    """Half-open range of the suffix array whose suffixes start with pattern (the FM-index returns the same range)."""
    m, lo, hi = len(pattern), 0, len(sa)
    while lo < hi:                                   # first suffix >= pattern
        mid = (lo + hi) // 2
        if text[sa[mid]:sa[mid] + m] < pattern:
            lo = mid + 1
        else:
            hi = mid
    first, hi = lo, len(sa)
    while lo < hi:                                   # first suffix whose prefix > pattern
        mid = (lo + hi) // 2
        if text[sa[mid]:sa[mid] + m] <= pattern:
            lo = mid + 1
        else:
            hi = mid
    return first, lo

def map_read(read: str, ref: str, sa: list[int], max_diff: int = 3, accept: int = 6):
    """Pigeonhole seed-and-verify: max_diff + 1 disjoint exact seeds per strand, ungapped verification.
    Returns candidate placements (mismatches, 0-based pos, strand), best first."""
    L = len(read)
    seed_len = L // (max_diff + 1)
    hits = {}
    for strand, seq in (("+", read), ("-", reverse_complement(read))):
        for j in range(max_diff + 1):
            off = j * seed_len
            lo, hi = sa_interval(ref, sa, seq[off:off + seed_len])
            for k in range(lo, hi):
                pos = sa[k] - off
                if 0 <= pos <= len(ref) - L and (pos, strand) not in hits:
                    hits[(pos, strand)] = sum(a != b for a, b in zip(seq, ref[pos:pos + L]))
    return sorted((mm, pos, s) for (pos, s), mm in hits.items() if mm <= accept)

# ---- invented reference with one exact 400 bp duplication, and a sample with SNPs ----
rng = random.Random(11)
def random_dna(n): return "".join(rng.choice("ACGT") for _ in range(n))
repeat = random_dna(400)
ref = random_dna(9000) + repeat + random_dna(10000) + repeat + random_dna(10000)   # 29 800 bp
sample = list(ref)
for p in rng.sample(range(len(ref)), 30):                     # 30 invented SNPs, about 1 per kb
    sample[p] = rng.choice([b for b in "ACGT" if b != ref[p]])
sample = "".join(sample)
sa = suffix_array(ref)

L, ERR = 100, 0.005
outcome = {"unique, correct": 0, "unique, wrong": 0, "tie (multi-mapping)": 0, "unmapped": 0}
diffs, sam_lines = [], []
for r in range(3000):
    pos = rng.randrange(len(ref) - L + 1)
    strand = rng.choice("+-")
    frag = "".join(b if rng.random() > ERR else rng.choice([x for x in "ACGT" if x != b])
                   for b in sample[pos:pos + L])
    read = frag if strand == "+" else reverse_complement(frag)   # what the sequencer reports
    hits = map_read(read, ref, sa)
    diffs.append(sum(a != b for a, b in zip(frag, ref[pos:pos + L])))
    if not hits:
        outcome["unmapped"] += 1
        continue
    best = [h for h in hits if h[0] == hits[0][0]]
    if len(best) > 1:
        outcome["tie (multi-mapping)"] += 1
    elif (best[0][1], best[0][2]) == (pos, strand):
        outcome["unique, correct"] += 1
    else:
        outcome["unique, wrong"] += 1
    mm, p, s = best[0]
    if len(sam_lines) < 2 or (len(sam_lines) == 2 and s == "-"):
        seq = read if s == "+" else reverse_complement(read)  # SAM stores the forward-strand sequence
        sam_lines.append(f"read{r}\t{16 if s == '-' else 0}\tchrToy\t{p + 1}\t255\t{L}M\t*\t0\t0\t{seq[:12]}...\tNM:i:{mm}")

print(outcome)
print("true differences per read:", {d: diffs.count(d) for d in sorted(set(diffs))})
print("\n".join(sam_lines))

# ---- chance hits and naive cost ----
for G in (5e6, 3.1e9):
    print(f"G={G:.1e}", {k: round(2 * G / 4 ** k, 4) for k in (10, 12, 16, 20, 25)})
print(f"naive comparisons: {1e8 * 3.1e9 * 100:.1e}")
```

Output:

```text
{'unique, correct': 2933, 'unique, wrong': 0, 'tie (multi-mapping)': 66, 'unmapped': 1}
true differences per read: {0: 1633, 1: 1014, 2: 287, 3: 48, 4: 18}
read0	0	chrToy	25483	255	100M	*	0	0	CGACGCTGCTAG...	NM:i:1
read1	0	chrToy	11174	255	100M	*	0	0	GTACATACTAAC...	NM:i:0
read3	16	chrToy	15885	255	100M	*	0	0	ACCCGCATGGAT...	NM:i:0
G=5.0e+06 {10: 9.5367, 12: 0.596, 16: 0.0023, 20: 0.0, 25: 0.0}
G=3.1e+09 {10: 5912.7808, 12: 369.5488, 16: 1.4435, 20: 0.0056, 25: 0.0}
naive comparisons: 3.1e+19
```

What it shows:

- **Every read with at most 3 differences is found**, as the pigeonhole argument guarantees; the single unmapped read has 4 differences, one in each seed.
- **66 reads (2.2 %) tie** between the two copies of the duplication: a read lying entirely inside a 400 bp exact repeat has two perfect placements, and no aligner can choose. The expected fraction is $2 \times 301 / 29\,701 = 2.0\,\%$ of start positions.
- **SAM fields**: POS is 1-based, FLAG 16 marks the reverse strand and the stored sequence is the reverse complement of the read; MAPQ is 255, "not available",[^sam] because this toy does not compute it ([[Mapping Quality]]). A real mapper writes these records to BAM, which is then sorted and indexed.

## Worked example

> [!example] Seeding and verifying one read by hand (invented data)
> Reference (33 bp, 0-based positions):
>
> ```text
>           0         1         2         3
>           012345678901234567890123456789012
>           GATTACAGGCTTACCGATCGGCTTACCGATAGT
> ```
>
> Read `GCTTACGGATAG` (12 bp), at most $d = 1$ mismatch allowed, so $d + 1 = 2$ seeds of 6 bp.
>
> 1. **Seed 1** `GCTTAC` (offset 0): its suffix-array interval is rows [19, 21), i.e. positions 8 and 20. Candidates: 8 and 20.
> 2. **Seed 2** `GGATAG` (offset 6): empty interval, no candidate. (The read's mismatch sits in this seed.)
> 3. **Reverse strand**: neither seed of `CTATCCGTAAGC` occurs.
> 4. **Verify** each candidate over the whole read:
>
> ```text
> pos 20  GCTTACCGATAG     pos 8   GCTTACCGATCG
>         ||||||.|||||             ||||||.|||.|
> read    GCTTACGGATAG     read    GCTTACGGATAG      1 mismatch vs 2 mismatches
> ```
>
> 5. **Report** position 20 (POS 21 in SAM, CIGAR `12M`, `NM:i:1`). The second candidate is only one mismatch worse: the placement is plausible but not certain, which is exactly what [[Mapping Quality]] quantifies.

## Common misconceptions

> [!warning] "The mapper finds where the read really comes from"
> It finds where the read aligns best **in the reference**. If the true source is missing from the reference (a gap, a sample-specific insertion, a contaminant), the read is placed at the most similar sequence that is present, sometimes with high confidence.

> [!warning] "An unmapped read is a bad read"
> Reads fail to map because of adapter, too many differences for the seeds, sequence absent from the reference or the wrong reference. Check those before discarding them; the unmapped fraction is a QC metric, not noise ([[Read Quality Control]]).

> [!warning] "Indexes make mapping exact and complete"
> The FM-index makes **exact** lookups fast. Every guarantee about inexact matches comes from the search strategy (pigeonhole seeds, backtracking limits), and mappers trade sensitivity for speed with heuristics: two mappers can disagree on the same read.

> [!warning] "Mapping and alignment are the same step"
> Mapping decides **where** (candidate positions); alignment decides **how** (CIGAR, gaps) at a chosen position. Seed-and-extend tools do both, but a seed hit is not yet an alignment ([[Seed and Extend]]).

## Exercises

> [!question] Exercise 1 (L2)
> Compare the naive cost of mapping $10^8$ reads of 100 bp to a 3.1 Gb genome with the cost of FM-index lookups of 4 seeds of 25 bp per read and strand, counting one step per seed base.

> [!success]- Solution
> Naive: $10^8 \times 3.1 \times 10^9 \times 100 = 3.1 \times 10^{19}$ comparisons. Seeds: $10^8 \times 2 \times 4 \times 25 = 2 \times 10^{10}$ index steps, plus verification of the candidates (a few hundred base comparisons per read when seeds are specific). The index removes the factor $G$: the cost no longer depends on the genome size, only on the reads and the number of candidates. Building the index is paid once per reference.

> [!question] Exercise 2 (L2)
> Using $E[\text{hits}] \approx 2G/4^k$ and the output above, choose the shortest seed with fewer than 0.01 expected chance hits for a 5 Mb bacterial genome and for the human genome. Why are real hit counts higher?

> [!success]- Solution
> Bacterium: $k = 15$, with $10^7 / 4^{15} = 0.0093$ (the table shows 0.0023 for $k = 16$ and 0.6 for $k = 12$). Human: $k = 20$ gives 0.0056, while $k = 19$ gives 0.023 and $k = 16$ still 1.4. The random-genome model ignores repeats, low-complexity sequence and gene families: a seed from an *Alu* element or a satellite has thousands of real occurrences, which no seed length removes ([[Mapping Quality]]).

> [!question] Exercise 3 (L2)
> Reads are 150 bp and you want every placement with at most 4 differences. How many seeds, of which length? Does an insertion break the pigeonhole guarantee?

> [!success]- Solution
> $d + 1 = 5$ seeds of 30 bp. A single-base insertion is one edit: it lies in one piece, so at least 4 pieces are still exact. But the pieces downstream of it match the reference one position further than expected, so their candidate start is off by one. The guarantee that some seed matches still holds; the verification must be a gapped (banded) alignment around the candidate, not a plain Hamming comparison ([[Semi-Global Alignment]]).

> [!question] Exercise 4 (L3, Python)
> Continuing the code above, measure how often the true placement is found when a read from unique sequence carries 3, 5, 8 or 12 differences, with 4 seeds of 25 bp ($d = 3$) and with 8 seeds of 12 bp ($d = 7$).

> [!success]- Solution
> ```python
> def sensitivity(n_diff: int, max_diff: int, trials: int = 400) -> float:
>     found = 0
>     for _ in range(trials):
>         pos = rng.randrange(9000)                        # unique part of ref
>         frag = list(ref[pos:pos + L])
>         for p in rng.sample(range(L), n_diff):
>             frag[p] = rng.choice([b for b in "ACGT" if b != frag[p]])
>         hits = map_read("".join(frag), ref, sa, max_diff=max_diff, accept=L)
>         found += any(h[1] == pos and h[2] == "+" for h in hits)
>     return found / trials
> for d in (3, 5, 8, 12):
>     print(d, [round(sensitivity(d, k), 3) for k in (3, 7)])
> # 3 [1.0, 1.0]
> # 5 [0.723, 1.0]
> # 8 [0.4, 0.998]
> # 12 [0.11, 0.887]
> ```
>
> Within the guarantee ($\le d$ differences) sensitivity is 1; beyond it, it decays, slowly for short seeds. The price of 12 bp seeds would appear on a human genome: about 370 chance hits per seed and strand to verify (Mathematical representation), against almost none for 25 bp seeds.

> [!question] Exercise 5 (L3)
> At a heterozygous site, reference-allele reads have at most 3 differences and are always found, while alternative-allele reads, in a region with other nearby variants, carry 5 differences and are found with probability 0.723 (Exercise 4, $d = 3$). What allele fraction does the mapper report instead of 0.5? Name two ways to reduce this bias.

> [!success]- Solution
> Alternative reads kept: $0.5 \times 0.723 = 0.36$; reference reads: $0.5$. Observed fraction $0.36 / (0.36 + 0.5) = 0.42$. A caller expecting 0.5 for a heterozygote sees fewer alternative reads than it should. Remedies: more sensitive seeding (more, shorter seeds, at a higher verification cost), local mode or a higher score tolerance, and references that include known alternative alleles so that they do not count as differences.

## Mastery checklist

- [ ] 1 Recognized: I can state what read mapping produces (position, strand, CIGAR, MAPQ in SAM) and name BWA and Bowtie 2 as FM-index mappers.
- [ ] 2 Understood: I can explain why the reference is indexed, what the FM-index returns, the pigeonhole seed argument, both strands, end-to-end versus local mode and multi-mapping.
- [ ] 3 Practiced: I can run the toy seed-and-verify mapper, compute chance seed hits and measure sensitivity as differences grow.
- [ ] 4 Applied: in [[10-genomic-pipeline]], I index a real reference, map real reads with BWA or Bowtie 2, and explain the mapping rate, the multi-mapping fraction and the unmapped reads.
- [ ] 5 Explained: I can teach the speed/sensitivity trade-off of seeds, reference bias and why a mapper's answer is conditional on the reference.

## References

[^li09]: [[Li 2009 - Fast and Accurate Short Read Alignment with Burrows-Wheeler Transform]], *Bioinformatics* 25(14):1754-1760 (backward search over the BWT of the reference with mismatches and gaps; hash-based predecessors; SAM output).
[^bowtie]: [[Langmead 2009 - Ultrafast and Memory-Efficient Alignment of Short DNA Sequences to the Human Genome]], *Genome Biology* 10(3):R25 (Burrows-Wheeler index of the human genome, about 1.3 GB).
[^bowtie2]: [[Langmead 2012 - Fast Gapped-Read Alignment with Bowtie 2]], *Nature Methods* 9(4):357-359 (ungapped seeds in the FM-index, SIMD dynamic-programming extension); Bowtie 2 manual for the end-to-end and local modes.
[^maq]: [[Li 2008 - Mapping Short DNA Sequencing Reads and Calling Variants Using Mapping Quality Scores]], *Genome Research* 18(11):1851-1858 (equally good placements: one chosen at random, mapping quality 0).
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Locate Disease-Causing Mutations?" (read mapping with suffix arrays and the Burrows-Wheeler transform; approximate matching by splitting the pattern into exact pieces).
[^bentley]: [[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]], *Nature* 456(7218):53-59 (resequencing: short reads compared with a reference to find variation).
[^sam]: [[GA4GH hts-specs]], `SAMv1`, §1.4 "The alignment section: mandatory fields" (FLAG 0x10, sequence stored on the forward strand, POS 1-based, MAPQ 255 = unavailable).
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], *Science* 376:44-53 (T2T-CHM13, 3.055 Gbp).
