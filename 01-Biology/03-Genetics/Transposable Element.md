---
aliases:
  - TE
  - Transposon
  - Mobile Genetic Element
  - Jumping Gene
  - Élément transposable
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Genome]]"
  - "[[DNA]]"
  - "[[Mutation]]"
  - "[[Reverse Transcription]]"
  - "[[Chromosome]]"
related:
  - "[[Structural Variant]]"
  - "[[Repeat Masking]]"
  - "[[Genome Assembly]]"
  - "[[Mapping Quality]]"
  - "[[Virus]]"
  - "[[Plasmid]]"
  - "[[Horizontal Gene Transfer]]"
  - "[[Molecular Clock]]"
  - "[[Jukes-Cantor Model]]"
  - "[[Comparative Genomics]]"
projects: []
sources:
  - "[[NobelPrize.org]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Molecular Cell Biology (Lodish)]]"
  - "[[An Introduction to Genetic Analysis (Griffiths)]]"
  - "[[Lander 2001 - Initial Sequencing and Analysis of the Human Genome]]"
  - "[[Schnable 2009 - The B73 Maize Genome]]"
  - "[[Elliott 2015 - The C-Value Enigma and the Evolution of Eukaryotic Genome Content]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
  - "[[Bioinformatics Data Skills (Buffalo)]]"
  - "[[GA4GH hts-specs]]"
  - "[[Molecular Evolution (Yang)]]"
---

# Transposable Element

> [!abstract]
> A transposable element is a stretch of DNA that can move to new places in the genome, by cutting itself out or by copying itself through RNA; its copies accumulate until they make up much of a eukaryotic genome.

## Definition

A **transposable element (TE)**, or transposon, is a DNA sequence able to move from one site of a genome to another. **DNA transposons** move as DNA: a transposase, usually encoded by the element, cuts it out and inserts it elsewhere. **Retrotransposons** move through an RNA copy that is reverse transcribed into DNA and inserted at a new site, while the original stays in place.[^alberts][^griffiths] Barbara McClintock discovered mobile elements in maize in the 1940s and 1950s and received the 1983 Nobel Prize in Physiology or Medicine "for her discovery of mobile genetic elements".[^nobel]

## Why it matters

