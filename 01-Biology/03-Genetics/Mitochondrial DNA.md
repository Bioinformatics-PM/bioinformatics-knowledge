---
aliases:
  - mtDNA
  - Mitochondrial Genome
  - Mitogenome
  - ADN mitochondrial
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Mitochondrion]]"
  - "[[Genome]]"
  - "[[Mendelian Inheritance]]"
  - "[[Ploidy]]"
  - "[[Mutation]]"
  - "[[Genetic Code]]"
related:
  - "[[Haplotype]]"
  - "[[Pedigree Analysis]]"
  - "[[Sex-Linked Inheritance]]"
  - "[[Coalescent Theory]]"
  - "[[Wright-Fisher Model]]"
  - "[[Effective Population Size]]"
  - "[[Genetic Drift]]"
  - "[[Molecular Clock]]"
  - "[[Human Evolution]]"
  - "[[Variant Calling]]"
  - "[[Reference Genome]]"
projects: []
sources:
  - "[[Anderson 1981 - Sequence and Organization of the Human Mitochondrial Genome]]"
  - "[[Andrews 1999 - Reanalysis and Revision of the Cambridge Reference Sequence for Human Mitochondrial DNA]]"
  - "[[Cann 1987 - Mitochondrial DNA and Human Evolution]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[An Introduction to Genetic Analysis (Griffiths)]]"
  - "[[NCBI Genetic Codes]]"
  - "[[GA4GH hts-specs]]"
  - "[[Molecular Evolution (Yang)]]"
---

# Mitochondrial DNA

> [!abstract]
> Mitochondrial DNA is the small circular genome of the mitochondrion: present in many copies per cell, inherited from the mother only, and sometimes mixed within one person, which makes it both a tracer of maternal ancestry and a special case for variant analysis.

## Definition

**Mitochondrial DNA (mtDNA)** is the genome carried inside mitochondria, separate from the nuclear chromosomes. In humans it is a circular molecule of 16,569 bp with genes for 2 ribosomal RNAs, 22 transfer RNAs and 13 proteins.[^anderson] A cell holds many copies, inherited through the cytoplasm rather than shared out by meiosis; in humans they come from the mother.[^alberts14] The copies of one cell need not be identical:[^alberts14][^griffiths] a mixture of mtDNA sequences is called **heteroplasmy**, a single sequence **homoplasmy**.

## Why it matters

- **A second genome in every dataset.** Whole-genome reads include mtDNA, stored as its own record in the assembly ([[Genome]], [[Mitochondrion]]); its genes are translated with the vertebrate mitochondrial code, NCBI table 2 ([[Genetic Code]]).[^ncbi]
- **A different ploidy model.** VCF writes mitochondrial genotypes as haploid calls,[^hts] yet a heteroplasmic site is a fraction of copies, not a genotype; mitochondrial [[Variant Calling]] is its own task.
- **Maternal ancestry.** Passed from mother to child without the reshuffling of meiosis, mtDNA records one line of descent; the first global analysis traced all sampled human mtDNAs to a single ancestor, probably in Africa.[^cann]

## Core (L2)

### A small genome in many copies

| | Human mtDNA | Human nuclear genome |
|---|---|---|
| Molecule | one circle of 16,569 bp[^anderson] | linear chromosomes ([[Chromosome]]) |
| Genes | 37: 13 protein-coding, 2 rRNA, 22 tRNA[^anderson] | see [[Genome]] |
| Copies per cell | many[^alberts14] | two (diploid) |
| Transmission | cytoplasmic, from the mother[^alberts14] | biparental, Mendelian ([[Mendelian Inheritance]]) |
| Genetic code | NCBI table 2[^ncbi] | standard (table 1) |
| Recombination | assumed absent in the lineage models below | crossing over at every meiosis ([[Genetic Recombination]]) |

### Maternal inheritance

```mermaid
flowchart TD
    GM["grandmother<br/>mtDNA a"] --> M["mother: a"]
    GF["grandfather<br/>mtDNA b"] -. "not transmitted" .-> M
    M --> D["daughter: a"]
    M --> S["son: a"]
    D --> GD["her children: a"]
    S -. "not transmitted" .-> SC["his children: their<br/>own mother's mtDNA"]
```

Because mitochondria reach the next generation through the cytoplasm of the egg, a mother transmits her mtDNA to all her children and a father to none.[^alberts14] Two pedigree rules follow ([[Pedigree Analysis]]): a mitochondrial trait passes from a mother to sons and daughters alike, and it never passes through a man. This differs from X-linked inheritance, where fathers transmit to all daughters ([[Sex-Linked Inheritance]]).

