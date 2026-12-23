---
aliases:
  - Sequence Evolution
  - Substitution Rate
  - dN/dS
  - Évolution moléculaire
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Mutation]]"
  - "[[Genetic Code]]"
  - "[[Silent Mutation]]"
  - "[[Missense Mutation]]"
  - "[[Genetic Drift]]"
  - "[[Natural Selection]]"
related:
  - "[[Neutral Theory of Molecular Evolution]]"
  - "[[Fixation Probability]]"
  - "[[Molecular Clock]]"
  - "[[Purifying Selection]]"
  - "[[Positive Selection]]"
  - "[[Jukes-Cantor Model]]"
  - "[[Nucleotide Substitution Model]]"
  - "[[Codon Substitution Model]]"
  - "[[McDonald-Kreitman Test]]"
  - "[[Codon Usage Bias]]"
  - "[[Evolutionary Constraint]]"
  - "[[Gene Duplication]]"
  - "[[Paralog]]"
  - "[[Substitution Matrix]]"
projects: []
sources:
  - "[[Kimura 1968 - Evolutionary Rate at the Molecular Level]]"
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Evolution (Futuyma)]]"
  - "[[Molecular Evolution (Yang)]]"
  - "[[Nei 1986 - Simple Methods for Estimating the Numbers of Synonymous and Nonsynonymous Nucleotide Substitutions]]"
---

# Molecular Evolution

> [!abstract]
> A mutation is a change in one individual's DNA; a substitution is a mutation that spread until the whole population carries it. Comparing substitution rates at synonymous and nonsynonymous sites shows how strongly selection filters changes to proteins.

## Definition

**Molecular evolution** is the change of DNA and protein sequences over generations, and the study of its rates and patterns.[^futuyma] Two words must be kept apart.[^hartl][^futuyma]

- A **mutation** is a heritable change in the DNA of one individual ([[Mutation]]). When it arises it is one copy among the $2N$ copies of a diploid population.
- A **substitution** is the replacement of one allele by another in a population or lineage: a mutation that reached **fixation**. Fixed differences between species are substitutions.

The rate of molecular evolution is the **substitution rate**, in substitutions per site per generation or per year. At coding sites it is measured separately for **synonymous** changes, which keep the amino acid ([[Silent Mutation]]), and **nonsynonymous** ones, which change it ([[Missense Mutation]]).

## Why it matters

- **Every comparison of sequences counts substitutions.** Distances between sequences, [[Substitution Matrix|substitution matrices]], [[Phylogenetic Tree|phylogenetic trees]] and [[Molecular Clock|molecular clocks]] all estimate how many substitutions separate two sequences, which is more than the differences seen (saturation).[^yang]
- **Detecting selection on proteins.** The ratio $\omega = d_N/d_S$ of nonsynonymous to synonymous substitution rates tells purifying selection, neutral evolution and positive selection apart, and is computed gene by gene in comparative genomics ([[Purifying Selection]], [[Positive Selection]], [[Codon Substitution Model]]).[^yang]
- **Conservation as a signal of function.** Sites where selection removes most changes evolve slowly; conservation scores used to annotate variants rely on this ([[Evolutionary Constraint]], [[Variant Annotation]]).[^futuyma]
- **The neutral null model.** Kimura's argument that most substitutions are neutral, fixed by drift, makes the neutral rate the baseline against which selection is tested ([[Neutral Theory of Molecular Evolution]]).[^kimura]

## Core (L2)

### From mutation to substitution

```mermaid
flowchart LR
    M["Mutation<br/>1 new copy among 2N"] --> P["Polymorphism<br/>segregating in the population"]
    P -->|"drift and selection<br/>(most new mutations)"| L["Lost"]
    P -->|"probability u"| F["Fixed: a substitution<br/>a difference between species"]
    classDef fix fill:#dcfce7,stroke:#15803d,color:#1f2937
    classDef lost fill:#fee2e2,stroke:#b91c1c,color:#1f2937
    class F fix
    class L lost
```

Each generation, $2N\mu$ new mutations arise at a site ($\mu$ per copy per generation), and each is eventually fixed with probability $u$. The substitution rate is therefore[^hartl]

