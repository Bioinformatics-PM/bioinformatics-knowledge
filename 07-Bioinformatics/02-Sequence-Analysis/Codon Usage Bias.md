---
aliases:
  - Codon Bias
  - Synonymous Codon Usage Bias
  - Codon Usage
  - Biais d'usage des codons
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - domain/statistics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Genetic Code]]"
  - "[[Codon]]"
  - "[[Silent Mutation]]"
  - "[[GC Content]]"
  - "[[K-mer]]"
  - "[[Logarithm]]"
related:
  - "[[Transfer RNA]]"
  - "[[Translation]]"
  - "[[Gene Expression]]"
  - "[[Molecular Evolution]]"
  - "[[Horizontal Gene Transfer]]"
  - "[[Kullback-Leibler Divergence]]"
  - "[[Codon Substitution Model]]"
  - "[[Natural Selection]]"
  - "[[Genetic Drift]]"
projects: []
sources:
  - "[[Sharp 1987 - The Codon Adaptation Index - A Measure of Directional Synonymous Codon Usage Bias]]"
  - "[[Wright 1990 - The Effective Number of Codons Used in a Gene]]"
  - "[[Hershberg 2008 - Selection on Codon Bias]]"
  - "[[NCBI Genetic Codes]]"
  - "[[Molecular Evolution (Yang)]]"
---

# Codon Usage Bias

> [!abstract]
> Synonymous codons are not used equally: each genome, and each gene within it, prefers some codons over their synonyms; measuring this bias (RSCU, codon adaptation index, effective number of codons) separates the share due to base composition from the share due to selection for efficient translation, which is strongest in highly expressed genes.

## Definition

**Codon usage bias** is the unequal use of synonymous codons, the codons that encode the same amino acid in a [[Genetic Code]]. It is measured per amino acid family (for example the six leucine codons) and summarized per gene or per genome. Bias reflects a balance between mutation, which pushes base composition one way, weak selection on synonymous sites, and [[Genetic Drift|genetic drift]]; the main source of selection is that preferred codons are translated more accurately or efficiently.[^hershberg]

## Why it matters

- **Expression from sequence.** Codon bias correlates most strongly with expression level,[^hershberg] and the codon adaptation index (CAI), computed against a reference set of highly expressed genes, was designed to predict expression and to compare codon usage across organisms.[^sharp]
- **Hosts and foreign genes.** CAI also assesses how well the genes of a virus are adapted to the codon usage of its host;[^sharp] composition-based detection of transferred genes uses the same logic ([[Horizontal Gene Transfer]]).
- **Synonymous sites are not perfectly neutral.** Molecular evolution uses synonymous changes as a neutral reference ($d_N/d_S$); weak selection on codon choice means this reference is approximate, and codon models include codon frequencies to account for unequal use ([[Molecular Evolution]], [[Codon Substitution Model]]).[^yang][^hershberg]
- **Annotation and design.** Codon counts are cheap $k$-mer statistics in frame ($k = 3$, [[K-mer]]); they describe a gene's origin and expression class before any experiment.

## Core (L2)

### Where bias can exist

