---
aliases:
  - Germline Mutation Rate
  - De Novo Mutation Rate
  - De Novo Mutation
  - DNM
  - Taux de mutation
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
  - "[[Mutation]]"
  - "[[Point Mutation]]"
  - "[[Genome]]"
  - "[[Pedigree Analysis]]"
  - "[[Poisson Distribution]]"
related:
  - "[[Trio Analysis]]"
  - "[[Variant Calling]]"
  - "[[Somatic Mutation]]"
  - "[[Single Nucleotide Polymorphism]]"
  - "[[Haplotype]]"
  - "[[DNA Repair]]"
  - "[[DNA Replication]]"
  - "[[Molecular Clock]]"
  - "[[Neutral Theory of Molecular Evolution]]"
  - "[[Watterson Estimator]]"
  - "[[Coalescent Theory]]"
  - "[[Genetic Disease]]"
projects: []
sources:
  - "[[Kong 2012 - Rate of De Novo Mutations and the Importance of Father's Age to Disease Risk]]"
  - "[[Jónsson 2017 - Parental Influence on Human Germline De Novo Mutations in 1,548 Trios from Iceland]]"
  - "[[Luria 1943 - Mutations of Bacteria from Virus Sensitivity to Virus Resistance]]"
  - "[[Kimura 1968 - Evolutionary Rate at the Molecular Level]]"
  - "[[Watterson 1975 - On the Number of Segregating Sites in Genetical Models Without Recombination]]"
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[An Introduction to Genetic Analysis (Griffiths)]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
---

# Mutation Rate

> [!abstract]
> The mutation rate says how often DNA changes per base and per generation: in humans about one change per hundred million bases, which still gives each child some seventy new mutations.

## Definition

The **mutation rate** is the probability that a new mutation arises at a given unit of DNA (a base pair, a gene, a genome) per unit of time: per generation for multicellular organisms, per cell division or per replication for cells and microbes.[^griffiths] For humans it is usually expressed **per base pair per generation**; sequencing of parent-offspring trios gave $1.20 \times 10^{-8}$ per nucleotide per generation.[^kong] A **de novo mutation** (DNM) is a mutation present in a child and absent from both parents' genomes. The mutation rate is not the **mutation frequency**, the proportion of mutants in a population, which also depends on how mutants grew and were selected after they arose.[^griffiths]

## Why it matters

- **Rare disease.** Trio sequencing looks for de novo variants in a sick child ([[Trio Analysis]]); the expected background of about seventy per genome tells how many candidates are normal and how surprising a de novo hit in a given gene is. De novo mutations matter for disorders such as autism and schizophrenia, and paternal age raises their number.[^kong]
- **Quality control.** A trio pipeline reporting thousands of de novo SNVs is reporting errors: the expected count is a check on [[Variant Calling]].
- **Population genetics and evolution.** The rate converts genetic diversity into population size ($\theta = 4N\mu$, [[Watterson Estimator]]) and divergence into time ([[Molecular Clock]]).[^watterson][^kimura]
- **Cancer.** Somatic mutation rates and their spectra record the processes active in a tumour ([[Somatic Mutation]]).

## Core (L2)

### Units and orders of magnitude

| Quantity | Symbol | Human value or computation |
|---|---|---|
| Rate per base pair per generation | $\mu$ | $1.2 \times 10^{-8}$[^kong] |
| Haploid genome size | $G$ | 3.055 Gbp (complete T2T assembly)[^nurk] |
| New mutations per child (diploid) | $2\mu G$ | $1.2 \times 10^{-8} \times 2 \times 3.055 \times 10^9 \approx 73$ |
| Observed in 1,548 trios | | 108,778 DNMs, $\approx 70$ per trio[^jonsson] |

The factor 2 counts the two genome copies a child receives, one per parent. Each child is therefore a mutant at dozens of sites, but any single base is hit with probability about $10^{-8}$ per generation.

### Measuring it in trios

```mermaid
flowchart LR
  A["Sequence mother,<br/>father, child"] --> B["Sites where the child is<br/>heterozygous and both<br/>parents homozygous REF"]
  B --> C["Filters: depth, ALT reads<br/>in parents, child allele<br/>fraction, mappability"]
  C --> D["n de novo<br/>mutations"]
  A --> E["Callable genome L:<br/>sites where a DNM<br/>could have been seen"]
  D --> F["μ = n / (2L)"]
  E --> F
```

