---
aliases:
  - Microbial Community
  - Microbial Communities
  - Écologie microbienne
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Microorganism]]"
  - "[[Bacterial Growth]]"
  - "[[Microbial Metabolism]]"
  - "[[16S Ribosomal RNA]]"
related:
  - "[[Microbial Taxonomy]]"
  - "[[Microbiome]]"
  - "[[Metagenomics]]"
  - "[[Bacteriophage]]"
  - "[[Horizontal Gene Transfer]]"
  - "[[Taxonomic Classification]]"
  - "[[Amplicon Sequence Variant]]"
  - "[[Compositional Data Analysis]]"
  - "[[Shannon Entropy]]"
  - "[[Lotka-Volterra Model]]"
  - "[[Logistic Growth]]"
projects: []
sources:
  - "[[Stewart 2012 - Growing Unculturable Bacteria]]"
  - "[[Lloyd 2018 - Phylogenetically Novel Uncultured Microbial Cells Dominate Earth Microbiomes]]"
  - "[[Gloor 2017 - Microbiome Datasets Are Compositional]]"
  - "[[Daims 2015 - Complete Nitrification by Nitrospira Bacteria]]"
  - "[[Korem 2015 - Growth Dynamics of Gut Microbiota Inferred from Single Metagenomic Samples]]"
  - "[[Mathematical Biology (Murray)]]"
  - "[[Microbiology (OpenStax)]]"
  - "[[Hug 2016 - A New View of the Tree of Life]]"
---

# Microbial Ecology

> [!abstract]
> Microbes live in mixed communities where each population occupies a niche defined by what it eats and what it excretes, and where neighbours feed, poison and prey on each other. Most of them have never grown in a laboratory, so their ecology is read from sequences.

## Definition

**Microbial ecology** is the study of microorganisms in their environment: which populations are present, which **niches** they occupy (the set of conditions and resources in which a population can persist), how they interact, and what they do to the chemistry of the habitat. Because most microbes have no cultured representative,[^lloyd] it is largely practised through **culture-independent** methods: sequence the DNA of the community and infer who is there and what they can do ([[Metagenomics]], [[16S Ribosomal RNA]]).

## Why it matters

- **It is the source of most sequence data about microbes.** Amplicon and shotgun datasets are samples of communities, not of organisms; every analysis choice downstream (rarefaction, normalization, diversity) is an ecological choice ([[Microbiome]]).
- **Communities, not organisms, perform the processes.** A pathway can be split across populations that exchange intermediates, so a genome that lacks a step is not evidence that the step is missing from the habitat ([[Microbial Metabolism]]).
- **The data are compositional.** Sequencing imposes a fixed total, so abundances are relative and only ratios carry information; ignoring this produces spurious correlations and false "changes".[^gloor]
- **The uncultured majority is the reason this field is computational.** Uncultured genera may hold about 81 % of microbial cells and uncultured phyla about 25 %.[^lloyd] For those organisms, the only phenotype available is the one predicted from a genome.

## Core (L2)

### Community, population, niche

A **community** is the set of populations sharing a habitat; a **population** is the cells of one type (in sequence terms, one taxon or one [[Amplicon Sequence Variant|variant]]). A population's **niche** is set mainly by its metabolism: which electron donor and acceptor it uses, which carbon source, in which range of temperature, pH, salinity and oxygen ([[Microbial Metabolism]]).[^m8] Two populations with the same niche in the same habitat compete, and in a constant environment the better competitor excludes the other (Exercise 4); coexistence requires that they differ in some resource, place or time.

### Interactions, by their signs

Each interaction is summarized by its effect on the two partners:

| Interaction | Signs | Microbial example |
|---|---|---|
| Competition | $-/-$ | two heterotrophs on the same sugar |
| Predation / parasitism | $+/-$ | a phage lysing its host ([[Bacteriophage]]); *Bdellovibrio* |
| Mutualism (syntrophy) | $+/+$ | fermenters feeding hydrogen to methanogens |
| Commensalism | $+/0$ | a strain growing on another's waste product |
| Amensalism | $-/0$ | an antibiotic producer inhibiting neighbours ([[Antibiotic]]) |

