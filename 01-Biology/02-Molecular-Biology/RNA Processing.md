---
aliases:
  - Pre-mRNA Processing
  - mRNA Maturation
  - Splicing
  - Capping
  - Polyadenylation
  - Maturation des ARN
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Transcription]]"
  - "[[Messenger RNA]]"
  - "[[RNA]]"
  - "[[Gene]]"
related:
  - "[[Alternative Splicing]]"
  - "[[Non-Coding RNA]]"
  - "[[Nonsense-Mediated Decay]]"
  - "[[Spliced Read Alignment]]"
  - "[[Gene Annotation]]"
  - "[[Gene Finding]]"
  - "[[GFF Format]]"
  - "[[SAM Format]]"
  - "[[Sequence Motif]]"
  - "[[Position Weight Matrix]]"
  - "[[RNA Sequencing]]"
  - "[[Mutation]]"
projects:
  - "[[09-genome-browser]]"
sources:
  - "[[Biology 2e (OpenStax)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Molecular Cell Biology (Lodish)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Wang 2008 - Alternative Isoform Regulation in Human Tissue Transcriptomes]]"
  - "[[GA4GH hts-specs]]"
---

# RNA Processing

> [!abstract]
> RNA processing turns the raw copy of a eukaryotic gene into a usable messenger: a protective cap is added at the 5' end, introns are cut out and exons joined, and the 3' end is cut and given a poly(A) tail, all in the nucleus and mostly while the RNA is still being made.

## Definition

