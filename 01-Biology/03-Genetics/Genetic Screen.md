---
aliases:
  - Mutant Screen
  - Forward Genetics
  - Reverse Genetics
  - Complementation Test
  - Complementation Group
  - CRISPR Screen
  - Crible génétique
  - Test de complémentation
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Mutation]]"
  - "[[Allele]]"
  - "[[Genotype]]"
  - "[[Phenotype]]"
  - "[[Dominance]]"
  - "[[Mendelian Inheritance]]"
  - "[[Model Organism]]"
related:
  - "[[Epistasis]]"
  - "[[Genetic Linkage]]"
  - "[[Genetic Disease]]"
  - "[[Gene]]"
  - "[[CRISPR-Cas9]]"
  - "[[High-Throughput Screening]]"
  - "[[Poisson Distribution]]"
projects: []
sources:
  - "[[An Introduction to Genetic Analysis (Griffiths)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[MIT 7.03 - Genetics]]"
  - "[[Beadle 1941 - Genetic Control of Biochemical Reactions in Neurospora]]"
  - "[[Luria 1943 - Mutations of Bacteria from Virus Sensitivity to Virus Resistance]]"
  - "[[Shalem 2014 - Genome-Scale CRISPR-Cas9 Knockout Screening in Human Cells]]"
---

# Genetic Screen

> [!abstract]
> A genetic screen breaks genes on purpose and watches what goes wrong: either you collect mutants with a phenotype and then find their genes (forward genetics), or you disrupt chosen genes and look at the phenotype (reverse genetics).

## Definition

A **genetic screen** is the systematic search, among many mutagenized individuals, cells or lines, for those that show a phenotype of interest.[^griffiths] **Forward genetics** goes from phenotype to gene: random mutations are induced, mutants with the phenotype are isolated, and the responsible genes are then identified. **Reverse genetics** goes from gene to phenotype: a gene known by its sequence is disrupted or silenced deliberately, and the resulting phenotype reveals its function.[^alberts] The **complementation test** decides whether two recessive mutations with the same phenotype lie in the same gene or in different genes.[^griffiths][^alberts]

## Why it matters

- **Where gene functions come from.** A large part of what databases say a gene "does" was first inferred from a mutant phenotype in a [[Model Organism]]; the model organism databases catalogue alleles and their phenotypes.
- **Screens are data.** A pooled CRISPR screen is read by sequencing: guide RNAs are counted before and after selection, and gene hits are ranked from those counts.[^shalem] Normalization, fold changes and agreement between guides are bioinformatics tasks (Computational representation).
- **Human genetics reuses the logic.** When two parents affected by the same recessive disorder have unaffected children, their mutations are in different genes: complementation in a pedigree ([[Genetic Disease]], [[Pedigree Analysis]]).
- **Genetic analysis of function** is the core method taught in [[MIT 7.03 - Genetics]].[^mit703]

## Core (L2)

### Forward and reverse genetics

```mermaid
flowchart LR
  subgraph F["Forward genetics: phenotype → gene"]
    F1["Mutagenize<br/>(random hits)"] --> F2["Screen or select<br/>for the phenotype"] --> F3["Complementation:<br/>how many genes?"] --> F4["Map and identify<br/>each gene"]
  end
  subgraph R["Reverse genetics: gene → phenotype"]
    R1["Choose a gene<br/>(from its sequence)"] --> R2["Disrupt it:<br/>knockout, knockdown"] --> R3["Observe the<br/>phenotype"]
  end
```

Forward genetics makes no assumption about which genes matter, so it can find genes nobody suspected; its cost is the work of finding the mutated gene afterwards, classically by [[Genetic Linkage|mapping]].[^griffiths] Reverse genetics became routine once genomes were sequenced: every gene is known by sequence before its function, and it can be knocked out (in mice by homologous recombination in embryonic stem cells), knocked down by RNA interference, or, today, edited with [[CRISPR-Cas9]].[^alberts]

### Screens and selections

In a **screen**, every individual is examined and the mutants are picked out; in a **selection**, conditions are set so that only mutants survive, which lets very rare mutants be found among huge numbers.[^griffiths] Beadle and Tatum screened induced *Neurospora* mutants for new nutritional requirements and found that each mutation blocked one enzymatic step,[^beadle] the founding forward screen. Luria and Delbrück instead plated bacteria with phage, so that only resistant mutants formed colonies: a selection.[^luria]