- **Most of the sequence.** About 45% of the human genome derives from TEs[^lander] and nearly 85% of the maize genome;[^schnable] by length, a eukaryotic reference is mostly old TE copies ([[Genome#Deeper (L2)]]).
- **Masking.** Genome FASTA files often write repeats in lowercase (soft-masking), which tools may use or ignore ([[Repeat Masking]]).[^buffalo]
- **Mapping blind spots.** Reads from young, near-identical copies have several equally good placements; aligners give them very low MAPQ and most variant callers ignore them ([[Mapping Quality]]).[^samterms]
- **Assembly.** Repeats longer than the reads break assemblies; the last gaps of the human genome were closed only with long reads ([[Genome Assembly]]).[^nurk]
- **Variation and function.** A new insertion is a [[Structural Variant]]. McClintock showed that elements changing position can switch nearby genes on or off.[^nobel]

## Core (L2)

### Two ways to move

```mermaid
flowchart TD
    TE["Transposable element"] --> D["DNA transposons<br/>cut and paste, as DNA"]
    TE --> R["Retrotransposons<br/>copy and paste, through RNA"]
    D --> DA["autonomous: encode a transposase<br/>(Ac in maize)"]
    D --> DN["non-autonomous: borrow it<br/>(Ds in maize)"]
    R --> L["LTR retrotransposons<br/>retrovirus-like (Ty1, copia)"]
    R --> N["non-LTR retrotransposons"]
    N --> LI["LINEs: autonomous (L1)"]
    N --> SI["SINEs: non-autonomous (Alu)"]
```

![[transposable-element-structures.svg]]

| Family | Moves as | Encodes | Ends | Examples |
|---|---|---|---|---|
| DNA transposon | DNA (cut and paste) | transposase | short inverted repeats | Ac-Ds (maize), P element (*Drosophila*), bacterial transposons |
| LTR retrotransposon | RNA, then DNA | reverse transcriptase, integrase | long terminal repeats, same orientation | Ty1 (yeast), copia (*Drosophila*) |
| Non-LTR retrotransposon | RNA, then DNA | LINE: endonuclease and reverse transcriptase; SINE: nothing | A-rich 3' end | L1 and Alu (human) |

(After [^alberts][^lodish][^griffiths].)

**Target-site duplication.** The enzymes that insert an element cut the two strands of the target at staggered positions; once the single-stranded gaps are filled, the short target sequence is present on both sides, so an inserted element sits between two **direct repeats** of host DNA, the target-site duplication (TSD).[^alberts]

**DNA transposons.** The transposase binds the inverted repeats at both ends, excises the element and inserts it at a new target.[^alberts] An element whose transposase gene is broken can still move if an intact relative supplies the enzyme: McClintock's Ds moves only in the presence of Ac.[^griffiths] Cut and paste by itself conserves the number of copies; a gain needs an extra step, such as the donor site being repaired by homologous recombination from a sister chromatid that still carries the element ([[DNA Repair]]).

**Retrotransposons.** Their RNA is reverse transcribed into DNA that integrates elsewhere ([[Reverse Transcription]]), so every successful event adds a copy. LTR elements resemble retroviruses ([[Virus]]): long terminal repeats, reverse transcriptase and integrase.[^alberts] A full-length human L1 is about 6 kb and encodes an endonuclease and a reverse transcriptase, but most genomic copies are truncated at their 5' end and can no longer move. Alu elements, about 300 bp long, encode no protein and are copied by L1 proteins.[^lodish][^alberts]

### Why eukaryotic genomes are repetitive

1. **Copy and paste adds copies**, and non-autonomous elements multiply on the machinery of autonomous ones.
2. **Copies decay instead of disappearing.** Each inserted copy accumulates mutations independently, drifting away from its family consensus; old copies are recognized only by similarity. In the hominid lineage, overall TE activity has declined, leaving mostly such fossils.[^lander]
3. **Most insertions land outside genes.** In a genome where less than 2% codes for protein ([[Genome#Deeper (L2)]]), a random insertion site is almost always non-coding.
4. **Bursts expand genomes.** The maize genome grew to 2.3 Gb over roughly the last 3 million years through a proliferation of LTR retrotransposons.[^schnable] Which sequences fill genomes, and how DNA is gained and lost, is the core of the C-value enigma ([[Genome#The C-value paradox]]).[^elliott]

| Genome | TE-derived share | Composition |
|---|---|---|
| Human | about 45% | LINEs ≈ 20%, SINEs ≈ 13%, LTR elements ≈ 8%, DNA transposons ≈ 3%[^lander] |
| Maize | nearly 85% | hundreds of families; DNA transposons (855 families) 8.6%, the rest mostly retrotransposons[^schnable] |

Bacteria, by contrast, have compact genomes; their elements include insertion sequences and larger transposons that can carry antibiotic-resistance genes between chromosome and [[Plasmid|plasmids]] ([[Horizontal Gene Transfer]]).[^griffiths]

## Advanced (L3)

### Dating copies

All copies of a family descend from one source sequence, approximated by the family **consensus**. After insertion, each copy mutates independently, so its divergence from the consensus measures its age; the human draft analysis used such divergences to date repeat families, Alu among them.[^lander] Raw divergence underestimates the substitutions that occurred, because a site can change more than once; the [[Jukes-Cantor Model]] corrects for this (Mathematical representation).[^yang] Young families have the most identical copies, hence the worst mapping ambiguity.

### TEs in sequencing data

- **Reference-absent insertions.** A TE present in a sample but not in the reference leaves pairs with one mate in unique flank and the other in sequence matching a TE consensus, and split reads that end in the element's 3' tail; the TSD appears as a short duplication at the junction ([[Structural Variant]]).
- **Masking is not deletion.** Soft-masked bases are still there in lowercase;[^buffalo] whether an aligner seeds in them is a parameter.
- **Processed pseudogenes.** Reverse-transcribed copies of cellular mRNAs inserted into the genome are intronless gene copies that attract RNA-seq reads ([[Reverse Transcription]]).[^alberts]

## Mathematical representation

**Copy dynamics.** Let $A_t$ be the active and $D_t$ the inactive copies at generation $t$, $r$ the new active copies made per active copy per generation (copy and paste) and $\delta$ the fraction inactivated (truncation, mutation):

$$A_{t+1} = A_t\,(1 + r - \delta), \qquad D_{t+1} = D_t + \delta A_t.$$

> [!tip] In plain words
> Each generation, active copies gain $r$ new ones per copy and lose a share $\delta$, like an account with interest and fees. The lost ones are not erased: they join the pile of inactive copies, which never shrinks.

Active copies grow if $r > \delta$; the total $A_t + D_t$ never decreases. When activity stops ($r = 0$), $A_t$ decays geometrically while $D_t$ plateaus: a genome full of dead copies (Exercise 4). For cut and paste, each event moves a copy; if the donor site is restored with probability $q$, the expected gain is $q$ per event.

**Target-site duplication.** If the target is $x\,s\,y$ and the cut is staggered by $n = |s|$ bases, the insertion of element $E$ gives $x\,s\,E\,s\,y$.

**Terminal inverted repeats.** An element $e$ has TIR $t$ when $e$ starts with $t$ and ends with $\mathrm{rc}(t)$ ([[DNA#Mathematical representation]]).

**Age from divergence.** With $p$ the fraction of sites where a copy differs from the consensus, the Jukes-Cantor distance is[^yang]

$$K = -\tfrac{3}{4}\ln\!\left(1 - \tfrac{4}{3}p\right),$$

and with a substitution rate $\mu$ per site per year, the age is $t = K/\mu$. There is no factor 2, unlike the divergence of two sampled sequences, because the consensus stands for the ancestral source rather than a second evolving lineage.

> [!tip] In plain words
> Some sites have changed more than once, so the differences seen today undercount the changes. The logarithm adds back the hidden ones. With 20 % of sites different, the estimate is about 0.23 changes per site.

## Computational representation

The code finds the TIR and the TSD of an invented insertion, then ages two invented copies of a toy family. The rate is an illustrative assumption, not a measured value.

```python
import math
import random

COMPLEMENT = str.maketrans("ACGT", "TGCA")


def rc(seq: str) -> str:
    return seq.translate(COMPLEMENT)[::-1]


def terminal_inverted_repeat(element: str, min_len: int = 4) -> str:
    """Longest prefix of the element whose reverse complement ends it (the TIR)."""
    best = ""
    for k in range(min_len, len(element) // 2 + 1):
        if element[:k] == rc(element[-k:]):
            best = element[:k]
    return best


def target_site_duplication(left: str, right: str, max_len: int = 12) -> str:
    """Longest suffix of the left flank repeated, same orientation, at the start of the right flank."""
    for k in range(max_len, 0, -1):
        if left[-k:] == right[:k]:
            return left[-k:]
    return ""


def jc_distance(p: float) -> float:
    """Jukes-Cantor corrected substitutions per site from the observed proportion p."""
    return -0.75 * math.log(1 - 4 * p / 3)


def p_distance(a: str, b: str) -> float:
    return sum(x != y for x, y in zip(a, b)) / len(a)


# Invented insertion: host left flank + TSD + element + TSD + host right flank
tir = "CAGGTATGCC"
element = tir + "GATTGCGCAATTTACGGCGTAAT" + rc(tir)
locus = "TTGCAGCCGATT" + "AGCTT" + element + "AGCTT" + "GACCTGATCA"
start = locus.find(element)                 # in practice: boundaries from alignment to the family consensus
end = start + len(element)
print("TIR:", terminal_inverted_repeat(element), "| right end:", element[-len(tir):])
print("TSD:", target_site_duplication(locus[:start], locus[end:]))

random.seed(7)
consensus = "".join(random.choice("ACGT") for _ in range(300))   # invented family consensus


def mutate(seq: str, n: int) -> str:
    """Copy with n substitutions at random distinct sites (toy decay of an inserted copy)."""
    s = list(seq)
    for i in random.sample(range(len(s)), n):
        s[i] = random.choice([b for b in "ACGT" if b != s[i]])
    return "".join(s)


young, old = mutate(consensus, 6), mutate(consensus, 45)
MU_YEAR = 2e-9                              # assumed neutral rate per site per year (illustrative)
for name, copy in (("young", young), ("old", old)):
    p = p_distance(copy, consensus)
    k = jc_distance(p)
    print(f"{name}: p = {p:.3f}, K = {k:.3f}, age ~ {k / MU_YEAR / 1e6:.0f} Myr")
```

```text
TIR: CAGGTATGCC | right end: GGCATACCTG
TSD: AGCTT
young: p = 0.020, K = 0.020, age ~ 10 Myr
old: p = 0.150, K = 0.167, age ~ 84 Myr
```

Real annotation aligns the genome against libraries of family consensus sequences ([[Repeat Masking]]) and reports, for each copy, its family, its boundaries and its divergence.

## Worked example

> [!example] Reading an insertion (invented sequences)
> Empty allele (reference): `TTGCAGCCGATT AGCTT GACCTGATCA`. Sample: `TTGCAGCCGATT AGCTT [element] AGCTT GACCTGATCA`, element = `CAGGTATGCC ... GGCATACCTG` (43 bp).
> 1. **TSD.** `AGCTT` occurs once in the empty allele and on both sides of the element in the sample: a 5 bp target-site duplication, the footprint of a staggered cut.
> 2. **Ends.** The element starts with `CAGGTATGCC` and ends with `GGCATACCTG`, its reverse complement: terminal inverted repeats, the mark of a DNA transposon. No A-rich tail, no LTRs.
> 3. **Size of the variant.** Relative to the reference, the sample carries $43 + 5 = 48$ extra bases. Below 50 bp, a variant caller would report it as an insertion [[Indel]]; a full-length L1 (about 6 kb) would be a structural variant ([[Structural Variant]]).
> 4. **Age.** Compared with its family consensus, a copy differing at 2% of sites is young ($K = 0.020$), one at 15% old ($K = 0.167$); with an assumed rate of $2 \times 10^{-9}$ per site per year, about 10 and 84 million years.

## Common misconceptions

> [!warning] "TEs are inert junk"
> Most copies are dead, but insertions can change the activity of nearby genes; that is how McClintock found them.[^nobel]

> [!warning] "Every transposition adds a copy"
> Retrotransposition does; cut-and-paste moves a DNA transposon without copying it, unless the donor site is repaired from a sister chromatid.

> [!warning] "All repeats are transposable elements"
> Tandem repeats such as centromeric satellite arrays are another kind of repeat, built side by side rather than dispersed by transposition ([[Chromosome]]).[^nurk]

> [!warning] "Masked sequence was removed"
> Soft-masking keeps the bases, in lowercase.[^buffalo] Check how your reference marks repeats before counting bases or filtering variants.

## Exercises

> [!question] Exercise 1 (L2)
> Classify each element and say whether it can move on its own: (a) 7 kb, flanked by 300 bp direct repeats, encodes reverse transcriptase and integrase; (b) 2 kb, 20 bp inverted ends, encodes a transposase; (c) 300 bp, A-rich 3' end, no open reading frame; (d) 1.5 kb, A-rich 3' end, part of a reverse-transcriptase ORF, no 5' end.

> [!success]- Solution
> (a) LTR retrotransposon, autonomous. (b) DNA transposon, autonomous if its transposase gene is intact. (c) SINE, non-autonomous: it needs LINE proteins. (d) A 5'-truncated LINE, the common fate of L1 copies: dead.

> [!question] Exercise 2 (L2)
> Reference `ACGTTGACCATGGTCA`; sample `ACGTTGACC` + E + `GACCATGGTCA`, where E is an inserted element. Find the target-site duplication, the inserted length and the coordinates of the insertion relative to the reference.

> [!success]- Solution
> The left flank ends in `GACC` and the right flank starts with `GACC`; the reference has it once (positions 6-9, 1-based): a 4 bp TSD. The sample carries $|E| + 4$ extra bases, inserted at the GACC target between reference positions 5 and 10; the exact anchor of the reported insertion depends on the normalization convention ([[VCF Format]]).

> [!question] Exercise 3 (L3, Python)
> Tabulate the Jukes-Cantor distance $K$, the ratio $K/p$ and the age at an assumed $\mu = 2 \times 10^{-9}$ per site per year for $p = 0.05, 0.10, 0.20, 0.30$. Why does the correction matter more for old families?

> [!success]- Solution
> ```python
> import math
> MU_YEAR = 2e-9
> def jc_distance(p):
>     return -0.75 * math.log(1 - 4 * p / 3)
> for p in (0.05, 0.10, 0.20, 0.30):
>     k = jc_distance(p)
>     print(p, round(k, 4), round(k / p, 3), round(k / MU_YEAR / 1e6, 1))
> # 0.05 0.0517 1.035 25.9
> # 0.1 0.1073 1.073 53.7
> # 0.2 0.2326 1.163 116.3
> # 0.3 0.3831 1.277 191.6
> ```
> At 5% divergence the correction adds 3.5%; at 30% it adds 28%. The more substitutions, the more often a site has changed twice, which the raw count misses; uncorrected ages of old families are underestimated.

> [!question] Exercise 4 (L3, Python)
> With $r = 0.05$ and $\delta = 0.02$ per generation from one active copy, and activity stopping at generation 300, compute active and dead copies at generations 200, 400 and 800. How many generations of 3% net growth take one copy to 10,000?

> [!success]- Solution
> ```python
> import math
> def simulate(steps, r, delta, stop=None, a0=1.0):
>     active, dead = a0, 0.0
>     for t in range(steps):
>         rate = 0.0 if stop is not None and t >= stop else r
>         active, dead = active * (1 + rate - delta), dead + delta * active
>     return active, dead
> for steps in (200, 400, 800):
>     a, d = simulate(steps, r=0.05, delta=0.02, stop=300)
>     print(steps, round(a, 1), round(d, 1), round(d / (a + d), 3))
> print(math.ceil(math.log(1e4) / math.log(1.03)))
> # 200 369.4 245.6 0.399
> # 400 941.4 10888.8 0.92
> # 800 0.3 11829.9 1.0
> # 312
> ```
> During the burst both counts grow; once activity stops, active copies vanish and the dead ones remain, 100% of the family by generation 800: the human pattern of mostly old, inactive copies. Exponential growth needs only 312 generations to reach 10,000 copies.

> [!question] Exercise 5 (L3)
> Explain why the youngest L1 copies are nearly invisible to 150 bp paired reads but not to 10 kb reads, and how you would detect, with short paired reads, an Alu insertion present in a sample but absent from the reference.

> [!success]- Solution
> Young copies are nearly identical and about 6 kb long, so a 150 bp read inside one has many equally good placements and gets very low MAPQ;[^samterms] a 10 kb read covers the whole copy plus unique flanks and maps uniquely. For the Alu: look for clusters of pairs where one mate maps uniquely and the other matches the Alu consensus (or is multi-mapped to Alu copies), from both sides of one site, plus split reads whose clipped part matches the Alu end; the flanks should show a short duplicated target site.

## Mastery checklist

- [ ] 1 Recognized: I can define a transposable element and name DNA transposons, LTR retrotransposons, LINEs and SINEs.
- [ ] 2 Understood: I can explain cut-and-paste versus copy-and-paste, target-site duplications, autonomy, and why TEs fill eukaryotic genomes.
- [ ] 3 Practiced: I can find TIRs and TSDs, age copies with a Jukes-Cantor correction and model copy dynamics in Python.
- [ ] 4 Applied: I inspected the repeat annotation of a real reference region ([[Repeat Masking]]) and the MAPQ of reads falling in young elements.
- [ ] 5 Explained: I can teach how TEs shape genome size, mapping, assembly and structural variation, and the limits of dating copies by divergence.

## References

[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of transpositional recombination: the major families of transposable elements, transposase, target-site duplications, retroviral-like and nonretroviral retrotransposons, L1 and Alu, processed pseudogenes as reverse-transcribed mRNA copies.
[^lodish]: [[Molecular Cell Biology (Lodish)]], 4th ed. (2000), treatment of mobile DNA elements (LINEs and SINEs).
[^griffiths]: [[An Introduction to Genetic Analysis (Griffiths)]], 7th ed. (2000), treatment of transposable genetic elements (Ac and Ds in maize, bacterial insertion sequences and transposons).
[^nobel]: [[NobelPrize.org]], Nobel Prize in Physiology or Medicine 1983 (Barbara McClintock, "for her discovery of mobile genetic elements"), prize summary, press release and laureate page.
[^lander]: [[Lander 2001 - Initial Sequencing and Analysis of the Human Genome]], *Nature* 409:860-921, analysis of transposon-derived repeats.
[^schnable]: [[Schnable 2009 - The B73 Maize Genome]], *Science* 326:1112-1115.
[^elliott]: [[Elliott 2015 - The C-Value Enigma and the Evolution of Eukaryotic Genome Content]], *Philosophical Transactions of the Royal Society B*, abstract.
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], *Science* 376:44-53.
[^buffalo]: [[Bioinformatics Data Skills (Buffalo)]], treatment of FASTA files (soft-masked repeats).
[^samterms]: [[GA4GH hts-specs]], `SAMv1`, §1.2 "Terminologies and Concepts": multiple alignments and the MAPQ of non-primary mappings.
[^yang]: [[Molecular Evolution (Yang)]], models of nucleotide substitution (Jukes-Cantor distance).
