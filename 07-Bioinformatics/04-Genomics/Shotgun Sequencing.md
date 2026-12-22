---
aliases:
  - Shotgun DNA Sequencing
  - Whole-Genome Shotgun Sequencing
  - Hierarchical Shotgun Sequencing
  - Clone-by-Clone Sequencing
  - Séquençage shotgun
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[DNA Sequencing]]"
  - "[[Sanger Sequencing]]"
  - "[[Next-Generation Sequencing]]"
  - "[[Genome]]"
  - "[[Reverse Complement]]"
related:
  - "[[Lander-Waterman Model]]"
  - "[[Genome Assembly]]"
  - "[[Sequencing Coverage]]"
  - "[[Sequencing Read]]"
  - "[[Paired-End Read]]"
  - "[[Read Mapping]]"
  - "[[Molecular Cloning]]"
  - "[[Scaffolding]]"
  - "[[Long-Read Sequencing]]"
  - "[[Metagenomics]]"
projects: []
sources:
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Lander 2001 - Initial Sequencing and Analysis of the Human Genome]]"
  - "[[Venter 2001 - The Sequence of the Human Genome]]"
  - "[[Fleischmann 1995 - Whole-Genome Random Sequencing and Assembly of Haemophilus influenzae Rd]]"
  - "[[Lander 1988 - Genomic Mapping by Fingerprinting Random Clones]]"
  - "[[Miller 2010 - Assembly Algorithms for Next-Generation Sequencing Data]]"
  - "[[Shendure 2008 - Next-Generation DNA Sequencing]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
---

# Shotgun Sequencing

> [!abstract]
> Shotgun sequencing breaks many copies of a DNA molecule into random fragments, reads each fragment, and leaves software to put the pieces back together: the position of every read is lost, which turns genome sequencing into an assembly puzzle.

## Definition

**Shotgun sequencing** determines a long DNA sequence by fragmenting many copies of it at random, sequencing the fragments, and reconstructing the original from the overlaps between the resulting reads.[^compeau][^lander] Applied to whole genomes, it comes in two strategies:

- **Whole-genome shotgun (WGS)**: the entire genome is fragmented at once and all reads are assembled together, without a prior map.[^fleischmann][^venter]
- **Hierarchical (clone-by-clone) shotgun**: the genome is first cut into large-insert clones (bacterial artificial chromosomes, BACs) whose positions are mapped; each clone of a minimal tiling path is then shotgun-sequenced and assembled on its own.[^lander]

## Why it matters

- Reads from almost every sequencing run come from a shotgun library: they arrive without coordinates ([[Sequencing Read]], [[FASTQ Format]]), so software must either place them on a reference ([[Read Mapping]]) or assemble them ([[Genome Assembly]]).
- How much to sequence is a shotgun calculation: the coverage $c = NL/G$ and the expected number of gaps follow from random read placement ([[Sequencing Coverage]], [[Lander-Waterman Model]]).[^lw]
- The two ends of one fragment, read as a pair, carry the long-range information that orders contigs into scaffolds ([[Paired-End Read]], [[Scaffolding]]).[^venter]
- Shotgun sequencing of a whole microbial community instead of one genome is [[Metagenomics]].

## Core (L2)

### What the sequencer forgets

```mermaid
flowchart TB
    subgraph W["Whole-genome shotgun"]
        direction TB
        W1["Many copies of the genome"] --> W2["Random fragments<br/>(often both ends read)"]
        W2 --> W3["All reads, no positions"]
        W3 --> W4["One genome-wide assembly"]
    end
    subgraph H["Hierarchical shotgun"]
        direction TB
        H1["Many copies of the genome"] --> H2["Large-insert clones (BACs)"]
        H2 --> H3["Clone map, tiling path"]
        H3 --> H4["Shotgun of each clone"]
        H4 --> H5["One small assembly per clone,<br/>joined along the map"]
    end
```

Fragmentation is random, so a read says nothing about where it came from. Three pieces of information are lost, and each must be recovered computationally:

| Lost | Why | Recovered by |
|---|---|---|
| Position | fragments start at random | overlaps between reads ([[Genome Assembly]]) or a reference ([[Read Mapping]]) |
| Strand | a fragment can be read from either strand | testing each read and its [[Reverse Complement]] |
| Copy | reads from identical repeat copies are identical | reads, read pairs or clones longer than the repeat |

Overlaps exist only if each base is read several times. With $N$ reads of length $L$ on a genome of length $G$, the coverage is $c = NL/G$, and with random read starts a fraction $e^{-c}$ of the genome is expected to stay unread: the model of Lander and Waterman, first derived for random clones.[^lw] ([[Poisson Distribution]] gives the derivation; [[Lander-Waterman Model]] the consequences for contigs.)

