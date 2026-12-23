---
aliases:
  - Haplotypes
  - Haplotype Phase
  - Linkage Phase
  - Phase
  - Cis and Trans
  - Compound Heterozygote
  - Haplotype (génétique)
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Genotype]]"
  - "[[Allele]]"
  - "[[Chromosome]]"
  - "[[Genetic Recombination]]"
  - "[[Genetic Linkage]]"
  - "[[Single Nucleotide Polymorphism]]"
related:
  - "[[Haplotype Phasing]]"
  - "[[Linkage Disequilibrium]]"
  - "[[Genotype Imputation]]"
  - "[[Identity by Descent]]"
  - "[[VCF Format]]"
  - "[[Pedigree Analysis]]"
  - "[[Trio Analysis]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Expectation-Maximization Algorithm]]"
  - "[[Hidden Markov Model]]"
  - "[[Long-Read Sequencing]]"
projects: []
sources:
  - "[[An Introduction to Genetic Analysis (Griffiths)]]"
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Browning 2011 - Haplotype Phasing - Existing Methods and New Developments]]"
  - "[[Auton 2015 - A Global Reference for Human Genetic Variation]]"
  - "[[GA4GH hts-specs]]"
  - "[[Richards 2015 - Standards and Guidelines for the Interpretation of Sequence Variants]]"
  - "[[Visscher 2017 - 10 Years of GWAS Discovery]]"
  - "[[Jónsson 2017 - Parental Influence on Human Germline De Novo Mutations in 1,548 Trios from Iceland]]"
---

# Haplotype

> [!abstract]
> A haplotype is the string of alleles written along one chromosome copy; a genotype only says which alleles a person has at each site, not which ones sit together on the same copy.

## Definition

A **haplotype** is the combination of alleles at several loci carried on one chromosome (one homolog), and transmitted together unless recombination separates them.[^griffiths][^hartl] A diploid individual has two haplotypes for each autosomal region, one from each parent. The **phase** of a multiply heterozygous individual says which alleles share a homolog: alleles on the same homolog are in **cis** (coupling), alleles on different homologs in **trans** (repulsion).[^griffiths] Determining phase from data is **haplotype phasing**.[^browning]

## Why it matters

- **Unphased data are the default.** Array genotypes and short-read calls give, at each site, two alleles without saying which homolog carries which; the VCF marks this with `/`, phased genotypes with `|`, and groups phased records into blocks with the `PS` field ([[VCF Format]]).[^gt]
- **Cis or trans decides disease.** For a recessive disorder, two damaging variants in one gene in trans leave no intact copy; in cis, the other homolog is intact. Whether a variant is in trans with a pathogenic variant is part of the allelic evidence used to classify variants ([[Genetic Disease]]).[^richards]
- **Reference panels.** The 1000 Genomes Project phased its 88 million variants onto haplotypes,[^auton] and association studies impute untyped variants into millions of samples from such sequenced panels ([[Genotype Imputation]], [[Genome-Wide Association Study]]).[^visscher]
- **Linkage disequilibrium is defined on haplotypes**: $D = p_{AB} - p_A p_B$ needs the haplotype frequency $p_{AB}$ ([[Linkage Disequilibrium]]).[^hartl]

## Core (L2)

### What a genotype hides

At one locus the genotype `A/a` is complete. At two heterozygous loci, `A/a ; B/b` is compatible with two configurations, $AB / ab$ (coupling) and $Ab / aB$ (repulsion), which produce different gametes and, for linked loci, different offspring ([[Genetic Recombination]]).[^griffiths] Each additional heterozygous site doubles the possibilities: $k$ heterozygous sites give $2^{k-1}$ haplotype pairs. Homozygous sites add no ambiguity.

![[haplotype-phase-ambiguity.svg]]

### Haplotypes are inherited in blocks

A gamete carries one haplotype per chromosome, a mosaic of the two parental haplotypes switched at the crossovers of that meiosis.[^griffiths] Crossovers are few per chromosome in each meiosis, so long stretches pass intact from parent to child ([[Genetic Recombination]] shows the computation on a phased mother-child pair). Over many generations, recombination breaks ancestral haplotypes into shorter shared segments, which is why nearby alleles stay associated in a population ([[Linkage Disequilibrium]]).[^hartl]

### Three ways to recover phase

