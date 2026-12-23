---
aliases:
  - PCR Duplicate
  - Optical Duplicate
  - Duplicate Marking
  - Read Deduplication
  - Doublon de lecture
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Sequencing Library Preparation]]"
  - "[[Polymerase Chain Reaction]]"
  - "[[Read Mapping]]"
  - "[[SAM Format]]"
  - "[[Paired-End Read]]"
  - "[[Binomial Distribution]]"
related:
  - "[[Library Complexity]]"
  - "[[Unique Molecular Identifier]]"
  - "[[Variant Calling]]"
  - "[[Genotype Likelihood]]"
  - "[[Sequencing Coverage]]"
  - "[[Mapping Quality]]"
  - "[[Read Quality Control]]"
  - "[[Next-Generation Sequencing]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[GA4GH hts-specs]]"
  - "[[Picard]]"
  - "[[Ebbert 2016 - Evaluating the Necessity of PCR Duplicate Removal from Next-Generation Sequencing Data and a Comparison of Approaches]]"
  - "[[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]]"
  - "[[Aird 2011 - Analyzing and Minimizing PCR Amplification Bias in Illumina Sequencing Libraries]]"
  - "[[Nielsen 2011 - Genotype and SNP Calling from Next-Generation Sequencing Data]]"
---

# Duplicate Read

> [!abstract]
> Duplicate reads are several reads of one and the same library molecule, made by PCR or by the optics of the sequencer; they look like independent evidence but are not, so they are found by their mapping coordinates and flagged before variant calling.

## Definition

**Duplicate reads** (or read pairs) are reads that come from the same original molecule of the sequencing library instead of from distinct molecules.[^ebbert] Two kinds are distinguished:[^samfields]

- **PCR duplicates**: library amplification makes copies of each template, and several copies of one template bind the flow cell and are each sequenced.[^ebbert]
- **Optical duplicates**: a single cluster is detected as two clusters close together on the flow cell; MarkDuplicates calls two duplicate clusters optical when they are within a maximum distance in image coordinates (by default 100 for unpatterned Illumina flow cells, 2500 recommended for patterned ones).[^picard]

SAM flags both kinds with FLAG bit 0x400, "PCR or optical duplicate".[^samfields]

## Why it matters

