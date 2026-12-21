---
aliases:
  - SNP
  - SNPs
  - Single-Nucleotide Polymorphism
  - Single-Nucleotide Variant
  - SNV
  - Polymorphisme nucléotidique simple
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
  - "[[Point Mutation]]"
  - "[[Allele]]"
  - "[[Genotype]]"
  - "[[Mutation]]"
  - "[[Genetic Linkage]]"
related:
  - "[[Allele Frequency]]"
  - "[[Hardy-Weinberg Equilibrium]]"
  - "[[Haplotype]]"
  - "[[Linkage Disequilibrium]]"
  - "[[Genome-Wide Association Study]]"
  - "[[VCF Format]]"
  - "[[Variant Calling]]"
  - "[[Genetic Variant]]"
  - "[[Indel]]"
  - "[[Structural Variant]]"
  - "[[Microarray]]"
  - "[[Watterson Estimator]]"
  - "[[Mutation Rate]]"
projects:
  - "[[03-genome-diff]]"
sources:
  - "[[Brookes 1999 - The Essence of SNPs]]"
  - "[[Auton 2015 - A Global Reference for Human Genetic Variation]]"
  - "[[Kong 2012 - Rate of De Novo Mutations and the Importance of Father's Age to Disease Risk]]"
  - "[[Watterson 1975 - On the Number of Segregating Sites in Genetical Models Without Recombination]]"
  - "[[GA4GH hts-specs]]"
  - "[[Visscher 2017 - 10 Years of GWAS Discovery]]"
  - "[[Nielsen 2011 - Genotype and SNP Calling from Next-Generation Sequencing Data]]"
  - "[[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]]"
  - "[[Homer 2008 - Resolving Individuals Contributing Trace Amounts of DNA to Highly Complex Mixtures]]"
  - "[[Principles of Population Genetics (Hartl)]]"
---

# Single Nucleotide Polymorphism

> [!abstract]
> A SNP is a position in the genome where people commonly carry different bases, for example A on some chromosomes and G on others: the most abundant kind of genetic difference, and the standard marker of human genetics.

## Definition

A **single nucleotide polymorphism** (SNP) is a single-base position at which alternative bases (alleles) coexist in a population, the least abundant allele having a frequency of at least 1 %; below that threshold the variant is called rare.[^brookes] The threshold is a convention. Large catalogues use "SNP" for every single-base variant whatever its frequency,[^auton] so this vault calls any single-base variant an **SNV** (single-nucleotide variant) and keeps "SNP" for the common ones whenever the distinction matters.

## Why it matters

- **Most of a genome's differences.** A typical human genome differs from the reference at 4.1 to 5.0 million sites; the 1000 Genomes Project catalogued 84.7 million SNPs, against 3.6 million short [[Indel|indels]] and 60,000 [[Structural Variant|structural variants]], in 2,504 people.[^auton]
- **Files and identifiers.** Each SNP is a VCF record with one-base REF and ALT; the `ID` column holds identifiers such as dbSNP rs numbers ([[VCF Format]]).[^vcf]
- **Markers for mapping.** Genome-wide association studies test hundreds of thousands to millions of SNPs, genotyped on arrays and imputed from sequenced reference panels ([[Genome-Wide Association Study]]).[^price][^visscher]
- **Calling.** Deciding from sequencing reads whether a site is a SNP, and which genotype each person carries, is a probabilistic problem ([[Variant Calling]]).[^nielsen] [[03-genome-diff]] finds SNPs between two sequences and reports their consequence.

## Core (L2)

### From mutation to polymorphism

A SNP starts as one [[Point Mutation]] in one germ cell. Most new alleles stay rare or disappear; a few drift or are selected to appreciable frequency ([[Allele Frequency]], [[Genetic Drift]]).[^hartl] "Mutation" names the event, "SNP" the population-level result.