$$k = 2N\mu \times u.$$

> [!tip] In plain words
> The number of mutations that appear each generation, times the chance that each one ends up taking over. If 100 appear per generation and 1 in 1,000 succeeds, one replaces the others every 10 generations on average.

For a **neutral** mutation, $u = 1/2N$ and $k = \mu$: the substitution rate equals the mutation rate, whatever the population size.[^kimura] (The derivation is Exercise 6 of [[Genetic Drift]].) Selection changes $u$, hence $k$. With Kimura's fixation probability ([[Fixation Probability]]), $k/\mu$ depends on the scaled selection coefficient $S = 4Ns$:[^hartl]

| $S = 4Ns$ | −40 | −4 | −1 | 0 | +1 | +4 | +40 |
|---|---:|---:|---:|---:|---:|---:|---:|
| $k/\mu$ | $1.7 \times 10^{-16}$ | 0.075 | 0.58 | 1 | 1.58 | 4.07 | 40 |

(Computed for $N = 10{,}000$ with `relative_rate` of the Computational representation.) Harmful mutations are almost never substituted, advantageous ones are substituted faster than they arise, and mutations with $|4Ns| \lesssim 1$ behave nearly as neutral ones.

### Functional constraint

Rates differ among genes and among sites within a gene: the more a change disrupts function, the more often selection removes it and the slower that site evolves.[^futuyma] Kimura's 1968 argument started from rates of amino acid substitution estimated from protein comparisons, which he found too high to be explained by selection alone and explained by the fixation of neutral mutations by drift.[^kimura] Slow sites are constrained sites; that inference underlies every conservation score.

### Counting substitutions between two sequences

Two species that diverged $t$ generations ago are separated by two lineages, each accumulating substitutions at rate $k$, so the expected number of substitutions per site between them is $d = 2kt$ ([[Molecular Clock]]). The proportion $p$ of differing sites underestimates $d$: a site hit twice counts once, and a site that changed back counts zero. Under the [[Jukes-Cantor Model]], where every base changes to each of the other three at the same rate,[^yang]

$$p = \tfrac34\left(1 - e^{-4d/3}\right) \quad\Longleftrightarrow\quad d = -\tfrac34\ln\!\left(1 - \tfrac43 p\right).$$

> [!tip] In plain words
> The first form says that visible differences level off at 75 %, however long the lineages evolve: by then, letters match only by luck. The second recovers the number of changes behind them: 30 % of differences stands for about 0.38 changes per site.

![[jukes-cantor-saturation.svg]]

*The curve is the Jukes-Cantor relation; the dots are the simulation of Exercise 4. Up to $d \approx 0.1$, $p \approx d$; then $p$ bends toward 3/4, the proportion of differences between unrelated random sequences, and the correction amplifies sampling noise. At $p = 3/4$ the logarithm diverges: unrelated random sequences already differ there, so the data no longer carry information about $d$.*

### Synonymous and nonsynonymous rates