Every step fights errors in both directions. A **false positive** arises when the child carries a sequencing or mapping error, or when a heterozygous parent shows no ALT read by chance: with $d$ reads, a true heterozygote shows no ALT read with probability $(1/2)^d$. A **false negative** arises when real DNMs are filtered out. The denominator $L$ must count only the sites where the filters would have let a DNM through, otherwise the rate is underestimated. Kong and colleagues used high-coverage whole-genome sequencing of 78 trios.[^kong]

### Fathers contribute more, and more with age

The number of DNMs in a child rises with the father's age, about two per year in the first trio study.[^kong] Separating each parent's contribution needs the parent of origin of each DNM, obtained by phasing it with nearby inherited variants ([[Haplotype]]): in 1,548 trios, maternal DNMs increased by 0.37 per year of the mother's age, a quarter of the 1.51 per year of the father's age.[^jonsson]

## Advanced (L3)

### Rate versus frequency: the fluctuation test

In a growing culture, a mutation that arises early leaves many mutant descendants (a "jackpot"), one that arises late leaves few. Luria and Delbrück compared parallel cultures plated with phage: resistant counts fluctuated far beyond Poisson sampling, showing that resistance mutations arise before exposure, at random, rather than being induced by the virus.[^luria] The counts estimate the rate only through a model of growth. The simplest estimator uses the cultures with **no** mutant: if mutation events per culture are Poisson with mean $m$, the fraction of cultures without any event is $p_0 = e^{-m}$, whatever the jackpots do to the others; the rate per cell per division is then about $m$ divided by the number of cells in a culture.

### Mutation rate versus substitution rate

A **substitution** is a mutation that has spread to fixation in a species. For a neutral mutation, $2N\mu$ new copies arise per generation in a diploid population of size $N$, each fixed with probability $1/(2N)$, so the substitution rate equals the mutation rate: $k = \mu$, independent of population size.[^kimura] Two lineages separated for $t$ generations accumulate neutral differences at rate $2\mu$ per site, giving the [[Molecular Clock]] $d = 2\mu t$. Diversity within a species measures the same rate through the population: under neutrality, $\theta = 4N\mu$ is estimated from the number of segregating sites.[^watterson][^hartl]

### Where the rate varies

The rate is not uniform: methylated CpG sites mutate much faster than average ([[Mutation]]), and the spectrum and regional pattern of DNMs depend on the parent's sex and age. With maternal age, C>G DNMs increase and CpG>TpG decrease as a fraction, and maternal DNMs are more often clustered.[^jonsson]

## Frontier (M1)

Large trio studies now map mutation along the genome and by parent. The most striking case so far is a 20 Mb region of chromosome 8p where the maternal C>G rate reaches up to 50 times that of the rest of the genome.[^jonsson] Such maps are built from tens of thousands of phased DNMs ([[Haplotype Phasing]]), and every estimate depends on a careful callable-genome denominator; the open questions are how DNA damage, repair and replication in each germline combine to set these rates ([[DNA Repair]], [[DNA Replication]]).

## Mathematical representation

Let $L$ be the number of callable base pairs per haploid genome and $T$ the number of trios. If each base of each transmitted genome mutates independently with probability $\mu$, the number of DNMs is

$$X \sim \mathrm{Binomial}(2LT, \mu) \approx \mathrm{Poisson}(\lambda = 2LT\mu), \qquad \hat\mu = \frac{X}{2LT}.$$

> [!tip] In plain words
> Each trio lets $2L$ transmitted bases be checked, and each has a tiny chance of being mutated. To estimate that chance, divide the mutations found by the bases checked: 60 mutations in 6 billion bases give 1 in 100 million.

An exact $1 - \alpha$ interval for $\lambda$ is $\left[\tfrac12 \chi^2_{\alpha/2}(2X),\ \tfrac12 \chi^2_{1-\alpha/2}(2X + 2)\right]$, divided by $2LT$ for $\mu$; its relative width shrinks like $1/\sqrt{X}$ ([[Poisson Distribution]]).