Most SNPs are **biallelic**. The germline mutation rate is about $1.2 \times 10^{-8}$ per nucleotide per generation,[^kong] so a second independent mutation at the same site, in the same population history, is rare. Population genetics formalizes this as the **infinite-sites model**: every new mutation hits a new site.[^watterson] Recurrent sites (methylated CpGs, for instance, [[Mutation]]) and multiallelic records do exist and must be handled by code.

```text
position          1000      2200        3100
chromosome 1  ...A.........G...........T...
chromosome 2  ...G.........G...........C...
chromosome 3  ...A.........T...........C...
chromosome 4  ...A.........G...........C...
                 A/G       G/T         T/C        (invented sequences)
```

### Writing a SNP down

| Field | Example | Meaning |
|---|---|---|
| Position | `chr1:1000` | coordinate on a [[Reference Genome]] build |
| REF / ALT | `A` / `G` | reference base, alternate base ([[VCF Format]]) |
| Substitution | A > G | transition or transversion ([[Point Mutation]]) |
| Genotype | `0/1` or 1 | allele pair, or count of ALT alleles 0, 1, 2 ([[Genotype]]) |
| Frequency | AF = 0.35 | frequency of ALT; MAF = min(AF, 1 − AF) ([[Allele Frequency]]) |

The minor allele frequency, not the ALT frequency, decides whether a site is a SNP: REF is the base of the reference genome, which is sometimes the rarer allele ([[Allele Frequency]] explains this trap).

### Why SNPs make good markers

1. **Abundant**: millions per genome, so there is a SNP near any gene.[^auton]
2. **Stable**: low mutation rate per site, so alleles are inherited faithfully over many generations.[^kong]
3. **Cheap to type in parallel**: dense microarrays genotype many SNPs at once, and sequencing finds them all.[^auton]
4. **Mapped**: each has a coordinate, so a signal at a SNP points to a region.

A marker is useful for [[Genetic Linkage|linkage]] only in a parent who is heterozygous, since only then can the two transmitted copies be told apart. Under [[Hardy-Weinberg Equilibrium]] a biallelic SNP with minor allele frequency $p$ is heterozygous with probability $H = 2p(1-p)$, at most 0.5. One SNP is therefore less informative than a marker with many alleles, but SNPs win by number. In association studies, a typed SNP stands in for untyped neighbours carried on the same [[Haplotype|haplotypes]] ([[Linkage Disequilibrium]]).

## Advanced (L3)

### Discovery and ascertainment

A site is seen as polymorphic in a sample of $n$ chromosomes only if both alleles are drawn. Rare SNPs are missed by small discovery panels: a SNP chosen because it was polymorphic in a few people is biased toward common alleles, and toward alleles common in the populations sampled. Marker sets built that way give biased diversity estimates, and allele frequencies that differ between populations can confound association tests (population stratification), which principal components computed from the SNPs themselves can correct.[^price]

### How many SNPs does a sample reveal?

Under the neutral infinite-sites model, the expected number of segregating sites in $n$ sampled sequences is $\theta a_n$, with $a_n = \sum_{i=1}^{n-1} 1/i$; dividing the observed number by $a_n$ estimates $\theta$ ([[Watterson Estimator]]).[^watterson] Since $a_n$ grows like $\ln n$, each new genome adds fewer new SNPs, but the count never stops growing: large samples are dominated by rare variants.

### From reads to SNP calls

A SNP call is an inference: base qualities give, for each candidate genotype, the likelihood of the observed reads, and a prior over genotypes turns them into posterior calls.[^nielsen] Low coverage, mapping errors and paralogous sequence create false SNPs; [[Variant Calling]] and [[Genotype Likelihood]] treat this in detail.

## Frontier (M1)

SNP data identify people. Homer and colleagues showed that an individual's genotypes at many SNPs, compared with the allele frequencies of a DNA mixture and of a reference population, reveal whether that individual contributed to the mixture, even below 0.1 % of it; aggregate allele frequencies of a study can therefore reveal its participants.[^homer] Sharing association summary statistics is therefore a privacy question ([[Genomic Data Privacy]]).

## Mathematical representation