### Whole-genome shotgun

Fleischmann and colleagues obtained the complete 1,830,137 bp genome of the bacterium *Haemophilus influenzae* Rd by sequencing and assembling unselected pieces of the whole chromosome, an approach that removes the need for an initial map.[^fleischmann] Celera Genomics applied the strategy to the human genome: 27,271,853 reads totalling 14.8 billion bases (5.11-fold coverage), read from both ends of plasmid clones made from the DNA of five individuals, assembled with data from the public project; more than 90% of the genome ended in scaffolds of 100,000 bp or more.[^venter]

### Hierarchical shotgun

The public Human Genome Project used the clone-based hierarchical strategy: map large-insert clones first, then shotgun each one.[^lander] Each clone is a small, local assembly problem: a repeat whose copies lie in different clones cannot confuse it, and its place in the genome is known from the map. The price is the up-front work of building and mapping the clone library and of preparing one shotgun library per clone.

| | Whole-genome shotgun | Hierarchical shotgun |
|---|---|---|
| Map before sequencing | no | yes (clone map) |
| Unit of assembly | whole genome | one clone |
| Repeats with distant copies | mixed in one assembly | separated by clone |
| Read pairs to compare ($N$ reads, $m$ clones) | $\approx N^2/2$ | $\approx N^2/(2m)$ |
| Human genome, 2001 | Celera[^venter] | public consortium[^lander] |

## Advanced (L3)

- **Short reads made WGS the default.** Next-generation instruments sequence amplified, immobilized fragments of genomic DNA massively in parallel, without bacterial clones ([[Next-Generation Sequencing]]);[^shendure] their de novo assembly is whole-genome shotgun assembly, the setting of the assembler review by Miller and colleagues.[^miller]
- **Long-range information replaces the map.** Without clones, what places reads across repeats is read length or read pairs: Celera's paired plasmid ends built scaffolds,[^venter] and long reads finally assembled the centromeric satellites, segmental duplications and acrocentric arms left unfinished in the human reference ([[Long-Read Sequencing]]).[^nurk] Exercise 5 shows the geometric limit of a read pair.
- **The comparison count.** Assembly starts by finding overlapping reads. Comparing all pairs costs $\binom{N}{2} \approx N^2/2$ tests; splitting the reads into $m$ balanced clones costs $m \binom{N/m}{2} \approx N^2/(2m)$, an $m$-fold saving. Indexing reads by their [[K-mer|k-mers]] reduces the cost further and is what modern assemblers rely on ([[Overlap-Layout-Consensus]]), or they avoid pairwise overlaps entirely ([[De Bruijn Graph]]).
- **Mixed samples.** In [[Metagenomics]] the shotgun covers many genomes at different abundances, so each genome has its own coverage, and low-abundance genomes fall in the "too few reads" regime of the Lander-Waterman model.

## Mathematical representation

