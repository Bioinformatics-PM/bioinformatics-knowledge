---
aliases:
  - Duplicate Gene
  - Duplicate Genes
  - Duplication génique
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Gene]]"
  - "[[Mutation]]"
  - "[[Genetic Recombination]]"
  - "[[Natural Selection]]"
  - "[[Genetic Drift]]"
  - "[[Molecular Evolution]]"
related:
  - "[[Paralog]]"
  - "[[Ortholog]]"
  - "[[Protein Family]]"
  - "[[Synteny]]"
  - "[[Gene Tree Reconciliation]]"
  - "[[Copy Number Variation]]"
  - "[[Structural Variant]]"
  - "[[Transposable Element]]"
  - "[[Gene Regulation]]"
  - "[[Speciation]]"
  - "[[Comparative Genomics]]"
  - "[[Birth-Death Process]]"
projects: []
sources:
  - "[[Evolution (Futuyma)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[An Introduction to Genetic Analysis (Griffiths)]]"
  - "[[Lynch 2000 - The Evolutionary Fate and Consequences of Duplicate Genes]]"
  - "[[Force 1999 - Preservation of Duplicate Genes by Complementary, Degenerative Mutations]]"
  - "[[Kellis 2004 - Proof and Evolutionary Analysis of Ancient Genome Duplication in the Yeast Saccharomyces cerevisiae]]"
  - "[[Koonin 2005 - Orthologs, Paralogs, and Evolutionary Genomics]]"
  - "[[Manning 2002 - The Protein Kinase Complement of the Human Genome]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
---

# Gene Duplication

> [!abstract]
> A gene duplication copies a gene inside its own genome; the extra copy is usually lost within a few million years, but when complementary losses or a new function make both copies necessary, the pair becomes the seed of a gene family of paralogs.

## Definition

A **gene duplication** is a mutation that produces an additional copy of a stretch of DNA containing a gene, from part of a gene to a chromosome segment or the whole genome.[^futuyma][^griffiths] The copies descend from one ancestral gene through the duplication: they are [[Paralog|paralogs]].[^koonin] Duplication followed by divergence is a major way in which new genes arise, and it is why genomes contain families of genes encoding related proteins.[^alberts]

## Why it matters

- **Gene families everywhere.** The human genome contains 518 protein kinase genes and 106 kinase pseudogenes, one family mined from one genome.[^manning] Membership of a family is often the first clue to the function of a new gene ([[Protein Family]]).
- **Orthology and annotation.** Duplications and losses make gene trees differ from species trees; distinguishing orthologs from paralogs is critical for reliable functional annotation of new genomes ([[Ortholog]], [[Gene Tree Reconciliation]]).[^koonin]
- **Reads and assemblies.** Recent duplicates are nearly identical, so short reads map ambiguously between them ([[Paralog]], Exercise 5); recent segmental duplications were among the regions completed only by the telomere-to-telomere human assembly.[^nurk]
- **Genome history.** Dating duplicate pairs by their synonymous divergence ([[Molecular Evolution]]) reveals the rate of duplication and loss, and past whole-genome duplications as peaks (figure below).

## Core (L2)

### How duplicates arise

| Mechanism | What is copied | Typical signature |
|---|---|---|
| Unequal crossing over | a segment with one or a few genes, after misaligned homologs cross over: one product gains a copy, the other loses it | tandem copies, side by side[^griffiths][^futuyma] |
| Retrotransposition | an mRNA, reverse-transcribed and inserted elsewhere | intronless copy, usually without its promoter, often a processed pseudogene[^futuyma] |
| Segmental duplication | a chromosome segment, possibly many genes, copied to another location | long blocks of near-identical sequence, hard to assemble[^nurk] |
| Whole-genome duplication | every chromosome (polyploidy) | duplicated blocks with conserved gene order; all pairs of the same age[^kellis] |

Mechanism matters for what the copy can do: a tandem or segmental duplicate usually keeps its regulatory sequences, a retrocopy usually does not ([[Transposable Element]], [[Gene Regulation]]).[^futuyma]

