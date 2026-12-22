---
aliases:
  - De Novo Assembly
  - De Novo Genome Assembly
  - Sequence Assembly
  - Fragment Assembly
  - Assemblage de génome
tags:
  - type/concept
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Shotgun Sequencing]]"
  - "[[Lander-Waterman Model]]"
  - "[[Sequencing Read]]"
  - "[[K-mer]]"
  - "[[Graph]]"
  - "[[Reverse Complement]]"
related:
  - "[[Overlap-Layout-Consensus]]"
  - "[[De Bruijn Graph]]"
  - "[[K-mer Spectrum]]"
  - "[[Assembly Quality Assessment]]"
  - "[[Scaffolding]]"
  - "[[Long-Read Assembly]]"
  - "[[Repeat Masking]]"
  - "[[Read Mapping]]"
  - "[[Reference Genome]]"
  - "[[Transposable Element]]"
  - "[[Shortest Common Superstring]]"
  - "[[Paired-End Read]]"
  - "[[Transcriptome Assembly]]"
  - "[[Pangenome]]"
projects: []
sources:
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Coursera UCSD - Bioinformatics Specialization]]"
  - "[[Miller 2010 - Assembly Algorithms for Next-Generation Sequencing Data]]"
  - "[[Pevzner 2001 - An Eulerian Path Approach to DNA Fragment Assembly]]"
  - "[[Myers 2005 - The Fragment Assembly String Graph]]"
  - "[[Lander 2001 - Initial Sequencing and Analysis of the Human Genome]]"
  - "[[Venter 2001 - The Sequence of the Human Genome]]"
  - "[[IHGSC 2004 - Finishing the Euchromatic Sequence of the Human Genome]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
  - "[[Cornish-Bowden 1985 - Nomenclature for Incompletely Specified Bases in Nucleic Acid Sequences]]"
---

# Genome Assembly

> [!abstract]
> Genome assembly rebuilds a genome's sequence from millions of short, unordered reads by finding how they overlap; repeats make the answer ambiguous, so assemblies come out as gap-free contigs, ordered into scaffolds where long-range information allows.

## Definition

**De novo genome assembly** reconstructs the sequence of a genome from its sequencing reads alone, without a reference, by finding how the reads overlap.[^compeau][^miller] Its output is a set of **contigs**, contiguous sequences without gaps, each the consensus of overlapping reads, and of **scaffolds**, contigs ordered and oriented with long-range information such as read pairs, separated by gaps of estimated length.[^miller][^venter] Unknown bases in a gap are written as runs of `N`, the IUPAC symbol for any base.[^cornish]

## Why it matters

- **Every reference begins as an assembly.** A [[Reference Genome]] is a versioned assembly; its contigs, gaps and errors are inherited by every analysis that maps reads to it ([[Genome]]).
- **What mapping cannot see.** A read from sequence absent from the reference has nowhere to map ([[Read Mapping]]); assembling the sample itself reveals such insertions and rearrangements ([[Structural Variant]]).
- **Downstream work runs on contigs.** [[Gene Annotation]], [[Comparative Genomics]] and [[Metagenomic Binning]] all start from assembled sequence, and inherit its fragmentation.
- **Algorithms.** Assembly is the classic case of choosing a graph model to make a problem tractable, the topic of course II of the UCSD specialization.[^coursera][^compeau]

## Core (L2)

### The problem

The input is a multiset of reads: unordered, from either strand, with errors ([[Shotgun Sequencing]]). A natural first formulation is to find the **shortest string containing every read** ([[Shortest Common Superstring]]). It is the wrong target: a genome with repeated sequence is longer than the shortest string that contains all its reads, so the shortest superstring collapses repeat copies (Exercise 3). Assemblers instead build a **graph** of how reads or their k-mers follow one another and look for paths through it.[^compeau][^miller]