- **Missed parental heterozygote**: $P(\text{0 ALT reads} \mid \text{het}, d) = 2^{-d}$, ignoring sequencing errors.
- **Paternal age** (linear model): $\mathbb{E}[X_{\text{pat}}] = a + b\, A_{\text{father}}$, where $b$ is the yearly increase; two children of fathers aged $A_1 < A_2$ differ in expectation by $b(A_2 - A_1)$.
- **Fluctuation test**: $\hat m = -\ln \hat p_0$, where $\hat p_0$ is the fraction of cultures without mutants.
- **Neutral substitution**: $k = 2N\mu \cdot \frac{1}{2N} = \mu$.

## Computational representation

Filter de novo candidates in an invented trio, estimate $\mu$ with an exact Poisson interval, and check the depth needed to trust a parent's homozygous call. SciPy provides the $\chi^2$ quantiles.

```python
import math
from scipy.stats import chi2

# Invented trio calls: (site, child, mother, father); each sample is (genotype, alt reads, depth)
TRIO = [
    ("s1", ("0/1", 14, 30), ("0/0", 0, 28), ("0/0", 0, 33)),   # clean candidate
    ("s2", ("0/1", 9, 20), ("0/0", 0, 4), ("0/0", 0, 25)),     # mother covered by 4 reads only
    ("s3", ("0/1", 12, 26), ("0/0", 2, 31), ("0/0", 0, 29)),   # alt reads in the mother
    ("s4", ("0/1", 3, 35), ("0/0", 0, 30), ("0/0", 0, 27)),    # low allele fraction in the child
    ("s5", ("0/1", 11, 24), ("0/1", 10, 22), ("0/0", 0, 30)),  # inherited, not de novo
]


def de_novo_candidates(trio, min_depth=15, min_vaf=0.3):
    """Child heterozygous, both parents homozygous reference with no ALT read, all deep enough."""
    for site, (cg, ca, cd), (mg, ma, md), (fg, fa, fd) in trio:
        if cg != "0/1" or mg != "0/0" or fg != "0/0":
            continue
        reasons = [r for r, bad in (("low depth", min(cd, md, fd) < min_depth),
                                    ("ALT in a parent", ma + fa > 0),
                                    ("low child VAF", ca / cd < min_vaf)) if bad]
        yield site, "PASS" if not reasons else ", ".join(reasons)


for site, status in de_novo_candidates(TRIO):
    print(site, status)


def rate_with_ci(n_dnm: int, callable_bp: float, level: float = 0.95):
    """mu = n / (2 L), with an exact Poisson interval on n."""
    a = 1 - level
    lo = chi2.ppf(a / 2, 2 * n_dnm) / 2 if n_dnm else 0.0
    hi = chi2.ppf(1 - a / 2, 2 * n_dnm + 2) / 2
    return [x / (2 * callable_bp) for x in (n_dnm, lo, hi)]


mu, lo, hi = rate_with_ci(64, 2.6e9)          # invented trio: 64 de novo SNVs, 2.6 Gb callable
print(f"mu = {mu:.2e} per bp per generation, 95% CI [{lo:.2e}, {hi:.2e}]")

for d in (5, 10, 20):
    print(d, f"{0.5 ** d:.1e}")                # P(no ALT read in a true heterozygous parent)

print(round(1.2e-8 * 2 * 3.055e9, 1), round(108778 / 1548, 1))
```

```text
s1 PASS
s2 low depth
s3 ALT in a parent
s4 low child VAF
mu = 1.23e-08 per bp per generation, 95% CI [9.48e-09, 1.57e-08]
5 3.1e-02
10 9.8e-04
20 9.5e-07
73.3 70.3
```

Site s5 is inherited and never enters the loop. s2 may be a heterozygous mother seen through 4 reads ($2^{-4} \approx 6$ % chance of no ALT read); s3 suggests the variant is in the mother, perhaps mosaic; s4, at 3 ALT reads out of 35, looks like a post-zygotic (somatic) mutation in the child or an artefact rather than a germline DNM ([[Somatic Mutation]]). One trio gives a rate with a ±25 % interval. The last line compares the rate-based expectation (73 per child) with the average of the 1,548 trios (70).