**Cross-feeding** is the workhorse of microbial communities: the waste of one population is the substrate of the next, and chains of such steps run the carbon, nitrogen and sulfur cycles.

```mermaid
flowchart LR
    P["Polymer<br/>(cellulose, protein)"] --> F["Fermenters<br/>sugars → acids, H₂, CO₂"]
    F -->|"acetate"| A["Acetoclastic methanogens<br/>→ CH₄"]
    F -->|"H₂ + CO₂"| M["Hydrogenotrophic methanogens<br/>→ CH₄"]
    M -.->|"keeps H₂ low,<br/>makes fermentation favourable"| F
```

The dashed arrow is the point: removing hydrogen keeps the fermentation step thermodynamically possible, so neither partner grows well alone. A community can therefore do what none of its members can, and a single genome can look incomplete while the community is not.

### Niches can be narrower, or wider, than expected

Ecological roles inferred from culture are often wrong in detail. Nitrification was long taught as a two-step process split between two guilds (ammonia to nitrite, nitrite to nitrate), until *Nitrospira* bacteria performing both steps in one organism were found,[^daims] a reminder that "who does what" is a hypothesis to test, not a fact to assume.

### Why most microbes are not in culture

Plate a natural sample and count: the colonies are a small fraction of the cells seen under the microscope, the **great plate count anomaly**.[^stewart] The non-growing cells are not usually dead, and "unculturable" means that current techniques fail, not that growth is impossible: the usual explanation is that the laboratory fails to reproduce essential aspects of the organism's environment.[^stewart] Known obstacles and remedies:

| Obstacle | Remedy that has worked |
|---|---|
| Missing growth factors made by neighbours (for instance siderophores) | co-culture with the neighbouring strain[^stewart] |
| Medium far too rich, or the wrong electron donor or acceptor | dilute media, simulated natural conditions[^stewart] |
| Very slow growth, or growth only in small populations | microcultivation and long incubation[^stewart] |

The consequence for bioinformatics is structural: the reference databases are biased towards what grows on plates, so a large part of the sequences in a real sample has no close cultured relative ([[Taxonomic Classification]]), and the deep structure of the tree of life had to be filled in with genomes reconstructed from environmental DNA.[^hug]

### Describing a community in numbers

Three summaries of one sample (**alpha diversity**), computed on relative abundances $p_i$ of $S$ taxa:

- **Richness** $S$: how many taxa are present. Very sensitive to sequencing depth and to the clustering threshold.
- **Shannon index** $H = -\sum_i p_i \ln p_i$: combines richness and evenness, the same quantity as [[Shannon Entropy]] in information theory.
- **Simpson index** $\lambda = \sum_i p_i^2$: the probability that two reads drawn at random come from the same taxon; $1 - \lambda$ is the usual diversity form.

Comparing two samples (**beta diversity**) means measuring how different their compositions are, with a distance appropriate to compositional data.[^gloor]

## Advanced (L3)