1. **Family (trio) phasing.** A child's alleles must come one from each parent: where a parent is homozygous, the child's allele from that parent is known. Only sites where mother, father and child are all heterozygous stay ambiguous ([[Trio Analysis]], [[Pedigree Analysis]]).
2. **Physical (read-based) phasing.** A sequencing read or read pair covering two heterozygous sites shows which alleles lie on the same molecule; long reads phase over long distances ([[Long-Read Sequencing]]).
3. **Statistical (population) phasing.** Unrelated people share haplotype segments inherited from common ancestors; methods that model this sharing infer the most likely haplotype pairs, and long shared segments (identity by descent) are especially informative.[^browning]

These approaches differ in cost, in the data they need and in accuracy, and are combined in practice ([[Haplotype Phasing]]).[^browning]

## Advanced (L3)

### Haplotype frequencies from unphased genotypes

For two biallelic loci, only the double heterozygote $AaBb$ is ambiguous. If haplotype frequencies were known, the probability that a double heterozygote is in coupling would be

$$w = \frac{p_{AB}\, p_{ab}}{p_{AB}\, p_{ab} + p_{Ab}\, p_{aB}}$$

(both haplotype pairs have the factor 2 under random union of gametes, which cancels). Frequencies are not known, so they are estimated iteratively with the [[Expectation-Maximization Algorithm]]: split each double heterozygote between the two configurations in proportions $w$ and $1 - w$ (E-step), recount haplotypes (M-step), repeat. When the loci are in strong linkage disequilibrium, $w$ is close to 0 or 1 and population data phase the double heterozygote confidently; near linkage equilibrium, $w \approx 1/2$ and they cannot (Exercise 4).

> [!tip] In plain words
> Two pairings give the same double heterozygote: AB with ab, or Ab with aB. Multiply the two frequencies within each pairing, then take the first product as a share of both. Products of 0.15 and 0.05 give 75 %.

### Measuring phasing accuracy

A useful error count is the number of **switches**: the positions where an inferred haplotype must jump to the other homolog to follow the truth. Long-range errors matter for compound heterozygosity calls; a few switches over a chromosome matter little for imputation, which works on local segments.

### Parent of origin

Phasing a child's new mutation onto the haplotype it shares with one parent tells which parent transmitted it. In 1,548 Icelandic trios, de novo mutations were assigned to a parent by read pairs reaching nearby phased variants, among other methods,[^jonsson] which is how paternal and maternal age effects are separated ([[Mutation Rate]]).

## Frontier (M1)

Statistical phasing and imputation share one model: a person's haplotype is treated as a mosaic of haplotypes in a reference panel, copied segment by segment, with switches between template haplotypes at rates set by the recombination map. Written this way, the template being copied is a hidden state along the chromosome and phasing is inference in a [[Hidden Markov Model]], the same structure as dense linkage maps ([[Genetic Linkage]]). Identity-by-descent segments are the long-copying limit of this model, which is why they help phasing.[^browning] Scaling these methods to biobanks of hundreds of thousands of genomes, and combining them with read-based phasing from long reads, is the current engineering problem ([[Haplotype Phasing]]).

## Mathematical representation

