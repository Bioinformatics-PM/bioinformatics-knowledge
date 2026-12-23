---
aliases:
  - Sequence Variant
  - Variant
  - DNA Variant
  - MNV
  - Multi-Nucleotide Variant
  - Variant génétique
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Mutation]]"
  - "[[Reference Genome]]"
  - "[[Genomic Coordinate System]]"
  - "[[Allele]]"
related:
  - "[[Single Nucleotide Polymorphism]]"
  - "[[Indel]]"
  - "[[Structural Variant]]"
  - "[[VCF Format]]"
  - "[[Variant Normalization]]"
  - "[[Variant Calling]]"
  - "[[Variant Annotation]]"
  - "[[Variant Nomenclature]]"
  - "[[Haplotype]]"
  - "[[Haplotype Phasing]]"
  - "[[Genotype]]"
  - "[[Value Object]]"
projects:
  - "[[03-genome-diff]]"
  - "[[06-mutation-lab]]"
  - "[[10-genomic-pipeline]]"
  - "[[bio-core]]"
sources:
  - "[[GA4GH hts-specs]]"
  - "[[den Dunnen 2016 - HGVS Recommendations for the Description of Sequence Variants]]"
  - "[[Holmes 2020 - SPDI - Data Model for Variants and Applications at NCBI]]"
  - "[[Wang 2020 - Landscape of Multi-Nucleotide Variants in 125,748 Human Exomes and 15,708 Genomes]]"
  - "[[Auton 2015 - A Global Reference for Human Genetic Variation]]"
  - "[[Mahmoud 2019 - Structural Variant Calling - The Long and the Short of It]]"
  - "[[Chaisson 2019 - Multi-Platform Discovery of Haplotype-Resolved Structural Variation in Human Genomes]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
  - "[[Tan 2015 - Unified Representation of Genetic Variants]]"
  - "[[Richards 2015 - Standards and Guidelines for the Interpretation of Sequence Variants]]"
---

# Genetic Variant

> [!abstract]
> A genetic variant is a difference between a sequence and a reference, written as a position on a named reference plus the reference and alternate alleles; SNVs, MNVs, insertions, deletions, delins and structural variants are its size classes.

## Definition

A **genetic variant** is a difference between an observed sequence and a reference sequence, described by four values: the reference sequence (a contig of a named assembly), a position on it, the **reference allele** (the bases the reference has there) and the **alternate allele** (what replaces them). This is the content of a VCF record's CHROM, POS, REF and ALT fields; VCF requires REF to match the reference at POS.[^fixed] Where a [[Mutation]] is an event (a heritable change that happened in a lineage), a variant is an observed difference: REF only means "what the reference has", not "ancestral" or "normal".

## Why it matters

- **It is the unit of genomic data.** Call sets, population databases and clinical reports are lists of variants. The 1000 Genomes Project catalogued 84.7 million SNPs, 3.6 million indels and 60,000 structural variants in 2,504 people, and a typical genome differs from the reference at 4.1 to 5.0 million sites.[^auton] Clinical laboratories classify each variant on a five-tier scale from pathogenic to benign.[^richards]
- **Representation decides comparisons.** The same change can be written in several ways; inconsistent representations make call sets disagree on paper even when they agree in biology ([[Variant Normalization]]).[^tan]
- **Annotation needs the right unit.** Two changes in one codon on the same chromosome copy can give a different amino acid than each change alone, so annotating them one by one can be wrong.[^wang]
- **Projects.** [[03-genome-diff]] produces variants by comparing two sequences; [[06-mutation-lab]] and [[10-genomic-pipeline]] annotate them; [[bio-core]] stores them as values ([[Value Object]]).

## Core (L2)

### Classes by size and shape

Remove the bases REF and ALT share at their ends, then classify by what is left.