### The fate of a new duplicate: a race between mutations

The three possible outcomes, loss (nonfunctionalization), neofunctionalization and subfunctionalization, are defined in [[Paralog#Why paralogs diverge in function]]. Which one occurs depends on which mutations arrive first in the redundant copies.

- **Loss is the default.** From the genome databases of several eukaryotes, Lynch and Conery estimated that duplicate genes arise at a high rate, about 0.01 per gene per million years, and that the vast majority are silenced within a few million years.[^lynch] Inactivating mutations are far more common than mutations creating a new function, so the classical expectation is that one copy degenerates, and that both survive only on the rare occasions when one acquires a new adaptive function.[^force]
- **Subfunctionalization without new functions.** In the duplication-degeneration-complementation (DDC) model, each copy loses some, but not all, of the ancestral subfunctions, for example expression in different tissues controlled by separate regulatory elements; if the losses are complementary, both copies are needed to do what the ancestral gene did, and both are preserved. Degenerative mutations in regulatory elements can then increase, rather than reduce, the probability of keeping both copies.[^force]

A minimal version of the DDC model with $z = 2$ subfunctions makes this quantitative. Each copy has a coding region (null mutations at rate $u_c$) and two regulatory elements r1, r2 (null mutations at rate $u_r$ each, $\rho = u_r/u_c$). Selection purges any mutation that would remove the last working copy of a function.

```mermaid
flowchart LR
    D["Duplicate pair<br/>both copies: coding + r1 + r2"] -->|"coding null in either copy<br/>weight 2"| X["One copy lost<br/>(nonfunctionalization)"]
    D -->|"r1 or r2 null in either copy<br/>weight 4ρ"| H["Copy A lost r1<br/>B is now required for r1"]
    H -->|"A loses coding or r2<br/>weight 1 + ρ"| X
    H -->|"B loses r2<br/>weight ρ"| S["Subfunctionalization<br/>A does r2, B does r1"]
    classDef good fill:#dcfce7,stroke:#15803d,color:#1f2937
    classDef bad fill:#fee2e2,stroke:#b91c1c,color:#1f2937
    class S good
    class X bad
```

Multiplying along the only path to preservation, $P(\text{sub}) = \dfrac{4\rho}{2 + 4\rho} \times \dfrac{\rho}{1 + 2\rho} = \dfrac{2\rho^2}{(1 + 2\rho)^2}$: 0.22 for $\rho = 1$, and up to 1/2 when regulatory mutations dominate. More subfunctions give more chances of complementary losses (Computational representation).

### Gene families: birth and death

Repeated duplications, each followed by loss or retention, build families of paralogs whose members differ in age, sequence and function; dead members remain for a while as pseudogenes, like the 106 kinase pseudogenes beside the 518 kinase genes of the human genome.[^manning] Paralogous genes that encode related proteins in one cell, such as the α- and β-globin chains of hemoglobin ([[Paralog]]), are the survivors of this birth-and-death process.[^alberts]

### Dating duplications with synonymous divergence

Synonymous sites evolve nearly neutrally, at a rate close to the mutation rate ([[Molecular Evolution]]). After a duplication, the two copies diverge independently, so their synonymous distance grows as $d_S \approx 2\mu_s a$, with $a$ the time since the duplication and $\mu_s$ the synonymous rate per site. Plotting the $d_S$ of all duplicate pairs of a genome shows its history:

![[duplicate-age-distribution.svg]]

*Simulated with the code of Exercise 4: small-scale duplications at 0.01 per gene per My[^lynch], an illustrative half-life of 4 My for young duplicates, 2% of pairs preserved, and an invented whole-genome duplication 80 My ago with 10% of its pairs retained.* Constant birth with fast death gives the L shape: many very young pairs, few older ones. A whole-genome duplication creates thousands of pairs of the same age, a peak broadened by sampling noise; beyond $d_S \approx 1.5$ to 2, saturation makes ages unreliable (Exercise 6).

## Advanced (L3)

- **Proving a whole-genome duplication.** Peaks of $d_S$ are suggestive, conserved order is the proof: the genome of *Kluyveromyces waltii*, which diverged before the duplication, maps 1:2 onto that of *Saccharomyces cerevisiae*, region by region.[^kellis] What happened next to the yeast duplicate pairs is the subject of [[Paralog#Advanced (L3)]] and [[Synteny]].
- **Reciprocal loss and speciation.** If two isolated populations lose different copies of a duplicate pair, each keeps one working copy, but 1/16 of their second-generation hybrids inherit no working copy at all (Exercise 5). Silencing duplicates, a neutral process, can therefore create hybrid incompatibilities ([[Speciation]]).
- **Reconciliation.** Mapping a gene tree onto the species tree locates each duplication and loss on a branch of the species tree, which is how family expansions and contractions are measured across genomes ([[Gene Tree Reconciliation]], [[Comparative Genomics]]).[^koonin]
- **Duplicates still segregating.** A duplication that has not reached fixation is a copy number variant in the population; the population-genetic fate of a new duplicate is the [[Genetic Drift|drift]] and [[Natural Selection|selection]] of such a variant ([[Copy Number Variation]], [[Structural Variant]]).
- **Limits of the DDC toy model.** The simulation below assumes independent subfunctions, equal mutation rates across elements, no neofunctionalization, and ignores the time each mutation takes to fix. It illustrates the logic of the model; the quantitative predictions of the original paper rest on richer assumptions.[^force]

## Mathematical representation

- **Young duplicates at steady state.** With $G$ genes, duplication rate $\lambda$ per gene per unit time and loss rate $\delta$ per duplicate, the number $n$ of young duplicate pairs follows $\dfrac{dn}{dt} = \lambda G - \delta n$, so $n^* = \lambda G/\delta$. A cohort of new duplicates decays as $e^{-\delta a}$, with half-life $\ln 2/\delta$, and the surviving pairs of age $a$ have density $\lambda G e^{-\delta a}$: the L shape.
- **Family size.** If each member duplicates at rate $\lambda$ and is lost at rate $\delta$, family size is a linear [[Birth-Death Process]] with $E[n(t)] = n_0 e^{(\lambda - \delta)t}$.
- **Minimal DDC, $z = 2$.** $P(\text{subfunctionalization}) = 2\rho^2/(1 + 2\rho)^2$, $\rho = u_r/u_c$.
- **Age from divergence.** $\hat a = \hat d_S/(2\mu_s)$, with $\hat d_S$ from the Jukes-Cantor correction of $p_S$ ([[Molecular Evolution#Mathematical representation]]).
- **Reciprocal loss.** For one duplicate pair at two unlinked loci, with population 1 fixed for a null allele at the second copy and population 2 at the first, an F2 hybrid lacks both working copies with probability $\tfrac14 \times \tfrac14 = \tfrac{1}{16}$; with $n$ such independent pairs, $P(\text{at least one}) = 1 - (15/16)^n$.

## Computational representation

The minimal DDC model as a Monte Carlo: at each step one allowed mutation is drawn with probability proportional to its rate, until one copy is dead or useless (nonfunctionalization) or every subfunction has a single owner (subfunctionalization).

```python
import random


def ddc_fate(z: int, rho: float, rng: random.Random) -> str:
    """Fate of a duplicate pair in a minimal DDC model with z subfunctions per copy.
    rho = rate of a null mutation in one subfunction / rate of a null mutation in the coding region.
    Mutations that would remove the last working copy of a function are purged by selection."""
    subs = [set(range(z)), set(range(z))]
    while True:
        options = []                                       # (rate, copy, subfunction or None)
        for c in (0, 1):
            other = 1 - c
            if len(subs[other]) == z:                      # the other copy can do everything
                options.append((1.0, c, None))             # so losing copy c entirely is tolerated
            for j in subs[c] & subs[other]:                # j is backed up by the other copy
                options.append((rho, c, j))
        if not options:                                    # every subfunction now has a single owner
            return "subfunctionalization"
        r = rng.random() * sum(rate for rate, _, _ in options)
        for rate, c, j in options:
            r -= rate
            if r < 0:
                break
        if j is None:
            return "nonfunctionalization"                  # copy c became a pseudogene
        subs[c].discard(j)
        if not subs[c]:                                    # copy c does nothing any more
            return "nonfunctionalization"


rng = random.Random(1)
reps = 20_000
for rho in (0.5, 1.0, 2.0):
    row = []
    for z in range(1, 7):
        sub = sum(ddc_fate(z, rho, rng) == "subfunctionalization" for _ in range(reps)) / reps
        row.append(f"{sub:.3f}")
    print(f"rho={rho}: P(subfunctionalization) for z=1..6:", " ".join(row),
          f"| z=2 formula {2 * rho ** 2 / (1 + 2 * rho) ** 2:.3f}")
```

```text
rho=0.5: P(subfunctionalization) for z=1..6: 0.000 0.127 0.253 0.358 0.435 0.498 | z=2 formula 0.125
rho=1.0: P(subfunctionalization) for z=1..6: 0.000 0.218 0.404 0.523 0.614 0.670 | z=2 formula 0.222
rho=2.0: P(subfunctionalization) for z=1..6: 0.000 0.318 0.541 0.663 0.748 0.799 | z=2 formula 0.320
```

With a single subfunction ($z = 1$), complementary loss is impossible and every pair is lost. Preservation rises with the number of independent subfunctions and with the share of mutations that hit regulatory elements rather than the coding region, the qualitative prediction of the DDC model.[^force]

## Worked example

> [!example] Fate of a duplicate with two tissue-specific enhancers (toy model, $\rho = 1$)
> A gene is expressed in liver (enhancer r1) and in brain (enhancer r2). It duplicates; null mutations hit the coding region or either enhancer at the same rate.
> 1. **First mutation.** Six targets are possible (2 coding regions, 4 enhancers), all allowed because every function still has a backup. With probability 2/6 a coding region is hit: one copy is a pseudogene, end of story.
> 2. **An enhancer is hit** (probability 4/6), say r1 in copy A. Copy B is now the only one expressed in liver: B's coding region and B's r1 are protected by selection. Three targets remain: A's coding region, A's r2, B's r2.
> 3. **Second mutation.** If it hits A's coding region or A's r2 (2/3), copy A is useless: nonfunctionalization. If it hits B's r2 (1/3), A is the only brain copy and B the only liver copy: both are now required.
> 4. **Result.** $P = 4/6 \times 1/3 = 2/9 = 0.22$, as the formula and the simulation (0.218) give. In this model, about one duplicate in five is preserved by two purely degenerative mutations, with no new function involved.

## Common misconceptions

> [!warning] "Gene duplication is a rare event"
> Duplicates arise at about 0.01 per gene per million years:[^lynch] a genome of 20,000 genes produces about 200 new duplicates per million years (Exercise 2). What is rare is long-term survival of both copies.

> [!warning] "A duplicate copy is free to evolve a new function, and usually does"
> The vast majority are silenced within a few million years;[^lynch] the origin of a new adaptive function is a rare route to preservation.[^force]

> [!warning] "Keeping both copies requires one of them to gain a new function"
> Complementary degenerative mutations can make both copies necessary without any new function (DDC model).[^force]

> [!warning] "Every member of a gene family is a working gene"
> Families contain dead members: 106 pseudogenes accompany the 518 human kinase genes.[^manning] Annotation pipelines must tell them apart, for example by disrupted reading frames.

## Exercises

> [!question] Exercise 1 (L2)
> Name the most likely duplication mechanism: (a) a copy of a gene on another chromosome, without introns and with a poly(A) stretch at its end; (b) two nearly identical copies of a gene side by side; (c) every gene of a yeast genome present twice, in blocks whose gene order matches one region of a related yeast.

> [!success]- Solution
> (a) Retrotransposition: the copy derives from a processed mRNA, which has lost its introns and carries a poly(A) tail. (b) Unequal crossing over, which produces tandem copies. (c) Whole-genome duplication: all genes are duplicated at once, and each region of a genome that diverged before the event maps onto two regions, as in yeast.[^kellis]

> [!question] Exercise 2 (L2)
> A genome has 20,000 genes and duplicates arise at 0.01 per gene per million years.[^lynch] With an illustrative half-life of 4 My for young duplicates, how many new duplicates appear per million years, how many young duplicates exist at steady state, and what fraction of a cohort survives 20 My?

> [!success]- Solution
> Birth: $20{,}000 \times 0.01 = 200$ per My. Loss rate $\delta = \ln 2/4 = 0.173$ per My, so $n^* = 200/0.173 \approx 1{,}154$ young duplicates present at any time. After 20 My, five half-lives: $(1/2)^5 \approx 3\%$ of a cohort survives (ignoring pairs preserved by sub- or neofunctionalization).

> [!question] Exercise 3 (L2)
> In the minimal DDC model with $z = 2$, compute the probability of subfunctionalization for $\rho = 0.5$ and $\rho = 2$. What does the trend mean biologically?

> [!success]- Solution
> $2\rho^2/(1 + 2\rho)^2$: $0.5/4 = 0.125$ for $\rho = 0.5$, and $8/25 = 0.32$ for $\rho = 2$. When degenerative mutations fall more often on regulatory elements than on the coding region, complementary losses become more likely and more duplicates are preserved: degeneration itself favours preservation, the counter-intuitive point of the DDC model.[^force]

> [!question] Exercise 4 (L3, Python)
> Simulate the age distribution of the figure: duplications at 0.01 per gene per My over 300 My in a genome of 10,000 genes, loss with half-life 4 My except for 2% of pairs that are preserved, plus a whole-genome duplication 80 My ago keeping 10% of pairs. Convert ages to noisy $d_S$ values (invented synonymous rate 0.005 per site per My, 400 synonymous sites) and count pairs in bins of 0.05.

> [!success]- Solution
> ```python
> import math
> import random
>
> rng = random.Random(7)
> G, b, T = 10_000, 0.01, 300.0          # genes; duplications per gene per My (Lynch 2000); My simulated
> delta = math.log(2) / 4                 # illustrative loss rate of young duplicates: half-life 4 My
> keep_forever = 0.02                     # invented: fraction of new pairs that are preserved
> mu_s, L_s = 0.005, 400                  # invented: synonymous rate per site per My; synonymous sites
>
>
> def ds_estimate(age: float) -> float | None:
>     """Noisy d_S of a pair duplicated `age` My ago: binomial count of differing sites, JC-corrected."""
>     p = 0.75 * (1 - math.exp(-4 * (2 * mu_s * age) / 3))
>     x = 1 - 4 * rng.binomialvariate(L_s, p) / (3 * L_s)
>     return -0.75 * math.log(x) if x > 0 else None
>
>
> ages = [a for a in (rng.uniform(0, T) for _ in range(round(b * G * T)))          # small-scale events
>         if rng.random() < keep_forever + (1 - keep_forever) * math.exp(-delta * a)]
> n_small = len(ages)
> ages += [80.0] * sum(rng.random() < 0.1 for _ in range(G))   # invented WGD 80 My ago, 10% of pairs kept
> counts = [0] * 30                                             # d_S bins of width 0.05 up to 1.5
> for d in map(ds_estimate, ages):
>     if d is not None and d < 1.5:
>         counts[int(d / 0.05)] += 1
> print(n_small, len(ages) - n_small)
> print(counts)
> ```
> ```text
> 1138 992
> [356, 138, 67, 28, 25, 9, 19, 8, 17, 7, 9, 4, 15, 85, 178, 241, 269, 162, 85, 27, 20, 5, 8, 12, 12, 8, 16, 12, 8, 13]
> ```
> Of 30,000 small-scale duplications, only 1,138 survive, mostly very young (356 pairs with $d_S < 0.05$, that is younger than 5 My here) or preserved; 992 pairs remain from the whole-genome duplication, all in the peak around $d_S = 0.8$. Each bin of the flat tail holds about 10 pairs, the expected $0.02 \times 100 \times 5$ preserved pairs per 5 My.

> [!question] Exercise 5 (L3)
> Two isolated populations inherit a duplicate pair (copies X and Y on different chromosomes). Population 1 fixes a null allele of Y, population 2 a null allele of X; each population is healthy. What fraction of F2 hybrids has no working copy? And if the two populations have resolved 10, then 30, such pairs reciprocally?

> [!success]- Solution
> F1 hybrids carry one working X and one working Y. An F2 hybrid lacks both if it is null/null at X (1/4) and null/null at Y (1/4): $1/16$. With $n$ independent reciprocal pairs, the fraction of F2 with at least one such defect is $1 - (15/16)^n$: 0.48 for $n = 10$, 0.86 for $n = 30$. Random, neutral loss of duplicates thus builds reproductive isolation between populations ([[Speciation]]).

> [!question] Exercise 6 (L3)
> Two paralogs differ at a proportion $p_S = 0.3$ of synonymous sites. With an invented synonymous rate of 0.005 per site per My, estimate the age of the duplication. Repeat for $p_S = 0.7$, and comment.

> [!success]- Solution
> $\hat d_S = -\tfrac34\ln(1 - 0.4) = 0.383$, so $\hat a = 0.383/(2 \times 0.005) = 38$ My. For $p_S = 0.7$: $\hat d_S = -\tfrac34\ln(0.0667) = 2.03$, $\hat a = 203$ My, but close to saturation a few differences more or less move $\hat d_S$ by a lot ([[Molecular Evolution#Advanced (L3)]]). Old duplications are better dated by $d_N$, by protein distances or by their position on a species tree ([[Gene Tree Reconciliation]]).

## Mastery checklist

- [ ] 1 Recognized: I can define gene duplication, name four mechanisms, and say that duplicates are paralogs.
- [ ] 2 Understood: I can explain why loss is the default fate, and how subfunctionalization preserves both copies without a new function.
- [ ] 3 Practiced: I can compute steady-state numbers of duplicates, the DDC probability for $z = 2$, and simulate a duplicate age distribution.
- [ ] 4 Applied: I identified the paralog pairs of a real genome, computed their $d_S$, and read the age distribution for an L shape and possible whole-genome duplication peaks.
- [ ] 5 Explained: I can teach the birth and death of gene families, the DDC model and its limits, reciprocal loss as a route to speciation, and why duplications complicate annotation and read mapping.

## References

[^futuyma]: [[Evolution (Futuyma)]], 5th ed. (2023), evolution of genes and genomes: gene duplication, its mechanisms and the fates of duplicated genes (chapter numbers not verified).
[^griffiths]: [[An Introduction to Genetic Analysis (Griffiths)]], 7th ed. (2000), treatment of chromosome rearrangements (duplications, unequal crossing over).
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), on how new genes arise from preexisting ones (gene duplication and divergence) and on families of related genes.
[^koonin]: [[Koonin 2005 - Orthologs, Paralogs, and Evolutionary Genomics]], *Annual Review of Genetics* 39:309-338.
[^lynch]: [[Lynch 2000 - The Evolutionary Fate and Consequences of Duplicate Genes]], *Science* 290(5494):1151-1155.
[^force]: [[Force 1999 - Preservation of Duplicate Genes by Complementary, Degenerative Mutations]], *Genetics* 151(4):1531-1545.
[^kellis]: [[Kellis 2004 - Proof and Evolutionary Analysis of Ancient Genome Duplication in the Yeast Saccharomyces cerevisiae]], *Nature* 428:617-624.
[^manning]: [[Manning 2002 - The Protein Kinase Complement of the Human Genome]], *Science* 298(5600):1912-1934.
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], the telomere-to-telomere assembly of a human genome.
