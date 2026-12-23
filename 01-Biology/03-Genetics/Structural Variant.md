---
aliases:
  - SV
  - Structural Variation
  - Chromosomal Rearrangement
  - Variant structural
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Mutation]]"
  - "[[Chromosome]]"
  - "[[Genome]]"
  - "[[Indel]]"
  - "[[Genetic Recombination]]"
  - "[[Reference Genome]]"
  - "[[SAM Format]]"
related:
  - "[[Copy Number Variation]]"
  - "[[Structural Variant Calling]]"
  - "[[Transposable Element]]"
  - "[[VCF Format]]"
  - "[[Paired-End Read]]"
  - "[[Read Mapping]]"
  - "[[Mapping Quality]]"
  - "[[Long-Read Sequencing]]"
  - "[[Genome Assembly]]"
  - "[[Haplotype]]"
  - "[[Somatic Mutation]]"
  - "[[Pangenome]]"
projects: []
sources:
  - "[[Mahmoud 2019 - Structural Variant Calling - The Long and the Short of It]]"
  - "[[Chaisson 2019 - Multi-Platform Discovery of Haplotype-Resolved Structural Variation in Human Genomes]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[An Introduction to Genetic Analysis (Griffiths)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[GA4GH hts-specs]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
---

# Structural Variant

> [!abstract]
> A structural variant is a change in how a genome is arranged: a segment of at least about 50 bp lost, copied, inserted, flipped or moved, rather than a change of a few letters.

## Definition

A **structural variant (SV)** is a large genomic alteration, "large" meaning by a conventional and somewhat arbitrary cutoff a segment of at least 50 bp.[^mahmoud] Its classes are the chromosome rearrangements of classical genetics, **deletions**, **duplications**, **inversions** and **translocations**,[^os13][^griffiths] plus **insertions** of sequence absent from the reference, which the [[VCF Format]] encodes with its own symbolic allele.[^vcfalt] An SV is **unbalanced** when it changes the amount of DNA (deletion, duplication, insertion: the dosage changes studied as [[Copy Number Variation]]) and **balanced** when it only rearranges it (inversion, reciprocal translocation).

## Why it matters

- **Short-read call sets are partial.** Sequencing three parent-child trios with many technologies found, per genome, 27,622 SVs (≥ 50 bp) next to 818,054 smaller indels: about seven times more SVs than standard short-read studies had reported.[^chaisson]
- **Genes and dosage.** Deletions and duplications change how many copies of a gene a cell has; a breakpoint can cut a gene or fuse two, as the translocation between chromosomes 9 and 22 does in chronic myelogenous leukemia ([[Cancer]]).[^alberts]
- **Files.** SVs appear in VCF as symbolic alleles such as `<DEL>` or as breakends ([[VCF Format]]);[^vcfalt] the reads that cross them appear in BAM as chimeric alignments, a primary record plus supplementary ones linked by `SA` tags ([[SAM Format]]).[^samterms] Finding them is [[Structural Variant Calling]].
- **Assembly.** The repeats that mediate many SVs also break assemblies: the gapless T2T-CHM13 genome needed long reads to resolve recent segmental duplications and centromeric arrays ([[Genome Assembly]], [[Long-Read Sequencing]]).[^nurk]

## Core (L2)

### Five classes