| Class | Trimmed REF / ALT | Example (VCF style) | Note |
|---|---|---|---|
| SNV | 1 / 1 base | `G` → `A` | [[Single Nucleotide Polymorphism]] when common |
| MNV | equal lengths, ≥ 2 bases | `TC` → `GA` | Nearby changes on the same haplotype[^wang] |
| Insertion | 0 / ≥ 1 | `A` → `AA` | [[Indel]]; VCF keeps a padding base |
| Deletion | ≥ 1 / 0 | `ATG` → `A` | [[Indel]] |
| Delins (complex) | different nonzero lengths | `CCT` → `AG` | One event or several; ambiguous |
| Structural variant | ≥ 50 bp, or a symbolic allele | `C` → `<DEL>` | [[Structural Variant]][^mahmoud] |

Structural variants are usually written with **symbolic alleles** (`<DEL>`, `<INS>`, `<DUP>`, `<INV>`, `<CNV>`) or breakend notation rather than sequence.[^alt] The size threshold of 50 bp is a convention of the field.[^mahmoud] Small classes dominate counts, but large ones dominate affected bases: long-read, haplotype-resolved studies found about 818,000 indels and 27,600 SVs per genome, about seven times more SVs than standard short-read studies.[^chaisson]

### Site, allele, genotype, haplotype

- A **site** is a position; it can carry several alternate alleles (a **multiallelic** site, ALT `T,CA`).[^fixed]
- A **genotype** says which alleles one sample carries at a site (`0/1`, `1/2`); for a diploid with $k$ alternate alleles there are $(k+1)(k+2)/2$ possible genotypes, in a fixed VCF order.[^gt]
- A **haplotype** is the set of alleles on one chromosome copy; VCF marks phased genotypes with `|` and groups them with a phase set (`PS`).[^gt] Phase is what separates an MNV (changes in *cis*) from two unrelated SNVs (in *trans*) ([[Haplotype]], [[Haplotype Phasing]]).[^wang]

### Three notations for one change

| | VCF | HGVS genomic | SPDI |
|---|---|---|---|
| Purpose | Files of call sets | Human-readable, clinical | Data model, database identifiers |
| Coordinates | 1-based, the base before an indel kept as padding[^repr] | 1-based, no padding | Boundaries between bases; an insertion deletes zero bases[^spdi] |
| Shifting rule | Left alignment by normalizing tools[^tan] | Most 3' position (3' rule)[^hgvs] | Ambiguity resolved by NCBI's normalization (VOCA)[^spdi] |
| Deletion of `TG` in a `TGTG...` run (toy below) | `chrT 11 ATG A` | `g.18_19del` | `(chrT, 11, TG, "")` before normalization |

HGVS names five DNA-level types: substitution (`>`, a single base only), deletion (`del`), duplication (`dup`, an insertion copying the adjacent sequence), insertion (`ins`) and deletion-insertion (`delins`), so an MNV is a `delins`.[^hgvs] The variant itself is the same in all three columns; converting between them is the job of [[Variant Nomenclature]] tools.

## Advanced (L3)

### Representation is not unique