### Heteroplasmy

A new mutation arises in one copy among many, so it starts as a minority. When an organelle population with mixed genomes divides, the copies are shared out at random between daughter cells, and the mutant fraction drifts from one cell lineage to the next; some lineages end up homoplasmic.[^alberts14][^griffiths] One person can therefore carry different fractions in different tissues, measured from read counts as $h = a/(a + r)$ ([[Mitochondrion#Mathematical representation]]).

Between generations, the same sampling acts on the copies that found the egg. In a **bottleneck** model, the child's mtDNA descends from $n$ copies drawn from a mother with mutant fraction $h$, so the child's fraction is binomial (Mathematical representation). The smaller $n$, the wider the spread:

![[mtdna-bottleneck-heteroplasmy.svg]]

With $n = 10$, a mother at 30% can have a child at 0% or one above 60%; with $n = 100$, children stay close to 30% (Worked example). A family's outcome is then a probability, not a fixed transmission.

### mtDNA in ancestry studies

Treat mtDNA as one maternally inherited, non-recombining locus. Then each person's mtDNA has exactly one ancestor per generation, the genealogy of a sample of mtDNAs is a tree, and every mutation marks the branch where it arose: lineages sharing a set of mutations form a clade, called a **haplogroup** in human mtDNA studies ([[Phylogenetic Tree]], [[Haplotype]]). Many copies per cell make it easy to recover.

Cann, Stoneking and Wilson analysed the mtDNA of 147 people from five geographic populations by restriction mapping. All the mtDNAs stem from one woman postulated to have lived about 200,000 years ago, probably in Africa, and every population examined except the African one has multiple origins, implying that each area was colonised repeatedly.[^cann]

Three cautions frame such results:

- **A common ancestor is not a first woman.** Going back in time, maternal lineages merge until one remains ([[Coalescent Theory]]); the woman at that point is the most recent common ancestor of the sampled mtDNAs, while her contemporaries also left descendants through nuclear DNA and through lines that are not purely maternal.
- **One line among many.** Your mtDNA follows your mother's mother's mother; $g$ generations back you have up to $2^g$ genealogical ancestors, and it speaks for exactly one of them.
- **One locus, one realization.** A single tree carries large random variation in its depth and shape (Exercise 4); genome-wide data average over many independent genealogies ([[Human Evolution]]).

## Advanced (L3)

### Population genetics of a maternal, haploid locus

Only women transmit mtDNA, and each transmits one copy, so a population of $N$ adults with equal sex ratio carries $N/2$ transmissible mtDNA copies against $2N$ copies of each autosome: the mitochondrial effective size is about a quarter of the autosomal one ([[Effective Population Size]]). Drift is faster ([[Genetic Drift]]), lineages coalesce sooner, and populations tend to diverge in mtDNA before they do in autosomes.

### mtDNA in sequencing pipelines

- **A reference, not an ancestor.** The revised Cambridge sequence corrected the errors of the 1981 sequence, some due to HeLa and bovine sequence used at ambiguous sites, but deliberately kept its rare alleles so that it remains one real sequence rather than a consensus, and kept its numbering, which all human mtDNA positions still follow.[^andrews] A "variant" relative to it may be the common human allele, and references may differ in which mitochondrial sequence they contain ([[Reference Genome]]).
- **Nuclear look-alikes.** Genes moved from the mitochondrion to the nucleus during evolution,[^alberts14] and nuclear segments similar to mtDNA (often called NUMTs) can attract mitochondrial reads, or send nuclear reads to the mtDNA record, where they mimic low-level heteroplasmy.
- **Fractions, not genotypes.** A haploid GT field cannot express a 20% variant;[^hts] pipelines report a fraction and must separate low heteroplasmy from sequencing error, which very deep mtDNA coverage makes possible ([[Mitochondrion#Advanced (L3)]]).

## Mathematical representation

**Maternal line.** With $m(i)$ the mother of individual $i$, the mtDNA of $i$ is that of $m(i)$ plus any new mutations. The mitochondrial ancestors of $i$ are $i, m(i), m(m(i)), \dots$: one per generation, among up to $2^g$ genealogical ancestors $g$ generations back.

**Bottleneck.** If the offspring's copies descend from $n$ copies drawn from a mother with mutant fraction $h$, the number $K$ of mutant founders is $\mathrm{Bin}(n, h)$ and the offspring fraction is $H' = K/n$:

$$\mathbb{E}[H'] = h, \qquad \mathrm{Var}(H') = \frac{h(1-h)}{n}, \qquad P(\text{homoplasmic}) = h^n + (1-h)^n.$$

> [!tip] In plain words
> On average the child's fraction equals the mother's, but luck moves it, and more so when few copies pass. The last part is the chance that all $n$ founders are of one kind: half of the time for $h = 1/2$ and $n = 2$.

Over $g$ successive bottlenecks, $\mathbb{E}[H'(1-H') \mid H] = H(1-H)(1 - 1/n)$ gives

$$\mathrm{Var}(H_g) = h(1-h)\left[1 - \left(1 - \tfrac{1}{n}\right)^g\right],$$

and since $\mathbb{E}[H_g] = h$ for all $g$, the probability that the lineage eventually becomes homoplasmic mutant is $h$.

> [!tip] In plain words
> The spread between lineages grows with each bottleneck, fast at first, then leveling off at $h(1-h)$. By then nearly every lineage is pure, all mutant or all normal. A narrower bottleneck (smaller $n$) gets there sooner.

**Effective size.** With $N$ adults and equal sex ratio, $N_{\mathrm{mt}} = N/2$ transmitted copies against $2N$ autosomal copies: $N_{\mathrm{mt}} / N_{\mathrm{auto}} = 1/4$.

**Coalescent.** In a haploid [[Wright-Fisher Model]] of $N$ copies, two lineages pick the same parent with probability $1/N$ per generation, so their coalescence time is geometric with mean $N$ generations. With $k$ lineages, a merger happens at rate about $\binom{k}{2}/N$, and the time to the most recent common ancestor of $n$ sequences has expectation[^yang]

$$\mathbb{E}[T_{\mathrm{MRCA}}] = \sum_{k=2}^{n} \frac{N}{\binom{k}{2}} = 2N\left(1 - \frac{1}{n}\right).$$

> [!tip] In plain words
> Go back in time and add up the waiting times between mergers, from $n$ lineages down to one. Mergers come quickly while many pairs exist. The last wait, with two lineages left, takes $N$ generations on average, at least half of the total.

**Dating.** Two mtDNAs separated for $T$ years have accumulated differences on both branches: with $\mu$ substitutions per site per year, the expected divergence per site is $d \approx 2\mu T$, so $\hat T = d/(2\mu)$ ([[Molecular Clock]]).

## Computational representation

Maternal lines in a pedigree, the bottleneck distribution, and the assignment of samples to clades of a tree defined by shared variants. Pedigree, variants and clades are invented.

```python
from math import comb

# Invented pedigree: person -> (mother, father); None = founder
PEDIGREE = {
    "Ada": (None, None), "Bob": (None, None), "Cara": ("Ada", "Bob"), "Dev": ("Ada", "Bob"),
    "Eli": (None, None), "Fay": (None, None), "Gus": ("Cara", "Eli"), "Hana": ("Fay", "Dev"),
}


def maternal_line(person):
    """The person, their mother, her mother...: the only ancestors whose mtDNA they carry."""
    while person is not None:
        yield person
        person = PEDIGREE[person][0]


def bottleneck(h: float, n: int) -> list[float]:
    """P(offspring carries k of n founding copies mutant), k = 0..n, mother at fraction h."""
    return [comb(n, k) * h**k * (1 - h)**(n - k) for k in range(n + 1)]


def summary(h: float, n: int, threshold: float = 0.6) -> tuple[float, float, float]:
    """P(homoplasmic), P(fraction >= threshold), and the SD of the offspring fraction."""
    dist = bottleneck(h, n)
    homoplasmic = dist[0] + dist[n]
    above = sum(p for k, p in enumerate(dist) if k / n >= threshold)
    sd = (h * (1 - h) / n) ** 0.5
    return round(homoplasmic, 4), round(above, 4), round(sd, 3)


# Invented variant sets (relative to a reference) and clades defined by them
CLADES = {"X": {"v1"}, "X1": {"v1", "v2"}, "X1a": {"v1", "v2", "v5"}, "Y": {"v3"}, "Y2": {"v3", "v4"}}


def assign(variants: set[str]) -> str:
    """Deepest clade whose defining variants the sample carries ('root' if none)."""
    hits = [c for c, defining in CLADES.items() if defining <= variants]
    return max(hits, key=lambda c: len(CLADES[c]), default="root")


print(list(maternal_line("Gus")), list(maternal_line("Hana")))
for n in (10, 100):
    print(n, summary(0.3, n))
samples = {"s1": {"v1", "v2", "v5", "v9"}, "s2": {"v1", "v6"}, "s3": {"v3", "v4"}, "s4": {"v7"}}
print({s: assign(v) for s, v in samples.items()}, len(samples["s1"] ^ samples["s3"]))
```

```text
['Gus', 'Cara', 'Ada'] ['Hana', 'Fay']
10 (0.0283, 0.0473, 0.145)
100 (0.0, 0.0, 0.046)
{'s1': 'X1a', 's2': 'X', 's3': 'Y2', 's4': 'root'} 6
```

Hana's father Dev is Ada's son, yet Hana carries Fay's mtDNA, not Ada's. For $n = 100$ both probabilities round to 0 (about $3 \times 10^{-16}$ and $5 \times 10^{-10}$). Private variants such as `v9` do not change a clade assignment; `s1` and `s3` differ at 6 sites. Real haplogroup assignment walks a published tree of defining mutations and must tolerate missing or recurrent ones.

## Worked example

> [!example] Three children of a heteroplasmic mother (toy model)
> A mother carries a variant at $h = 0.3$ in her germline. Assume each child's mtDNA descends from $n = 10$ founding copies.
> 1. **Distribution.** $P(K = k) = \binom{10}{k} 0.3^k 0.7^{10-k}$ for $k = 0, \dots, 10$: `0.028, 0.121, 0.233, 0.267, 0.200, 0.103, 0.037, 0.009, 0.001, 0.000, 0.000`.
> 2. **Low fractions.** $P(H' \le 0.1) = 0.028 + 0.121 = 0.149$: about one child in seven carries at most 10%, and one in 36 none at all.
> 3. **High fractions.** $P(H' \ge 0.6) = 0.047$: about one child in 21 carries 60% or more, twice the mother's level. If, for illustration, a tissue were affected above 60%, an unaffected mother could have an affected child.
> 4. **Spread.** The standard deviation is $\sqrt{0.3 \times 0.7/10} = 0.145$; with $n = 100$ it would be $0.046$ and both tails would vanish. Different fractions among siblings are expected under the model, not a sign of sample swaps.

## Common misconceptions

> [!warning] "Mitochondrial Eve was the only woman alive"
> The single ancestor of the sampled mtDNAs[^cann] is where maternal lineages coalesce. Other women of her time have descendants today; their mitochondrial lines simply died out (a man, or no daughters, ends a line).

> [!warning] "An mtDNA test tells you your ancestry"
> It tells you about one ancestor per generation, the strictly maternal line, out of up to $2^g$ genealogical ancestors $g$ generations back.

> [!warning] "The reference mtDNA is the ancestral or typical human sequence"
> The revised Cambridge sequence is one individual's sequence, with its rare alleles kept on purpose and its numbering preserved.[^andrews] Some reported "variants" are the reference being unusual.

## Exercises

> [!question] Exercise 1 (L2)
> In the pedigree of the code (Ada and Bob have Cara and Dev; Cara and Eli have Gus; Fay and Dev have Hana), who carries Ada's mtDNA? If Dev has a mitochondrial disease variant, which of his relatives can inherit it from him?

> [!success]- Solution
> Ada, Cara, Dev and Gus (through Cara). Hana carries Fay's mtDNA. Dev transmits mtDNA to nobody: none of his descendants inherits the variant from him, though his mother and siblings may share it.

> [!question] Exercise 2 (L2)
> A mother has $h = 0.5$; each child is founded by $n = 4$ copies. What is the probability that a child is homoplasmic (either way), and that it is still heteroplasmic?

> [!success]- Solution
> $P(\text{homoplasmic}) = 0.5^4 + 0.5^4 = 0.125$, so heteroplasmic with probability $0.875$. With so small a bottleneck, one child in eight has lost the mixture in a single generation.

> [!question] Exercise 3 (L3, Python)
> Iterate the bottleneck ($n = 10$, starting at $h = 0.3$) as a Markov chain on $K = 0, \dots, 10$. After $g = 1, 5, 20, 50$ generations, report the probabilities of loss and fixation, the mean and the variance, and check the variance formula.

> [!success]- Solution
> ```python
> from math import comb
> def bottleneck(h, n):
>     return [comb(n, k) * h**k * (1 - h)**(n - k) for k in range(n + 1)]
> def step(dist):
>     n = len(dist) - 1
>     new = [0.0] * (n + 1)
>     for k, p in enumerate(dist):
>         for j, q in enumerate(bottleneck(k / n, n)):
>             new[j] += p * q
>     return new
> n, h = 10, 0.3
> dist = [0.0] * (n + 1)
> dist[3] = 1.0
> for g in range(1, 51):
>     dist = step(dist)
>     if g in (1, 5, 20, 50):
>         mean = sum(k / n * p for k, p in enumerate(dist))
>         var = sum((k / n - mean) ** 2 * p for k, p in enumerate(dist))
>         print(g, round(dist[0], 3), round(dist[n], 3), round(mean, 3), round(var, 4),
>               round(h * (1 - h) * (1 - (1 - 1 / n) ** g), 4))
> # 1 0.028 0.0 0.3 0.021 0.021
> # 5 0.311 0.029 0.3 0.086 0.086
> # 20 0.631 0.232 0.3 0.1845 0.1845
> # 50 0.697 0.297 0.3 0.2089 0.2089
> ```
> The mean stays at 0.3, the variance matches the formula, and lineages end homoplasmic: mutant with probability tending to $h = 0.3$, normal with $0.7$.

> [!question] Exercise 4 (L3, Python)
> Simulate the genealogy of $n = 10$ mtDNAs backwards in a haploid Wright-Fisher population of $N = 50$ copies (each generation, every lineage picks a parent uniformly at random). Compare the mean $T_{\mathrm{MRCA}}$ with $2N(1 - 1/n)$, and the mean pairwise coalescence time with $N$.

> [!success]- Solution
> ```python
> import random
> random.seed(3)
> def tmrca(n_sample, n_pop):
>     lineages, t = n_sample, 0
>     while lineages > 1:
>         t += 1
>         lineages = len({random.randrange(n_pop) for _ in range(lineages)})   # parents picked this generation
>     return t
> N, n = 50, 10
> times = [tmrca(n, N) for _ in range(4000)]
> print(round(sum(times) / len(times), 1), 2 * N * (1 - 1 / n))
> pair = [tmrca(2, N) for _ in range(4000)]
> print(round(sum(pair) / len(pair), 1), N)
> # 88.9 90.0
> # 50.5 50
> ```
> The simulation agrees with the formulas. More than half of the expected depth (the term $N/\binom{2}{2} = N$) is the wait for the last two lineages to merge, which is why the age of one locus's common ancestor is so variable.

> [!question] Exercise 5 (L3)
> Two complete mtDNAs (16,569 sites) differ at 60 positions. With an assumed rate of $1.7 \times 10^{-8}$ substitutions per site per year (illustrative), estimate their divergence time, and list three reasons the estimate is uncertain.

> [!success]- Solution
> $d = 60 / 16{,}569 = 0.00362$; $\hat T = d / (2\mu) \approx 106{,}500$ years. Uncertainty: the rate itself must be calibrated (fossils, archaeology or pedigrees) and is the main source of error; mutations are a Poisson process, so 60 differences carry about $\sqrt{60} \approx 8$ of counting noise; and one rate for all sites is a simplification: if some sites evolve much faster, they saturate and the count underestimates the changes ([[Molecular Clock]]).

## Mastery checklist

- [ ] 1 Recognized: I can state the size and gene content of human mtDNA and that it is maternally inherited.
- [ ] 2 Understood: I can explain heteroplasmy, segregation and the bottleneck, and why mtDNA traces one maternal line.
- [ ] 3 Practiced: I can compute bottleneck distributions, maternal lines, effective size ratios and coalescent expectations in Python.
- [ ] 4 Applied: I called mitochondrial variants as fractions from a real BAM, against a stated reference, and assigned the sample to a clade of a published tree.
- [ ] 5 Explained: I can teach what "mitochondrial Eve" means and does not mean, and the pitfalls of mtDNA pipelines (reference choice, NUMTs, haploid calls).

## References

[^anderson]: [[Anderson 1981 - Sequence and Organization of the Human Mitochondrial Genome]], *Nature* 290:457-465.
[^alberts14]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), ch. 14 "Energy Conversion: Mitochondria and Chloroplasts" (the genetic systems of mitochondria, many copies per organelle and per cell, cytoplasmic and maternal inheritance, segregation of mixed organelle genomes, gene transfer to the nucleus).
[^griffiths]: [[An Introduction to Genetic Analysis (Griffiths)]], 7th ed. (2000), treatment of extranuclear inheritance (cells with mixed organelle genomes and their segregation).
[^ncbi]: [[NCBI Genetic Codes]], translation table 2 (vertebrate mitochondrial code).
[^hts]: [[GA4GH hts-specs]], `VCFv4.5`, §1.6.2 "Genotype fields" (GT, haploid calls such as on the mitochondrion).
[^cann]: [[Cann 1987 - Mitochondrial DNA and Human Evolution]], *Nature* 325:31-36, abstract.
[^andrews]: [[Andrews 1999 - Reanalysis and Revision of the Cambridge Reference Sequence for Human Mitochondrial DNA]], *Nature Genetics* 23:147.
[^yang]: [[Molecular Evolution (Yang)]], the coalescent (coalescence times in a Wright-Fisher population).