| | [[Overlap-Layout-Consensus]] | [[De Bruijn Graph]] |
|---|---|---|
| Nodes | reads | $(k-1)$-mers |
| Edges | suffix-prefix overlaps between reads | k-mers of the reads |
| Genome as | a path visiting every read ([[Hamiltonian Path]]) | a path using every k-mer ([[Eulerian Path]]) |
| Main cost | finding overlaps between read pairs | memory for all distinct k-mers |

Pevzner, Tang and Waterman proposed the de Bruijn formulation as an alternative to overlap-layout-consensus;[^pevzner] Myers's string graph later made overlap graphs compact again.[^myers] Both paradigms remain in use, and Miller and colleagues compare them for short reads.[^miller]

### Repeats

A **repeat** is a sequence present in two or more copies, identical or nearly so. About half of the human genome derives from [[Transposable Element|transposable elements]].[^lander] Reads lying entirely inside a copy are identical whichever copy they come from, so the assembler cannot tell which flanks belong together. The precise condition (Mathematical representation): with perfect, error-free reads of length $L$, a repeat of length $r$ whose copies are interleaved with unique sequence leaves the genome ambiguous whenever $L \le r + 1$, because no read spans a copy with unique bases on both sides. At a repeat an assembler can:

1. **stop**: end the contigs at the repeat borders (the safe choice);
2. **collapse**: output one copy, which then has the depth of all copies together (Exercise 4);
3. **misassemble**: join the wrong flanks, creating a chimeric contig.

More coverage does not help: the [[Lander-Waterman Model]] counts only the breaks due to missing reads, and repeat breaks remain at any depth. Longer reads, read pairs spanning the repeat ([[Paired-End Read]]) or long-range maps do help.

### Contigs and scaffolds

![[genome-assembly-contigs-scaffolds.svg]]

A contig stops where the assembler cannot continue unambiguously, so a typical first assembly is a set of contigs separated by repeats and coverage gaps. Read pairs whose two reads land in different contigs tell which contig follows which, in which orientation, and roughly how far apart: this builds **scaffolds** ([[Scaffolding]]). Celera's whole-genome shotgun of the human genome put more than 90% of the sequence into scaffolds of 100,000 bp or more by using reads from both ends of plasmid clones.[^venter] Scaffold gaps are then closed by finishing: the public human sequence of 2004 had 2.85 billion nucleotides and 341 gaps,[^ihgsc] the T2T-CHM13 assembly of 2022 none (except chromosome Y, not included).[^nurk]

## Advanced (L3)