**Recessive mutations need homozygotes.** In a haploid organism (bacteria, *Neurospora*, haploid yeast) a recessive mutation shows at once. In a diploid, a new mutation is heterozygous in the first generation, so recessive screens breed the mutagenized line for two more generations to obtain homozygous mutants.[^griffiths]

### The complementation test

Cross two true-breeding recessive mutants with the same phenotype and look at the F1:[^griffiths][^alberts]

| F1 phenotype | Interpretation | Genotype of the F1 |
|---|---|---|
| Wild type | The mutations **complement**: different genes | `a/+ ; +/b`: each parent provides the working copy the other lacks |
| Mutant | **Failure to complement**: same gene | `a1/a2`: no working copy of that gene |

Mutations that fail to complement each other form one **complementation group**, which in the simple case is one gene.[^griffiths] The number of groups found in a screen estimates the number of genes needed for the process. The test requires recessive mutations: a dominant mutation gives a mutant F1 whatever the partner, so it says nothing about allelism. The two-gene F1 is the same `AaBb` situation that underlies the modified ratios of [[Epistasis]].

## Advanced (L3)

### Saturation: how many genes did we miss?

If mutations hit the $N$ genes of a pathway at random, the number of alleles recovered per gene is roughly Poisson with mean $m$ ([[Poisson Distribution]]), and a gene is missed with probability $e^{-m}$. Only genes with at least one allele are seen, so $m$ is estimated from the observed groups with the **zero-truncated** Poisson mean $m / (1 - e^{-m})$. When most groups have several alleles the screen is near **saturation**; many singletons mean that many genes are still unfound. Real screens deviate from this model: genes differ in size and mutability (hotspots), and some genes are missed for biological reasons, for instance because their loss is lethal or redundant with another gene.

### When complementation misleads

- **Intragenic (interallelic) complementation**: two mutations in one gene, damaging different domains of a protein that works as a multimer, can sometimes restore function in the F1, making one gene look like two.[^griffiths]
- **Non-allelic non-complementation**: in a sensitized pathway, two heterozygous mutations in different genes can give a mutant F1 together.
- In data, these appear as contradictions: a pair that complements although both members fail to complement a third mutant (Exercise 4).

### Modifier screens and pooled screens

Starting from a mutant, a second screen for **suppressors** (mutations that restore the wild phenotype) or **enhancers** (that worsen it) finds interacting genes; the double mutants are then ordered into pathways by [[Epistasis]] analysis. Pooled reverse screens do the same at genome scale: Shalem and colleagues transduced human cells with 64,751 guide RNAs against 18,080 genes, selected for resistance to the BRAF inhibitor vemurafenib in A375 melanoma cells, and recovered known resistance genes (NF1, MED12) as well as new ones (NF2, CUL3, TADA2B, TADA1); independent guides against the same gene agreed well.[^shalem] Guide abundance replaces the visual phenotype, which turns the screen into a [[High-Throughput Screening|high-throughput]] counting experiment.

## Mathematical representation

**Complementation as a partition.** Let $M$ be the set of recessive mutants and $x \sim y$ mean "$x$ and $y$ fail to complement". In the ideal model $\sim$ is an equivalence relation (reflexive, symmetric, transitive), and the complementation groups are the classes of $M/\!\sim$. Observed data define a graph whose edges are failed complementations; its connected components are the candidate genes, and a complementing pair inside a component violates transitivity.

**Saturation.** With $G$ observed groups carrying $A$ alleles in total, solve

$$\frac{m}{1 - e^{-m}} = \frac{A}{G}, \qquad \hat N = \frac{G}{1 - e^{-m}}, \qquad P(\text{gene missed}) = e^{-m}.$$

> [!tip] In plain words
> Genes that were never hit leave no trace, so the average number of alleles per observed gene is too high. The first equation finds the true average $m$; the others give the total number of genes and the chance of missing one: 5 % for $m = 3$.

To miss each gene with probability at most $\alpha$, one needs $m \ge \ln(1/\alpha)$ alleles per gene on average.