Let a site have alleles $\{A_0, A_1\}$ with population frequencies $1 - f$ and $f$ (ALT). Its minor allele frequency is $p = \min(f, 1 - f)$, and the site is a SNP if $p \ge 0.01$.[^brookes]

- **Heterozygosity** under Hardy-Weinberg: $H = 2p(1 - p)$, maximal at $p = 1/2$. For $k$ alleles with frequencies $p_i$, $H = 1 - \sum_i p_i^2$.
- **Discovery**: in $n$ independently sampled chromosomes, $P(\text{site polymorphic}) = 1 - p^n - (1 - p)^n$.
- **Segregating sites**: $\mathbb{E}[S_n] = \theta\, a_n$, $a_n = \sum_{i=1}^{n-1} 1/i$, where $\theta$ is the population mutation parameter of the region.[^watterson]

## Computational representation

Filter biallelic SNPs from VCF lines, classify each substitution, apply the 1 % rule to the population frequency, and compute heterozygosity; then the discovery probability. Standard library only; the records are invented.

```python
TRANSITIONS = {frozenset("AG"), frozenset("CT")}

# Invented VCF lines; INFO AF = ALT frequency in a large invented reference population
VCF = """\
#CHROM\tPOS\tID\tREF\tALT\tQUAL\tFILTER\tINFO
chr1\t1000\t.\tA\tG\t60\tPASS\tAF=0.35
chr1\t1500\t.\tC\tT\t55\tPASS\tAF=0.004
chr1\t2200\t.\tG\tT\t70\tPASS\tAF=0.12
chr1\t2600\t.\tAT\tA\t40\tPASS\tAF=0.20
chr1\t3100\t.\tT\tC\t80\tPASS\tAF=0.93
chr1\t3900\t.\tC\tA,G\t50\tPASS\tAF=0.05,0.01
chr1\t4400\t.\tG\tC\t45\tPASS\tAF=0.0008
"""


def biallelic_snps(vcf: str):
    """Yield (pos, ref, alt, af) for records with one single-base REF and one single-base ALT."""
    for line in vcf.splitlines():
        if line.startswith("#"):
            continue
        chrom, pos, _id, ref, alt, _q, _f, info = line.split("\t")[:8]
        alts = alt.split(",")
        if len(ref) == 1 and len(alts) == 1 and len(alts[0]) == 1 and alts[0] in "ACGT":
            af = float(dict(kv.split("=") for kv in info.split(";"))["AF"])
            yield int(pos), ref, alts[0], af


def describe(ref: str, alt: str, af: float, threshold: float = 0.01) -> tuple:
    maf = min(af, 1 - af)
    kind = "Ts" if frozenset(ref + alt) in TRANSITIONS else "Tv"
    label = "SNP" if maf >= threshold else "rare SNV"
    return kind, round(maf, 4), label, round(2 * maf * (1 - maf), 3)   # last: HWE heterozygosity


ts = tv = 0
for pos, ref, alt, af in biallelic_snps(VCF):
    kind, maf, label, het = describe(ref, alt, af)
    ts, tv = ts + (kind == "Ts"), tv + (kind == "Tv")
    print(pos, f"{ref}>{alt}", kind, maf, label, het)
print("Ts/Tv =", ts / tv)


def discovery_probability(p: float, n: int) -> float:
    """P(a biallelic site with allele frequency p is polymorphic in n sampled chromosomes)."""
    return 1 - p ** n - (1 - p) ** n


for p in (0.005, 0.05, 0.5):
    print(p, [round(discovery_probability(p, n), 3) for n in (4, 48, 5008)])
```

```text
1000 A>G Ts 0.35 SNP 0.455
1500 C>T Ts 0.004 rare SNV 0.008
2200 G>T Tv 0.12 SNP 0.211
3100 T>C Ts 0.07 SNP 0.13
4400 G>C Tv 0.0008 rare SNV 0.002
Ts/Tv = 1.5
0.005 [0.02, 0.214, 1.0]
0.05 [0.185, 0.915, 1.0]
0.5 [0.875, 1.0, 1.0]
```