- **Compositions, not quantities.** A sequencer returns a fixed number of reads, so the data are relative abundances constrained to sum to one. If one taxon's absolute abundance falls, every other taxon's relative abundance rises, with no biological change ([[Compositional Data Analysis]]).[^gloor] Correlations computed on raw proportions are therefore biased towards spurious negative associations, and "differential abundance" needs log-ratio methods or an external measurement of total load (Exercise 5).
- **Activity is not abundance.** A dormant population can hold a large share of the DNA. Shotgun data carry an independent signal of in-situ growth: in a growing population, coverage peaks at the replication origin and dips at the terminus, and the peak-to-trough ratio estimates the growth rate; for several species that ratio, not relative abundance, was associated with disease.[^korem] See [[Bacterial Growth]].
- **Predation shapes diversity.** Phages lyse the most abundant hosts first, which limits any single population and keeps diversity high ([[Bacteriophage]]); the same mortality moves genes between hosts ([[Horizontal Gene Transfer]]). Microbial communities are therefore not only competitive networks but also predator-prey systems ([[Lotka-Volterra Model]]).[^murray]
- **Function can be more stable than taxonomy.** Two samples with very different taxa can carry the same pathways, since a niche can be filled by different organisms. Reporting functional profiles alongside taxonomic ones is standard practice for this reason ([[Metagenomics]]).
- **Spatial structure changes everything.** Diffusion gradients, biofilms and particles create microscale niches: an oxic surface micrometres from an anoxic interior. A bulk sample averages over all of them, which is why aggregate profiles can look impossible thermodynamically.

## Mathematical representation

**Diversity as an expectation.** With $p_i$ the relative abundance of taxon $i$ and $S$ the number of taxa, Hill numbers unify the usual indices:

$$^{q}\!D = \left( \sum_{i=1}^{S} p_i^{\,q} \right)^{1/(1-q)}, \qquad q \neq 1,$$

with $^{0}\!D = S$ (richness), $^{1}\!D = e^{H}$ (the limit $q \to 1$, exponential of Shannon) and $^{2}\!D = 1/\lambda$ (inverse Simpson). Larger $q$ weights abundant taxa more. **Evenness** is $J = H / \ln S \in [0, 1]$, equal to 1 when all taxa are equally abundant.

> [!tip] In plain words
> An "effective" number of taxa: how many equally common taxa would give the same diversity. With $q = 2$, two taxa at 50 % each count as 2, but two taxa at 90 % and 10 % count as only about 1.2.