- **Assembly as graph simplification.** Real assemblers do not search for one path through all the data. They compact chains without branching into **unitigs**, remove structures caused by sequencing errors (dead-end **tips**, short parallel **bubbles**), then try to resolve the remaining branch points with read pairs or long reads; the contigs are the paths between unresolved branch points ([[De Bruijn Graph#Advanced (L3)]], [[Overlap-Layout-Consensus]]).
- **Diploid genomes.** The two haplotypes of a diploid organism differ at heterozygous sites. Each difference opens two short alternative paths that rejoin, a bubble indistinguishable in shape from an error bubble but supported by about half the coverage on each side. Assemblers either merge the two paths into one pseudo-haploid sequence or keep both as separate haplotype contigs. The [[K-mer Spectrum]] estimates heterozygosity before assembly, which tells you which case to expect.
- **Depth as a copy-number signal.** A collapsed repeat keeps the reads of all its copies, so its depth is a multiple of the genome-wide depth (Exercise 4). Coverage per contig therefore flags collapsed repeats and contamination ([[Assembly Quality Assessment]]).
- **Assembly versus mapping.** Mapping to a reference is cheaper and enough for single-base variants in unique sequence; assembly is needed for new species, for sequence absent from the reference and for large rearrangements ([[Read Mapping]], [[Structural Variant]]).

## Frontier (M1)

- **Telomere to telomere.** About 8% of the human genome remained unfinished two decades after the draft: centromeric satellite arrays, recent segmental duplications and the short arms of the acrocentric chromosomes, all repeat-rich. Long-read assembly completed them in the T2T-CHM13 sequence of 3.055 Gb, which corrected errors in earlier references and added nearly 200 million base pairs.[^nurk] Why read length solves what coverage cannot is the subject of [[Long-Read Assembly]].
- **One genome is not a species.** A single assembly holds one haplotype (or a mixture) at each position. Representing a population needs several assemblies aligned into a [[Pangenome]], often as a graph rather than a string.
- **Evaluating without the truth.** For a new species there is no answer key: contiguity (N50), consistency with the reads and the presence of expected conserved genes are measured instead ([[Assembly Quality Assessment]]).

## Mathematical representation

- **Reads.** Genome $g \in \Sigma^G$. With perfect coverage and no errors, the data are the **$L$-spectrum** $S_L(g)$, the multiset of all $G - L + 1$ substrings of length $L$ (strand ignored here).
- **Assembly problem.** Find $g'$ with $S_L(g') = S_L(g)$. The genome is identifiable from its reads only if this equation has the single solution $g' = g$.
- **Repeat ambiguity.** Let $g = X\,R\,Y\,R\,Z\,R\,W$ with $|R| = r$ and $X, Y, Z, W$ non-empty, and $g' = X\,R\,Z\,R\,Y\,R\,W$. If $L \le r + 1$, a window of length $L$ cannot contain a base before a copy of $R$ and a base after it (that needs $r + 2$ letters). So every window lies in one of the blocks $XR$, $RYR$, $RZR$, $RW$, and the windows of $g$ are those of the four blocks (windows entirely inside a shared copy of $R$ counted once). Swapping $Y$ and $Z$ only permutes the blocks: $S_L(g') = S_L(g)$. For $L \ge r + 2$ a window containing the base before and the base after a copy of $R$ can tell the two genomes apart, as the code below shows.
- **Contig and scaffold.** A contig is a string $c$; a scaffold is a sequence $(c_1, o_1), d_1, (c_2, o_2), \dots, (c_m, o_m)$ of contigs with orientations $o_i \in \{+, -\}$ and estimated gap lengths $d_i$, written $c_1^{o_1}\,N^{d_1}\,c_2^{o_2} \cdots$, where $c^{-} = \mathrm{rc}(c)$.
- **Depth of a collapsed repeat.** With k-mer coverage $c_k$ (see [[Lander-Waterman Model#The k-mer version]]), a k-mer present in $n$ copies is seen about $n\,c_k$ times: depth estimates copy number.

## Computational representation

The first block builds an invented genome with three copies of a 10 bp repeat, swaps two unique segments, and compares the read sets for several read lengths. The second writes a scaffold as a string.

```python
import random
from collections import Counter

rng = random.Random(11)


def rand_seq(n: int) -> str:
    return "".join(rng.choices("ACGT", k=n))


# Invented genome X R Y R Z R W: a repeat R present three times.
R = "GATTACAGGT"                      # 10 bp repeat
X, Y, Z, W = (rand_seq(12) for _ in range(4))
genome = X + R + Y + R + Z + R + W
swapped = X + R + Z + R + Y + R + W   # Y and Z exchanged
print(genome)
print(swapped)


def read_multiset(seq: str, L: int) -> Counter:
    """Every read of length L, i.e. perfect coverage: the best data a sequencer could give."""
    return Counter(seq[i:i + L] for i in range(len(seq) - L + 1))


for L in (8, 11, 12, 13):
    same = read_multiset(genome, L) == read_multiset(swapped, L)
    print(f"L = {L:2d}: identical read sets = {same}")
```

```text
CGTCGGAGGTACGATTACAGGTATGATTGGAAGAGATTACAGGTAAACCTGGCGCCGATTACAGGTTTTGCACATCTC
CGTCGGAGGTACGATTACAGGTAAACCTGGCGCCGATTACAGGTATGATTGGAAGAGATTACAGGTTTTGCACATCTC
L =  8: identical read sets = True
L = 11: identical read sets = True
L = 12: identical read sets = False
L = 13: identical read sets = False
```

Up to $L = r + 1 = 11$, the two genomes produce exactly the same reads: no assembler, however clever, can choose between them. From $L = 12$ on, reads see across the repeat.

```python
# Scaffold: contigs placed in order and orientation, gaps of estimated size written as N.
COMPLEMENT = str.maketrans("ACGT", "TGCA")


def scaffold(parts: list[tuple[str, str]], gaps: list[int]) -> str:
    """parts = [(contig, '+' or '-')], gaps[i] = estimated bases between part i and part i + 1."""
    seqs = [c if o == "+" else c.translate(COMPLEMENT)[::-1] for c, o in parts]
    out = seqs[0]
    for gap, seq in zip(gaps, seqs[1:]):
        out += "N" * gap + seq
    return out


contigs = [("ACGTTGCAAC", "+"), ("TTGACCATGA", "-"), ("CCGTAGGA", "+")]
s = scaffold(contigs, [5, 3])
print(s, len(s), sum(len(c) for c, _ in contigs), s.count("N"))
```

```text
ACGTTGCAACNNNNNTCATGGTCAANNNCCGTAGGA 36 28 8
```

In [[FASTA Format]] a scaffold is one record; tools that split scaffolds back into contigs cut at runs of `N`.

## Worked example

> [!example] From contigs to a scaffold (invented assembly)
> An assembly of an invented 152 kb region gives four contigs: A (48 kb, mean depth 30), B (52 kb, depth 31), C (40 kb, depth 29) and R (6 kb, depth 61). Read pairs come from fragments of about 10 kb.
> 1. **Depth.** R has about twice the depth of the rest: two collapsed copies of a 6 kb repeat (Exercise 4).
> 2. **Order and orientation.** Many pairs have one read near the end of A and the other near the start of B, facing each other: B follows A, both in `+` orientation. Others link B to C the same way. None link A directly to C.
> 3. **Gap size.** A pair whose first read lies 3 kb before the end of A and whose second lies 1 kb into B spans $10 - 3 - 1 = 6$ kb of unknown sequence. Averaging such pairs estimates both gaps at about 6 kb.
> 4. **Scaffold.** $A\,N^{6000}\,B\,N^{6000}\,C$: $48 + 6 + 52 + 6 + 40 = 152$ kb, of which 140 kb are known bases.
> 5. **Filling.** The 6 kb gaps match the length of R, the collapsed repeat. Placing a copy of R in each gap is a hypothesis that long reads spanning R with both flanks can confirm.

## Common misconceptions

> [!warning] "An assembly is the genome"
> It is a model of it: repeats may be collapsed or misjoined, scaffolds contain gaps of estimated size, and consensus errors remain. That is why references are versioned and why the 2022 T2T assembly could still correct earlier references.[^nurk]

> [!warning] "The shortest superstring of the reads is the best assembly"
> A repeated region produces the same reads as a single copy, so the shortest superstring drops copies (Exercise 3). A correct assembly can be longer than the shortest string explaining the reads.

> [!warning] "More coverage will fix a fragmented assembly"
> Coverage fixes breaks due to chance ([[Lander-Waterman Model]]). Breaks at repeats need reads, pairs or maps longer than the repeat.

> [!warning] "Scaffold length is sequence length"
> A scaffold's `N`s are unknown bases of estimated number. Contig and scaffold statistics differ, and both should be reported ([[Assembly Quality Assessment]]).

## Exercises

> [!question] Exercise 1 (L2)
> Read the scaffold printed by the code above: how many contigs, how many known bases, how many gaps, and which contig was reverse-complemented?

> [!success]- Solution
> `ACGTTGCAAC NNNNN TCATGGTCAA NNN CCGTAGGA`: three contigs, $10 + 10 + 8 = 28$ known bases, two gaps (5 and 3 `N`), total length 36. The middle part `TCATGGTCAA` is the reverse complement of the second contig `TTGACCATGA`, placed in `-` orientation.

> [!question] Exercise 2 (L2)
> A genome contains a 300 bp repeat in several copies. Can error-free 150 bp reads resolve it? Pairs from 500 bp fragments? What fragment length or read length would?

> [!success]- Solution
> Reads: no, they resolve repeats of length $r \le L - 2 = 148$ (from $L \ge r + 2$). Pairs: both reads must lie in unique flank sequence, so the fragment must contain read, repeat and read: $\ell \ge 2L + r = 600$ bp ([[Shotgun Sequencing]], Exercise 5). Fragments of 500 bp are too short; about 600 bp or more, or reads of at least 302 bp, would work.

> [!question] Exercise 3 (L2, Python)
> Compute the exact shortest common superstring of all 6-mers of the invented sequence `TTACGATCGATCGATCGGA` and compare its length with the sequence.

> [!success]- Solution
> ```python
> tandem = "TTACGATCGATCGATCGGA"       # invented: CGAT repeated
> reads = sorted(set(tandem[i:i + 6] for i in range(len(tandem) - 5)))
>
>
> def overlap(a: str, b: str) -> int:
>     return max((k for k in range(1, min(len(a), len(b))) if a[-k:] == b[:k]), default=0)
>
>
> def shortest_superstring(strings: list[str]) -> str:
>     """Exact SCS by dynamic programming over subsets (exponential: toy sizes only)."""
>     n = len(strings)
>     best = {(1 << i, i): strings[i] for i in range(n)}
>     for mask in range(1, 1 << n):
>         for last in range(n):
>             if (mask, last) not in best:
>                 continue
>             for nxt in range(n):
>                 if mask & (1 << nxt):
>                     continue
>                 cand = best[(mask, last)] + strings[nxt][overlap(strings[last], strings[nxt]):]
>                 key = (mask | 1 << nxt, nxt)
>                 if key not in best or len(cand) < len(best[key]):
>                     best[key] = cand
>     full = (1 << n) - 1
>     return min((best[(full, i)] for i in range(n)), key=len)
>
>
> scs = shortest_superstring(reads)
> print(len(reads), tandem, len(tandem))
> print(scs, len(scs), all(r in scs for r in reads))
> ```
> Output: `9 TTACGATCGATCGATCGGA 19`, then `TTACGATCGATCGGA 15 True`. The 14 windows contain only 9 distinct 6-mers, and a 15-letter string contains them all: one of the three `CGAT` units has disappeared. The superstring explains every read and is wrong. The dynamic program examines $2^n n$ states, the same exponential wall as [[Hamiltonian Path]].

> [!question] Exercise 4 (L3, Python)
> Continuing the first code block (same random generator), build an invented genome $A\,R\,B\,R\,C$ with 5 kb unique segments and a 1.5 kb repeat, draw 100 bp reads at 20× coverage, count 25-mers and compare the median k-mer depth inside A, B and R.

> [!success]- Solution
> ```python
> A, Rep, B, C = rand_seq(5000), rand_seq(1500), rand_seq(5000), rand_seq(5000)
> g2 = A + Rep + B + Rep + C
> L2, cov, k = 100, 20, 25
> reads2 = []
> for _ in range(cov * len(g2) // L2):
>     p = rng.randrange(len(g2) - L2 + 1)
>     reads2.append(g2[p:p + L2])
> counts = Counter(r[i:i + k] for r in reads2 for i in range(L2 - k + 1))
>
>
> def median_depth(seq: str) -> float:
>     vals = sorted(counts[seq[i:i + k]] for i in range(100, len(seq) - 100 - k))
>     return vals[len(vals) // 2]
>
>
> print(f"median k-mer depth: unique A {median_depth(A)}, unique B {median_depth(B)}, repeat {median_depth(Rep)}")
> ```
> Output: `median k-mer depth: unique A 15, unique B 15, repeat 32`. The expected k-mer depth is $c_k = 20 \times 76/100 = 15.2$ for unique sequence and twice that for the two-copy repeat. In an assembly, the repeat would be one contig at double depth: the signature of a collapse.

> [!question] Exercise 5 (L3)
> The finished human sequence of 2004 had 341 gaps;[^ihgsc] the T2T-CHM13 assembly has none (chromosome Y excluded).[^nurk] Which kinds of sequence filled the gaps, and why did they need a change of read technology rather than more coverage?

> [!success]- Solution
> The missing sequence was centromeric satellite arrays, recent segmental duplications and the short arms of the acrocentric chromosomes, about 8% of the genome.[^nurk] All are long, highly similar repeats. By the condition $L \ge r + 2$ (and its pair-based analogue), no amount of short-read or Sanger coverage can place reads inside repeats longer than the reads; only long reads spanning them with unique flanks, or unique variants within them, can.

> [!question] Exercise 6 (M1)
> A diploid individual has a heterozygous SNP every 1 kb on average and, at one locus, a 5 kb insertion on one haplotype only. Describe what a de Bruijn assembler with $k = 31$ sees at each, and what a pseudo-haploid assembly reports.

> [!success]- Solution
> Each SNP creates two paths of $k = 31$ k-mers that diverge and rejoin: a bubble, each branch at about half the homozygous depth (see [[De Bruijn Graph]]). With SNPs about 1 kb apart, bubbles are separated by unique stretches, and the assembler can pop each one, keeping one allele. The 5 kb insertion makes a much longer alternative path (about 5 kb) next to a direct junction: a large bubble that error-removal rules will not pop, often ending contigs. A pseudo-haploid assembly reports one allele per bubble, so it can contain the insertion or not, and can switch haplotypes between bubbles; haplotype-resolved assemblies keep both.

## Mastery checklist

- [ ] 1 Recognized: I can define de novo assembly, contig and scaffold, and name the two graph paradigms.
- [ ] 2 Understood: I can explain why repeats make the read data ambiguous, state the $L \ge r + 2$ condition, and list stop, collapse and misjoin as outcomes.
- [ ] 3 Practiced: I can show by code that two genomes share their reads, write a scaffold with `N` gaps, and detect a collapsed repeat from depth.
- [ ] 4 Applied: I assembled a public bacterial read set with a standard assembler, inspected its contig depths and scaffold gaps, and compared it with the reference.
- [ ] 5 Explained: I can teach why the human reference took 20 years to complete, what long reads changed, and why one assembly cannot represent a species.

## References

[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Assemble Genomes?".
[^coursera]: [[Coursera UCSD - Bioinformatics Specialization]], course II "Genome Sequencing".
[^miller]: [[Miller 2010 - Assembly Algorithms for Next-Generation Sequencing Data]], *Genomics* 95(6):315-327.
[^pevzner]: [[Pevzner 2001 - An Eulerian Path Approach to DNA Fragment Assembly]], *PNAS* 98(17):9748-9753.
[^myers]: [[Myers 2005 - The Fragment Assembly String Graph]], *Bioinformatics* 21(Suppl 2):ii79-ii85.
[^lander]: [[Lander 2001 - Initial Sequencing and Analysis of the Human Genome]], *Nature* 409:860-921 (repeats and transposable elements).
[^venter]: [[Venter 2001 - The Sequence of the Human Genome]], *Science* 291:1304-1351 (paired plasmid-end reads, scaffolds of 100 kb or more).
[^ihgsc]: [[IHGSC 2004 - Finishing the Euchromatic Sequence of the Human Genome]], *Nature* 431:931-945 (2.85 billion nucleotides, 341 gaps).
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], *Science* 376:44-53.
[^cornish]: [[Cornish-Bowden 1985 - Nomenclature for Incompletely Specified Bases in Nucleic Acid Sequences]], the IUPAC codes, including N.