## Worked example

> [!example] From a rate to a diagnosis (rates from the sources, target size invented)
> A child with a severe developmental disorder has exome sequencing with both parents. The exome target is taken here as 30 Mb (an illustrative size).
>
> 1. **Expected DNMs in the target**: $\lambda = 2 \times 3 \times 10^7 \times 1.2 \times 10^{-8} = 0.72$.
> 2. **Probability of at least one**: $1 - e^{-0.72} = 0.51$: about half of all children carry one or more coding DNMs, so finding one is not by itself a diagnosis.
> 3. **Paternal age**: if the father is 20 years older than another father, his child expects $20 \times 1.51 \approx 30$ more paternal DNMs genome-wide,[^jonsson] about 1 % of which fall in a 30 Mb target.
> 4. **Interpretation**: a DNM becomes compelling when it hits a gene in which DNMs are rare in healthy children and recurrent in patients with the same disorder; this comparison needs gene-level mutation rates ([[Trio Analysis]], [[Genetic Disease]]).

## Common misconceptions

> [!warning] "A low mutation rate means new mutations are rare events in a person"
> Per base, yes: $10^{-8}$. Per genome, every child carries some seventy new mutations. Scale matters: per site, per genome and per population give very different pictures.

> [!warning] "Mutation rate and mutation frequency are the same thing"
> The rate counts new mutational events per unit of DNA and time. The frequency of mutants in a population also reflects when they arose (jackpots), how they grew and whether selection favoured them.[^luria]

> [!warning] "Every Mendelian inconsistency in a trio is a de novo mutation"
> Most are errors: a missed heterozygote in a parent, a false call in the child, a mapping artefact, or wrong parentage. Real DNMs are a small, filtered subset, and the denominator must match the filters.

> [!warning] "The substitution rate between species measures selection, not mutation"
> For neutral sites the substitution rate equals the mutation rate.[^kimura] Selection shows up as departures from this neutral expectation, which is why neutral sites calibrate clocks.

## Exercises

> [!question] Exercise 1 (L2)
> With $\mu = 1.2 \times 10^{-8}$ per bp per generation, how many new mutations does one haploid genome of 3.055 Gbp carry, and how many does a child carry? How many new mutations arose in the 8 billion people alive today (one generation of mutations each)?

> [!success]- Solution
> Haploid: $1.2 \times 10^{-8} \times 3.055 \times 10^9 \approx 37$. Child: $\approx 73$. Population: $73 \times 8 \times 10^9 \approx 5.9 \times 10^{11}$, while the haploid genome offers $3 \times 3.055 \times 10^9 \approx 9.2 \times 10^9$ possible single-base changes: each one arose, on average, about 64 times in this single generation.

> [!question] Exercise 2 (L2, Python)
> Ten trios with 2.7 Gb callable per haploid genome yield 680 de novo SNVs in total. Estimate $\mu$ with `rate_with_ci`, and compare the interval with that of one trio with 68 DNMs.

> [!success]- Solution
> `rate_with_ci(680, 10 * 2.7e9)` gives $\hat\mu = 1.26 \times 10^{-8}$ with 95 % interval $[1.17, 1.36] \times 10^{-8}$; one trio with 68 DNMs gives the same estimate with interval $[0.98, 1.60] \times 10^{-8}$. Ten times more data shrink the interval by about $\sqrt{10} \approx 3.2$. The statistical uncertainty soon becomes smaller than the systematic one, which comes from the callable-genome estimate and the filters.

> [!question] Exercise 3 (L2)
> A pipeline requires at least 15 reads in each parent. Why? Estimate the probability that a heterozygous parent with 15 reads shows no ALT read, and the expected number of false DNMs this creates if the child inherited 2 million heterozygous sites from parents genotyped at that depth.

> [!success]- Solution
> A parent who is truly heterozygous but shows only REF reads looks `0/0`, so the inherited variant in the child looks de novo. With 15 reads, $P = 2^{-15} \approx 3.1 \times 10^{-5}$. Over $2 \times 10^6$ inherited heterozygous sites, about $2 \times 10^6 \times 3.1 \times 10^{-5} \approx 61$ false DNMs: as many as the real ones. Requiring that the parental sites be genotyped confidently, not just covered, and checking ALT reads in the parents at a lower threshold are both needed.