Let $m$ biallelic sites have alleles coded 0 and 1. A haplotype is $h \in \{0, 1\}^m$; a diploid individual carries an unordered pair $\{h, h'\}$ and its unphased genotype is $g = h + h' \in \{0, 1, 2\}^m$ (allele counts, [[Genotype]]).

- **Compatibility.** $\{h, h'\}$ explains $g$ iff $h_j + h'_j = g_j$ for all $j$. With $k = |\{j : g_j = 1\}|$ heterozygous sites, the number of compatible unordered pairs is $2^{k-1}$ for $k \ge 1$ (each heterozygous site can be flipped, and swapping $h$ and $h'$ gives the same pair).
- **Population likelihood.** With haplotype frequencies $\pi_h$ and random union of gametes, $P(g) = \sum_{\{h, h'\} \text{ compatible}} c_{h h'}\, \pi_h \pi_{h'}$, with $c = 2$ if $h \ne h'$ and 1 otherwise. EM maximizes $\prod_i P(g_i)$ over $\pi$.
- **Trio constraint.** If the child's transmitted maternal haplotype is $h^{(m)}$ and paternal $h^{(f)}$, then $h^{(m)}_j \in$ mother's alleles at $j$ and $h^{(f)}_j \in$ father's alleles at $j$ for every site.

## Computational representation

Enumerate the haplotype pairs of a genotype, phase a child from its parents, and estimate two-locus haplotype frequencies by EM. Standard library only; all data are invented.

```python
from itertools import product


def haplotype_pairs(genotype: list[tuple[str, str]]) -> list[tuple[str, str]]:
    """All unordered haplotype pairs consistent with an unphased multi-site genotype."""
    pairs = set()
    for flips in product((False, True), repeat=len(genotype)):
        h1 = "".join(b if f else a for (a, b), f in zip(genotype, flips))
        h2 = "".join(a if f else b for (a, b), f in zip(genotype, flips))
        pairs.add(tuple(sorted((h1, h2))))
    return sorted(pairs)


def phase_by_trio(child, mother, father):
    """Per site, the (maternal, paternal) allele of the child, '?' if both orders fit,
    'ERR' if none does (Mendelian inconsistency)."""
    out = []
    for c, m, f in zip(child, mother, father):
        fits = {(a, b) for a, b in (c, c[::-1]) if a in m and b in f}
        out.append(fits.pop() if len(fits) == 1 else ("?", "?") if fits else ("ERR", "ERR"))
    return out


def em_two_locus(counts: dict[str, int], iterations: int = 50) -> dict[str, float]:
    """Haplotype frequencies (AB, Ab, aB, ab) from unphased two-locus genotype counts.
    Keys are genotypes such as 'AaBb'; only the double heterozygote is ambiguous."""
    freq = dict.fromkeys(("AB", "Ab", "aB", "ab"), 0.25)
    n_chrom = 2 * sum(counts.values())
    for _ in range(iterations):
        hap = dict.fromkeys(freq, 0.0)
        for g, n in counts.items():
            a_alleles, b_alleles = g[:2], g[2:]
            if a_alleles == "Aa" and b_alleles == "Bb":
                cis = freq["AB"] * freq["ab"]
                w = cis / (cis + freq["Ab"] * freq["aB"])          # E-step: P(AB/ab | AaBb)
                for h, x in (("AB", w), ("ab", w), ("Ab", 1 - w), ("aB", 1 - w)):
                    hap[h] += n * x
            else:                                    # at most one heterozygous locus: phase known
                for x, y in zip(a_alleles, b_alleles):
                    hap[x + y] += n
        freq = {h: c / n_chrom for h, c in hap.items()}           # M-step
    return {h: round(f, 3) for h, f in freq.items()}


print(haplotype_pairs([("A", "G"), ("C", "C"), ("G", "T"), ("A", "T")]))

child = [("A", "G"), ("C", "T"), ("G", "T"), ("A", "A"), ("C", "T")]
mother = [("A", "G"), ("C", "C"), ("G", "T"), ("A", "A"), ("T", "T")]
father = [("A", "A"), ("C", "T"), ("G", "T"), ("A", "A"), ("C", "C")]
phased = phase_by_trio(child, mother, father)
print("maternal", "".join(m for m, _ in phased), "paternal", "".join(p for _, p in phased))

counts = {"AABB": 50, "AABb": 20, "AAbb": 2, "AaBB": 20, "AaBb": 64,
          "Aabb": 12, "aaBB": 2, "aaBb": 12, "aabb": 18}           # invented, 200 people
f = em_two_locus(counts)
pA, pB = f["AB"] + f["Ab"], f["AB"] + f["aB"]
print(f, "D =", round(f["AB"] - pA * pB, 3))
```

```text
[('ACGA', 'GCTT'), ('ACGT', 'GCTA'), ('ACTA', 'GCGT'), ('ACTT', 'GCGA')]
maternal GC?AT paternal AT?AC
{'AB': 0.5, 'Ab': 0.1, 'aB': 0.1, 'ab': 0.3} D = 0.14
```

Three heterozygous sites (the second is homozygous) give the predicted $2^2 = 4$ pairs. In the trio, the third site is heterozygous in all three people and stays unphased (`?`). The 64 double heterozygotes in the genotype table were split by EM, which recovers the frequencies used to invent the table and a positive linkage disequilibrium $D = 0.14$.

## Worked example

> [!example] Phasing a child from its parents (invented genotypes, the trio of the code)
>
> | Site | Mother | Father | Child | Child's maternal / paternal allele |
> |---:|---|---|---|---|
> | 1 | A/G | A/A | A/G | father can only give A, so G / A |
> | 2 | C/C | C/T | C/T | mother can only give C, so C / T |
> | 3 | G/T | G/T | G/T | both orders fit: unknown |
> | 4 | A/A | A/A | A/A | A / A |
> | 5 | T/T | C/C | C/T | T / C |
>
> The child's maternal haplotype is `G C ? A T`, its paternal haplotype `A T ? A C`. Site 3 needs another source of phase: a read covering site 3 and a neighbouring phased site, a sibling, or population haplotypes. If the child had been `T/T` at site 5, no order would fit: a Mendelian inconsistency, flagging a genotyping error, a de novo mutation or wrong parentage.

## Common misconceptions

> [!warning] "A haplotype is the same as a genotype at several loci"
> A multi-locus genotype lists unordered allele pairs; a haplotype is one ordered string along one homolog. One genotype with $k$ heterozygous sites corresponds to $2^{k-1}$ haplotype pairs.

> [!warning] "Two heterozygous pathogenic variants in a recessive gene mean the person is affected"
> Only if they are in trans. In cis, one homolog carries both variants and the other is intact: the person is a carrier. Phase must be established, for example by testing the parents.[^richards]

> [!warning] "`0|1` and `1|0` are the same genotype, so the order does not matter"
> At a single site they encode the same alleles. Across sites in the same phase set, the order says which allele is on which homolog: `0|1` then `1|0` means the two ALT alleles are in trans.[^gt]

> [!warning] "Phased data are true haplotypes"
> Statistical phasing is an inference with switch errors, especially between distant sites and for rare variants. Treat long-range phase from population methods with caution when a clinical decision depends on it.

## Exercises

> [!question] Exercise 1 (L2)
> A genotype has alleles A/G, C/T, G/G, A/T, C/G, T/T and A/C at seven sites. How many haplotype pairs are compatible with it? Check with `haplotype_pairs`.

> [!success]- Solution
> Five heterozygous sites (G/G and T/T are homozygous), so $2^{5-1} = 16$ pairs. `len(haplotype_pairs([...]))` returns 16.

> [!question] Exercise 2 (L2)
> In the worked example, which extra data would phase site 3? Explain why trio phasing can never phase a site where mother, father and child are all heterozygous.

> [!success]- Solution
> If both parents are G/T, the child G/T could have received G from the mother and T from the father, or the reverse: both are Mendelian-consistent, so transmission alone cannot decide. A sequencing read spanning site 3 and site 2 or 4 (if heterozygous) would show which allele sits with a phased allele; a sibling, together with the parents' own phase, or population haplotype frequencies could also decide.

> [!question] Exercise 3 (L2)
> A patient with a suspected recessive disorder carries two rare damaging variants in the same gene, reported with phased genotypes in one phase set. Case 1: `0|1` and `1|0`. Case 2: `0|1` and `0|1`. Case 3: `0/1` and `0/1`. Interpret each.

> [!success]- Solution
> Case 1: the ALT alleles are on different homologs (trans): no intact copy, consistent with the disorder (compound heterozygote). Case 2: both ALT alleles on the same homolog (cis): the other homolog is intact, the patient is a carrier of a double-mutant allele. Case 3: unphased, cis and trans are both possible; testing the parents (each should carry one variant if trans) or long reads would resolve it.[^richards]

> [!question] Exercise 4 (L3, Python)
> Using `f` from the code, compute the probability $w$ that a double heterozygote is $AB/ab$. Then run `em_two_locus` on the invented table `{"AABB": 26, "AABb": 35, "AAbb": 12, "AaBB": 35, "AaBb": 46, "Aabb": 15, "aaBB": 12, "aaBb": 15, "aabb": 4}` and compute $w$ again. What do the two results say about phasing from population data?

> [!success]- Solution
> ```python
> w = f["AB"] * f["ab"] / (f["AB"] * f["ab"] + f["Ab"] * f["aB"])
> print(round(w, 3))                     # 0.938
> eq = {"AABB": 26, "AABb": 35, "AAbb": 12, "AaBB": 35, "AaBb": 46,
>       "Aabb": 15, "aaBB": 12, "aaBb": 15, "aabb": 4}
> fe = em_two_locus(eq)
> print(fe, round(fe["AB"] * fe["ab"] / (fe["AB"] * fe["ab"] + fe["Ab"] * fe["aB"]), 3))
> # {'AB': 0.359, 'Ab': 0.246, 'aB': 0.246, 'ab': 0.149} 0.469
> ```
>
> In the first population, $D = 0.14$ and a double heterozygote is in coupling with probability 0.94: population data phase it well. In the second, the frequencies are close to linkage equilibrium ($p_A p_B = 0.605^2 \approx 0.366 \approx p_{AB}$) and $w \approx 0.47$: a coin toss. Statistical phasing works through linkage disequilibrium; where there is none, it needs family or read data.

> [!question] Exercise 5 (L3, Python)
> A double heterozygote A/G at site 1 and C/T at site 2 is sequenced; 14 read pairs cover both sites and show allele pairs `AC` 7 times, `GT` 6 times and `AT` once. Write `read_phase(reads)` returning the supported configuration and the counts for and against it, and interpret the odd read.

> [!success]- Solution
> ```python
> from collections import Counter
>
> def read_phase(reads: list[str]) -> tuple[str, int, int]:
>     """reads: alleles observed at two heterozygous sites (A/G, C/T) on the same fragment."""
>     c = Counter(reads)
>     cis, trans = c["AC"] + c["GT"], c["AT"] + c["GC"]
>     return ("AC/GT" if cis > trans else "AT/GC"), cis, trans
>
> print(read_phase(["AC"] * 7 + ["GT"] * 6 + ["AT"]))   # ('AC/GT', 13, 1)
> ```
>
> The haplotypes are `AC` and `GT`, supported 13 to 1. The single `AT` read is most likely a sequencing error at one of the two sites, or a chimeric fragment; with both configurations supported by real molecules you would suspect a mosaic or a sample mixture instead ([[Somatic Mutation]]).

## Mastery checklist

- [ ] 1 Recognized: I can define haplotype, phase, cis and trans, and read `|` and `/` in a VCF.
- [ ] 2 Understood: I can explain why a genotype with $k$ heterozygous sites has $2^{k-1}$ haplotype pairs and how trios, reads and populations recover phase.
- [ ] 3 Practiced: I can enumerate haplotype pairs, phase a trio and run a two-locus EM in Python.
- [ ] 4 Applied: on a real VCF, I check cis or trans for two variants in one gene using phase sets, parents or reads.
- [ ] 5 Explained: I can teach why statistical phasing depends on linkage disequilibrium, what switch errors are, and how phasing underlies imputation and parent-of-origin analysis.

## References

[^griffiths]: [[An Introduction to Genetic Analysis (Griffiths)]], 7th ed. (2000), chromosome mapping by recombination: crossing over, linkage phase, coupling (cis) and repulsion (trans) arrangements of linked alleles.
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), linkage disequilibrium: gametic (haplotype) frequencies, $D$, and its decay by recombination.
[^browning]: [[Browning 2011 - Haplotype Phasing - Existing Methods and New Developments]], *Nature Reviews Genetics* 12(10):703-714: experimental and computational approaches, statistical methods, choice of strategy, identity by descent.
[^auton]: [[Auton 2015 - A Global Reference for Human Genetic Variation]], *Nature* 526:68-74: over 88 million variants, all phased onto high-quality haplotypes.
[^gt]: [[GA4GH hts-specs]], `VCFv4.5`, §1.6.2 "Genotype fields": GT separators (`/` unphased, `|` phased) and PS (phase set).
[^richards]: [[Richards 2015 - Standards and Guidelines for the Interpretation of Sequence Variants]], *Genetics in Medicine* 17(5):405-424, allelic data (variants in trans with a pathogenic variant in recessive disorders).
[^visscher]: [[Visscher 2017 - 10 Years of GWAS Discovery]], *American Journal of Human Genetics* 101(1):5-22: studies of millions of samples imputed to sequenced reference panels.
[^jonsson]: [[Jónsson 2017 - Parental Influence on Human Germline De Novo Mutations in 1,548 Trios from Iceland]], *Nature* 549:519-522: parental origin of de novo mutations, including read-pair tracing to nearby phased variants.