The indel at 2600 and the multiallelic record at 3900 are skipped: a real pipeline handles them separately rather than silently. At 3100 the ALT frequency is 0.93, so the SNP's minor allele is the reference base. A panel of 4 chromosomes finds a SNP at 5 % frequency less than one time in five, whereas 5,008 chromosomes (the size of the 1000 Genomes sample, 2 × 2,504) find it with certainty.

## Worked example

> [!example] Is it a SNP, and is it a useful marker? (invented data)
> Among 1,000 unrelated people genotyped at a C/T site: 810 CC, 180 CT, 10 TT.
>
> 1. **Allele counts**: T = 180 + 2 × 10 = 200 of 2,000 chromosomes, so $p_T = 0.10$; MAF = 0.10 ≥ 0.01: a SNP.
> 2. **Substitution**: C ↔ T, a transition.
> 3. **Hardy-Weinberg check**: expected genotypes $1000 \times (0.81, 0.18, 0.01) = (810, 180, 10)$, a perfect fit.
> 4. **Informativeness**: $H = 2 \times 0.1 \times 0.9 = 0.18$: fewer than one parent in five is informative for linkage at this site; a SNP with MAF 0.5 would be informative in half of them.
> 5. **Use**: on an array, this SNP could tag a nearby untyped variant on the same haplotype ([[Linkage Disequilibrium]]).

## Common misconceptions

> [!warning] "SNP and mutation are synonyms"
> A mutation is the event (or a new change in one individual); a SNP is a site where alleles are common in a population. A de novo change in a child is a mutation, not a SNP.

> [!warning] "The ALT allele is the minor allele"
> ALT is defined against the reference genome. Where the reference carries the rarer base, AF of ALT exceeds 0.5, and the MAF is $1 - \mathrm{AF}$.

> [!warning] "A GWAS SNP is the causal variant"
> The associated SNP is often only a marker carried on the same haplotypes as the causal variant; fine-mapping and functional work are needed to find which variant acts ([[Genome-Wide Association Study]]).

> [!warning] "Every SNP in a database is common"
> Catalogues list single-base variants of every frequency under the name SNP.[^auton] Filter on frequency explicitly when "common" matters.

## Exercises

> [!question] Exercise 1 (L2)
> In 500 people, a G/A site shows 494 GG, 6 GA and 0 AA. Is it a SNP under the 1 % convention? And in 50 people with 49 GG and 1 GA?

> [!success]- Solution
> First case: 6 A alleles of 1,000, $p = 0.006 < 0.01$: a rare variant (SNV), not a SNP. Second case: 1 of 100, $p = 0.01$: formally at the threshold, but with one copy observed the estimate is extremely uncertain. The 1 % rule applies to population frequencies, which small samples cannot pin down ([[Allele Frequency]]).

> [!question] Exercise 2 (L2)
> For linkage mapping in families, rank three SNPs with MAF 0.5, 0.2 and 0.05 by the probability that a random parent is informative.

> [!success]- Solution
> $H = 2p(1 - p)$: 0.5, 0.32 and 0.095. The SNP at MAF 0.5 is informative in half the parents, the one at 0.05 in fewer than one in ten. Dense SNP maps compensate for the low $H$ of each marker by combining neighbouring SNPs into [[Haplotype|haplotypes]].

> [!question] Exercise 3 (L2, Python)
> Add to the invented VCF a record `chr1\t5000\t.\tA\tT\t50\tPASS\tAF=0.5`. What does the script print for it, and what is the new Ts/Tv ratio?

> [!success]- Solution
> `5000 A>T Tv 0.5 SNP 0.5`: a transversion at maximal heterozygosity. Ts/Tv becomes 3 / 3 = 1.0. Under a uniform mutation model the ratio would be 0.5 (4 transitions against 8 transversions among the 12 substitutions, [[Mutation]]); values above that reflect the excess of transitions in real mutation.