**Pooled screens.** For guide $g$ with read counts $c_g^{\text{pre}}$ and $c_g^{\text{post}}$, the log fold change is $\mathrm{LFC}_g = \log_2 \frac{c_g^{\text{post}} + 0.5}{c_g^{\text{pre}} + 0.5} - \operatorname{median}_{h \in \mathcal{C}} \log_2 \frac{c_h^{\text{post}} + 0.5}{c_h^{\text{pre}} + 0.5}$, centred on the non-targeting controls $\mathcal{C}$ (0.5 is a pseudocount). A gene's score is the median of its guides' LFCs, robust to one failed guide.

## Computational representation

Complementation groups by union-find over failed crosses; the Poisson saturation estimate; and gene scores of a pooled screen. All data are invented.

```python
import math
from collections import defaultdict
from statistics import median


def complementation_groups(results: dict[frozenset, str]) -> list[list[str]]:
    """Union-find over the pairs that FAIL to complement ('-'): each class is one gene."""
    mutants = sorted({m for pair in results for m in pair})
    parent = {m: m for m in mutants}

    def find(m: str) -> str:
        while parent[m] != m:
            parent[m] = parent[parent[m]]
            m = parent[m]
        return m

    for pair, outcome in results.items():
        if outcome == "-":
            a, b = sorted(pair)
            parent[find(a)] = find(b)
    groups = defaultdict(list)
    for m in mutants:
        groups[find(m)].append(m)
    return sorted(groups.values())


def contradictions(results: dict[frozenset, str], groups: list[list[str]]) -> list[tuple[str, str]]:
    """Pairs put in one group by transitivity although their own cross complemented."""
    return [(a, b) for g in groups for i, a in enumerate(g) for b in g[i + 1:]
            if results.get(frozenset((a, b))) == "+"]


def saturation(alleles_per_gene: dict[int, int]) -> tuple[float, float]:
    """Zero-truncated Poisson: mean hits per gene m, and estimated total number of genes."""
    groups = sum(alleles_per_gene.values())
    alleles = sum(k * n for k, n in alleles_per_gene.items())
    target = alleles / groups                       # solve m / (1 - e^-m) = alleles / groups
    lo, hi = 1e-9, 50.0
    for _ in range(100):
        mid = (lo + hi) / 2
        lo, hi = (mid, hi) if mid / (1 - math.exp(-mid)) < target else (lo, mid)
    m = (lo + hi) / 2
    return m, groups / (1 - math.exp(-m))


def gene_scores(pre: dict[str, int], post: dict[str, int], control: str = "NT") -> dict[str, float]:
    """Pooled screen: log2 fold change per guide, centred on the non-targeting controls,
    then the median over the guides of each gene."""
    lfc = {g: math.log2((post[g] + 0.5) / (pre[g] + 0.5)) for g in pre}
    shift = median(v for g, v in lfc.items() if g.startswith(control))
    by_gene = defaultdict(list)
    for guide, value in lfc.items():
        by_gene[guide.split("_")[0]].append(value - shift)
    return {gene: round(median(v), 2) for gene, v in by_gene.items()}


# Invented complementation table: '-' = mutant F1 (same gene), '+' = wild-type F1
mutants = ["m1", "m2", "m3", "m4", "m5", "m6", "m7"]
fail = {("m1", "m3"), ("m1", "m6"), ("m3", "m6"), ("m2", "m5")}
results = {frozenset((a, b)): "-" if (a, b) in fail or (b, a) in fail else "+"
           for i, a in enumerate(mutants) for b in mutants[i + 1:]}
groups = complementation_groups(results)
print(groups, contradictions(results, groups))

# Invented screen: number of complementation groups with k alleles
m, genes = saturation({1: 9, 2: 6, 3: 3, 4: 1, 5: 1})
print(f"m = {m:.2f} alleles per gene, P(gene missed) = {math.exp(-m):.2f}, estimated genes = {genes:.1f}")

# Invented pooled positive-selection screen (guide read counts before and after the drug)
pre = {"GENEA_1": 500, "GENEA_2": 450, "GENEA_3": 600, "GENEB_1": 520, "GENEB_2": 480,
       "GENEB_3": 510, "GENEC_1": 490, "GENEC_2": 530, "GENEC_3": 470, "NT_1": 500, "NT_2": 505}
post = {"GENEA_1": 4000, "GENEA_2": 3100, "GENEA_3": 150, "GENEB_1": 480, "GENEB_2": 530,
        "GENEB_3": 470, "GENEC_1": 2500, "GENEC_2": 2900, "GENEC_3": 2200, "NT_1": 490, "NT_2": 515}
print(gene_scores(pre, post))
n_pre, n_post = sum(pre.values()), sum(post.values())
print("NT_1 share of reads:", round(pre["NT_1"] / n_pre, 3), "->", round(post["NT_1"] / n_post, 3))
```