Inside a repeat, a deletion or insertion can be placed at several positions with the same result ([[Indel#One indel, several positions]]); across notations, VCF tools shift left and HGVS shifts right.[^tan][^hgvs] Complex events add another degree of freedom: a caller can report `CCT → AG` as one delins, or as two SNVs plus a deletion. Two call sets of the same genome can therefore disagree record by record while describing the same haplotypes, the problem that [[Variant Normalization]] solves for single records and haplotype-aware comparison solves in general.[^tan]

### MNVs and phase

Wang and colleagues studied MNVs in gnomAD (125,748 exomes and 15,708 genomes), using phased pairs of SNVs within 2 bp, and showed that an MNV in one codon can have a combined effect on the protein that differs from the effects of its component SNVs.[^wang] Annotating variants one at a time misses this; pipelines that annotate consequence must look at phased neighbouring variants (Exercise 4).

### A variant needs its reference

Coordinates only mean something with the assembly version: the T2T-CHM13 assembly added sequence and corrected errors of the previous human reference,[^nurk] so the same base has different coordinates, and sometimes different REF alleles, in different builds. VCF records the assembly and contig lengths in its header (`##reference`, `##contig`).[^contig]

## Mathematical representation

Let $S$ be a reference contig of length $n$ (0-based indices). A variant is $v = (p, R, A)$ with $S[p, p + |R|) = R$. Its **alternate haplotype** is

$$h(S, v) = S[0, p) \cdot A \cdot S[p + |R|, n).$$

> [!tip] In plain words
> Cut the reference letters out at the position of the variant and put the alternate ones in their place; everything before and after stays the same. In ACGT, replacing the C by TT gives ATTGT.

Two records describe **the same change** when they produce the same haplotype: $v \sim v' \iff h(S, v) = h(S, v')$. This is an equivalence relation, and choosing one representative per class is normalization ([[Variant Normalization]], [[Value Object]]).

**Class function.** Strip the longest common suffix, then the longest common prefix, of $R$ and $A$, giving lengths $(r, a)$: SNV if $r = a = 1$, MNV if $r = a \ge 2$, insertion if $r = 0$, deletion if $a = 0$, delins otherwise; structural if $\max(r, a) \ge 50$.[^mahmoud]

**Genotypes at a site.** With $k$ alternate alleles and ploidy $P$, the number of unordered genotypes is $\binom{k + P}{P}$, so $(k+1)(k+2)/2$ for a diploid.[^gt]

**Close pairs by chance.** If $N$ variant sites were scattered uniformly over a genome of size $G$, the expected number of pairs at distance $\le d$ is about $N \cdot (d N / G) = d N^2 / G$. Phase then decides which pairs are MNVs (Exercise 5).

## Computational representation

The code classifies VCF-style records on an invented 31 bp reference and writes each in SPDI-style (trimmed, not normalized) and HGVS genomic notation, with the 3' shift and `dup` detection.

```python
REF = "ATGGCTTCAGATGTGTGTGCTGACCTGAAAC"      # invented 31 bp reference "chrT", 1-based in VCF

def apply(ref, pos, r, a):
    """ALT haplotype of a VCF-style record (1-based pos, REF checked)."""
    assert ref[pos - 1:pos - 1 + len(r)] == r, "REF does not match the reference"
    return ref[:pos - 1] + a + ref[pos - 1 + len(r):]

def trim(pos, r, a):
    """Remove shared last, then shared first bases (alleles may become empty)."""
    while r and a and r[-1] == a[-1]:
        r, a = r[:-1], a[:-1]
    while r and a and r[0] == a[0]:
        r, a, pos = r[1:], a[1:], pos + 1
    return pos, r, a

def classify(r, a, sv_min=50):
    if a.startswith("<") or "[" in a or "]" in a:
        return "structural (symbolic allele)"
    _, r, a = trim(1, r, a)
    if max(len(r), len(a)) >= sv_min:
        return "structural (sequence-resolved)"
    if len(r) == len(a):
        return "SNV" if len(r) == 1 else "MNV"
    if not r:
        return "insertion"
    if not a:
        return "deletion"
    return "complex (delins)"

def to_spdi(seqid, pos, r, a):
    """(sequence, interbase position counted from 0, deleted, inserted)."""
    p, r, a = trim(pos, r, a)
    return (seqid, p - 1, r, a)

def to_hgvs_g(ref, pos, r, a):
    """Genomic HGVS-style description, indels shifted to their most 3' position."""
    p, r, a = trim(pos, r, a)
    s = p - 1                                         # 0-based start of the changed region
    if len(r) == len(a) == 1:
        return f"g.{p}{r}>{a}"
    if r and not a:                                   # deletion: slide right while possible
        while s + len(r) < len(ref) and ref[s] == ref[s + len(r)]:
            s += 1
        r = ref[s:s + len(r)]
        return f"g.{s + 1}del" if len(r) == 1 else f"g.{s + 1}_{s + len(r)}del"
    if a and not r:                                   # insertion at boundary s
        while s < len(ref) and ref[s] == a[0]:
            a, s = a[1:] + a[0], s + 1
        if ref[s - len(a):s] == a:                    # copy of the preceding bases
            return f"g.{s - len(a) + 1}dup" if len(a) == 1 else f"g.{s - len(a) + 1}_{s}dup"
        return f"g.{s}_{s + 1}ins{a}"
    return f"g.{p}_{p + len(r) - 1}delins{a}"

RECORDS = [(4, "G", "A"), (7, "TC", "GA"), (11, "ATG", "A"), (28, "A", "AA"),
           (24, "CCT", "AG"), (5, "C", "<DEL>")]          # invented VCF records on REF
for pos, r, a in RECORDS:
    kind = classify(r, a)
    if kind.startswith("structural (symbolic"):
        print(pos, r, a, "|", kind)
        continue
    print(pos, r, a, "|", kind, "|", to_spdi("chrT", pos, r, a), "|", to_hgvs_g(REF, pos, r, a),
          "|", apply(REF, pos, r, a))
```

Output:

```text
4 G A | SNV | ('chrT', 3, 'G', 'A') | g.4G>A | ATGACTTCAGATGTGTGTGCTGACCTGAAAC
7 TC GA | MNV | ('chrT', 6, 'TC', 'GA') | g.7_8delinsGA | ATGGCTGAAGATGTGTGTGCTGACCTGAAAC
11 ATG A | deletion | ('chrT', 11, 'TG', '') | g.18_19del | ATGGCTTCAGATGTGTGCTGACCTGAAAC
28 A AA | insertion | ('chrT', 27, '', 'A') | g.30dup | ATGGCTTCAGATGTGTGTGCTGACCTGAAAAC
24 CCT AG | complex (delins) | ('chrT', 23, 'CCT', 'AG') | g.24_26delinsAG | ATGGCTTCAGATGTGTGTGCTGAAGGAAAC
5 C <DEL> | structural (symbolic allele)
```

A production model would make the record an immutable, validated value that normalizes itself on construction ([[Value Object]]); symbolic alleles cannot be applied to the reference from the ALT field alone, since their sequence is not spelled out.[^alt]

## Worked example

> [!example] One deletion, three descriptions
> The toy reference has a `TG` repeat at positions 12-19 (`A TG TG TG TG C`, positions 11-20).
> 1. **VCF.** The record `chrT 11 . ATG A` deletes `TG` at 12-13; the padding base `A` at 11 is required because ALT cannot be empty.[^repr]
> 2. **HGVS.** Deleting any `TG` unit of the run gives the same sequence, `...GATGTGTGCTG...`; the 3' rule picks the last copy, 18-19, hence `g.18_19del`.[^hgvs]
> 3. **SPDI.** Trimmed, the change deletes `TG` at the boundary 11 (between the 11th and 12th bases) and inserts nothing: `(chrT, 11, TG, "")`. The deleted string is placed at the left here; NCBI's normalization rewrites such ambiguous tuples into a contextual allele.[^spdi]
> 4. **Check.** All three produce the same haplotype, the definition of "same variant" in the Mathematical representation; the `dup` line shows the insertion side of the same rule: one extra `A` in `AAA` is `g.30dup`, not `g.28_29insA`.[^hgvs]

## Common misconceptions

> [!warning] "Variant and mutation mean the same thing"
> A mutation is an event in a lineage ([[Mutation]]); a variant is a difference from a reference. The REF allele is the reference's base, which can be the rarer or the derived allele.[^fixed]

> [!warning] "A variant is identified by its position"
> One site can carry several alleles, and one change inside a repeat can be written at several positions and in several notations.[^fixed][^tan] Identity is the resulting haplotype, on a named reference.

> [!warning] "Two adjacent SNVs in a sample form an MNV"
> Only if they are on the same haplotype. In *trans*, each copy carries one change, and the combined codon of an MNV does not exist in the sample.[^wang]

> [!warning] "Structural variants are written like long indels"
> They often are not: VCF uses symbolic alleles and breakends whose sequence is not spelled out, and SV and small-variant call sets are usually built and compared with different tools.[^alt][^mahmoud]

## Exercises

> [!question] Exercise 1 (L2)
> Classify each VCF-style allele pair: (a) `A`/`G`; (b) `AT`/`A`; (c) `A`/`ATTT`; (d) `ACG`/`TCA`; (e) `G`/`<INV>`; (f) REF `C`, ALT `T,CA`.

> [!success]- Solution
> (a) SNV. (b) Deletion of `T`. (c) Insertion of `TTT`. (d) MNV: no shared first or last base, three equal-length changes; in HGVS a `delins`.[^hgvs] (e) Structural variant (inversion) with a symbolic allele.[^alt] (f) A multiallelic site: an SNV (`C>T`) and an insertion of `A`, two alleles in one record.[^fixed]

> [!question] Exercise 2 (L2, Python)
> On the toy reference, a sample has one extra `TG` unit. Write it as a VCF record anchored at position 11, then in SPDI-style and HGVS notation. Show that the record anchored at 19 (`G` → `GTG`) is the same variant. Finally describe an insertion of `AT` after position 20.

> [!success]- Solution
> ```python
> print(classify("A", "ATG"), to_spdi("chrT", 11, "A", "ATG"), to_hgvs_g(REF, 11, "A", "ATG"))
> print(apply(REF, 11, "A", "ATG") == apply(REF, 19, "G", "GTG"))
> print(to_hgvs_g(REF, 20, "C", "CAT"), to_spdi("chrT", 20, "C", "CAT"))
> # insertion ('chrT', 11, '', 'TG') g.18_19dup
> # True
> # g.20_21insAT ('chrT', 20, '', 'AT')
> ```
> The extra unit copies the last `TG` of the run, so HGVS calls it a duplication at its most 3' position.[^hgvs] `AT` copies nothing adjacent, so it is a plain insertion between 20 and 21.

> [!question] Exercise 3 (L2)
> A diploid sample is genotyped at a site with REF `C` and ALT `T,CA`. List all possible genotypes in VCF order and give their number.

> [!success]- Solution
> $k = 2$ alternate alleles, so $(2+1)(2+2)/2 = 6$ genotypes, in the VCF order `0/0`, `0/1`, `1/1`, `0/2`, `1/2`, `2/2`.[^gt] `1/2` carries the SNV on one copy and the insertion on the other.

> [!question] Exercise 4 (L3, Python)
> A coding sequence `ATGAAACCC` (invented) has two variants in its second codon: `A>G` at position 4 and `A>T` at position 6. Give the amino acid of codon 2 on the reference, with each variant alone, and with both in *cis*. What does a sample with the two variants in *trans* make?

> [!success]- Solution
> ```python
> BASES = "TCAG"
> STD = "FFLLSSSSYY**CC*WLLLLPPPPHHQQRRRRIIIMTTTTNNKKSSRRVVVVAAAADDEEGGGG"
> CODE = {a + b + c: STD[16 * i + 4 * j + k] for i, a in enumerate(BASES)
>         for j, b in enumerate(BASES) for k, c in enumerate(BASES)}
> cds = "ATGAAACCC"
> def mutate(seq, changes):
>     s = list(seq)
>     for p, base in changes:
>         s[p - 1] = base
>     return "".join(s)
> v1, v2 = (4, "G"), (6, "T")
> for name, hap in [("ref", cds), ("v1 only", mutate(cds, [v1])), ("v2 only", mutate(cds, [v2])),
>                   ("cis", mutate(cds, [v1, v2]))]:
>     print(name, hap[3:6], CODE[hap[3:6]])
> # ref AAA K
> # v1 only GAA E
> # v2 only AAT N
> # cis GAT D
> ```
> Annotated separately, the variants are Lys→Glu and Lys→Asn; in *cis* the protein carries Asp, which neither annotation reports ([[Genetic Code]]).[^wang] In *trans*, one copy makes Glu and the other Asn, and no Asp exists: phase changes the biology.

> [!question] Exercise 5 (L3, Python)
> Take $N = 4.5$ million variant sites per genome (within the 1000 Genomes range)[^auton] and $G = 3.055$ Gbp.[^nurk] How many pairs of sites within 2 bp would a uniform scattering produce? What does this imply for annotation pipelines?

> [!success]- Solution
> ```python
> N, G = 4.5e6, 3.055e9
> print(round(2 * N * N / G))
> # 13257
> ```
> About 13,000 close pairs per genome even under a uniform model that ignores any mechanism creating both changes at once. Those in *cis* inside a codon are MNVs whose consequence differs from their parts, so an annotation pipeline must merge phased neighbours before predicting consequences.[^wang]

## Mastery checklist

- [ ] 1 Recognized: I can define a variant as (reference, position, REF, ALT) and name its size classes.
- [ ] 2 Understood: I can explain site, allele, genotype and haplotype, and why phase separates an MNV from two SNVs.
- [ ] 3 Practiced: I can classify records and convert them between VCF, HGVS genomic and SPDI-style notation in Python, with the 3' rule and `dup` detection.
- [ ] 4 Applied: I produced the variants between two real sequences in [[03-genome-diff]] and annotated them, including MNVs, in [[06-mutation-lab]].
- [ ] 5 Explained: I can teach why one change has many representations, why a variant needs its reference build, and why annotating SNVs one by one can mislead.

## References

[^fixed]: [[GA4GH hts-specs]], `VCFv4.5`, §1.6.1 "Fixed fields" (CHROM, POS, REF, ALT; REF must match the reference; multiple ALT alleles).
[^gt]: [[GA4GH hts-specs]], `VCFv4.5`, §1.6.2 "Genotype fields": GT, phased and unphased separators, PS, "Genotype Ordering".
[^alt]: [[GA4GH hts-specs]], `VCFv4.5`, §1.4.5 "Alternative allele field format" (symbolic structural variant alleles) and the sections on structural variants and breakends.
[^contig]: [[GA4GH hts-specs]], `VCFv4.5`, §1.1 "An example" (`##reference` line) and §1.4.7 "Contig field format".
[^repr]: [[GA4GH hts-specs]], `VCFv4.5`, "Representing variation in VCF records": padding base of indels.
[^hgvs]: [[den Dunnen 2016 - HGVS Recommendations for the Description of Sequence Variants]], DNA-level variant types (`>`, `del`, `dup`, `ins`, `delins`) and the 3' rule.
[^spdi]: [[Holmes 2020 - SPDI - Data Model for Variants and Applications at NCBI]], *Bioinformatics* 36(6):1902-1907: the four attributes, boundary positions, zero-length deletions, contextual allele from VOCA.
[^wang]: [[Wang 2020 - Landscape of Multi-Nucleotide Variants in 125,748 Human Exomes and 15,708 Genomes]], *Nature Communications* 11:2539: MNV definition, gnomAD cohort, phased SNV pairs within 2 bp, combined consequences.
[^auton]: [[Auton 2015 - A Global Reference for Human Genetic Variation]], *Nature* 526:68-74: 84.7 million SNPs, 3.6 million indels, 60,000 structural variants in 2,504 individuals; 4.1 to 5.0 million variant sites per genome.
[^mahmoud]: [[Mahmoud 2019 - Structural Variant Calling - The Long and the Short of It]], *Genome Biology* 20:246: SVs as alterations of at least 50 bp; SV calling methods.
[^chaisson]: [[Chaisson 2019 - Multi-Platform Discovery of Haplotype-Resolved Structural Variation in Human Genomes]], *Nature Communications* 10, abstract: 818,054 indels and 27,622 SVs per genome, about sevenfold more SVs than standard short-read studies.
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], *Science* 376:44-53: 3.055 Gbp T2T-CHM13 sequence, corrections to the previous reference.
[^tan]: [[Tan 2015 - Unified Representation of Genetic Variants]], *Bioinformatics* 31(13):2202-2204: inconsistent representations of the same variant and their effect on call-set comparison; left-aligned, parsimonious, normalized entries.
[^richards]: [[Richards 2015 - Standards and Guidelines for the Interpretation of Sequence Variants]], *Genetics in Medicine* 17(5):405-424: five-tier terminology for variants in Mendelian disease genes.