> [!question] Exercise 4 (L3)
> A SNP array was designed from SNPs discovered by sequencing 24 people (48 chromosomes) of one population. Using `discovery_probability`, compare the chance that the panel found a SNP with frequency 0.005 and one with frequency 0.05. What does this imply for an array used in a different population?

> [!success]- Solution
> 0.214 and 0.915: the panel finds most SNPs at 5 % but only about one in five at 0.5 %. The array is enriched for SNPs common in the discovery population. In another population, SNPs that are common there but rare in the panel population are under-represented, and diversity estimated from the array is biased. Sequencing-based catalogues avoid this discovery step but still depend on sample size.

> [!question] Exercise 5 (L3, Python)
> With an illustrative $\theta = 10^{-3}$ per site, how many segregating sites does a 1 Mb region show, in expectation, in 2, 10, 100 and 5,008 chromosomes? Interpret the growth.

> [!success]- Solution
> ```python
> def watterson_a(n: int) -> float:
>     return sum(1 / i for i in range(1, n))
>
> theta_per_site, length = 1e-3, 1_000_000        # illustrative values, not a measured human theta
> for n in (2, 10, 100, 5008):
>     print(n, round(watterson_a(n), 2), round(theta_per_site * length * watterson_a(n)))
> # 2 1.0 1000
> # 10 2.83 2829
> # 100 5.18 5177
> # 5008 9.1 9096
> ```
>
> Going from 100 to 5,008 chromosomes, a 50-fold larger sample, does not even double the count: $a_n \approx \ln n + 0.58$. The SNPs added by large samples are almost all rare, which is why big cohorts mainly discover rare variants.[^watterson]

## Mastery checklist

- [ ] 1 Recognized: I can define a SNP, state the 1 % convention and distinguish it from a mutation and from an SNV.
- [ ] 2 Understood: I can explain why most SNPs are biallelic and why SNPs make good markers, including heterozygosity $2p(1-p)$.
- [ ] 3 Practiced: I can filter biallelic SNPs from a VCF, compute MAF, Ts/Tv and heterozygosity in Python.
- [ ] 4 Applied: in [[03-genome-diff]] and on a real VCF, I separate SNPs from indels and multiallelic sites and check frequencies against a population catalogue.
- [ ] 5 Explained: I can teach ascertainment bias, the growth of SNP counts with sample size, and why SNP data raise privacy issues.

## References

[^brookes]: [[Brookes 1999 - The Essence of SNPs]], *Gene* 234(2):177-186: definition, with the least abundant allele at 1 % or more.
[^auton]: [[Auton 2015 - A Global Reference for Human Genetic Variation]], *Nature* 526:68-74: 2,504 individuals; 84.7 million SNPs, 3.6 million indels, 60,000 structural variants; 4.1 to 5.0 million variant sites per genome; low-coverage sequencing, exomes and dense microarray genotyping.
[^kong]: [[Kong 2012 - Rate of De Novo Mutations and the Importance of Father's Age to Disease Risk]], *Nature* 488:471-475.
[^watterson]: [[Watterson 1975 - On the Number of Segregating Sites in Genetical Models Without Recombination]], *Theoretical Population Biology* 7(2):256-276: infinite-sites model and the moments of the number of segregating sites.
[^vcf]: [[GA4GH hts-specs]], `VCFv4.5`, §1.6.1 "Fixed fields" (ID: identifiers such as dbSNP rs numbers; REF and ALT).
[^visscher]: [[Visscher 2017 - 10 Years of GWAS Discovery]], *American Journal of Human Genetics* 101(1):5-22.
[^nielsen]: [[Nielsen 2011 - Genotype and SNP Calling from Next-Generation Sequencing Data]], *Nature Reviews Genetics* 12:443-451.
[^price]: [[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]], *Nature Genetics* 38(8):904-909.
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), evolutionary forces: mutation, drift and selection acting on new alleles.
[^homer]: [[Homer 2008 - Resolving Individuals Contributing Trace Amounts of DNA to Highly Complex Mixtures]], *PLoS Genetics* 4(8):e1000167.