The comparison of rates must account for opportunity: a coding sequence has fewer synonymous than nonsynonymous **sites** ([[Silent Mutation#Deeper (L2)]] counts them). The Nei-Gojobori method proceeds in four steps:[^nei]

1. **Sites.** Count synonymous sites $S$ and nonsynonymous sites $N$ in each sequence and average the two.
2. **Differences.** For each pair of aligned codons, count synonymous ($S_d$) and nonsynonymous ($N_d$) differences. When codons differ at two or three positions, the order of the changes matters, so average over the possible pathways, discarding those that pass through a stop codon.
3. **Proportions.** $p_S = S_d/S$ and $p_N = N_d/N$.
4. **Correction.** Apply the Jukes-Cantor formula to each: $d_S$ and $d_N$, substitutions per synonymous and per nonsynonymous site.

Their ratio $\omega = d_N/d_S$ compares the rate at which amino acid changes are fixed with the rate of changes invisible to the protein: $\omega < 1$, amino acid changes are removed ([[Purifying Selection]]); $\omega \approx 1$, they are as free as silent ones (neutral evolution); $\omega > 1$, they are favoured ([[Positive Selection]]).[^yang]

For most genes, $d_N$ is far below $d_S$, because most changes to a protein are harmful while many synonymous changes are nearly neutral.[^yang][^futuyma] Synonymous sites are a convenient neutral reference, not a perfect one ([[Codon Usage Bias]], [[Silent Mutation#Advanced (L3)]]).

## Advanced (L3)

- **Pathways and weights.** Nei and Gojobori gave the pathways between multiply-different codons equal weights; earlier methods weighted them, with essentially the same results. Their simulations showed accurate synonymous estimates unless the number of substitutions per site is very large, and a tendency of all methods to underestimate nonsynonymous substitutions when it is large.[^nei] Counting methods also ignore the transition bias and unequal codon usage, which codon substitution models estimate by maximum likelihood ([[Codon Substitution Model]]).[^yang]
- **Saturation of $d_S$.** Synonymous sites change fastest, so they saturate first: when $p_S$ approaches 3/4 the correction diverges and the variance of $\hat d_S$, about $p(1 - p)/[L(1 - 4p/3)^2]$ for $L$ sites by the delta method, explodes. Between distantly related species $d_S$, and hence $\omega$, is unreliable; $d_N$ remains informative for longer.
- **Averages hide adaptation.** A gene-wide $\omega$ averages over sites and lineages. A few positively selected codons in a gene otherwise under purifying selection give an average well below 1 (Exercise 5). Site models and branch models let $\omega$ vary across codons and lineages.[^yang]
- **Polymorphism versus divergence.** Within species, the same contrast applies to polymorphic sites; comparing the ratio of nonsynonymous to synonymous polymorphisms with that of fixed differences is the idea of the [[McDonald-Kreitman Test]].[^yang]

## Mathematical representation

- **Substitution rate.** $k = 2N\mu\,u(s)$, with Kimura's fixation probability of a new mutant $u(s) = \dfrac{1 - e^{-2s}}{1 - e^{-4Ns}}$ ($N$ the effective size, $s$ the selection coefficient).[^hartl] For small $s$, $k/\mu \approx \dfrac{S}{1 - e^{-S}}$ with $S = 4Ns$, which tends to 1 as $S \to 0$.
- **Divergence.** $d = 2kt$ substitutions per site between two sequences separated by $t$ generations on each lineage.
- **Jukes-Cantor.** Each base changes to each other base at rate $\alpha$; with $d = 3\alpha T$ the expected substitutions per site along a path of total length $T$, $P(\text{differ}) = \tfrac34(1 - e^{-4d/3})$, inverted as $\hat d = -\tfrac34\ln(1 - \tfrac43\hat p)$.[^yang] Delta method: $\operatorname{Var}(\hat d) \approx \dfrac{\hat p(1 - \hat p)}{L(1 - 4\hat p/3)^2}$.
- **Nei-Gojobori.** $S = \tfrac12\sum_k [s(c_k) + s(c'_k)]$, $N = 3L - S$; $S_d$, $N_d$ averaged over shortest pathways; $d_S = -\tfrac34\ln(1 - \tfrac43 S_d/S)$, $d_N = -\tfrac34\ln(1 - \tfrac43 N_d/N)$, $\omega = d_N/d_S$.[^nei]

## Computational representation

The Nei-Gojobori estimator in the standard library, for two aligned coding sequences without gaps or stop codons, and the function $k/\mu$ behind the table of the Core section. Site counting follows [[Silent Mutation#Computational representation]].

```python
from itertools import permutations
from math import exp, log

BASES = "TCAG"
CODONS = [a + b + c for a in BASES for b in BASES for c in BASES]
CODE = dict(zip(CODONS, "FFLLSSSSYY**CC*WLLLLPPPPHHQQRRRRIIIMTTTTNNKKSSRRVVVVAAAADDEEGGGG"))  # NCBI table 1


def syn_sites(codon: str) -> float:
    """Synonymous sites of a sense codon; changes to a stop count as nonsynonymous."""
    return sum(CODE[codon[:i] + b + codon[i + 1:]] == CODE[codon]
               for i in range(3) for b in BASES if b != codon[i]) / 3


def codon_differences(c1: str, c2: str) -> tuple[float, float]:
    """(synonymous, nonsynonymous) differences, averaged over the shortest pathways that avoid stops."""
    diff = [i for i in range(3) if c1[i] != c2[i]]
    paths = []
    for order in permutations(diff):
        cur, s, n = c1, 0, 0
        for i in order:
            nxt = cur[:i] + c2[i] + cur[i + 1:]
            if CODE[nxt] == "*":
                break                                   # pathway through a stop codon: discarded
            s, n, cur = s + (CODE[nxt] == CODE[cur]), n + (CODE[nxt] != CODE[cur]), nxt
        else:
            paths.append((s, n))
    return sum(p[0] for p in paths) / len(paths), sum(p[1] for p in paths) / len(paths)


def jukes_cantor(p: float) -> float:
    """Substitutions per site from the proportion p of differing sites (Jukes-Cantor)."""
    return -0.75 * log(1 - 4 * p / 3)


def nei_gojobori(cds1: str, cds2: str) -> dict[str, float]:
    """Nei-Gojobori estimates for two aligned coding sequences without gaps or stop codons."""
    pairs = [(cds1[i:i + 3], cds2[i:i + 3]) for i in range(0, len(cds1), 3)]
    S = sum(syn_sites(a) + syn_sites(b) for a, b in pairs) / 2
    N = 3 * len(pairs) - S
    Sd = sum(codon_differences(a, b)[0] for a, b in pairs)
    Nd = sum(codon_differences(a, b)[1] for a, b in pairs)
    dS, dN = jukes_cantor(Sd / S), jukes_cantor(Nd / N)
    return {"S": S, "N": N, "Sd": Sd, "Nd": Nd, "pS": Sd / S, "pN": Nd / N,
            "dS": dS, "dN": dN, "omega": dN / dS}


print(codon_differences("AGA", "CGT"), codon_differences("CAA", "GAA"), codon_differences("TGG", "TAC"))
cds1 = "ATGGCTCTAAAAGATTGTCACAGAGGTTTCACTCAAGAGCCATACGTTAACATCTGGCGC"   # invented, 20 codons
cds2 = "ATGGCCCTAAAGGATTGTCATCGTGGTTTCACTGAAGAGCCATACATTAACATCTGGCGC"
print({k: round(v, 3) for k, v in nei_gojobori(cds1, cds2).items()})


def relative_rate(N: int, s: float) -> float:
    """k / mu = 2N u(s), with Kimura's fixation probability u(s) of a new mutant (s = 0: neutral)."""
    if s == 0:
        return 1.0
    u = (1 - exp(-2 * s)) / (1 - exp(-4 * N * s))
    return 2 * N * u
```

```text
(1.0, 1.0) (0.0, 1.0) (0.0, 2.0)
{'S': 11.667, 'N': 48.333, 'Sd': 4.0, 'Nd': 3.0, 'pS': 0.343, 'pN': 0.062, 'dS': 0.458, 'dN': 0.065, 'omega': 0.141}
```

`TGG` → `TAC` has one valid pathway: through `TAG` it would pass a stop codon, so only `TGG → TGC → TAC` (Trp → Cys → Tyr) counts, two nonsynonymous steps. Published tools differ in such conventions (stop codons, ambiguous bases, gaps), so check them before comparing numbers between tools.

## Worked example

> [!example] $d_N/d_S$ for two invented 20-codon sequences
> ```text
> seq1 ATG GCT CTA AAA GAT TGT CAC AGA GGT TTC ACT CAA GAG CCA TAC GTT AAC ATC TGG CGC
> seq2 ATG GCC CTA AAG GAT TGT CAT CGT GGT TTC ACT GAA GAG CCA TAC ATT AAC ATC TGG CGC
>            s       s           s x x             n               n
> s synonymous, n nonsynonymous, x two differences in one codon (pathways in step 3)
> ```
> 1. **Sites.** Averaged over both sequences, $S = 11.667$ synonymous and $N = 48.333$ nonsynonymous sites of 60: under a fifth of the sites are synonymous.
> 2. **Single-position differences.** GCT → GCC (Ala), AAA → AAG (Lys) and CAC → CAT (His) are synonymous; CAA → GAA (Gln → Glu) and GTT → ATT (Val → Ile) are nonsynonymous.
> 3. **Two-position difference.** AGA → CGT can go through CGA (Arg → Arg → Arg: 2 synonymous) or through AGT (Arg → Ser → Arg: 2 nonsynonymous). The average counts 1 of each.
> 4. **Totals.** $S_d = 4$, $N_d = 3$; $p_S = 4/11.667 = 0.343$, $p_N = 3/48.333 = 0.062$.
> 5. **Correction.** $d_S = -\tfrac34\ln(1 - \tfrac43 \times 0.343) = 0.458$ (34% more than $p_S$), $d_N = 0.065$ (5% more than $p_N$).
> 6. **Ratio.** $\omega = 0.065/0.458 = 0.14$: amino acid changes were fixed at about a seventh of the rate of silent ones, a signature of purifying selection. With 20 codons, the sampling error is so large that this is only an illustration; real estimates use whole genes.

## Common misconceptions

> [!warning] "The substitution rate equals the mutation rate"
> Only for neutral mutations.[^kimura] Harmful mutations are substituted far more slowly than they arise, advantageous ones faster: $k = 2N\mu u$, and $u$ depends on selection.

> [!warning] "Larger populations accumulate more neutral substitutions because they produce more mutations"
> They produce $2N\mu$ mutations per generation, but each is fixed with probability $1/2N$: the neutral rate $\mu$ does not depend on $N$.[^kimura]

> [!warning] "$\omega < 1$ means the gene is not under selection"
> It means the opposite: selection removes most amino acid changes ([[Purifying Selection]]). Neutral evolution corresponds to $\omega \approx 1$.

> [!warning] "No $\omega > 1$, no adaptation"
> A gene-wide $\omega$ averages over all codons and lineages; positive selection on a few sites is diluted by purifying selection on the others (Exercise 5).[^yang]

## Exercises

> [!question] Exercise 1 (L2)
> Two species differ at 12 of 1,000 aligned neutral sites. Assuming an invented neutral rate of $10^{-9}$ substitutions per site per year in each lineage, estimate the time since they diverged.

> [!success]- Solution
> $\hat d = -\tfrac34\ln(1 - \tfrac43 \times 0.012) = 0.0121$, barely above $p$ at this small distance. Two lineages accumulate substitutions, so $d = 2kt$ and $t = 0.0121/(2 \times 10^{-9}) \approx 6.05$ million years. Forgetting the factor 2 doubles the estimate.

> [!question] Exercise 2 (L2)
> A gene has $S = 30$ synonymous and $N = 90$ nonsynonymous sites. Two orthologs show $S_d = 6$ and $N_d = 3$. Compute $d_S$, $d_N$ and $\omega$, and interpret.

> [!success]- Solution
> $p_S = 0.2$, $d_S = -\tfrac34\ln(1 - 0.2667) = 0.233$; $p_N = 0.0333$, $d_N = 0.0341$; $\omega = 0.147$. Nonsynonymous sites evolve at about 15% of the synonymous rate: purifying selection. Comparing raw counts ($3$ versus $6$) would suggest a ratio of 0.5, because it ignores that there are three times more nonsynonymous sites.

> [!question] Exercise 3 (L2, Python)
> With `relative_rate` from the code above, compute $k/\mu$ for a population of $N = 1{,}000$ and $s = -0.01, -0.001, -0.0001, 0.0001, 0.001, 0.01$. Which of these mutations behave as nearly neutral?

> [!success]- Solution
> ```python
> for s in (-0.01, -0.001, -0.0001, 0.0001, 0.001, 0.01):
>     print(s, f"{relative_rate(1000, s):.3g}")
> ```
> ```text
> -0.01 1.72e-16
> -0.001 0.0747
> -0.0001 0.813
> 0.0001 1.21
> 0.001 4.07
> 0.01 39.6
> ```
> With $|s| = 10^{-4}$, $|4Ns| = 0.4$ and $k/\mu$ stays within 20% of 1: nearly neutral. The same $s = -10^{-4}$ in a population of $10^4$ ($4Ns = -4$) gives 0.075 (table above): whether a mutation is "effectively neutral" depends on $Ns$, not on $s$ alone.

> [!question] Exercise 4 (L3, Python)
> Continuing the code above, simulate saturation: evolve a random 3,000-nt sequence by $dL$ random substitutions (each to one of the three other bases) for $d$ from 0.1 to 2, and compare the observed $p$ and the Jukes-Cantor estimate with the true $d$.

> [!success]- Solution
> ```python
> import random
>
> rng = random.Random(42)
> L = 3000
> anc = "".join(rng.choice("ACGT") for _ in range(L))
>
> def evolve(seq: str, events: int, rng: random.Random) -> str:
>     s = list(seq)
>     for _ in range(events):
>         i = rng.randrange(len(s))
>         s[i] = rng.choice([b for b in "ACGT" if b != s[i]])
>     return "".join(s)
>
> for d in (0.1, 0.25, 0.5, 0.75, 1.0, 1.5, 2.0):
>     other = evolve(anc, round(d * L), rng)
>     p = sum(a != b for a, b in zip(anc, other)) / L
>     print(f"true d={d:4.2f} p={p:.3f} JC={jukes_cantor(p):.3f}")
> ```
> ```text
> true d=0.10 p=0.092 JC=0.098
> true d=0.25 p=0.214 JC=0.252
> true d=0.50 p=0.359 JC=0.489
> true d=0.75 p=0.467 JC=0.730
> true d=1.00 p=0.557 JC=1.019
> true d=1.50 p=0.656 JC=1.560
> true d=2.00 p=0.689 JC=1.886
> ```
> The raw $p$ falls ever further behind $d$ (0.689 for a true 2.0), while the correction recovers $d$ on average. At $d = 2$ the estimate is already off by 6% with 3,000 sites: near saturation, a few more or fewer differences change $\hat d$ a lot. The data follow the Jukes-Cantor model here because they were simulated under it; real sequences need a model that fits them ([[Nucleotide Substitution Model]]).

> [!question] Exercise 5 (L3)
> A gene of 300 codons has 280 codons under purifying selection with $\omega = 0.1$ and 20 under positive selection with $\omega = 3$. Assuming the same synonymous rate and the same number of nonsynonymous sites per codon everywhere, what gene-wide $\omega$ is measured?

> [!success]- Solution
> $\omega = (280 \times 0.1 + 20 \times 3)/300 = 88/300 = 0.29$. The gene looks constrained although 20 codons evolve adaptively, three times faster than neutral. Detecting them needs models in which $\omega$ varies among sites ([[Codon Substitution Model]]).

## Mastery checklist

- [ ] 1 Recognized: I can define mutation, substitution, synonymous and nonsynonymous sites, and $\omega = d_N/d_S$.
- [ ] 2 Understood: I can derive $k = 2N\mu u$, explain why the neutral rate equals $\mu$, and why observed differences underestimate substitutions.
- [ ] 3 Practiced: I can implement the Jukes-Cantor correction and the Nei-Gojobori method, including pathway averaging.
- [ ] 4 Applied: I computed $d_N$, $d_S$ and $\omega$ for real orthologous genes and checked my values against an established tool.
- [ ] 5 Explained: I can teach saturation, the limits of counting methods, why averaging hides positive selection, and how constraint becomes a conservation score.

## References

[^kimura]: [[Kimura 1968 - Evolutionary Rate at the Molecular Level]], *Nature* 217:624-626.
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), treatment of molecular population genetics: rate of substitution, fixation probability of neutral and selected mutations.
[^futuyma]: [[Evolution (Futuyma)]], 5th ed. (2023), molecular evolution: mutation and substitution, rates of molecular evolution, functional constraint, synonymous and nonsynonymous rates (chapter numbers not verified).
[^yang]: [[Molecular Evolution (Yang)]], models of nucleotide substitution (Jukes-Cantor), estimation of synonymous and nonsynonymous rates, codon models and tests of selection.
[^nei]: [[Nei 1986 - Simple Methods for Estimating the Numbers of Synonymous and Nonsynonymous Nucleotide Substitutions]], *Molecular Biology and Evolution* 3(5):418-426.