```text
[['m1', 'm3', 'm6'], ['m2', 'm5'], ['m4'], ['m7']] []
m = 1.53 alleles per gene, P(gene missed) = 0.22, estimated genes = 25.6
{'GENEA': 2.78, 'GENEB': -0.11, 'GENEC': 2.35, 'NT': 0.0}
NT_1 share of reads: 0.09 -> 0.028
```

Seven mutants fall into four genes. The screen of 39 alleles in 20 groups has $m \approx 1.5$: about 22 % of the genes, some 5 or 6, were probably missed. In the pooled screen, enriched guides take over the library after selection, so the share of a neutral control guide drops from 9 % to 2.8 %: normalizing to total reads would make every neutral gene look depleted, which is why the code centres on the controls. The median protects GENEA from its third, inactive guide.

## Worked example

> [!example] Five white-eyed mutants (invented data)
> A screen of a fly line yields five recessive white-eyed mutants, $w_1$ to $w_5$. All pairwise crosses give these F1 eye colours (`-` mutant, `+` wild type):
>
> ```text
>       w2  w3  w4  w5
> w1    +   -   +   +
> w2        +   -   +
> w3            +   +
> w4                +
> ```
>
> 1. **Failures to complement**: $w_1$-$w_3$ and $w_2$-$w_4$.
> 2. **Groups**: $\{w_1, w_3\}$, $\{w_2, w_4\}$, $\{w_5\}$: three genes.
> 3. **Consistency**: no complementing pair lies inside a group, so the data are transitive.
> 4. **Next steps**: map one allele of each group ([[Genetic Linkage]]), then order the three genes in the pigment pathway with double mutants ([[Epistasis]]).

## Common misconceptions

> [!warning] "Complementation means the two mutations are in the same gene"
> It is the reverse: complementation (wild-type F1) means **different** genes, each parent supplying the copy the other lacks. Failure to complement means the same gene.

> [!warning] "A complementation group is always exactly one gene"
> Usually, not always: intragenic complementation splits one gene into apparent groups, and non-allelic non-complementation can merge two. Contradictions in the matrix are the warning sign.

> [!warning] "No mutant was found, so the gene is not involved"
> A screen that is far from saturation misses many genes by chance, and genes whose loss is lethal or compensated by a paralog are invisible to simple loss-of-function screens.

> [!warning] "Reverse genetics replaced forward genetics"
> Reverse genetics tests a hypothesis about a chosen gene. Forward screens, and unbiased genome-wide pooled screens, still find genes nobody suspected.

## Exercises

> [!question] Exercise 1 (L2)
> Two true-breeding yeast-like diploid lines, both unable to grow without histidine, are crossed. The F1 grows without histidine. A third line, also requiring histidine, crossed with the first gives F1 that cannot grow without histidine. How many genes are involved, and which lines are mutant for the same gene?

> [!success]- Solution
> The first F1 grows: lines 1 and 2 complement, so they are mutant in different genes. Lines 1 and 3 fail to complement: same gene. At least two genes, with lines 1 and 3 allelic. The cross of lines 2 and 3 should therefore complement (prediction to check).

> [!question] Exercise 2 (L2)
> Classify each experiment as forward or reverse genetics, and as a screen or a selection: (a) knocking out a gene identified by sequence similarity in mice; (b) plating mutagenized bacteria on an antibiotic; (c) inspecting 10,000 mutagenized fish embryos for heart defects.

> [!success]- Solution
> (a) Reverse genetics: the gene is chosen first. (b) Forward genetics, selection: only resistant mutants form colonies. (c) Forward genetics, screen: every embryo is examined. Distinguishing a screen from a selection matters for scale: a selection can sift billions of cells, a visual screen only as many as people can inspect.

> [!question] Exercise 3 (L2)
> Why can the complementation test not be applied to a dominant mutation? In a diploid, in which generation after mutagenesis of males does a recessive mutation first appear in homozygous form?