**RNA processing** is the set of covalent modifications that convert a primary transcript into a functional RNA. For the pre-mRNAs made by RNA polymerase II it has three steps: **5' capping**, **splicing** (removal of introns and joining of exons) and **3' end formation** by cleavage and polyadenylation. They take place in the nucleus, largely while transcription is still in progress, and only processed mRNAs are exported to the cytoplasm.[^alberts][^os15] Other RNAs, such as rRNA and tRNA precursors, are processed too, by cleavage and chemical modification ([[Non-Coding RNA]]).[^alberts] The overview is in [[Transcription#RNA processing (eukaryotes)]]; this note opens each step.

## Why it matters

- **Genome sequence is not transcript sequence.** A transcript model in an annotation is a list of exons; the mature mRNA is their concatenation, read on the gene's strand ([[GFF Format]], [[Gene Annotation]]). A genome browser draws exons as boxes and introns as lines ([[09-genome-browser]]).
- **Reads cross junctions.** An RNA-seq read spanning an exon-exon junction aligns to the genome in two pieces separated by the intron; in SAM, the skipped intron is the CIGAR operation `N` ([[Spliced Read Alignment]], [[SAM Format]]).[^sam]
- **Variants at intron ends.** A substitution in the splice signals can abolish correct splicing without changing a single codon, as in some β-thalassemias (Advanced).[^alberts]
- **3' ends vary.** Alternative cleavage and polyadenylation sites differ between tissues,[^wang] so transcript 3' ends, and the reads of 3'-biased protocols, depend on the sample ([[Messenger RNA#Advanced (L3)]]).

## Core (L2)

![[pre-mrna-processing-signals.svg]]

### Coupling to transcription

The largest subunit of RNA polymerase II carries a long C-terminal tail (CTD). Phosphorylated as transcription begins, it carries capping, splicing and polyadenylation factors, which move onto the RNA as it emerges from the polymerase.[^alberts] This is why the steps overlap in time and why processing follows the polymerase along the gene.

### 5' capping

As soon as RNA polymerase II has made about 25 nucleotides, three enzymes act on the 5' end: a phosphatase removes one phosphate from the 5' triphosphate, a guanylyl transferase adds a GMP in a reverse **5'-5'** linkage, and a methyl transferase adds a methyl group to the guanine, giving 7-methylguanosine.[^alberts] The cap is then bound by a cap-binding complex that helps export and, in the cytoplasm, translation initiation ([[Messenger RNA]]).[^alberts]

### Splicing

**Signals.** Introns are defined by short sequences: the **5' splice site** at the exon-intron boundary, the **3' splice site** at the intron-exon boundary, and the **branch point**, an adenine upstream of the 3' site, followed by a pyrimidine-rich stretch. Only the GU at the start of the intron and the AG at its end are nearly invariant; the surrounding positions follow a consensus loosely. Apart from these signals, introns vary widely in sequence and length.[^alberts][^lodish]

```text
            5' splice site                 branch point     3' splice site
exon ...AG | GURAGU ............................ A ...  YYYYYYNCAG | G... exon
```

(R = A or G, Y = C or U, N = any; consensus after [^alberts].)

**Chemistry: two transesterifications.**[^alberts][^berg]

1. The 2'-OH of the branch-point A attacks the phosphate at the 5' splice site. The intron's 5' end becomes joined to the A by a **2'-5' phosphodiester bond**, forming a **lariat**, and the 5' exon is released with a free 3'-OH.
2. That 3'-OH attacks the phosphate at the 3' splice site. The two exons are joined and the intron leaves as a lariat, later degraded.

Each step exchanges one phosphodiester bond for another, so the reactions themselves need no energy input; the spliceosome uses ATP to assemble and rearrange.[^alberts]

**The spliceosome.** Five small nuclear RNAs (U1, U2, U4, U5, U6), each in a small nuclear ribonucleoprotein (snRNP), plus many proteins. U1 base-pairs with the 5' splice site and U2 with the branch-point region; later rearrangements exchange partners, U6 replacing U1 at the 5' site, and the RNAs form the catalytic core.[^alberts][^lodish] Splice sites are therefore recognized largely by **RNA-RNA base pairing**, one of the functions of [[Non-Coding RNA|non-coding RNAs]]. A rare class of introns with AU-AC ends is removed by a second spliceosome with different snRNPs.[^alberts] Some introns splice themselves without proteins ([[RNA#Deeper (L2)]]).

**Exon definition.** In vertebrate genes, exons are usually short and introns much longer; proteins bound to exon sequences, such as SR proteins, mark the exons and help the spliceosome pair the right sites across each exon. Regulating these proteins is the basis of [[Alternative Splicing]].[^alberts]

### 3' end formation

The pre-mRNA carries an **AAUAAA** signal and, a little further downstream, a GU-rich element. Two complexes bind them, CPSF (cleavage and polyadenylation specificity factor) on AAUAAA and CstF (cleavage stimulation factor) on the GU-rich element; the RNA is cut typically 10 to 30 nucleotides downstream of AAUAAA, and poly(A) polymerase adds about 200 A residues, with no template, to the new 3' end.[^alberts] The RNA left downstream of the cut is degraded, and the polymerase then terminates.[^alberts]

### Quality control and export

Processed mRNAs, with their bound proteins, are exported through nuclear pores; excised introns and incompletely processed RNAs are retained and degraded in the nucleus.[^alberts] A second check, in the cytoplasm, detects mRNAs with premature stop codons ([[Nonsense-Mediated Decay]]).

| Step | Signal on the RNA | Machinery | Data consequence |
|---|---|---|---|
| Capping | the 5' triphosphate end | phosphatase, guanylyl transferase, methyl transferase | the cap is not in the genome or in transcript sequences |
| Splicing | 5' site (GU), branch-point A, 3' site (AG) | spliceosome (U1, U2, U4, U5, U6 snRNPs) | junction reads, CIGAR `N` |
| 3' end | AAUAAA and a downstream GU-rich element | CPSF, CstF, poly(A) polymerase | transcript ends at the cleavage site; tail absent from the genome |

(After [^alberts][^os15].)

## Advanced (L3)

- **Splice sites are weak motifs.** In random sequence a given dinucleotide occurs at a fraction $1/16$ of positions, about 62 GT per kilobase on one strand: GU and AG alone cannot define introns. The extended consensus, the branch point, the pyrimidine tract and exon definition add the missing information.[^alberts] Gene finders and spliced aligners score candidate sites with position-specific models ([[Position Weight Matrix]], [[Gene Finding]], Exercise 4).
- **Strand in the reference.** A minus-strand intron, read on the plus strand of the reference, shows CT ... AC instead of GT ... AG (Computational representation). The dinucleotides at the ends of a junction therefore reveal which strand a spliced read came from, even when the library itself is unstranded.
- **Splice-site mutations.** In some β-thalassemias, single-nucleotide changes at splice sites of the β-globin pre-mRNA cause exon skipping, the use of nearby "cryptic" splice sites, or retention of an intron.[^alberts] Variant consequence therefore depends on the distance to exon boundaries, not only on codons ([[Mutation]], Exercise 6).
- **Alternative 3' ends and splicing.** Most alternative cleavage and polyadenylation events, like alternative splicing events, vary between tissues, and the two are correlated across tissues.[^wang] Processing is a regulated layer of [[Gene Regulation]], developed in [[Alternative Splicing]].

## Mathematical representation

**Exons and introns.** A transcript on strand $\sigma$ has exons $E = ([s_1, e_1], \dots, [s_k, e_k])$ in 1-based inclusive genome coordinates, sorted with $e_i < s_{i+1}$. Its introns are $[e_i + 1,\, s_{i+1} - 1]$ and its mature length is $n = \sum_i (e_i - s_i + 1)$.

**Transcript to genome.** List the exons in transcript order ($E$ on `+`, reversed on `-`) and let $L_j$ be the cumulative length of the first $j$ of them ($L_0 = 0$). A transcript position $p$ with $L_{j-1} < p \le L_j$ lies in the $j$-th exon $[s, e]$ of that order and maps to
$$\varphi_+(p) = s + (p - L_{j-1}) - 1, \qquad \varphi_-(p) = e - (p - L_{j-1}) + 1.$$

> [!tip] In plain words
> Find the exon that holds the position, count how far into it the position lies, and walk that far along the genome: forward from the exon's start on the plus strand, backward from its end on the minus strand.

**Splice-site score.** For a site $x = x_1 \dots x_w$, with $f_i(b)$ the frequency of base $b$ at position $i$ among known sites (pseudocounts added) and background $q(b)$,
$$S(x) = \sum_{i=1}^{w} \log_2 \frac{f_i(x_i)}{q(x_i)}.$$

> [!tip] In plain words
> At each position, ask how much more common this base is in real sites than in the background. The base-2 logarithm counts doublings: 4 times more common gives $+2$, 4 times rarer gives $-2$. Add up the points over the site.

Positions where every site has the same base (the G and T of GT) contribute the most and penalize any other base heavily.

## Computational representation

Exons from a GFF file give everything else: introns, splice signals, the mature sequence and the alignment of reads:

```python
COMPLEMENT = str.maketrans("ACGT", "TGCA")


def reverse_complement(dna: str) -> str:
    return dna.translate(COMPLEMENT)[::-1]


def introns(exons: list[tuple[int, int]]) -> list[tuple[int, int]]:
    """Gaps between consecutive exons; all intervals 1-based inclusive, sorted by genome position."""
    return [(a[1] + 1, b[0] - 1) for a, b in zip(exons, exons[1:])]


def feature_seq(genome: str, iv: tuple[int, int], strand: str) -> str:
    """Sequence of a 1-based inclusive interval, read 5'->3' on the feature's strand."""
    s = genome[iv[0] - 1:iv[1]]
    return s if strand == "+" else reverse_complement(s)


def splice_signals(genome: str, exons, strand: str) -> list[str]:
    """First and last two bases of each intron, on the transcript's strand."""
    out = []
    for iv in introns(exons):
        s = feature_seq(genome, iv, strand)
        out.append(f"{s[:2]}..{s[-2:]}")
    return out


def tx_to_genome(pos: int, exons, strand: str) -> int:
    """Map a 1-based position of the mature transcript to a 1-based genome coordinate."""
    for s, e in (exons if strand == "+" else exons[::-1]):
        n = e - s + 1
        if pos <= n:
            return s + pos - 1 if strand == "+" else e - pos + 1
        pos -= n
    raise ValueError("position beyond the transcript end")


def read_cigar(tx_start: int, read_len: int, exons) -> tuple[int, str]:
    """Genome start and CIGAR of a + strand read placed on the transcript (M = aligned, N = intron)."""
    g = tx_to_genome(tx_start, exons, "+")
    ops, left = [], read_len
    for s, e in exons:
        if left == 0 or e < g:
            continue
        start = max(s, g)
        if ops:
            ops.append(f"{start - prev_end - 1}N")
        take = min(e - start + 1, left)
        ops.append(f"{take}M")
        left -= take
        prev_end = start + take - 1
    return g, "".join(ops)


# invented toy gene on the + strand: exon 1, intron (GT ... AG), exon 2, with flanks
genome = "GGC" + "ATGGCCATTCAG" + "GTAAGTCCTTTGCACTAATCTCTTTCAG" + "CTGGAAACCTGA" + "TTCA"
exons = [(4, 15), (44, 55)]
print(len(genome), introns(exons), splice_signals(genome, exons, "+"))
mature = "".join(feature_seq(genome, iv, "+") for iv in exons)
print(mature, len(mature))
print(tx_to_genome(13, exons, "+"), read_cigar(5, 15, exons))

# the same gene placed on the minus strand of another toy genome
genome_minus = reverse_complement(genome)
n = len(genome_minus)
exons_minus = sorted((n - e + 1, n - s + 1) for s, e in exons)
print(exons_minus, splice_signals(genome_minus, exons_minus, "-"),
      [genome_minus[s - 1:s + 1] + ".." + genome_minus[e - 2:e] for s, e in introns(exons_minus)])
print(tx_to_genome(1, exons_minus, "-"), tx_to_genome(13, exons_minus, "-"))
```

```text
59 [(16, 43)] ['GT..AG']
ATGGCCATTCAGCTGGAAACCTGA 24
44 (8, '8M28N7M')
[(5, 16), (45, 56)] ['GT..AG'] ['CT..AC']
56 16
```

On the minus-strand copy, the intron reads GT ... AG on the transcript's strand but CT ... AC on the reference, and transcript position 1 maps to the highest exon coordinate (56). `read_cigar` handles `+` strand transcripts only; a `-` strand version walks the exons in reverse and then reports the alignment on the reference strand.

## Worked example

> [!example] From exon coordinates to a spliced alignment (invented gene)
> The toy gene above has exons [4, 15] and [44, 55] on `+`.
> 1. **Intron**: [16, 43], 28 nt; it starts with `GT` (positions 16-17) and ends with `AG` (42-43): a canonical GU ... AG intron in RNA.
> 2. **Mature mRNA**: 12 + 12 = 24 nt, `ATG GCC ATT CAG | CTG GAA ACC TGA`, eight codons ending with a stop; the bar marks the junction.
> 3. **Transcript to genome**: position 13 is the first base of exon 2: $L_1 = 12$, so $\varphi_+(13) = 44 + (13 - 12) - 1 = 44$.
> 4. **A 15-nt read starting at transcript position 5**: genome start $\varphi_+(5) = 8$; it covers 8-15 (8 bases), skips the intron (28 bases) and continues at 44-50 (7 bases): CIGAR `8M28N7M`, the form a spliced aligner reports.[^sam]

## Common misconceptions

> [!warning] "Introns are removed after transcription is finished"
> Capping happens after about 25 nucleotides, and splicing factors ride on the polymerase tail: much processing is co-transcriptional.[^alberts]

> [!warning] "GT ... AG is enough to find an intron"
> GT occurs about every 16 nucleotides by chance. Real splice sites are recognized from the extended consensus, the branch point, the pyrimidine tract and exon definition together.[^alberts]

> [!warning] "Splicing consumes energy to break and make bonds"
> The two transesterifications exchange bonds one for one; the ATP is spent by the spliceosome on assembly and rearrangements.[^alberts]

> [!warning] "In the reference genome, every intron reads GT ... AG"
> Only on the transcript's strand. A minus-strand intron reads CT ... AC on the reference (Computational representation).

## Exercises

> [!question] Exercise 1 (L2)
> Match each factor to the signal it recognizes and the step it serves: U1 snRNP, U2 snRNP, CPSF, CstF, poly(A) polymerase, guanylyl transferase.

> [!success]- Solution
> U1: 5' splice site, splicing. U2: branch-point region, splicing. CPSF: AAUAAA, 3' end. CstF: downstream GU-rich element, 3' end. Poly(A) polymerase: the new 3' end after cleavage, adds the tail without a template. Guanylyl transferase: the 5' end of the nascent RNA, capping.[^alberts]

> [!question] Exercise 2 (L2)
> Follow the phosphodiester bonds through the two splicing steps. Which bond in the lariat is unusual, and why is it there?

> [!success]- Solution
> Step 1 breaks exon 1-intron and creates the bond between the intron's first nucleotide (the G of GU) and the 2'-OH of the branch-point A. Step 2 breaks intron-exon 2 and creates exon 1-exon 2. The unusual bond is the 2'-5' link at the branch point: the A uses its 2'-OH as the nucleophile, so it ends up with three phosphodiester bonds (5', 3' and 2'), which closes the lariat.[^alberts][^berg]

> [!question] Exercise 3 (L2)
> A gene on the `-` strand has exons [1,001, 1,100], [1,501, 1,560] and [2,001, 2,150] (GFF coordinates). Give the mature length, the introns, and the genome coordinate of transcript positions 1 and 151.

> [!success]- Solution
> Lengths 100, 60 and 150: mature length 310. Introns [1,101, 1,500] and [1,561, 2,000]. On `-` the transcript starts at the highest coordinate: position 1 is 2,150. The first exon in transcript order is [2,001, 2,150] (150 nt), so position 151 is the first base of the next one, [1,501, 1,560]: $\varphi_-(151) = 1{,}560 - (151 - 150) + 1 = 1{,}560$.

> [!question] Exercise 4 (L3, Python)
> Build a log-odds matrix from invented counts at 9 positions of 100 5' splice sites (3 exonic, then the 6 first intronic), with pseudocount 0.5 and a uniform background, and score `CAGGTAAGT`, `AAGGTGAGG`, `CAGGCAAGT` and `TTTGTCCTT`.

> [!success]- Solution
> ```python
> import math
> # invented counts at 9 positions of a 5' splice site (3 exonic, 6 intronic), 100 sites
> counts = {
>     "A": [35, 60, 10, 0, 0, 60, 70, 10, 15],
>     "C": [35, 15, 5, 0, 0, 5, 10, 5, 15],
>     "G": [15, 10, 80, 100, 0, 30, 10, 80, 20],
>     "T": [15, 15, 5, 0, 100, 5, 10, 5, 50],
> }
> pseudo, width = 0.5, 9
> pwm = {b: [math.log2((counts[b][i] + pseudo) / (100 + 4 * pseudo) / 0.25) for i in range(width)] for b in "ACGT"}
>
> def score(site: str) -> float:
>     return sum(pwm[b][i] for i, b in enumerate(site))
>
> for site in ("CAGGTAAGT", "AAGGTGAGG", "CAGGCAAGT", "TTTGTCCTT"):
>     print(site, round(score(site), 2))
> best = sum(max(pwm[b][i] for b in "ACGT") for i in range(width))
> print("max", round(best, 2))
> ```
> ```text
> CAGGTAAGT 12.7
> AAGGTGAGG 10.41
> CAGGCAAGT 5.05
> TTTGTCCTT -4.41
> max 12.7
> ```
> The consensus reaches the maximum. `AAGGTGAGG` keeps GT and scores well despite three differences. Replacing the invariant T by C (`CAGGCAAGT`) costs over 7 bits in one position. `TTTGTCCTT` contains a GT but is a poor site: a dinucleotide is not a splice site.

> [!question] Exercise 5 (L3, Python)
> Extend the toy gene to three exons, [4, 15], [44, 55] and [80, 95], and use `read_cigar` for a 30-nt read starting at transcript position 10.

> [!success]- Solution
> ```python
> print(read_cigar(10, 30, [(4, 15), (44, 55), (80, 95)]))
> # (13, '3M28N12M24N15M')
> ```
> The read starts at genome position 13, covers the last 3 bases of exon 1, all 12 of exon 2 and 15 of exon 3, with two `N` operations of 28 and 24 bases: a read can span several junctions when an exon is shorter than the read.

> [!question] Exercise 6 (L3)
> A patient carries a G → A change at the first base of intron 1 of a gene (GU → AU). Predict three possible outcomes for the mRNA, and what RNA-seq reads would show for each.

> [!success]- Solution
> (1) **Exon skipping**: the exon before the intron (if internal) is skipped; reads show a new junction joining its neighbours and lose the two normal junctions. (2) **Cryptic 5' splice site**: a nearby GU is used instead; junction reads start a few bases away from the normal boundary. (3) **Intron retention**: the intron stays in the mRNA; intronic coverage rises to exon-like levels. All three occur in β-thalassemia splice mutations.[^alberts] Skipped exons whose length is not a multiple of 3, and retained introns, often introduce premature stops ([[Nonsense-Mediated Decay]]).

## Mastery checklist

- [ ] 1 Recognized: I can name the three processing steps and the signal each one reads.
- [ ] 2 Understood: I can explain capping, the two transesterifications and the lariat, snRNA pairing in the spliceosome, cleavage and polyadenylation, and why they are co-transcriptional.
- [ ] 3 Practiced: I can derive introns, mature sequences, transcript-to-genome coordinates, CIGAR strings and splice-site scores from exon coordinates in Python.
- [ ] 4 Applied: I loaded a real GFF and RNA-seq alignments of one gene in a genome browser and matched junction reads to annotated introns ([[09-genome-browser]]).
- [ ] 5 Explained: I can teach how splice-site variants act, why the reference shows CT ... AC for minus-strand introns, and what spliced and unspliced reads each measure.

## References

[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of RNA processing: the RNA polymerase II tail, capping enzymes, splice-site consensus sequences and the branch point, the lariat mechanism, snRNPs and spliceosome rearrangements, the AT-AC spliceosome, exon definition and SR proteins, 3' end formation (AAUAAA, GU-rich element, CPSF, CstF, poly(A) polymerase), nuclear export and degradation of introns, and abnormal splicing of β-globin pre-mRNA in β-thalassemia.
[^os15]: [[Biology 2e (OpenStax)]], ch. 15 "Genes and Proteins" (eukaryotic RNA processing: cap, poly(A) tail, splicing).
[^lodish]: [[Molecular Cell Biology (Lodish)]], 4th ed. (2000), treatment of pre-mRNA processing (splice sites and snRNPs), as a cross-check.
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of RNA splicing (transesterification mechanism).
[^wang]: [[Wang 2008 - Alternative Isoform Regulation in Human Tissue Transcriptomes]], *Nature* 456:470-476.
[^sam]: [[GA4GH hts-specs]], SAMv1 specification, CIGAR operations (`N`: skipped region of the reference, an intron in mRNA-to-genome alignment).