Only amino acids with several codons can show bias: 18 of the 20 standard amino acids, since Met and Trp have one codon each ([[Genetic Code#Deeper (L2)]]).[^ncbi] Within a family, bias is a departure from equal use: a gene using CUG for 60 % of its leucines prefers it strongly, since equal use would be $1/6 \approx 17$ %.

### Relative synonymous codon usage (RSCU)

For codon $j$ of amino acid $i$, with $n_i$ synonymous codons and counts $X_{ij}$,

$$\mathrm{RSCU}_{ij} = \frac{X_{ij}}{\frac{1}{n_i}\sum_{j'} X_{ij'}},$$

the observed count divided by the count expected under equal use. RSCU = 1 means no preference, above 1 preferred, below 1 avoided, 0 never used. The codon adaptation index builds on RSCU values.[^sharp]

> [!tip] In plain words
> The bottom is what each codon would get if all the synonyms were used equally. With 4 synonymous codons counted 50, 30, 15 and 5, the equal share is 25, so the first one gets 2 and the last one 0.2.

### Codon adaptation index (CAI)

From a **reference set** of highly expressed genes of the same species, each codon gets a relative adaptiveness $w_{ij} = X_{ij} / \max_{j'} X_{ij'}$ (equivalently $\mathrm{RSCU}_{ij} / \max_{j'} \mathrm{RSCU}_{ij'}$): 1 for the reference's favourite synonym, less for the others. The CAI of a gene is the **geometric mean** of $w$ over its codons, between 0 and 1.[^sharp] A gene that always uses the reference's preferred codons scores 1.

### Effective number of codons (ENC)

The effective number of codons asks how many codons a gene "effectively" uses: from 20 when each amino acid uses a single codon, to 61 when all synonyms are used equally. It needs no reference set and is independent of gene length and amino acid composition.[^wright] For each amino acid, the **homozygosity** $F = (n \sum_j p_j^2 - 1)/(n - 1)$ ($n$ codons observed, $p_j$ their frequencies) is the probability that two codons drawn from it are identical, and $1/F$ the effective number of its codons; ENC adds these over the degeneracy classes.[^wright]

### Two causes

```mermaid
flowchart LR
    M["mutation bias<br/>(e.g. toward GC)"] --> C["third positions<br/>follow composition"]
    S["translational selection<br/>(accuracy, efficiency)"] --> P["preferred codons,<br/>strongest in highly<br/>expressed genes"]
    D["genetic drift"] --> B["observed codon usage"]
    C --> B
    P --> B
```

- **Mutation bias** affects all genes of a genome alike, mostly through the third codon position, so codon usage tracks [[GC Content]].
- **Translational selection** favours codons translated more accurately or efficiently and acts more strongly on highly expressed genes; a purely mutational model does not easily explain the variation of codon bias among genes of one genome.[^hershberg]

## Advanced (L3)

### Separating composition from selection

Wright derived the ENC expected if third-position composition were the only cause of bias, as a function of $s$ = GC3s (the G + C fraction at synonymous third positions): $\mathrm{ENC}_{\exp}(s) = 2 + s + 29/(s^2 + (1 - s)^2)$.[^wright] Plotting genes on these axes separates the two causes: genes on the curve are explained by composition; genes far below it are more biased than their composition predicts.

![[enc-gc3-expected-curve.svg]]

In the toy run below, a gene simulated with a GC3 bias alone falls on the curve (ENC 49.2 against 48.0 expected), whereas a gene simulated with preferred codons falls far below (31.5 against 55.2).

### Practical issues

- **The reference set decides CAI.** CAI is relative to the codons favoured by the chosen highly expressed genes; another reference or another species gives other weights. A codon absent from a small reference has $w = 0$ and sets the CAI of any gene using it to 0, so implementations add a small count or skip such codons.[^sharp]
- **Short genes are noisy.** ENC from a few hundred codons fluctuates; estimators that sample without replacement are more accurate for short genes than Wright's original one.[^wright]
- **Comparisons are relative.** Compare genes within a genome, or genomes with matched methods; differences in GC content alone shift every index.

## Frontier (M1)

Population genetics treats each synonymous site as under weak selection balanced against mutation and drift. Open questions include how the strength of selection depends on the level of bias (perhaps weak near equilibrium but strong for genes far from it), what determines which codons become preferred, and how a genome's preferences shift over evolution.[^hershberg] Answering them combines codon statistics with tRNA gene repertoires ([[Transfer RNA]]), expression data and population samples.

## Mathematical representation

Let amino acid $i$ have $n_i$ synonymous codons with counts $X_{i1}, \dots, X_{in_i}$ in a gene (or a reference set).

$$\mathrm{RSCU}_{ij} = \frac{n_i X_{ij}}{\sum_{j'} X_{ij'}}, \qquad w_{ij} = \frac{X^{\text{ref}}_{ij}}{\max_{j'} X^{\text{ref}}_{ij'}}, \qquad \mathrm{CAI} = \Big( \prod_{k=1}^{L} w_{c_k} \Big)^{1/L} = \exp\Big(\frac{1}{L}\sum_{k=1}^{L} \ln w_{c_k}\Big),$$

where $c_1, \dots, c_L$ are the gene's codons from multi-codon families (Met, Trp and stops excluded).[^sharp]

> [!tip] In plain words
> RSCU compares a codon with an equal share; $w$ compares it with the favorite codon of the reference set, which gets 1. CAI multiplies the weights along the gene and takes the $L$-th root, a kind of average that very rare codons pull down strongly.

**ENC.** For amino acid $i$ observed $n$ times with codon frequencies $p_j$: $F_i = \dfrac{n \sum_j p_j^2 - 1}{n - 1}$. With $\bar F_k$ the mean of $F_i$ over amino acids with $k$ codons (standard code: 9 two-fold, 1 three-fold, 5 four-fold, 3 six-fold families),

$$\mathrm{ENC} = 2 + \frac{9}{\bar F_2} + \frac{1}{\bar F_3} + \frac{5}{\bar F_4} + \frac{3}{\bar F_6},$$

with range 20 to 61.[^wright] Sampling noise can push the estimate above 61 and an absent class must be imputed; the code below caps at 61 and replaces a missing $\bar F_3$ (no Ile) by the mean of $\bar F_2$ and $\bar F_4$. If every family uses one codon, all $F = 1$ and ENC $= 2 + 9 + 1 + 5 + 3 = 20$.

> [!tip] In plain words
> For each amino acid, $1/F$ is roughly the number of codons really in use: 1 if a single one serves, 4 if four serve equally. Add these numbers over all the families, plus 2 for the two amino acids that have a single codon.

**Composition-only expectation.** $\mathrm{ENC}_{\exp}(s) = 2 + s + \dfrac{29}{s^2 + (1-s)^2}$, maximal (60.5) at $s = 0.5$.[^wright]

## Computational representation

Codon counts are a 64-entry table per gene, read in frame from a coding sequence (CDS) and keyed by DNA codons with the NCBI table string of [[Genetic Code#Computational representation]]. The code computes RSCU, CAI against a reference set, ENC and GC3s for three invented genes: one with a preference for a set of "preferred" codons (the toy stand-in for translational selection), one with a GC bias at third positions only, one with equal use of synonyms.

```python
import math
import random
from collections import Counter, defaultdict

BASES = "TCAG"
CODE = "FFLLSSSSYY**CC*WLLLLPPPPHHQQRRRRIIIMTTTTNNKKSSRRVVVVAAAADDEEGGGG"   # NCBI table 1
CODONS = [a + b + c for a in BASES for b in BASES for c in BASES]
TABLE = dict(zip(CODONS, CODE))
SYN = defaultdict(list)                       # amino acid -> its synonymous codons
for codon, aa in TABLE.items():
    if aa != "*":
        SYN[aa].append(codon)
FAMILY = {aa: cods for aa, cods in SYN.items() if len(cods) > 1}   # Met and Trp excluded


def codon_counts(cds: str) -> Counter:
    return Counter(cds[i:i + 3] for i in range(0, len(cds) - 2, 3) if TABLE.get(cds[i:i + 3], "*") != "*")


def rscu(counts: Counter) -> dict[str, float]:
    """Observed count / count expected if all synonyms were used equally."""
    out = {}
    for aa, cods in FAMILY.items():
        total = sum(counts[c] for c in cods)
        for c in cods:
            out[c] = counts[c] * len(cods) / total if total else float("nan")
    return out


def relative_adaptiveness(reference: Counter, pseudocount: float = 0.5) -> dict[str, float]:
    """w = X / X_max within each synonymous family of the reference set (pseudocount avoids w = 0)."""
    w = {}
    for aa, cods in FAMILY.items():
        top = max(reference[c] + pseudocount for c in cods)
        for c in cods:
            w[c] = (reference[c] + pseudocount) / top
    return w


def cai(cds: str, w: dict[str, float]) -> float:
    """Geometric mean of w over the gene's codons from multi-codon families."""
    logs = [math.log(w[c]) for c, n in codon_counts(cds).items() if c in w for _ in range(n)]
    return math.exp(sum(logs) / len(logs))


def enc(cds: str) -> float:
    """Wright's effective number of codons, from homozygosities F averaged per degeneracy class."""
    counts, F = codon_counts(cds), defaultdict(list)
    for aa, cods in FAMILY.items():
        n = sum(counts[c] for c in cods)
        if n > 1:
            F[len(cods)].append((n * sum((counts[c] / n) ** 2 for c in cods) - 1) / (n - 1))
    mean = {k: sum(v) / len(v) for k, v in F.items()}
    if 3 not in mean:                                  # Ile absent: impute from F2 and F4
        mean[3] = (mean[2] + mean[4]) / 2
    return min(61.0, 2 + 9 / mean[2] + 1 / mean[3] + 5 / mean[4] + 3 / mean[6])


def gc3s(cds: str) -> float:
    counts = codon_counts(cds)
    syn = [(c, n) for c, n in counts.items() if TABLE[c] in FAMILY]
    return sum(n for c, n in syn if c[2] in "GC") / sum(n for _, n in syn)


def expected_enc(s: float) -> float:
    """ENC expected from GC3s alone (no selection), Wright 1990."""
    return 2 + s + 29 / (s ** 2 + (1 - s) ** 2)


def random_gene(rng, n_codons: int, weight) -> str:
    """Invented gene: uniform amino acids, synonymous codon drawn with probability ∝ weight(codon)."""
    aas = sorted(SYN)
    out = ["ATG"]
    for _ in range(n_codons):
        cods = SYN[rng.choice(aas)]
        out.append(rng.choices(cods, weights=[weight(c) for c in cods])[0])
    return "".join(out) + "TAA"


rng = random.Random(2)
PREFERRED = {cods[-1] if aa not in "LRS" else cods[0] for aa, cods in FAMILY.items()}
strong = lambda c: 8.0 if c in PREFERRED else 1.0                  # translational preference (toy)
gc_only = lambda c: 0.8 if c[2] in "GC" else 0.2                   # mutation bias toward GC3 only
uniform = lambda c: 1.0
reference = sum((codon_counts(random_gene(rng, 300, strong)) for _ in range(5)), Counter())
w = relative_adaptiveness(reference)
r = rscu(reference)
print("reference Leu RSCU:", {c: round(r[c], 2) for c in FAMILY["L"]})
genes = {"preferred": random_gene(rng, 400, strong), "GC3 bias": random_gene(rng, 400, gc_only),
         "uniform": random_gene(rng, 400, uniform)}
for name, g in genes.items():
    s = gc3s(g)
    print(f"{name:<9} CAI {cai(g, w):.3f}  ENC {enc(g):5.1f}  GC3s {s:.2f}  "
          f"expected ENC from GC3s {expected_enc(s):5.1f}")
print("extremes: one codon per amino acid ->", enc("".join(SYN[aa][0] * 3 for aa in sorted(FAMILY)) * 5))
```

Output:

```text
reference Leu RSCU: {'TTA': 3.78, 'TTG': 0.66, 'CTT': 0.25, 'CTC': 0.49, 'CTA': 0.41, 'CTG': 0.41}
preferred CAI 0.638  ENC  31.5  GC3s 0.66  expected ENC from GC3s  55.2
GC3 bias  CAI 0.413  ENC  49.2  GC3s 0.77  expected ENC from GC3s  48.0
uniform   CAI 0.281  ENC  60.4  GC3s 0.48  expected ENC from GC3s  60.4
extremes: one codon per amino acid -> 20.0
```

The toy "preferred" set (one codon per family, mixing A/T- and G/C-ending codons) is invented; real preferred codons are species-specific. The GC3-biased gene has a higher GC3s than the preferred one but a much lower CAI: composition alone does not reproduce the reference's preferences.

## Worked example

> [!example] Leucine in an invented gene
> A gene has 20 leucines: CUG 12, CUC 3, CUU 2, UUG 2, UUA 1, CUA 0.
>
> 1. **RSCU.** Equal use would give $20/6 = 3.33$ per codon. RSCU: CUG $12/3.33 = 3.6$, CUC 0.9, CUU 0.6, UUG 0.6, UUA 0.3, CUA 0. CUG is strongly preferred, CUA never used.
> 2. **Homozygosity.** Frequencies $0.6, 0.15, 0.1, 0.1, 0.05, 0$: $\sum p^2 = 0.405$, $F = (20 \times 0.405 - 1)/19 = 0.374$. Leucine behaves as if it had $1/F = 2.7$ equally used codons instead of 6.
> 3. **CAI of a short gene.** Five codons with weights (from some reference) 1, 0.25, 0.5, 1, 0.1: $\mathrm{CAI} = (1 \times 0.25 \times 0.5 \times 1 \times 0.1)^{1/5} = 0.0125^{0.2} = 0.42$. One rare codon ($w = 0.1$) pulls the geometric mean down much more than it would an arithmetic mean (0.57).
> 4. **Interpretation.** Strong preference for one leucine codon is compatible with both causes; the ENC-GC3s plot and a comparison with lowly expressed genes of the same genome decide between them.

## Common misconceptions

> [!warning] "Synonymous changes are invisible to selection"
> They do not change the protein, but synonymous sites are under weak selection, and codon bias is maintained by selection, mutation and drift together.[^hershberg] Treat synonymous sites as an approximately, not perfectly, neutral reference ([[Silent Mutation]]).

> [!warning] "A high CAI proves that a gene is highly expressed"
> CAI measures similarity to the codon usage of the reference genes. It correlates with expression,[^hershberg][^sharp] but it is a prediction, sensitive to the reference set, gene length and composition, not a measurement of expression ([[Gene Expression]]).

> [!warning] "Codon bias is just GC content"
> Composition explains part of codon usage and acts on all genes alike. Bias that differs among genes of one genome, or that lies far below the ENC curve expected from GC3s, needs another explanation.[^hershberg][^wright]

## Exercises

> [!question] Exercise 1 (L2)
> In a gene, alanine (GCU, GCC, GCA, GCG) is encoded 10, 25, 5, 0 times. Compute the RSCU of each codon and the homozygosity $F$ of alanine.

> [!success]- Solution
> Equal use: $40/4 = 10$ per codon. RSCU: GCU 1.0, GCC 2.5, GCA 0.5, GCG 0. Frequencies $0.25, 0.625, 0.125, 0$: $\sum p^2 = 0.0625 + 0.390625 + 0.015625 = 0.46875$; $F = (40 \times 0.46875 - 1)/39 = 0.455$, about $1/F = 2.2$ effective codons out of 4.

> [!question] Exercise 2 (L2)
> A reference set gives $w = 1$ for GCC and $w = 0$ for GCG (never seen). A test gene uses GCG once among 300 codons. What is its CAI? What does this say about how CAI must be implemented?

> [!success]- Solution
> The product contains a factor 0, so CAI = 0, whatever the other 299 codons: one codon vetoes the gene. A codon absent from a small reference is not proof that it is forbidden; implementations add a small count to the reference (0.5 in the code above) or skip such codons, and the choice should be reported.[^sharp]

> [!question] Exercise 3 (L2)
> Why does ENC range from 20 to 61? Which genes reach each bound?

> [!success]- Solution
> If every amino acid uses a single codon, every $F = 1$ and ENC $= 2 + 9 + 1 + 5 + 3 = 20$, the 18 multi-codon amino acids plus Met and Trp. If all synonyms are used equally, $1/F$ equals the number of codons of each family and ENC sums them: $2 + 9 \times 2 + 3 + 5 \times 4 + 3 \times 6 = 61$, all sense codons.[^wright] Real genes lie in between; for short genes the estimate can exceed 61 by sampling noise, which is why the code caps it.

> [!question] Exercise 4 (L3, Python)
> Using `expected_enc`, compute the expected ENC at GC3s = 0.2, 0.5 and 0.9. A gene has GC3s = 0.9 and ENC = 30; another has GC3s = 0.9 and ENC = 38. Interpret each.

> [!success]- Solution
> ```python
> for s in (0.2, 0.5, 0.9):
>     print(s, round(expected_enc(s), 1))
> # 0.2 44.8
> # 0.5 60.5
> # 0.9 38.3
> ```
> At GC3s = 0.9 composition alone already reduces ENC to about 38. The gene with ENC 38 is fully explained by its GC3 bias; the gene with ENC 30 uses fewer codons than its composition predicts, a candidate for selection on codon choice (or another non-compositional cause). The same ENC of 38 at GC3s = 0.5 would itself be a strong signal.

> [!question] Exercise 5 (L3)
> Why must the reference set of CAI come from the same genome as the genes scored, and why is it circular to validate CAI by showing that the reference genes themselves score high?

> [!success]- Solution
> Preferred codons are species-specific: they reflect a genome's own mutational biases and tRNA pool, so weights from another species score adaptation to the wrong translational machinery (that is the point when one deliberately asks how a viral gene fits its host).[^sharp] The reference genes define $w$; their codons are by construction the ones with $w$ close to 1, so their high CAI is guaranteed. Validation needs genes outside the reference, for example by comparing CAI with measured expression levels on independent genes.

> [!question] Exercise 6 (M1)
> Design an analysis, for a newly sequenced bacterial genome with expression data, that separates mutation bias from translational selection as causes of its codon usage. State what each hypothesis predicts.

> [!success]- Solution
> (1) Estimate the mutational baseline from sequence little affected by codon selection, such as intergenic regions, and GC3s of all genes. (2) Plot every gene on the ENC-GC3s axes with Wright's expected curve: mutation alone predicts genes near the curve.[^wright] (3) Compare highly and lowly expressed genes (or ribosomal protein genes against the rest): mutation acts on all genes alike and predicts no difference in which codons are used; translational selection predicts stronger bias toward the same preferred codons in highly expressed genes, below the curve, and a positive correlation between codon bias and expression.[^hershberg] (4) Check that the preferred codons match the most abundant tRNAs (tRNA gene copy numbers, [[Transfer RNA]]). Agreement of (3) and (4) supports selection; their absence leaves composition as the main cause.

## Mastery checklist

- [ ] 1 Recognized: I can define codon usage bias and name RSCU, CAI and ENC.
- [ ] 2 Understood: I can compute RSCU, CAI and ENC by hand and explain mutation bias versus translational selection.
- [ ] 3 Practiced: I implemented codon counts, RSCU, CAI with a reference set, ENC and GC3s in Python and tested them on simulated genes.
- [ ] 4 Applied: I computed these indices for all genes of a real genome, drew the ENC-GC3s plot and compared highly and lowly expressed genes.
- [ ] 5 Explained: I can teach why synonymous sites are not perfectly neutral, the pitfalls of reference sets and short genes, and how to argue for selection.

## References

[^hershberg]: [[Hershberg 2008 - Selection on Codon Bias]], *Annual Review of Genetics* 42:287-299.
[^sharp]: [[Sharp 1987 - The Codon Adaptation Index - A Measure of Directional Synonymous Codon Usage Bias]], *Nucleic Acids Research* 15(3):1281-1295.
[^wright]: [[Wright 1990 - The Effective Number of Codons Used in a Gene]], *Gene* 87(1):23-29.
[^ncbi]: [[NCBI Genetic Codes]], translation table 1 (standard code).
[^yang]: [[Molecular Evolution (Yang)]], codon substitution models and the estimation of synonymous and nonsynonymous rates.