> [!question] Exercise 4 (L3, Python)
> In one series of Luria and Delbrück, 20 parallel cultures gave resistant counts: 11 with none, and 1, 1, 3, 5, 5, 6, 35, 64, 107 in the others.[^luria] Compute the mean, the variance and their ratio, and estimate $m$ by the $p_0$ method. What would a Poisson model predict for the variance?

> [!success]- Solution
> ```python
> cultures = [0] * 11 + [1, 1, 3, 5, 5, 6, 35, 64, 107]
> n = len(cultures)
> mean = sum(cultures) / n
> var = sum((x - mean) ** 2 for x in cultures) / (n - 1)
> m = -math.log(cultures.count(0) / n)
> print(n, round(mean, 2), round(var, 1), round(var / mean, 1), round(m, 3))
> # 20 11.35 752.1 66.3 0.598
> ```
>
> A Poisson model (mutations induced at plating) predicts variance ≈ mean, 11.35. The observed variance is 66 times larger: jackpots from early mutations. The zero class gives $\hat m \approx 0.6$ mutation events per culture, unaffected by the jackpots; dividing by the number of cells per culture gives the rate.

> [!question] Exercise 5 (L3)
> Using the yearly increases of 1.51 (paternal) and 0.37 (maternal) DNMs per year,[^jonsson] compare two children: A, with parents aged 25 and 25; B, with a father aged 45 and a mother aged 35. How many more DNMs does B expect, and what fraction of the difference comes from the father?

> [!success]- Solution
> Paternal: $20 \times 1.51 = 30.2$. Maternal: $10 \times 0.37 = 3.7$. B expects about 34 more DNMs, 89 % of them from the father's extra age. The intercepts of the age models are not needed for a difference, which is why differences between children are more robust than absolute predictions.

## Mastery checklist

- [ ] 1 Recognized: I can give the human rate per bp per generation and the number of DNMs per child.
- [ ] 2 Understood: I can explain how trios measure the rate, why the callable genome matters, and the paternal age effect.
- [ ] 3 Practiced: I can filter DNM candidates, compute $\hat\mu$ with an exact Poisson interval and analyse fluctuation-test counts in Python.
- [ ] 4 Applied: on real trio data, I check the DNM count against expectation and diagnose excess candidates as filter or calling problems.
- [ ] 5 Explained: I can teach the difference between mutation rate, mutation frequency and substitution rate, and why neutral substitutions run at the mutation rate.

## References

[^griffiths]: [[An Introduction to Genetic Analysis (Griffiths)]], 7th ed. (2000), treatment of gene mutation: mutation rate and mutation frequency, spontaneous mutation.
[^kong]: [[Kong 2012 - Rate of De Novo Mutations and the Importance of Father's Age to Disease Risk]], Kong A et al., *Nature* 488:471-475: 78 trios, $1.20 \times 10^{-8}$ per nucleotide per generation, about two more mutations per year of father's age, implications for disease.
[^jonsson]: [[Jónsson 2017 - Parental Influence on Human Germline De Novo Mutations in 1,548 Trios from Iceland]], *Nature* 549:519-522: 108,778 DNMs, maternal and paternal age slopes, parent of origin, spectrum and the chromosome 8p region.
[^luria]: [[Luria 1943 - Mutations of Bacteria from Virus Sensitivity to Virus Resistance]], Luria SE, Delbrück M, *Genetics* 28:491-511: fluctuation of resistant counts in parallel cultures; one series of 20 cultures.
[^kimura]: [[Kimura 1968 - Evolutionary Rate at the Molecular Level]], *Nature* 217:624-626: substitution rate equal to the neutral mutation rate.
[^watterson]: [[Watterson 1975 - On the Number of Segregating Sites in Genetical Models Without Recombination]], *Theoretical Population Biology* 7(2):256-276: estimating $\theta$ from segregating sites.
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), molecular population genetics: the population mutation parameter $\theta = 4N\mu$.
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], *Science* 376:44-53: 3.055 Gbp.