Segments `A` to `E` stand for stretches of one chromosome written 5' → 3'; a prime marks the reverse complement, so an inverted `CD` reads `D' C'` because $\mathrm{rc}(uv) = \mathrm{rc}(v)\,\mathrm{rc}(u)$ ([[DNA#Mathematical representation]]).

```text
reference            chr1: A B C D E        chr2: V W Y Z
deletion             chr1: A B D E                             C lost
tandem duplication   chr1: A B C C D E                         C copied next to itself
insertion            chr1: A B X C D E                         X absent from the reference
inversion            chr1: A B D' C' E                         CD replaced by its reverse complement
reciprocal           chr1: A B C Y Z        chr2: V W D E       ends exchanged
translocation
```

| Class | Balanced | Copy number | Subtypes |
|---|---|---|---|
| Deletion | no | −1 per deleted copy | |
| Duplication | no | +1 | tandem (next to the original) or dispersed |
| Insertion | no | sequence gained | novel sequence, or a mobile element ([[Transposable Element]]) |
| Inversion | yes | unchanged | pericentric (includes the centromere) or paracentric (does not) |
| Translocation | yes if reciprocal | unchanged if reciprocal | reciprocal (exchange) or nonreciprocal |

(Classes and cytogenetic subtypes after [^os13][^griffiths].)

### How they form

- **Crossing over between repeats.** When two copies of a repeated sequence pair out of register at meiosis, a crossover between them (**unequal crossing over**) leaves one chromatid with a duplication of the segment between the copies and the other with the reciprocal deletion ([[Genetic Recombination]]).[^griffiths] The breakpoints then lie inside the repeat copies.
- **Broken ends joined to the wrong partner.** Non-homologous end joining ligates broken ends without a template ([[DNA Repair]]). With two breaks present at once, joining ends from different breaks deletes, flips or exchanges the segments between them (Exercise 1).
- **Transposition.** Mobile elements insert new copies of themselves, and their action can also produce inversions ([[Transposable Element]]).[^os13]

### Consequences

- **Dosage and gene structure.** Deletions remove genes, duplications add copies, breakpoints disrupt or fuse genes.[^alberts]
- **Balanced carriers.** An inversion changes gene order and orientation but not content, so unless a breakpoint disrupts a gene the carrier is usually unaffected.[^os13] Meiosis is another matter: in an inversion heterozygote, a crossover inside the inverted segment produces chromatids with duplications and deletions, so recombinant gametes are lost and the alleles inside the inversion are transmitted as one block ([[Genetic Linkage]], [[Haplotype]]).[^griffiths]

### Why short reads miss many of them

![[sv-read-pair-signatures.svg]]

A short-read library sequences both ends of DNA fragments of known length distribution ([[Paired-End Read]]). Mapped to the reference, the two reads of a normal pair face each other (→ ←) at a distance close to the fragment length. An SV leaves four kinds of trace, which follow from the geometry in the figure:

1. **Discordant pairs**: a span too long (deletion), outward-facing mates (tandem duplication), mates on the same strand (inversion), mates on two chromosomes (translocation).
2. **Split reads**: a read crossing a junction aligns in two pieces, a chimeric alignment.[^samterms]
3. **Read depth**: coverage falls over a deletion and rises over a duplication; balanced events leave it unchanged.
4. **Local assembly** of the reads around a junction.

Each trace has a blind spot:

- **Breakpoints in repeats.** A read lying inside a repeat longer than itself has several equally good placements; aligners report such multiple mappings with very low MAPQ, and most variant callers ignore them ([[Mapping Quality]]).[^samterms] SVs made by unequal crossing over have their junctions inside repeat copies, so neither a read nor a pair may reach unique sequence on both sides (Exercise 4).
- **Long insertions.** Reads from sequence absent from the reference do not map: the pair has one mate unmapped, and the inserted content and length stay unknown.
- **Balanced events.** Inversions and reciprocal translocations change no depth; only their junctions betray them. Most of the 156 inversions per genome found by the multi-platform study had escaped earlier detection.[^chaisson]
- **Thin evidence.** At usual depths a heterozygous SV is supported by a handful of reads (Exercise 3), which must be separated from mapping artifacts.

Long reads that span the repeat or the whole event remove most of these blind spots ([[Long-Read Sequencing]]); combining several platforms on the same genomes gave the sevenfold increase.[^chaisson]

## Advanced (L3)

### SVs in VCF

- **Symbolic alleles.** `<DEL>`, `<INS>`, `<DUP>`, `<INV>` or `<CNV>`, with subtypes such as `<DUP:TANDEM>`; POS is the base preceding the event.[^vcfalt]
- **Breakends** describe one novel adjacency at a time. The ALT field joins the REF base `t` to a mate position `p`, the bracket direction telling which side of `p` is attached and whether it is reverse complemented:[^vcfbnd]

| ALT | Meaning |
|---|---|
| `t[p[` | the piece extending to the right of `p` is joined after `t` |
| `t]p]` | the reverse complement of the piece extending to the left of `p` is joined after `t` |
| `]p]t` | the piece extending to the left of `p` is joined before `t` |
| `[p[t` | the reverse complement of the piece extending to the right of `p` is joined before `t` |

Each junction is written from both of its sides, so a reciprocal translocation, with two junctions, takes four breakend records, linked in pairs as mates.[^vcfbnd] Calls whose breakpoints are only bracketed, as in the worked example, are flagged imprecise and carry confidence intervals around POS and the end.[^vcfbnd]

### Comparing call sets

Breakpoints inferred from read pairs are uncertain, up to the spread of the fragment length (Worked example), and the same event can be described from either side. Matching SVs by exact position, as for SNPs, therefore fails; call sets are compared with a tolerance, such as a minimum reciprocal overlap or a maximum breakpoint distance (Mathematical representation, Exercise 5). The threshold is a choice to report with the comparison ([[Variant Calling]]). The same logic, applied between tumour and normal reads of one patient, finds somatic SVs ([[Somatic Mutation]], [[Somatic Variant Calling]]).

## Frontier (M1)

- **Haplotype-resolved SVs.** Combining several sequencing platforms with parent-child trios assigns each SV to a parental haplotype.[^chaisson]
- **From reads to assemblies.** Once genomes are assembled end to end, as T2T-CHM13 was from long reads, SV discovery can become the alignment of complete sequences rather than the interpretation of read signatures ([[Genome Assembly]]). A linear reference holds one arrangement per region; representing human structural diversity is a motivation for [[Pangenome|pangenome]] references.[^nurk]

## Mathematical representation

**SVs as operations on words.** With $u, v, w, x, y$ words over $\{A, C, G, T\}$ and $\mathrm{rc}$ the reverse complement:

$$
\begin{aligned}
\text{deletion}: &\; uxv \to uv &\qquad \text{tandem duplication}: &\; uxv \to uxxv\\
\text{insertion}: &\; uv \to uyv &\qquad \text{inversion}: &\; uxv \to u\,\mathrm{rc}(x)\,v\\
\text{reciprocal translocation}: &\; (ux,\, wy) \to (uy,\, wx)
\end{aligned}
$$

with $|x|$ or $|y| \ge 50$ for the event to count as structural.[^mahmoud] Each operation creates **novel adjacencies** (junctions absent from the reference): one for a deletion ($u|v$) and a tandem duplication ($x|x$), two for an insertion, an inversion and a reciprocal translocation. Split reads and discordant pairs observe junctions; depth observes copy number.

> [!tip] In plain words
> Cut the sequence into blocks and watch what happens to one of them: it disappears, is doubled, is added, or is flipped onto the other strand (that is $\mathrm{rc}$). In a translocation, two chromosomes swap their ends. The arrow goes from before to after.

**Discordant spans.** Model fragment lengths as $F \sim \mathcal{N}(\mu, \sigma^2)$ (an assumption). For mates mapped at leftmost positions $x_1 < x_2$ with read length $\ell$, the implied span is $S = x_2 + \ell - x_1$, and the pair is concordant if $|S - \mu| \le k\sigma$. Across a deletion of length $D$, $S = F + D$, so a typical pair is flagged when $D > k\sigma$.

**Expected support** at sequencing depth $c$ (reads per base), read length $\ell$, fragment length $F$ and minimal anchor $m$ bases. Pairs start at a rate $c/(2\ell)$ per base, and a pair brackets a junction with both mates clear of it when its start falls in a window of $F - 2\ell$ bases; a read splits usefully when its start falls in a window of $\ell - 2m$:

$$\lambda_{\mathrm{RP}} = \frac{c\,(F - 2\ell)}{2\ell}, \qquad \lambda_{\mathrm{SR}} = \frac{c\,(\ell - 2m)}{\ell},$$

each halved for a heterozygous SV, with Poisson-distributed counts.

> [!tip] In plain words
> The number of pairs (first) or split reads (second) expected to reveal the junction: how many start per base, times the number of starting places that work. At depth 30, with 100-base reads and an anchor of 20, 18 split reads are expected.

**Depth.** For ploidy $p$, mean depth $\bar d$ and window depth $d_w$, the estimated copy number is $\widehat{\mathrm{CN}} = p\, d_w / \bar d$: 1 for a heterozygous deletion, 0 homozygous, 3 for a heterozygous duplication.

**Repeats.** A junction inside identical repeat copies of length $R$ is anchored by a single read only if $\ell \ge R + 2m$, and by a pair only if $F - 2\ell \ge R$ (both mates in unique sequence).

**Reciprocal overlap** of intervals $a$ and $b$: $\mathrm{RO}(a, b) = \dfrac{|a \cap b|}{\max(|a|, |b|)}$, the smaller of the two overlap fractions.

## Computational representation

A classifier of read-pair signatures in standard-library Python, run on invented pairs. Real input comes from BAM records: strand from FLAG bits, mate position from RNEXT and PNEXT, split pieces from the `SA` tag ([[SAM Format]]).

```python
from collections import defaultdict

READ = 100                      # read length (toy library)
MU, SIGMA, K = 400, 40, 3       # mean and SD of fragment length, discordance cut-off in SDs


def signature(pair):
    """Classify a read pair: (chrom, leftmost 1-based pos, strand) for each mate."""
    (c1, x1, s1), (c2, x2, s2) = sorted([pair[:3], pair[3:]])
    if c1 != c2:
        return "translocation"
    if s1 == s2:
        return "inversion"            # both mates on the same strand
    if s1 == "-":
        return "tandem duplication"   # outward-facing: left mate reverse, right mate forward
    span = x2 + READ - x1             # fragment length implied by the reference positions
    if span > MU + K * SIGMA:
        return "deletion"
    if span < MU - K * SIGMA:
        return "insertion"
    return "concordant"


def cluster(pairs):
    """Group discordant pairs by signature; report support, mate regions and, for deletions, size."""
    groups = defaultdict(list)
    for p in pairs:
        kind = signature(p)
        if kind != "concordant":
            groups[kind].append(sorted([p[:3], p[3:]]))
    for kind, mates in groups.items():
        left = [m1[1] for m1, m2 in mates]
        right = [m2[1] for m1, m2 in mates]
        line = (f"{kind:18} n={len(mates)}  {mates[0][0][0]}:{min(left)}-{max(left) + READ - 1}"
                f" ~ {mates[0][1][0]}:{min(right)}-{max(right) + READ - 1}")
        if kind == "deletion":
            size = sum(m2[1] + READ - m1[1] for m1, m2 in mates) / len(mates) - MU
            line += f"  size ~ {size:.0f} bp"
        print(line)


pairs = [  # invented read pairs
    ("chr1", 5000, "+", "chr1", 5300, "-"),
    ("chr1", 9800, "+", "chr1", 10700, "-"),
    ("chr1", 9850, "+", "chr1", 10770, "-"),
    ("chr1", 9905, "+", "chr1", 10790, "-"),
    ("chr1", 20380, "+", "chr1", 20050, "-"),
    ("chr1", 20420, "+", "chr1", 20010, "-"),
    ("chr1", 30000, "+", "chr1", 30710, "+"),
    ("chr1", 40000, "+", "chr5", 1200, "-"),
]
print(signature(pairs[0]), signature(pairs[1]))
cluster(pairs)
```

```text
concordant deletion
deletion           n=3  chr1:9800-10004 ~ chr1:10700-10889  size ~ 602 bp
tandem duplication n=2  chr1:20010-20149 ~ chr1:20380-20519
inversion          n=1  chr1:30000-30099 ~ chr1:30710-30809
translocation      n=1  chr1:40000-40099 ~ chr5:1200-1299
```

Real callers add mapping-quality filters, require several supporting pairs and split reads, and model the fragment distribution of each library.

## Worked example

> [!example] A heterozygous deletion from three pairs (invented data)
> Library: reads of 100 bases, fragments $\mu = 400$, $\sigma = 40$; the cut-off is $\mu + 3\sigma = 520$.
> 1. **Spans.** The pair at 9,800 (+) and 10,700 (−) implies $S = 10{,}700 + 100 - 9{,}800 = 1{,}000$; the other two give 1,020 and 985. All exceed 520 with normal orientation: a deletion signature.
> 2. **Size.** Mean span minus $\mu$: $1{,}001.7 - 400 \approx 602$ bp.
> 3. **Position.** Left mates end by 10,004 and right mates start from 10,700: the deletion lies in the 695 bases between, and takes about 600 of them. Without a split read the exact junction is unknown: the call is imprecise.
> 4. **Zygosity.** Window depth 15.2 against a genome mean of 30.1 gives $\widehat{\mathrm{CN}} = 1.01$: one copy left, a heterozygous deletion.
> 5. **Record.** In VCF: ALT `<DEL>`, POS at the base before the event, flagged imprecise with a confidence interval on the breakpoints.[^vcfalt][^vcfbnd]

## Common misconceptions

> [!warning] "An SV is just a big indel, found by the same caller"
> A 10 bp deletion sits inside one read and appears as a gap in its alignment ([[Indel]]). A 5 kb deletion does not fit in a read: it is inferred from pairs, split reads and depth. The 50 bp boundary is a convention between these regimes, not biology.[^mahmoud]

> [!warning] "Normal coverage means no structural variant"
> Depth sees only unbalanced events. Inversions and reciprocal translocations keep every base at its usual copy number and show up only at their junctions.

> [!warning] "The SV calls of a 30x short-read genome are its SVs"
> A multi-platform analysis found about seven times more SVs per genome than standard short-read studies, including most of its inversions for the first time.[^chaisson] Absence of a call in a repeat-rich region is not evidence of absence.

## Exercises

> [!question] Exercise 1 (L2)
> Reference `chr1: A B C D E`, `chr2: V W Y Z`. Classify each sample arrangement, say whether it is balanced and count its novel adjacencies: (a) `A B E`; (b) `A B C D C D E`; (c) `A D' C' B' E`; (d) `chr1: A B C Y Z`, `chr2: V W D E`. (e) Breaks occur between B|C and D|E. Which rejoining gives a deletion, and which an inversion?

> [!success]- Solution
> (a) Deletion of CD, unbalanced, 1 adjacency (B|E). (b) Tandem duplication of CD, unbalanced, 1 (D|C). (c) Inversion of BCD, since $\mathrm{rc}(BCD) = D'C'B'$; balanced, 2 (A|D', B'|E). (d) Reciprocal translocation, balanced, 2 (C|Y, W|D). (e) Joining B to E drops the CD fragment: deletion. Joining B to the D end of the fragment and C to E (B D' C' E) flips it: inversion.

> [!question] Exercise 2 (L2)
> With $\mu = 350$, $\sigma = 30$ and $k = 3$, from which span is a pair discordant, and what is the smallest deletion flagged by a typical pair? How is a 30 bp deletion found instead?

> [!success]- Solution
> Discordant above $\mu + 3\sigma = 440$; a typical pair ($F = \mu$) is flagged when $D > 3\sigma = 90$ bp. A 30 bp deletion lies inside single reads: the aligner opens a gap and an indel caller reports it. Events of roughly 50 to 90 bp fall in between: awkward for gapped alignment of short reads and too short for the span test, they must come from split reads or local assembly.

> [!question] Exercise 3 (L3, Python)
> At depth $c = 30$, reads $\ell = 150$, fragments $F = 400$, anchors $m = 20$: how many discordant pairs and split reads support a heterozygous deletion on average? What is the probability of fewer than 3 of each, and of fewer than 3 in total?

> [!success]- Solution
> ```python
> import math
> c, F, l, m = 30, 400, 150, 20
> pairs_lambda = c * (F - 2 * l) / (2 * l) / 2     # heterozygous: half the fragments carry the deletion
> split_lambda = c * (l - 2 * m) / l / 2
> def p_less_than(k, lam):
>     return sum(math.exp(-lam) * lam**i / math.factorial(i) for i in range(k))
> print(pairs_lambda, split_lambda)
> print(round(p_less_than(3, pairs_lambda), 4), round(p_less_than(3, split_lambda), 6))
> print(round(p_less_than(3, pairs_lambda + split_lambda), 8))
> # 5.0 11.0
> # 0.1247 0.001211
> # 1.632e-05
> ```
> Five pairs and eleven split reads on average. With pairs alone, one heterozygous deletion in eight would have fewer than 3 supporting pairs; combining signals makes a miss very unlikely in unique sequence. The catch is the word *unique*: in repeats, these reads get low MAPQ and stop counting (Exercise 4).

> [!question] Exercise 4 (L3, Python)
> Build an invented 20 kb genome with two identical 1 kb repeat copies separated by 8 kb of unique sequence. For read lengths 100, 150, 1,000 and 1,500, count the read start positions whose read occurs more than once in the genome. Then explain why a deletion produced by unequal crossing over between the two copies is invisible to split reads and pairs of a 150 bp, 400 bp-fragment library, and how it could still be detected.

> [!success]- Solution
> ```python
> import random
> from collections import Counter
> random.seed(1)
> def rand_seq(n):
>     return "".join(random.choice("ACGT") for _ in range(n))
> REP = rand_seq(1000)
> genome = rand_seq(5000) + REP + rand_seq(8000) + REP + rand_seq(5000)   # invented, 20 kb
> for l in (100, 150, 1000, 1500):
>     counts = Counter(genome[i:i + l] for i in range(len(genome) - l + 1))
>     starts = len(genome) - l + 1
>     ambiguous = sum(n for n in counts.values() if n > 1)
>     print(l, starts, ambiguous, round(ambiguous / starts, 4))
> # 100 19901 1802 0.0905
> # 150 19851 1702 0.0857
> # 1000 19001 2 0.0001
> # 1500 18501 0 0.0
> ```
> For $\ell < R$, exactly $2(R - \ell + 1)$ starts fall wholly inside a copy and are ambiguous (1,702 for $\ell = 150$); at $\ell = R$ only the two full copies remain; above $R$ every read is unique. The deletion joins `unique1 + repeat + unique3`, and its junction lies inside the repeat: a split read must span the repeat plus anchors ($\ell \ge 1{,}040$) and a pair needs $F - 2\ell \ge 1{,}000$, impossible with 400 bp fragments. Only depth reveals it, as a drop over the 8 kb unique segment between the copies; an equivalent inversion between inverted copies would leave no short-read trace at all.

> [!question] Exercise 5 (M1, Python)
> Two callers report a deletion at chr1:10,001-10,600 and chr1:10,051-10,700. Compute their reciprocal overlap, then that of 10,001-10,600 with 10,401-11,400. With a 0.5 threshold, which pairs match? How many breakend records describe a reciprocal translocation, and why?

> [!success]- Solution
> ```python
> def reciprocal_overlap(a, b):
>     """Overlap of two intervals (1-based, inclusive) as a fraction of each, the smaller of the two."""
>     ov = max(0, min(a[1], b[1]) - max(a[0], b[0]) + 1)
>     return min(ov / (a[1] - a[0] + 1), ov / (b[1] - b[0] + 1))
> print(round(reciprocal_overlap((10001, 10600), (10051, 10700)), 3))
> print(round(reciprocal_overlap((10001, 10600), (10401, 11400)), 3))
> # 0.846
> # 0.2
> ```
> The first two describe the same deletion with breakpoints 50 and 100 bp apart (0.846 ≥ 0.5); the second pair is a different event (0.2). A reciprocal translocation has two junctions, each written from both sides as mate breakends: four records.[^vcfbnd]

## Mastery checklist

- [ ] 1 Recognized: I can name deletions, duplications, insertions, inversions and translocations, and the 50 bp convention.
- [ ] 2 Understood: I can explain balanced versus unbalanced SVs, unequal crossing over, and the read-pair, split-read and depth signatures of each class.
- [ ] 3 Practiced: I can classify read pairs, estimate expected support and copy number, and compute reciprocal overlap in Python.
- [ ] 4 Applied: I ran an SV caller on a real BAM ([[Structural Variant Calling]]), inspected its supporting reads in a genome browser and read its calls in VCF.
- [ ] 5 Explained: I can teach why short reads miss SVs in repeats and balanced events, how breakend notation works, and what long reads and complete assemblies change.

## References

[^mahmoud]: [[Mahmoud 2019 - Structural Variant Calling - The Long and the Short of It]], *Genome Biology* 20:246 (definition of SVs as alterations of at least 50 bp; review of short-read, long-read and hybrid methods).
[^chaisson]: [[Chaisson 2019 - Multi-Platform Discovery of Haplotype-Resolved Structural Variation in Human Genomes]], *Nature Communications* 10, abstract.
[^os13]: [[Biology 2e (OpenStax)]], section 13.2 "Chromosomal Basis of Inherited Disorders" (structural rearrangements: duplications, deletions, inversions, translocations).
[^griffiths]: [[An Introduction to Genetic Analysis (Griffiths)]], 7th ed. (2000), treatment of chromosome rearrangements (deletions, duplications, inversions, translocations, unequal crossing over, meiosis in inversion heterozygotes).
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of cancer genetics (chromosome translocations, the 9;22 translocation of chronic myelogenous leukemia).
[^vcfalt]: [[GA4GH hts-specs]], `VCFv4.5`, §1.4.5 "Alternative allele field format" (symbolic structural variant alleles).
[^vcfbnd]: [[GA4GH hts-specs]], `VCFv4.5`, sections on structural variants and on specifying complex rearrangements with breakends (breakend notation, mate records, imprecise calls and confidence intervals).
[^samterms]: [[GA4GH hts-specs]], `SAMv1`, §1.2 "Terminologies and Concepts": chimeric and multiple alignments, their causes, and the MAPQ of non-primary mappings.
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], *Science* 376:44-53.