- Genome $g \in \Sigma^G$, $\Sigma = \{A, C, G, T\}$. Read $i$ comes from start $x_i \in \{0, \dots, G - L\}$ and strand $s_i \in \{+, -\}$: $r_i = g[x_i, x_i + L)$ if $s_i = +$, and $r_i = \mathrm{rc}(g[x_i, x_i + L))$ otherwise.
- The data set is the multiset $\{r_1, \dots, r_N\}$; the pairs $(x_i, s_i)$ are **not observed**. Assembly estimates them; mapping looks them up in a reference.
- Coverage $c = NL/G$. For large $N$, read starts form approximately a Poisson process of rate $N/G = c/L$ per base, so the depth at a base is approximately $\mathrm{Pois}(c)$ and the uncovered fraction is $e^{-c}$.[^lw]
- A read pair $(r_i, r_i')$ reads both ends of one fragment of length $\ell_i$, drawn from a known distribution: the two reads face each other on opposite strands at distance $\approx \ell_i$, a constraint on their relative position and orientation ([[Paired-End Read]]).
- Hierarchical cost: with $m$ clones holding $n_1, \dots, n_m$ reads, $\sum_j \binom{n_j}{2} \ge m \binom{N/m}{2}$ (convexity), with equality for balanced clones.

## Computational representation

The simulation keeps the truth (start, strand) in a separate list that an assembler never sees, and uses it only to check the two claims above: half the reads come from the other strand, and coverage follows $1 - e^{-c}$.

```python
import math
import random

COMPLEMENT = str.maketrans("ACGT", "TGCA")


def reverse_complement(seq: str) -> str:
    return seq.translate(COMPLEMENT)[::-1]


def shotgun_reads(genome: str, n_reads: int, read_len: int, rng: random.Random):
    """Reads from random positions and random strands. The truth list is what the sequencer throws away."""
    reads, truth = [], []
    for _ in range(n_reads):
        start = rng.randrange(len(genome) - read_len + 1)
        read = genome[start:start + read_len]
        strand = rng.choice("+-")
        reads.append(read if strand == "+" else reverse_complement(read))
        truth.append((start, strand))
    return reads, truth


def covered_fraction(genome_len: int, truth, read_len: int) -> float:
    depth = [0] * (genome_len + 1)
    for start, _ in truth:                     # difference array: +1 at start, -1 after the end
        depth[start] += 1
        depth[start + read_len] -= 1
    covered, running = 0, 0
    for d in depth[:-1]:
        running += d
        covered += running > 0
    return covered / genome_len


rng = random.Random(7)
genome = "".join(rng.choices("ACGT", k=50_000))      # invented genome, 50 kb
L, c = 100, 5
N = round(c * len(genome) / L)
reads, truth = shotgun_reads(genome, N, L, rng)
print(N, reads[0][:30], truth[0])
forward = sum(r in genome for r in reads)
either = sum(r in genome or reverse_complement(r) in genome for r in reads)
print(f"found as written: {forward / N:.3f}, found on either strand: {either / N:.3f}")
print(f"covered: {covered_fraction(len(genome), truth, L):.4f}, Poisson 1 - e^-c: {1 - math.exp(-c):.4f}")

# Hierarchical: the same reads, but grouped by clone (m clones tiling the genome) before any comparison.
m = 10
clone_len = len(genome) // m
per_clone = [0] * m
for start, _ in truth:
    per_clone[min(start // clone_len, m - 1)] += 1
wgs_pairs = N * (N - 1) // 2
hier_pairs = sum(n * (n - 1) // 2 for n in per_clone)
print(f"read pairs to compare: WGS {wgs_pairs:,}, hierarchical {hier_pairs:,} ({wgs_pairs / hier_pairs:.1f}x fewer)")
```

```text
2500 ACGTGTGACGTCGCCACGATAGCTCAGCTG (12848, '+')
found as written: 0.514, found on either strand: 1.000
covered: 0.9937, Poisson 1 - e^-c: 0.9933
read pairs to compare: WGS 3,123,750, hierarchical 312,457 (10.0x fewer)
```

Real clones overlap their neighbours and reads straddle clone borders, which this sketch ignores. Real reads are stored as FASTQ records with qualities; here only the sequence matters.

## Worked example

> [!example] One repeat, two strategies (invented numbers)
> A genome contains two identical copies of a 5 kb repeat, one on each of two chromosomes, and is sequenced with 800 bp reads.
> 1. **Whole-genome shotgun.** Reads entirely inside either copy are identical, so the assembler sees one 5 kb sequence at twice the expected depth. It cannot tell which flanks go with which copy: the contigs stop at the four repeat borders, unless read pairs from fragments longer than 5 kb plus the two read lengths span a copy (Exercise 5).
> 2. **Hierarchical shotgun.** Each copy lies in a different clone, so each clone's assembly contains one copy with its own flanks, and the map says where each clone lies. The repeat costs nothing.
> 3. **Unless** both copies fall in the same clone (a tandem or nearby duplication): then the clone assembly faces the same ambiguity as WGS, at a smaller scale.
> 4. **Cost side.** With $N = 10^7$ reads (invented) and $m = 10^4$ clones, the all-pairs count drops from $5 \times 10^{13}$ to about $5 \times 10^9$, paid for by mapping $10^4$ clones and making $10^4$ libraries.

## Common misconceptions

> [!warning] "Reads come from the strand written in the reference"
> A fragment is read from either strand at random: in the simulation only 51.4% of reads occur as written in the genome, and all of them occur on one strand or the other. Assemblers and mappers must test each read and its reverse complement.

> [!warning] "Whole-genome shotgun needs no long-range information"
> It needs no map, but without read pairs or long reads an assembly breaks at every repeat longer than the reads. Celera's assembly rested on reads from both ends of plasmid clones, which built its scaffolds.[^venter]

> [!warning] "Enough coverage removes all gaps"
> Coverage reduces the gaps due to chance ($e^{-c}$ of the genome), not the breaks due to repeats, which persist at any depth ([[Genome Assembly]]).

> [!warning] "Hierarchical shotgun is a different sequencing technology"
> The reads are the same; only the organization differs: map clones first, then shotgun each clone.[^lander]

## Exercises

> [!question] Exercise 1 (L2)
> Celera reported 27,271,853 reads totalling 14.8 billion bases at 5.11-fold coverage.[^venter] Compute the mean read length and the genome length implied by $c = NL/G$.

> [!success]- Solution
> ```python
> bases, n_reads, cov = 14.8e9, 27_271_853, 5.11
> print(f"mean read length {bases / n_reads:.0f} bp, implied genome {bases / cov / 1e9:.2f} Gb")
> ```
> Output: `mean read length 543 bp, implied genome 2.90 Gb`. $NL$ is the total number of bases, so $G = NL/c$. The 2.90 Gb is the length the coverage was computed against, not a measurement of the genome.

> [!question] Exercise 2 (L2)
> A read `TTGACCA` is not found in a reference genome, but `TGGTCAA` is. What happened, and what does an assembler do with it?

> [!success]- Solution
> `TGGTCAA` is the reverse complement of `TTGACCA`: the fragment was read from the opposite strand. Assemblers treat a read and its reverse complement as two views of the same double-stranded piece and choose an orientation during layout.

> [!question] Exercise 3 (L2)
> An invented project has $N = 2 \times 10^8$ reads. How many read pairs would an all-pairs overlap search test? How many if the reads were first split into $m = 2 \times 10^4$ balanced clones?

> [!success]- Solution
> $\binom{N}{2} \approx N^2/2 = 2 \times 10^{16}$. With clones, $m \binom{N/m}{2} \approx N^2/(2m) = 10^{12}$. Neither is done in practice: assemblers find candidate overlaps through shared k-mers, or use k-mers instead of overlaps ([[De Bruijn Graph]]).

> [!question] Exercise 4 (L3)
> Explain why the hierarchical strategy handles a repeat whose copies are on different chromosomes better than WGS, and name the case where it gives no advantage.

> [!success]- Solution
> In the hierarchical strategy each clone is assembled separately and placed by the clone map, so reads from the two copies never meet in one assembly. It gives no advantage when both copies lie inside a single clone (a tandem or local duplication); the clone's assembly then faces the same ambiguity as WGS. See the Worked example.

> [!question] Exercise 5 (L3)
> Fragments of length $\ell$ are read from both ends with reads of length $L$. Show that a pair can tie a repeat copy to both of its flanks only if the repeat is shorter than $\ell - 2L$. Apply it to $\ell = 3{,}000$ bp and $L = 100$ bp, and to the 5 kb repeat of the Worked example.

> [!success]- Solution
> To be informative, each read of the pair must contain unique sequence, so the first read must end before the repeat starts and the second must start after it ends. The fragment then contains both reads and the whole repeat: $\ell \ge L + r + L$, i.e. $r \le \ell - 2L$ (strictly less if each read needs at least one unique base beyond the border). For $\ell = 3{,}000$ and $L = 100$, $r < 2{,}800$ bp. A 5 kb repeat needs fragments longer than about 5.2 kb or reads longer than the repeat itself: this is why long-insert libraries, and later long reads, were needed to cross large repeats.[^nurk]

## Mastery checklist

- [ ] 1 Recognized: I can define shotgun sequencing and name its two genome-scale strategies.
- [ ] 2 Understood: I can explain what information fragmentation destroys (position, strand, copy) and how assembly, mapping and read pairs recover it.
- [ ] 3 Practiced: I can simulate shotgun reads from both strands, compute coverage and compare the covered fraction with $1 - e^{-c}$.
- [ ] 4 Applied: on a public bacterial read set, I computed the coverage, the strand balance of reads mapped to the reference, and the fragment-length distribution of the pairs.
- [ ] 5 Explained: I can argue the trade-offs between whole-genome and hierarchical shotgun for a given genome and repeat structure, and why read length replaced clone maps.

## References

[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Assemble Genomes?".
[^lander]: [[Lander 2001 - Initial Sequencing and Analysis of the Human Genome]], *Nature* 409:860-921, sequencing strategy (hierarchical, clone-based shotgun).
[^venter]: [[Venter 2001 - The Sequence of the Human Genome]], *Science* 291:1304-1351 (reads, coverage, paired plasmid ends, five donors, scaffold statistics).
[^fleischmann]: [[Fleischmann 1995 - Whole-Genome Random Sequencing and Assembly of Haemophilus influenzae Rd]], *Science* 269:496-512.
[^lw]: [[Lander 1988 - Genomic Mapping by Fingerprinting Random Clones]], Lander ES, Waterman MS, *Genomics* 2(3):231-239.
[^miller]: [[Miller 2010 - Assembly Algorithms for Next-Generation Sequencing Data]], *Genomics* 95(6):315-327.
[^shendure]: [[Shendure 2008 - Next-Generation DNA Sequencing]], *Nature Biotechnology* 26(10):1135-1145 (cyclic array sequencing of amplified, immobilized fragments).
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], *Science* 376:44-53.