> [!success]- Solution
> A dominant mutation gives a mutant phenotype with one copy, so the F1 is mutant whether or not the partner is allelic: the test has no wild-type outcome to interpret. A mutagenized male transmits a new recessive allele to heterozygous F1 offspring; F1 heterozygotes are bred to produce F2 carriers, and crossing F2 carriers of the same allele gives homozygous mutants in the F3 (one quarter of their offspring).

> [!question] Exercise 4 (L3, Python)
> Add two crosses to the table of the Computational representation: $m_4$ fails to complement $m_7$, and $m_7$ fails to complement $m_2$. Rerun `complementation_groups` and `contradictions`, and interpret.

> [!success]- Solution
> ```python
> results2 = dict(results)
> results2[frozenset(("m4", "m7"))] = "-"
> results2[frozenset(("m7", "m2"))] = "-"
> g2 = complementation_groups(results2)
> print(g2)                          # [['m1', 'm3', 'm6'], ['m2', 'm4', 'm5', 'm7']]
> print(contradictions(results2, g2))  # [('m2', 'm4'), ('m4', 'm5'), ('m5', 'm7')]
> ```
>
> Transitivity merges $m_2$, $m_4$, $m_5$ and $m_7$, but three pairs inside that group complemented. The simplest reading is that $m_7$ is special: for example a deletion removing two adjacent genes (it fails to complement mutants of both), or an allele showing non-allelic non-complementation. Each contradiction is a cross to repeat and a mutant to examine molecularly, not something to resolve by majority vote.

> [!question] Exercise 5 (L3, Python)
> With `saturation`, how many alleles per gene on average are needed so that each gene is missed with probability at most 5 %, and how many times more mutants than in the invented screen must be screened? Then compute the per-guide LFCs of GENEA and explain why the gene score uses a median.

> [!success]- Solution
> $m \ge \ln 20 = 3.0$. Since $m$ grows in proportion to the number of mutagenized genomes screened, one needs $3.0 / 1.53 \approx 1.96$ times as many, about 77 alleles over the 25.6 estimated genes. For GENEA, the guide LFCs (centred on controls) are about $+3.0$, $+2.8$ and $-2.0$: two guides enriched, one not, perhaps because it cuts inefficiently. The mean would be dragged to $+1.3$; the median, $+2.8$, keeps the gene a clear hit. Requiring agreement between several guides per gene, as in the GeCKO screens,[^shalem] protects against both inactive guides and off-target effects of a single guide.

## Mastery checklist

- [ ] 1 Recognized: I can say what forward and reverse genetics are and what a complementation test decides.
- [ ] 2 Understood: I can explain screens versus selections, why recessive screens need homozygotes, and how to read complementation outcomes.
- [ ] 3 Practiced: I can group mutants from a complementation matrix, detect contradictions, and estimate saturation with the zero-truncated Poisson model in Python.
- [ ] 4 Applied: I can turn guide counts of a real pooled screen into control-normalized fold changes and a ranked gene list.
- [ ] 5 Explained: I can teach the limits of complementation (intragenic complementation, non-allelic non-complementation) and why screens miss lethal or redundant genes.

## References

[^griffiths]: [[An Introduction to Genetic Analysis (Griffiths)]], 7th ed. (2000), treatment of genetic dissection by mutants: mutant screens and selections, recessive mutations in haploids and diploids, the complementation test, complementation groups and intragenic complementation.
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of studying gene function: classical genetic screens, the complementation test, and reverse genetics (gene knockout in mice, RNA interference).
[^mit703]: [[MIT 7.03 - Genetics]], course description: genetic analysis, using genetic methods to analyze protein function.
[^beadle]: [[Beadle 1941 - Genetic Control of Biochemical Reactions in Neurospora]], Beadle GW, Tatum EL, *PNAS* 27(11):499-506.
[^luria]: [[Luria 1943 - Mutations of Bacteria from Virus Sensitivity to Virus Resistance]], Luria SE, Delbrück M, *Genetics* 28:491-511.
[^shalem]: [[Shalem 2014 - Genome-Scale CRISPR-Cas9 Knockout Screening in Human Cells]], *Science* 343(6166):84-87: GeCKO library, vemurafenib resistance screen, guide consistency.