- **False evidence for variants.** Duplicates are removed or flagged mainly because they can produce false-positive variant calls:[^ebbert] one molecule read ten times is counted as ten observations, errors included ([[Variant Calling]]).
- **Overstated depth.** Depth counts reads, but information comes from molecules: a 30x region made of 3 molecules read 10 times each holds the information of 3x ([[Sequencing Coverage]]).
- **A library diagnostic.** The duplication rate measures how many distinct molecules the library contained ([[Library Complexity]], [[Sequencing Library Preparation#Mathematical representation]]); MarkDuplicates also estimates library size, less accurately when optical duplicates are not counted.[^picard]
- **Lab project.** Duplicate marking is the stage of [[10-genomic-pipeline]] between [[Read Mapping]] and calling.

## Core (L2)

### How duplicates arise

On Illumina instruments, single library molecules are captured on the flow cell and amplified in place into clonal clusters, each read as one read or pair.[^bentley] Whatever the library contains is what is sampled: several PCR copies of one molecule give PCR duplicates, and a mis-segmented cluster gives optical duplicates.

```mermaid
flowchart LR
    M["Library molecule<br/>(one fragment)"] -->|"library PCR"| C["Copies<br/>(identical ends)"]
    C --> F1["Cluster 1"]
    C --> F2["Cluster 2<br/>(other tile)"]
    F1 --> R1["read pair"]
    F2 --> R2["PCR duplicate"]
    F1 -.->|"one cluster seen<br/>as two nearby"| R3["optical duplicate"]
```

### Finding them after mapping

Without a molecular tag, the identity of a molecule is inferred from where its reads map. MarkDuplicates compares the 5' positions of reads and of read pairs:[^picard] two pairs whose reads start at the same reference positions with the same orientations are presumed copies of one fragment. The 5' ends are the fragment's ends, fixed by fragmentation; the 3' end of a read depends on read length and trimming ([[Read Trimming]]). Soft-clipped bases must be counted back to recover the true 5' end, otherwise two copies clipped differently would not match (Mathematical representation).

In each set, one representative is kept (a natural choice is the read or pair with the best base qualities) and the others are flagged 0x400; flagging rather than deleting keeps the reads for QC. Within a set, pairs whose clusters lie within the optical distance (on the same tile, from coordinates encoded in the read names) are counted as optical.[^picard]

### Why they bias variant calling

Genotype likelihoods are computed from the reads at a site and their base qualities,[^nielsen] as products over reads assumed to be **independent** observations ([[Genotype Likelihood]]). Duplicates break that assumption in two ways:

1. **Copied errors.** A polymerase error made in an early PCR cycle is inherited by a large part of the molecule's descendants. Its duplicates show the same wrong base with high base quality, a pattern that independent sequencing errors almost never produce: 5 identical "alternative" bases among 300 reads at Q30 has probability $7.4 \times 10^{-8}$ under the error model (computed below).
2. **Distorted allele fractions.** If few molecules cover a heterozygous site and one is over-amplified (amplification is uneven, for example with GC content),[^aird] reads over-represent one allele.

After marking, each molecule counts once: in the simulation below, 3 false calls on a reference-only region disappear. The size of the effect depends on the design: on human whole genomes at about 37x, about 92 % of variants were called whether duplicates were removed or not, and removal had little effect on accuracy.[^ebbert] Duplicates matter most when reads per molecule are high: low input, small targets, deep sequencing.

### Chance duplicates

Distinct molecules can share coordinates by chance, and coordinate-based marking then discards real data. For single-end reads at high depth this is large: about 15 % of reads for a 5 Mb bacterial genome at 100x (computed below). Pairs are much safer, because both ends must match. Two designs must never be deduplicated by coordinates: **amplicons**, where all reads start at the primers by construction, and highly expressed RNA-seq genes, where many independent fragments share ends. [[Unique Molecular Identifier|UMIs]], random tags added before amplification, separate the two cases.

## Advanced (L3)

- **Duplication curves estimate complexity.** The duplicate fraction as a function of reads sequenced follows from the number of distinct molecules (Poisson sampling, [[Sequencing Library Preparation#Mathematical representation]]); inverting it estimates library size and the gain from deeper sequencing ([[Library Complexity]]). Optical duplicates must be excluded from that estimate, since they say nothing about the library.[^picard]
- **UMI-aware marking.** With UMIs, the key becomes (coordinates, UMI). UMIs can collide (two molecules, same position, same tag) and carry sequencing errors themselves, so UMI tools cluster near-identical tags; the collision probability is a birthday problem (Exercise 5).
- **When to keep duplicates.** In deep, complex human libraries removal changed little;[^ebbert] in RNA-seq quantification and amplicon panels, coordinate-based removal does harm. The decision belongs to the design, not to the pipeline template.

## Mathematical representation

**Duplicate key.** For a read with alignment start POS (1-based), CIGAR reference span $\ell$ and soft clips $s_{\text{lead}}$ and $s_{\text{trail}}$ ([[SAM Format#CIGAR]]), the unclipped 5' end is

$$p_5 = \begin{cases} \text{POS} - s_{\text{lead}} & \text{forward strand,} \\ \text{POS} + \ell - 1 + s_{\text{trail}} & \text{reverse strand.} \end{cases}$$

> [!tip] In plain words
> Find where the read really started, including the bases clipped by the aligner. On the forward strand, go back from POS by the clipped bases. On the reverse strand, the read starts at its right end: go to the last aligned base and add them.

A pair's key is $k = (\text{chrom}, p_5^{(1)}, \text{strand}_1, p_5^{(2)}, \text{strand}_2)$; reads with equal keys form a duplicate set.

**Chance collisions.** If $N$ reads fall independently and uniformly on $K$ possible keys, the expected number of distinct keys is $K(1 - e^{-N/K})$ and the fraction of reads flagged although they are distinct molecules is

$$f_{\text{chance}} = 1 - \frac{K\,(1 - e^{-N/K})}{N} \approx \frac{N}{2K} \quad (N \ll K),$$

with $K = 2G$ for single-end reads (position and strand) and about $2G \cdot W$ for pairs with $W$ distinct insert sizes.

> [!tip] In plain words
> Throw $N$ balls at random into $K$ boxes: a few land in a box already taken, and these are the false duplicates. With 1 million reads and 100 million possible keys, about 0.5 % are flagged by accident.

**Evidence under independence.** With $n$ reads at a site and error probability $\varepsilon$, a specific wrong base has probability $\varepsilon/3$ per read, and the number of reads showing it is $X \sim \mathrm{Bin}(n, \varepsilon/3)$ ([[Binomial Distribution]]). The tail $P(X \ge a)$ is what a duplicate family makes artificially small: $a$ copies of one error are one event, not $a$.

## Computational representation

A reference-only toy: an invented 2 kb target region (the sample equals the reference), 300 or 3 000 molecules of 250-350 bp, 10 PCR cycles at 90 % efficiency with an invented, deliberately high polymerase error rate of $10^{-4}$ per base per copy, 3 000 read pairs of 2 × 100 bp sampled from the copies, sequencing errors at Q30. Any "variant" is false. A site is called when its most frequent alternative base is too frequent for independent errors ($P < 10^{-6}$).

```python
import math
import random

rng = random.Random(3)
REGION, L, EPS = 2000, 100, 1e-3                  # target region (bp), read length, sequencing error (Q30)
ref = "".join(rng.choice("ACGT") for _ in range(REGION))     # invented region; the sample equals the reference

def poisson(lam: float) -> int:
    k, p, u = 0, math.exp(-lam), rng.random()
    while u > p:
        u -= p
        k += 1
        p *= lam / k
    return k

def build_library(n_molecules: int, cycles: int = 10, efficiency: float = 0.9, pcr_error: float = 1e-4):
    """Each copy = (molecule id, tuple of PCR errors (position, base)); errors are inherited by descendants."""
    molecules = []
    for _ in range(n_molecules):
        length = rng.randint(250, 350)
        molecules.append((rng.randint(0, REGION - length), length))
    copies = [(m, ()) for m in range(n_molecules)]
    for _ in range(cycles):
        new = []
        for m, errs in copies:
            if rng.random() < efficiency:                # this copy is duplicated in this cycle
                start, length = molecules[m]
                extra = []
                for _ in range(poisson(pcr_error * length)):
                    p = start + rng.randrange(length)
                    extra.append((p, rng.choice([b for b in "ACGT" if b != ref[p]])))
                new.append((m, errs + tuple(extra)))
        copies += new
    return molecules, copies

def sequence(molecules, copies, n_pairs: int):
    """Sample read pairs from copies; return (dedup key, list of (position, base)) per pair."""
    pairs = []
    for m, errs in rng.choices(copies, k=n_pairs):
        start, length = molecules[m]
        seq = dict(errs)
        covered = list(range(start, start + L)) + list(range(start + length - L, start + length))
        bases = []
        for p in covered:
            b = seq.get(p, ref[p])
            if rng.random() < EPS:
                b = rng.choice([x for x in "ACGT" if x != b])
            bases.append((p, b))
        pairs.append(((start, start + length), bases))   # key: outer 5' ends of the pair
    return pairs

def binom_sf(a: int, n: int, p: float) -> float:
    """P(X >= a) for X ~ Bin(n, p), summed in log space."""
    total = 0.0
    for k in range(a, n + 1):
        lp = math.lgamma(n + 1) - math.lgamma(k + 1) - math.lgamma(n - k + 1) + k * math.log(p) + (n - k) * math.log1p(-p)
        if lp < -745:
            break
        total += math.exp(lp)
    return total

def false_calls(pairs, alpha: float = 1e-6) -> int:
    """Sites where the best alternative base is too frequent for independent sequencing errors."""
    counts = [dict() for _ in range(REGION)]
    for _, bases in pairs:
        for p, b in bases:
            counts[p][b] = counts[p].get(b, 0) + 1
    calls = 0
    for p, c in enumerate(counts):
        depth = sum(c.values())
        alt = max((v for b, v in c.items() if b != ref[p]), default=0)
        if alt and binom_sf(alt, depth, EPS / 3) < alpha:
            calls += 1
    return calls

def mark_duplicates(pairs):
    seen, kept = set(), []
    for key, bases in pairs:
        if key not in seen:
            seen.add(key)
            kept.append((key, bases))
    return kept

print(f"{'molecules':>9} {'pairs':>6} {'dup %':>6} {'calls (all)':>11} {'calls (dedup)':>13}")
for n_mol in (300, 3000):
    molecules, copies = build_library(n_mol)
    pairs = sequence(molecules, copies, 3000)
    kept = mark_duplicates(pairs)
    print(f"{n_mol:9d} {len(pairs):6d} {1 - len(kept) / len(pairs):6.1%} {false_calls(pairs):11d} {false_calls(kept):13d}")

# chance ("natural") duplicates among single-end reads: N reads over n_keys equally likely (position, strand) keys
def chance_duplicate_fraction(n_reads: float, n_keys: float) -> float:
    return 1 - n_keys * (1 - math.exp(-n_reads / n_keys)) / n_reads
G = 3.1e9
print(f"human 30x, 150 bp SE: {chance_duplicate_fraction(30 * G / 150, 2 * G):.4f}")
print(f"same, pairs with 200 distinct insert sizes: {chance_duplicate_fraction(30 * G / 300, 2 * G * 200):.6f}")
print(f"bacterium 5 Mb, 100x, 150 bp SE: {chance_duplicate_fraction(100 * 5e6 / 150, 2 * 5e6):.4f}")
print(f"binomial: 5 of 300 -> {binom_sf(5, 300, EPS / 3):.1e};  1 of 30 -> {binom_sf(1, 30, EPS / 3):.1e}")
print(f"UMI 8 nt, 50 molecules at one position: P(some UMI shared) = {1 - math.prod(1 - i / 4**8 for i in range(50)):.3f}")
```

Output:

```text
molecules  pairs  dup % calls (all) calls (dedup)
      300   3000  90.0%           3             0
     3000   3000  39.1%           0             0
human 30x, 150 bp SE: 0.0484
same, pairs with 200 distinct insert sizes: 0.000125
bacterium 5 Mb, 100x, 150 bp SE: 0.1496
binomial: 5 of 300 -> 7.4e-08;  1 of 30 -> 1.0e-02
UMI 8 nt, 50 molecules at one position: P(some UMI shared) = 0.019
```

What it shows: with 300 molecules, 3 000 pairs are 90 % duplicates, and three early PCR errors, each copied into many reads of one family, pass the independent-error test; marking duplicates removes all three. With 3 000 molecules the same number of pairs is 39 % duplicates, families are small, and no false call appears. Chance duplicates are about 5 % of single-end reads for a 30x human genome but about 0.01 % for pairs, and 15 % for a deeply sequenced bacterium: coordinate marking is only safe when keys are numerous compared with reads.

## Worked example

> [!example] Marking one duplicate set by hand (invented records)
> Five read pairs on `chr1`, all with read 1 forward and read 2 reverse. Unclipped 5' ends computed from POS and CIGAR; read names carry `tile:x:y`.
>
> | pair | R1 POS, CIGAR | R1 5' | R2 5' | tile:x:y | base-quality sum |
> |---|---|---:|---:|---|---:|
> | p1 | 10 000, `100M` | 10 000 | 10 299 | 1101:5000:3000 | 3 610 |
> | p2 | 10 000, `100M` | 10 000 | 10 299 | 1101:5040:3020 | 3 550 |
> | p3 | 10 000, `100M` | 10 000 | 10 299 | 2204:1200:800 | 3 580 |
> | p4 | 10 000, `100M` | 10 000 | 10 310 | 1101:9000:100 | 3 600 |
> | p5 | 10 003, `3S97M` | 10 000 | 10 299 | 1102:300:4000 | 3 400 |
>
> 1. **Keys.** p5's alignment starts at 10 003, but its 3 soft-clipped bases put the 5' end at $10\,003 - 3 = 10\,000$. Keys: p1, p2, p3 and p5 share (10 000 +, 10 299 −); p4 differs at its second end (a different fragment, 11 bp longer).
> 2. **Representative.** Keep p1 (highest base-quality sum); flag p2, p3 and p5 with 0x400.
> 3. **Optical or PCR.** p2 is on p1's tile at distance $\sqrt{40^2 + 20^2} = 44.7$ pixels, below 100: optical. p3 (other tile) and p5 (other tile) are PCR duplicates.
> 4. **Result.** 3 of 5 pairs flagged (60 %), from 2 distinct fragments. Without counting soft clips back, p5 would have escaped and contributed a second, non-independent observation.

## Common misconceptions

> [!warning] "Identical coordinates prove a duplicate"
> They make it likely, not certain. Independent molecules collide by chance, often for single-end reads at high depth (15 % in the bacterial example) and always in amplicon designs. Only UMIs identify molecules.

> [!warning] "Duplicates mean the sequencer misbehaved"
> PCR duplicates are made in the library, by amplification of a limited number of molecules; their rate depends on reads per molecule ([[Sequencing Library Preparation]]). Only optical duplicates come from the instrument.[^picard]

> [!warning] "Duplicate removal always improves variant calls"
> It removes non-independent evidence, which matters when molecules are few. In deep human whole genomes the calls barely changed,[^ebbert] and in RNA-seq or amplicons coordinate-based removal deletes real signal.

> [!warning] "Removing duplicates fixes a low-complexity library"
> It only stops overcounting. The information is the number of distinct molecules, which no software step increases ([[Library Complexity]]).

## Exercises

> [!question] Exercise 1 (L2)
> Decode SAM FLAG 1107, and say whether the read is counted when computing unique-fragment depth.

> [!success]- Solution
> $1107 = 1024 + 64 + 16 + 2 + 1$: duplicate (0x400), first in pair (0x40), reverse strand (0x10), properly paired (0x2), paired (0x1). It is a flagged duplicate, so it is excluded when counting unique fragments ([[SAM Format#FLAG]]).

> [!question] Exercise 2 (L2)
> A 5 Mb bacterial genome is sequenced to 100x with 150 bp single-end reads. Using the output, what fraction of reads would coordinate-based marking flag even if the library had no PCR duplicates? What would you do instead?

> [!success]- Solution
> About 15 % (0.1496): $N = 100 \times 5 \times 10^6 / 150 = 3.3 \times 10^6$ reads over $K = 10^7$ keys, $N/K = 0.33$. Use paired-end reads (both ends must coincide, which makes chance collisions rare), estimate the expected chance rate and compare it with the observed one, or add UMIs. Removing 15 % of real reads also biases depth-based analyses ([[Sequencing Coverage]]).

> [!question] Exercise 3 (L2)
> Using the binomial line of the output, explain why 5 alternative reads out of 300 trigger a call, while 1 out of 30 after deduplication does not, although the alternative fraction is about the same.

> [!success]- Solution
> Under independent errors, a specific wrong base appears in a read with probability $\varepsilon/3 = 3.3 \times 10^{-4}$. Five such reads among 300: $P = 7.4 \times 10^{-8}$, far below $10^{-6}$. One among 30: $P = 0.01$, unremarkable. The fraction (1.7 % versus 3.3 %) is not what the test sees; the test sees the number of independent observations. Five copies of one PCR error are one observation counted five times: deduplication restores the correct count.

> [!question] Exercise 4 (L3, Python)
> Continuing the code above, keep one library of 300 molecules and sequence 300, 1 000, 3 000 and 10 000 pairs. Report the duplicate rate, the distinct molecules seen and the false calls with and without marking. What does deeper sequencing buy?

> [!success]- Solution
> ```python
> molecules, copies = build_library(300)
> for n_pairs in (300, 1000, 3000, 10000):
>     pairs = sequence(molecules, copies, n_pairs)
>     kept = mark_duplicates(pairs)
>     print(f"{n_pairs:6d} pairs  dup {1 - len(kept) / len(pairs):6.1%}  distinct {len(kept):4d}  "
>           f"calls all {false_calls(pairs):2d}  dedup {false_calls(kept):2d}")
> #    300 pairs  dup  36.7%  distinct  190  calls all  0  dedup  0
> #   1000 pairs  dup  71.2%  distinct  288  calls all  1  dedup  0
> #   3000 pairs  dup  90.0%  distinct  300  calls all 10  dedup  0
> #  10000 pairs  dup  97.0%  distinct  300  calls all 24  dedup  0
> ```
>
> Beyond about 1 000 pairs, every molecule has been seen: extra reads add duplicates, not information, and the false calls without marking grow with depth (10 here at 3 000 pairs, against 3 for the first library: which PCR errors arise early is random). With marking, false calls stay at 0. Deeper sequencing of a 300-molecule library buys nothing; a more complex library does.

> [!question] Exercise 5 (L3)
> UMIs of 8 random nucleotides are attached before PCR. At a deeply covered amplicon start position, 50 distinct molecules share the same coordinates. Using the output, how likely is it that two of them carry the same UMI, and what would happen to them? How does the risk change with 200 molecules?

> [!success]- Solution
> There are $4^8 = 65\,536$ UMIs; by the birthday computation, $P = 1 - \prod_{i<50}(1 - i/65\,536) = 0.019$. Colliding molecules would be merged into one, losing a molecule (an undercount, not a false variant). With 200 molecules, $P \approx 1 - e^{-200 \cdot 199 / (2 \cdot 65\,536)} \approx 0.26$: deep amplicon panels need longer UMIs or collision-aware counting ([[Unique Molecular Identifier]]).

## Mastery checklist

- [ ] 1 Recognized: I can define PCR and optical duplicates and find the 0x400 flag in a SAM record.
- [ ] 2 Understood: I can explain how duplicates arise, why coordinates (unclipped 5' ends) identify them, and why they violate the independence assumed by callers.
- [ ] 3 Practiced: I can mark duplicates by hand and in Python, and compute chance-duplicate fractions and binomial evidence.
- [ ] 4 Applied: in [[10-genomic-pipeline]], I mark duplicates on real BAM files, report the duplication and optical rates, and justify keeping or removing duplicates for the design.
- [ ] 5 Explained: I can teach when duplicates matter (low complexity, deep targets), when removal harms (amplicons, RNA-seq), and what UMIs change.

## References

[^samfields]: [[GA4GH hts-specs]], `SAMv1`, §1.4 "The alignment section: mandatory fields" (FLAG 0x400: PCR or optical duplicate).
[^picard]: [[Picard]], MarkDuplicates documentation (GATK 4.1.0.0 distribution): comparison of 5' positions of reads and read pairs; optical duplicate distance (100 unpatterned, 2500 patterned flow cells); cluster coordinates from read names; library-size estimation needs optical counts.
[^ebbert]: [[Ebbert 2016 - Evaluating the Necessity of PCR Duplicate Removal from Next-Generation Sequencing Data and a Comparison of Approaches]], *BMC Bioinformatics* 17(Suppl 7):239 (origin of PCR duplicates; concern about false positives; about 92 % of variants called either way in 99 whole genomes at about 37x).
[^bentley]: [[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]], *Nature* 456(7218):53-59 (single molecules amplified in situ into clonal clusters).
[^aird]: [[Aird 2011 - Analyzing and Minimizing PCR Amplification Bias in Illumina Sequencing Libraries]], *Genome Biology* 12(2):R18 (uneven amplification by base composition).
[^nielsen]: [[Nielsen 2011 - Genotype and SNP Calling from Next-Generation Sequencing Data]], *Nature Reviews Genetics* 12(6):443-451 (genotype likelihoods from reads and base qualities).