**Competition for one niche.** The Lotka-Volterra competition model extends [[Logistic Growth]] to two populations $N_1, N_2$ with intrinsic rates $r_i$, carrying capacities $K_i$ and competition coefficients $\alpha_{12}, \alpha_{21}$ (the effect of one individual of the other species, in units of one's own):[^murray]

$$\frac{dN_1}{dt} = r_1 N_1 \left( 1 - \frac{N_1 + \alpha_{12} N_2}{K_1} \right), \qquad
\frac{dN_2}{dt} = r_2 N_2 \left( 1 - \frac{N_2 + \alpha_{21} N_1}{K_2} \right).$$

> [!tip] In plain words
> Each population grows until its environment is full. The other species takes up room too: each of its individuals counts as $\alpha$ of one's own. When the total reaches $K_1$, the bracket is zero and species 1 stops growing.

Setting both derivatives to zero gives the coexistence equilibrium

$$N_1^{*} = \frac{K_1 - \alpha_{12} K_2}{1 - \alpha_{12}\alpha_{21}}, \qquad N_2^{*} = \frac{K_2 - \alpha_{21} K_1}{1 - \alpha_{12}\alpha_{21}},$$

which is positive and stable when $K_1 > \alpha_{12} K_2$ and $K_2 > \alpha_{21} K_1$ (together they imply $\alpha_{12}\alpha_{21} < 1$): each population limits itself more than it limits the other, the formal version of "coexistence requires different niches". When both inequalities are reversed, one population excludes the other and which one wins depends on the starting point; when only one holds, the same population always wins.

> [!tip] In plain words
> The numbers at which neither population changes any more. With both $K$ at 100 and both $\alpha$ at 0.5, each species settles at 50 divided by 0.75, about 67: fewer than alone, but more in total.

## Computational representation

A community profile is a vector of counts per taxon, one column per sample (an OTU or ASV table). The two computations below are the ones every microbiome analysis starts with: summarize a sample, and simulate the competition that shapes it.

```python
import math

profile = {"Bacteroides": 420, "Prevotella": 300, "Faecalibacterium": 150,
           "Akkermansia": 80, "Methanobrevibacter": 50}  # invented read counts


def richness(counts: dict[str, int]) -> int:
    return sum(1 for c in counts.values() if c > 0)


def shannon(counts: dict[str, int]) -> float:
    """Shannon entropy (natural log) of relative abundances."""
    n = sum(counts.values())
    return -sum(c / n * math.log(c / n) for c in counts.values() if c > 0)


def simpson(counts: dict[str, int]) -> float:
    """Probability that two reads drawn with replacement come from the same taxon."""
    n = sum(counts.values())
    return sum((c / n) ** 2 for c in counts.values())


def compete(r1, r2, K1, K2, a12, a21, n1=10.0, n2=10.0, dt=0.01, steps=40000):
    """Euler integration of the Lotka-Volterra competition model."""
    for _ in range(steps):
        d1 = r1 * n1 * (1 - (n1 + a12 * n2) / K1)
        d2 = r2 * n2 * (1 - (n2 + a21 * n1) / K2)
        n1, n2 = n1 + dt * d1, n2 + dt * d2
    return round(n1, 1), round(n2, 1)


even = {k: 200 for k in profile}
for name, prof in (("profile", profile), ("even", even)):
    h = shannon(prof)
    print(name, richness(prof), round(h, 3), round(simpson(prof), 3),
          round(h / math.log(richness(prof)), 3))

print(compete(1.0, 0.8, 1000, 1000, 0.5, 0.6))   # weak competition
print(compete(1.0, 0.8, 1000, 1000, 1.2, 1.4))   # strong competition
a12, a21, K1, K2 = 0.5, 0.6, 1000, 1000
print(round((K1 - a12 * K2) / (1 - a12 * a21), 1), round((K2 - a21 * K1) / (1 - a12 * a21), 1))
```

```text
profile 5 1.362 0.298 0.846
even 5 1.609 0.2 1.0
(714.3, 571.4)
(1000.0, 0.0)
714.3 571.4
```

Same richness (5), different Shannon index: diversity is not a count, it is a count weighted by evenness, and the even community reaches the maximum $H = \ln 5 = 1.609$ with evenness 1. The simulation reproduces the analytic equilibrium exactly for weak competition (here $K_1 = K_2$, so both conditions reduce to $\alpha_{12} < 1$ and $\alpha_{21} < 1$) and gives exclusion for strong competition.

## Worked example

> [!example] Reading a 16S profile of two gut samples (invented)
> Sample A: 420, 300, 150, 80, 50 reads for five taxa. Sample B: 200 reads each for the same five.
>
> 1. **Richness** is 5 in both: the taxa present are identical, so richness alone says the samples are the same.
> 2. **Shannon** is 1.362 (A) against 1.609 (B), and **evenness** 0.846 against 1.0: B spreads its reads evenly, A is dominated by two taxa. The difference is in the distribution, not in the membership.
> 3. **Simpson** 0.298 against 0.200: two reads drawn from A come from the same taxon 30 % of the time, from B 20 %.
> 4. **What this is not.** These are read fractions. If sample A came from a gut with ten times the total microbial load of B, both are compatible with A having more cells of every taxon.[^gloor] Nothing in the table measures load.
> 5. **Next question.** Do the two profiles differ because a taxon grew, or because another shrank? Only an absolute measurement (cell counts, spike-in) or an activity signal such as peak-to-trough coverage ratios answers it.[^korem]

## Common misconceptions

> [!warning] "Unculturable means it cannot be grown"
> It means current methods fail to grow it; co-culture, dilute media simulating the natural environment and microcultivation have brought many such organisms into culture.[^stewart] The non-growing cells on a plate are mostly alive.

> [!warning] "Relative abundances show which populations changed"
> They cannot, by themselves. The values are constrained to sum to one, so a drop in one taxon raises every other proportion with no biological change.[^gloor] Interpreting them requires log-ratio methods or an external measure of total load.

> [!warning] "More taxa means more diverse"
> Richness ignores evenness. A sample with 100 taxa of which one holds 99 % of the reads is less diverse by Shannon or Simpson than a sample with 20 even taxa. State which index you used.

> [!warning] "A genome missing a pathway step proves the step does not happen"
> Communities split pathways between populations and exchange intermediates, so the step may be done by a neighbour. Conversely, assuming a fixed division of labour can be wrong even for textbook processes: complete nitrifiers perform in one organism what was thought to need two guilds.[^daims]

## Exercises

> [!question] Exercise 1 (L2)
> Give the sign pair of each interaction and one microbial example: syntrophy, phage infection of a host, two strains using the same sugar, a strain growing on the acetate another excretes.

> [!success]- Solution
> Syntrophy $+/+$ (fermenters and hydrogenotrophic methanogens); phage infection $+/-$ (phage benefits, host lyses); same sugar $-/-$ (competition); growth on another's acetate $+/0$ (commensalism, if the producer is unaffected). Signs are a summary: the same pair of populations can change sign with conditions, for instance when a waste product accumulates to toxicity.

> [!question] Exercise 2 (L2)
> A soil sample contains about $2 \times 10^9$ cells per gram under the microscope but yields $1.5 \times 10^7$ colony-forming units per gram on a rich plate (invented values). Compute the culturable fraction and give two reasons for the gap that do not involve the cells being dead.

> [!success]- Solution
> $1.5 \times 10^7 / 2 \times 10^9 = 0.0075$, so 0.75 % form colonies. Reasons: the medium may lack a factor supplied in nature by neighbouring organisms (co-culture restores growth for some), and a rich plate is far from the dilute, slow conditions of soil; slow growers may also need weeks rather than days.[^stewart] Most non-growing cells are metabolically active, not dead.[^stewart]

> [!question] Exercise 3 (L2, Python)
> Two samples have counts `{"A": 900, "B": 50, "C": 50}` and `{"A": 340, "B": 330, "C": 330}` (invented). Compute richness, Shannon, Simpson and evenness for both and say which is more diverse and why.

> [!success]- Solution
> Using `shannon`, `simpson` and `richness` above: both have richness 3. The first gives $H \approx 0.39$, $\lambda \approx 0.82$, $J \approx 0.36$; the second $H \approx 1.10$, $\lambda \approx 0.33$, $J \approx 1.00$. The second is far more diverse although it contains the same number of taxa: the difference is evenness, which Shannon and Simpson capture and richness does not.

> [!question] Exercise 4 (L3, Python)
> Two populations share a niche exactly: $r_1 = r_2 = 1$, $K_1 = K_2 = 1000$, $\alpha_{12} = \alpha_{21} = 1$. Simulate from $(N_1, N_2) = (10, 10)$ and from $(30, 10)$ for 40 time units. Interpret with the stability condition.

> [!success]- Solution
> ```python
> print(compete(1.0, 1.0, 1000, 1000, 1.0, 1.0, n1=10, n2=10, steps=4000))
> print(compete(1.0, 1.0, 1000, 1000, 1.0, 1.0, n1=30, n2=10, steps=4000))
> ```
> Output: `(500.0, 500.0)` and `(750.0, 250.0)`. With $\alpha_{12}\alpha_{21} = 1$ the coexistence equilibrium is degenerate: the total converges to $K = 1000$ but the split is whatever the initial ratio was, and any perturbation moves it. Identical niches give no stable coexistence; persistent coexistence in a real community is evidence that the populations differ in resource, place or time.[^murray]

> [!question] Exercise 5 (L3, Python)
> A community holds taxa X, Y, Z with absolute abundances 100, 100, 800 before a treatment and 100, 100, 200 after it (invented): only Z changed. Compute the relative abundances before and after and explain what a naive reading of the table would claim.

> [!success]- Solution
> ```python
> before, after = {"X": 100, "Y": 100, "Z": 800}, {"X": 100, "Y": 100, "Z": 200}
> rel = lambda d: {k: round(v / sum(d.values()), 3) for k, v in d.items()}
> print(rel(before), rel(after))
> ```
> Output: `{'X': 0.1, 'Y': 0.1, 'Z': 0.8}` then `{'X': 0.25, 'Y': 0.25, 'Z': 0.5}`. A naive reading reports that X and Y increased by 150 %, although their absolute numbers never moved: the constraint that proportions sum to one transfers Z's loss to everyone else.[^gloor] Either measure total load separately, or analyse log-ratios, in which $\log(X/Y)$ is unchanged, as it should be.

> [!question] Exercise 6 (L3)
> You have shotgun metagenomes from a patient before and after an antibiotic course. Design the comparison so that "species X bloomed" is defensible, naming the artefacts each step removes.

> [!success]- Solution
> (1) Use the same extraction, library and depth for both samples, or subsample to a common depth, to remove depth effects on richness. (2) Add an external measurement of total microbial load (flow cytometry, qPCR or a spike-in) so that relative abundances can be converted into absolute ones, removing the compositional artefact of Exercise 5.[^gloor] (3) Analyse log-ratios rather than proportions as a cross-check.[^gloor] (4) Estimate in-situ replication from coverage peak-to-trough ratios, which distinguishes a population that is actually growing from one that merely survived the treatment that removed its competitors.[^korem] (5) Report the reference database and its version, since the taxon label depends on it ([[Microbial Taxonomy]]).

## Mastery checklist

- [ ] 1 Recognized: I can define a microbial community and a niche, and name the main interaction types.
- [ ] 2 Understood: I can explain cross-feeding, competitive exclusion and why most microbes do not grow on plates.
- [ ] 3 Practiced: I can compute richness, Shannon, Simpson and evenness, and simulate two-population competition.
- [ ] 4 Applied: I analysed a real community dataset and handled its compositional nature explicitly.
- [ ] 5 Explained: I can teach why function can be more stable than taxonomy, why abundance is not activity, and what the uncultured majority implies for reference databases.

## References

[^stewart]: [[Stewart 2012 - Growing Unculturable Bacteria]], *Journal of Bacteriology* 194(16):4151-4160 (the great plate count anomaly; "unculturable" as a limit of current methods; failure to reproduce the natural environment; co-culture, growth factors such as siderophores, simulated environments and microcultivation).
[^lloyd]: [[Lloyd 2018 - Phylogenetically Novel Uncultured Microbial Cells Dominate Earth Microbiomes]], *mSystems* 3(5):e00055-18 (about 81 % of microbial cells in uncultured genera, about 25 % in uncultured phyla).
[^gloor]: [[Gloor 2017 - Microbiome Datasets Are Compositional]], *Frontiers in Microbiology* 8:2224 (the total is set by the instrument, not the sample; analyses ignoring this mislead; log-ratio methods).
[^daims]: [[Daims 2015 - Complete Nitrification by Nitrospira Bacteria]], *Nature* 528(7583):504-509 (one organism performing both nitrification steps).
[^korem]: [[Korem 2015 - Growth Dynamics of Gut Microbiota Inferred from Single Metagenomic Samples]], *Science* 349(6252):1101-1106 (peak-to-trough coverage ratio as a growth rate; association with disease where relative abundance showed none).
[^murray]: [[Mathematical Biology (Murray)]], 3rd ed., Volume I, population models (competition and predator-prey systems, coexistence and exclusion).
[^m8]: [[Microbiology (OpenStax)]], ch. 8 "Microbial Metabolism" (classification by energy, electron and carbon source; aerobic and anaerobic respiration and fermentation).
[^hug]: [[Hug 2016 - A New View of the Tree of Life]], *Nature Microbiology* 1:16048 (1,011 of 3,083 genomes reconstructed from environmental samples; uncultivated lineages dominate the bacterial tree).
