---
aliases:
  - RNA-seq Normalization
  - Library Size Normalization
  - CPM
  - TPM
  - RPKM
  - FPKM
  - Normalisation des comptages
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Count Matrix]]"
  - "[[Gene Expression]]"
  - "[[RNA Sequencing]]"
  - "[[Logarithm]]"
related:
  - "[[Size Factor Estimation]]"
  - "[[Log Fold Change]]"
  - "[[Transcript Quantification]]"
  - "[[Compositional Data Analysis]]"
  - "[[Data Transformation]]"
  - "[[Variance-Stabilizing Transformation]]"
  - "[[Differential Expression Analysis]]"
  - "[[Batch Effect]]"
projects: []
sources:
  - "[[Mortazavi 2008 - Mapping and Quantifying Mammalian Transcriptomes by RNA-Seq]]"
  - "[[Wagner 2012 - Measurement of mRNA Abundance Using RNA-seq Data]]"
  - "[[Anders 2010 - Differential Expression Analysis for Sequence Count Data]]"
  - "[[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
---

# Count Normalization

> [!abstract]
> Raw RNA-seq counts depend on how deeply each sample was sequenced, how long each gene is, and what else is in the library; normalization rescales them so that the comparison you want to make (one gene across samples, or genes within a sample) is not driven by those technical factors.

## Definition

**Count normalization** turns the raw counts $K_{gj}$ of a [[Count Matrix]] into values that can be compared for a stated purpose. The common units are:

- **CPM** (counts per million): corrects for sequencing depth only, to compare **one gene across samples**.
- **TPM** (transcripts per million): corrects for gene length, then rescales each sample to a total of $10^6$; it estimates the share of each transcript among the molecules of a sample, to compare **genes within a sample**.[^wagner]
- **RPKM** (reads per kilobase per million mapped reads), the unit of the first mammalian RNA-seq transcriptomes,[^mortazavi] and FPKM, the same formula with fragments of paired-end reads: their values do not sum to a constant, so they are inconsistent between samples and discouraged.[^wagner]

Statistical tests of differential expression use none of these: they model raw counts with per-sample **size factors** ([[Size Factor Estimation]]).[^love][^anders2010] The units table of [[Gene Expression#Units]] summarizes the definitions; this note computes them and shows when each one fails.

## Why it matters

- **Every expression plot or table uses a unit**, and the wrong one creates differences that do not exist: depth differences look like expression changes in raw counts, length differences look like expression differences between genes in CPM.
- **Public data come in mixed units.** Old papers and portals report RPKM or FPKM, recent ones TPM, analysis code CPM or normalized counts; values in different units cannot be compared, and RPKM values cannot even be compared between samples of one study.[^wagner]
- **Normalization assumptions are biological claims.** CPM and TPM assume that the total is a fair reference; median-of-ratios size factors assume most genes do not change.[^anders2010] When those assumptions fail, fold changes are biased (Advanced).

## Core (L2)

### Three reasons raw counts are not comparable

Under uniform fragmentation, the expected count of gene $g$ in sample $j$ is $\mathbb{E}[K_{gj}] = N_j \dfrac{m_{gj} \ell_g}{\sum_k m_{kj} \ell_k}$, with $N_j$ the number of counted reads, $m_{gj}$ the molecules of the gene and $\ell_g$ its length ([[RNA Sequencing#Mathematical representation]]). Three factors other than $m_{gj}$ act on the count:

1. **Depth** $N_j$: a sample sequenced twice as deep has twice the counts (ctrl2 versus ctrl1 below).
2. **Length** $\ell_g$: a gene twice as long gives twice the reads per molecule.
3. **Composition** $\sum_k m_{kj} \ell_k$: if one gene takes a larger share of the library, every other gene gets fewer reads at fixed depth, even with the same number of molecules (trt1 below).

### CPM: correcting for depth

$\mathrm{CPM}_{gj} = 10^6\, K_{gj} / N_j$. It makes one gene comparable across samples of different depth, as long as composition is similar. It does not correct for length, so it cannot rank genes within a sample. Thresholds on CPM are depth-independent: 0.5 CPM is 10 reads in a 20 million read library and 5 in a 10 million one, which makes CPM a natural unit for low-count filters.

### TPM: correcting for length, then rescaling

$\mathrm{TPM}_{gj} = 10^6\, \dfrac{K_{gj}/\ell_g}{\sum_k K_{kj}/\ell_k}$. Dividing by length gives a quantity proportional to molecules; dividing by its own sum makes every sample total $10^6$, so TPM reads as "transcripts of this gene per million transcripts".[^wagner] Use it to compare genes within a sample (which transcripts dominate), and with care across samples (Advanced).

### RPKM and why it is discouraged

$\mathrm{RPKM}_{gj} = \dfrac{K_{gj}}{(\ell_g / 10^3)(N_j / 10^6)}$.[^mortazavi] Within one sample, RPKM and TPM are proportional: $\mathrm{TPM}_{gj} = 10^6\, \mathrm{RPKM}_{gj} / \sum_k \mathrm{RPKM}_{kj}$, so they rank genes identically. Across samples, the proportionality constant changes: $\sum_g \mathrm{RPKM}_{gj} = 10^9 / \bar\ell_j$, where $\bar\ell_j$ is the mean length of the transcripts of sample $j$, weighted by molecules (Mathematical representation). A sample that expresses longer transcripts gets lower RPKM values for **every** gene, without any change in their molar shares. Wagner and colleagues showed that this violates the invariance a measure of relative abundance should have and proposed TPM instead.[^wagner]

| Question | Unit | Why |
|---|---|---|
| Is gene $g$ higher in sample A or B (plot, filter)? | CPM (or normalized counts) | depth removed; same gene, same length |
| Which transcripts dominate this sample? | TPM | length removed; sums to $10^6$ |
| Is gene $g$ differentially expressed? | raw counts + size factors in a count model | models the noise of counts[^love] |
| Values from an old paper in RPKM | convert within each sample to TPM | the per-sample constant is unknown otherwise |

## Advanced (L3)

### Composition: when the total is not a fair reference

CPM and TPM are shares of a total. In the invented matrix below, one gene (G1) has eight times more molecules in the treated samples and nothing else changes; G1 then takes a larger share of each library, and all other genes lose CPM and TPM although their molecules did not change. Size factors estimated as the median of ratios to a per-gene geometric mean (DESeq's estimator) use the many unchanged genes as the reference instead of the total, and recover the truth as long as most genes do not change:[^anders2010][^holmes]
$$\hat s_j = \operatorname{median}_g \frac{K_{gj}}{\left(\prod_{v=1}^{m} K_{gv}\right)^{1/m}}.$$

> [!tip] In plain words
> For each gene, divide its count in the sample by its typical count across samples, then take the middle ratio: a few genes that change a lot barely move it. If most genes sit 1.5 times above their typical count, it is about 1.5.

In a count model the size factor enters the mean, $\mu_{gj} = s_j q_{gj}$, rather than dividing the data.[^love] The estimator and its alternatives (TMM) are the subject of [[Size Factor Estimation]]; the general theory of shares is [[Compositional Data Analysis]].

The computation on the invented matrix is at the end of the Computational representation.

### Effective length

A fragment of length $f$ can start at only $\ell - f + 1$ positions of a transcript of length $\ell$, so the number of fragments is proportional to this **effective length**, not to $\ell$. For long transcripts the difference is negligible; for transcripts close to the fragment size it is large, and using $\ell$ underestimates their TPM (Exercise 5). Transcript quantifiers therefore normalize by an effective length that accounts for the fragment-length distribution ([[Transcript Quantification]]).

### What normalization does not fix

Library protocol (poly(A) versus rRNA depletion), GC and 3' biases, and batch effects act gene by gene, not as one factor per sample; no global scaling removes them ([[RNA Sequencing#Limitations and biases]], [[Batch Effect]]). For PCA, clustering and heatmaps, normalized counts are further transformed (log with a pseudocount, variance-stabilizing transformations: [[Data Transformation]], [[Variance-Stabilizing Transformation]]).

## Mathematical representation

Notation: $K_{gj}$ raw count, $N_j = \sum_g K_{gj}$, $\ell_g$ length (bp), $m_{gj}$ molecules.

$$\mathrm{CPM}_{gj} = \frac{10^6 K_{gj}}{N_j}, \qquad \mathrm{RPKM}_{gj} = \frac{10^9 K_{gj}}{\ell_g N_j}, \qquad \mathrm{TPM}_{gj} = \frac{10^6\, K_{gj}/\ell_g}{\sum_k K_{kj}/\ell_k}.$$

> [!tip] In plain words
> CPM: out of a million reads, how many fall on this gene. RPKM also divides by the length of the gene, in thousands of bases. TPM divides by the length first, then rescales so that the values of a sample add up to one million.

- **Identities.** $\mathrm{RPKM}_{gj} = 10^3\, \mathrm{CPM}_{gj} / \ell_g$ and $\mathrm{TPM}_{gj} = 10^6\, \mathrm{RPKM}_{gj} / \sum_k \mathrm{RPKM}_{kj}$.
- **Sum of RPKM.** With $\mathbb{E}[K_{gj}] = N_j m_{gj}\ell_g / \sum_k m_{kj}\ell_k$,
$$\sum_g \mathrm{RPKM}_{gj} \approx \frac{10^9 \sum_g m_{gj}}{\sum_k m_{kj} \ell_k} = \frac{10^9}{\bar\ell_j}, \qquad \bar\ell_j = \frac{\sum_k m_{kj}\ell_k}{\sum_k m_{kj}},$$
the molecule-weighted mean transcript length: the RPKM scale of a sample depends on what it expresses.
  > [!tip] In plain words
  > Adding up the RPKM of a sample gives no fixed total: the longer its molecules are on average, the smaller the sum. With a mean length of 2,000 bases it is about 500,000; with 1,000 bases, about a million.
- **TPM estimates molar shares.** $\mathrm{TPM}_{gj} \approx 10^6\, m_{gj} / \sum_k m_{kj}$, so $\sum_g \mathrm{TPM}_{gj} = 10^6$ exactly.
- **Composition.** $\mathrm{CPM}_{gj} \approx 10^6\, m_{gj}\ell_g / \sum_k m_{kj}\ell_k$ depends on every other gene through the denominator: if gene 1 changes by a factor $a$ and the others do not, every other gene's CPM is multiplied by $\sum_k m_k \ell_k / (\sum_k m_k \ell_k + (a - 1) m_1 \ell_1)$.
- **Effective length.** For a fixed fragment length $f$, $\tilde\ell_g = \ell_g - f + 1$ (for $\ell_g \ge f$), and TPM uses $K_{gj}/\tilde\ell_g$.

## Computational representation

The invented matrix: six genes of different lengths, two controls (ctrl2 is ctrl1 sequenced twice as deep) and two treated samples in which G1 has eight times more molecules. By hand first, with dictionaries:

```python
import math

# Invented gene lengths (bp) and raw counts: ctrl2 is ctrl1 sequenced twice as deep;
# in trt1 and trt2, G1 has 8 times more molecules than in the controls and nothing else changed.
LENGTHS = {"G1": 1000, "G2": 2000, "G3": 500, "G4": 4000, "G5": 1500, "G6": 3000}
COUNTS = {
    "ctrl1": {"G1": 500, "G2": 1000, "G3": 250, "G4": 2000, "G5": 750, "G6": 1500},
    "ctrl2": {"G1": 1000, "G2": 2000, "G3": 500, "G4": 4000, "G5": 1500, "G6": 3000},
    "trt1": {"G1": 2526, "G2": 632, "G3": 158, "G4": 1263, "G5": 474, "G6": 947},
    "trt2": {"G1": 3789, "G2": 947, "G3": 237, "G4": 1895, "G5": 711, "G6": 1421},
}


def cpm(counts: dict) -> dict:
    n = sum(counts.values())
    return {g: x / n * 1e6 for g, x in counts.items()}


def rpkm(counts: dict, lengths: dict) -> dict:
    n = sum(counts.values())
    return {g: x / (lengths[g] / 1e3) / (n / 1e6) for g, x in counts.items()}


def tpm(counts: dict, lengths: dict) -> dict:
    per_kb = {g: x / (lengths[g] / 1e3) for g, x in counts.items()}
    total = sum(per_kb.values())
    return {g: v / total * 1e6 for g, v in per_kb.items()}


for s, c in COUNTS.items():
    print(f"{s:<5} N={sum(c.values()):>5}",
          "CPM G1/G2:", round(cpm(c)["G1"]), round(cpm(c)["G2"]),
          "| TPM G1/G2:", round(tpm(c, LENGTHS)["G1"]), round(tpm(c, LENGTHS)["G2"]),
          "| sum RPKM:", round(sum(rpkm(c, LENGTHS).values())))
```

```text
ctrl1 N= 6000 CPM G1/G2: 83333 166667 | TPM G1/G2: 166667 166667 | sum RPKM: 500000
ctrl2 N=12000 CPM G1/G2: 83333 166667 | TPM G1/G2: 166667 166667 | sum RPKM: 500000
trt1  N= 6000 CPM G1/G2: 421000 105333 | TPM G1/G2: 615285 76971 | sum RPKM: 684236
trt2  N= 9000 CPM G1/G2: 421000 105222 | TPM G1/G2: 615306 76893 | sum RPKM: 684213
```

The same computation on the whole matrix with NumPy, genes in rows and samples in columns as in a count file:

```python
import numpy as np

genes, samples = list(LENGTHS), list(COUNTS)
K = np.array([[COUNTS[s][g] for s in samples] for g in genes], dtype=float)   # genes x samples
ell = np.array([LENGTHS[g] for g in genes], dtype=float)[:, None] / 1e3       # kb, column vector
CPM = K / K.sum(axis=0) * 1e6
RPKM = CPM / ell
TPM = (K / ell) / (K / ell).sum(axis=0) * 1e6
print(np.round(TPM).astype(int))
print("TPM sums", TPM.sum(axis=0).round(), "| RPKM sums", RPKM.sum(axis=0).round())
print("TPM = RPKM / sum(RPKM) * 1e6:", np.allclose(TPM, RPKM / RPKM.sum(axis=0) * 1e6))
```

```text
[[166667 166667 615285 615306]
 [166667 166667  76971  76893]
 [166667 166667  76971  76974]
 [166667 166667  76911  76933]
 [166667 166667  76971  76974]
 [166667 166667  76890  76920]]
TPM sums [1000000. 1000000. 1000000. 1000000.] | RPKM sums [500000. 500000. 684236. 684213.]
TPM = RPKM / sum(RPKM) * 1e6: True
```

In the controls, every gene has the same number of molecules, so all TPM are equal ($10^6/6$) while CPM follow gene length. RPKM sums are $10^9 / 2000 = 500{,}000$ in the controls (mean length 2,000 bp) and about $10^9 / 1461.5 = 684{,}211$ in the treated samples, whose molecules are now dominated by the 1 kb gene G1: the formula of the Mathematical representation, up to the rounding of the invented counts.

**Size factors** (Advanced), on the same matrix:

```python
from statistics import geometric_mean, median

ref = {g: geometric_mean([COUNTS[s][g] for s in COUNTS]) for g in LENGTHS}         # pseudo-reference
size = {s: median(COUNTS[s][g] / ref[g] for g in LENGTHS) for s in COUNTS}
print("size factors:", {s: round(f, 3) for s, f in size.items()})
print("library sizes / 1000:", {s: sum(c.values()) / 1000 for s, c in COUNTS.items()})
for g in ("G1", "G2", "G5"):
    by_cpm = math.log2(cpm(COUNTS["trt1"])[g] / cpm(COUNTS["ctrl1"])[g])
    by_sf = math.log2((COUNTS["trt1"][g] / size["trt1"]) / (COUNTS["ctrl1"][g] / size["ctrl1"]))
    print(g, "log2 trt1/ctrl1 by CPM:", round(by_cpm, 2), "| by size factors:", round(by_sf, 2))
```

```text
size factors: {'ctrl1': 0.956, 'ctrl2': 1.912, 'trt1': 0.604, 'trt2': 0.906}
library sizes / 1000: {'ctrl1': 6.0, 'ctrl2': 12.0, 'trt1': 6.0, 'trt2': 9.0}
G1 log2 trt1/ctrl1 by CPM: 2.34 | by size factors: 3.0
G2 log2 trt1/ctrl1 by CPM: -0.66 | by size factors: 0.0
G5 log2 trt1/ctrl1 by CPM: -0.66 | by size factors: 0.0
```

ctrl1 and trt1 have the same library size, but the size factor of trt1 is smaller: part of its library was "used up" by G1. CPM reports a 5-fold increase of G1 ($2^{2.34}$) and a false 1.6-fold decrease of every other gene; size factors give the true 8-fold change and no change elsewhere ([[Log Fold Change]]).

## Worked example

> [!example] One gene, three units
> Gene G2 (2,000 bp) in trt1: $K = 632$, $N = 6{,}000$.
> 1. **CPM** $= 632 / 6000 \times 10^6 = 105{,}333$.
> 2. **RPKM** $= 632 / (2 \times 0.006) = 52{,}667$.
> 3. **TPM.** Reads per kb in trt1: G1 2,526; G2 316; G3 316; G4 315.75; G5 316; G6 315.67; total 4,105.4. $\mathrm{TPM} = 316 / 4105.4 \times 10^6 = 76{,}971$, equal to $10^6 \times 52{,}667 / 684{,}236$.
> 4. **Compare with ctrl1** (CPM 166,667, TPM 166,667): both units say G2 fell by about a third (a $\log_2$ ratio of $-0.66$ in CPM). The molecules of G2 did not change: the drop is composition, which only the size factors of the Advanced section remove.
> 5. **ctrl2 versus ctrl1**: raw counts double, CPM and TPM are identical. Depth is the one factor CPM removes completely.

## Common misconceptions

> [!warning] "RPKM and TPM differ only by a constant, so either is fine"
> Within a sample, yes; between samples the constant is $\sum_g \mathrm{RPKM}_{gj} / 10^6$, which changed from 500,000 to 684,236 above without any change in G2 to G6. Convert RPKM to TPM sample by sample before comparing.[^wagner]

> [!warning] "CPM corrects for gene length"
> CPM only divides by depth. In ctrl1, G4 has eight times the CPM of G3 with the same number of molecules, because it is eight times longer.

> [!warning] "Normalized values are the input of differential expression"
> DESeq2 and edgeR model raw counts, with size factors in the mean of a negative binomial; feeding them CPM, TPM or rounded normalized values breaks the mean-variance relationship the models rely on.[^love][^holmes]

> [!warning] "After normalization, samples differ only by biology"
> Global scaling removes one number per sample. Gene-specific biases (protocol, GC content, 3' coverage) and batch effects remain ([[Batch Effect]]).

## Exercises

> [!question] Exercise 1 (L2)
> Gene X has 450 reads in a library of 15 million reads and 600 reads in a library of 30 million. Compute its CPM in each library and the $\log_2$ CPM ratio. What would raw counts have suggested?

> [!success]- Solution
> CPM: $450 / 15 = 30$ and $600 / 30 = 20$; $\log_2(20/30) = -0.58$, a decrease of a third. Raw counts (450 to 600) suggested an increase: the second library is twice as deep.

> [!question] Exercise 2 (L2)
> A sample has three genes: P, 900 reads, 3 kb; Q, 400 reads, 0.5 kb; R, 700 reads, 1.4 kb. Compute TPM and decide which gene has the most transcripts. Check with `tpm`.

> [!success]- Solution
> Reads per kb: 300, 800, 500; total 1,600. TPM: P 187,500, Q 500,000, R 312,500. P has the most reads, Q the most transcripts.
> ```python
> print({g: round(v) for g, v in tpm({"P": 900, "Q": 400, "R": 700}, {"P": 3000, "Q": 500, "R": 1400}).items()})
> ```
> ```text
> {'P': 187500, 'Q': 500000, 'R': 312500}
> ```

> [!question] Exercise 3 (L2)
> Two samples contain the same two transcripts in the same molar proportions, 1:1. In sample A both are 1 kb long; in sample B, because of a different annotation, one of them is recorded as 3 kb (the reads are the same). Show that the RPKM of the unchanged 1 kb transcript is identical in A and B but its TPM is not. Which one is right, and what does it teach?

> [!success]- Solution
> Same reads $K_1 = K_2 = K$, $N = 2K$. RPKM of transcript 1: $10^9 K / (1000 \times 2K) = 500{,}000$ in both. TPM in A: $10^6 \times (K/1)/(K/1 + K/1) = 500{,}000$; in B: $10^6 \times (K/1)/(K/1 + K/3) = 750{,}000$. TPM changed because the length of the other transcript changed: TPM is a share, so an error on one length shifts all values of the sample, whereas RPKM of a gene depends only on its own length. TPM is right about shares only if every length is right: correct annotation and effective lengths matter ([[Transcript Quantification]]).

> [!question] Exercise 4 (L3, Python)
> Invented counts at 6,000 reads per sample: A = G1 500, G2 1,000, G3 250, G4 2,000, G5 750, G6 1,500; B = G1 1,455, G2 2,909, G3 91, G4 727, G5 273, G6 545 (G1 and G2 have 8 times more molecules in B). Compute median-of-ratios size factors for A and B and the $\log_2$ fold changes after scaling. Does the estimator still work when 2 of 6 genes change?

> [!success]- Solution
> ```python
> # Exercise 4: G1 and G2 both go up 8-fold in molecules (invented counts, 6,000 reads per sample)
> A = {"G1": 500, "G2": 1000, "G3": 250, "G4": 2000, "G5": 750, "G6": 1500}
> B = {"G1": 1455, "G2": 2909, "G3": 91, "G4": 727, "G5": 273, "G6": 545}
> geo = {g: math.sqrt(A[g] * B[g]) for g in A}
> sA, sB = (median(x[g] / geo[g] for g in A) for x in (A, B))
> print("size factors", round(sA, 3), round(sB, 3))
> print({g: round(math.log2((B[g] / sB) / (A[g] / sA)), 2) + 0.0 for g in A})
> ```
> ```text
> size factors 1.657 0.603
> {'G1': 3.0, 'G2': 3.0, 'G3': 0.0, 'G4': 0.0, 'G5': 0.0, 'G6': 0.0}
> ```
> Yes: with six genes the median averages the third and fourth ratios, both from unchanged genes. With half or more of the genes changing in the same direction, the median would be pulled and the "no change" reference lost: the assumption that most genes do not change is what makes it work.[^anders2010]

> [!question] Exercise 5 (L3, Python)
> Fragments are 200 bp. A short transcript (300 bp) and a long one (3,000 bp) have the same number of molecules, giving 101 and 2,801 reads. Compute effective lengths, and the TPM ratio short/long with naive and with effective lengths.

> [!success]- Solution
> ```python
> def effective_length(length: int, fragment: int) -> int:
>     """Number of start positions of a fragment of fixed size inside a transcript."""
>     return max(length - fragment + 1, 0)
>
>
> for L in (300, 3000):
>     print(L, effective_length(L, 200))
> x_short, x_long = 101, 2801                       # invented counts, proportional to effective lengths
> print("naive TPM ratio short/long:", round((x_short / 300) / (x_long / 3000), 3),
>       "| effective:", round((x_short / effective_length(300, 200)) / (x_long / effective_length(3000, 200)), 3))
> ```
> ```text
> 300 101
> 3000 2801
> naive TPM ratio short/long: 0.361 | effective: 1.0
> ```
> With naive lengths the short transcript looks 2.8 times less abundant than it is; effective lengths recover equal abundances.

## Mastery checklist

- [ ] 1 Recognized: I can name CPM, TPM, RPKM/FPKM and size factors and say what each corrects.
- [ ] 2 Understood: I can explain depth, length and composition effects and why RPKM is inconsistent between samples.
- [ ] 3 Practiced: I can compute CPM, TPM, RPKM and median-of-ratios size factors by hand and in NumPy, and derive the sum of RPKM.
- [ ] 4 Applied: I normalized a real count matrix, chose the unit for each plot and table, and converted public RPKM values to TPM.
- [ ] 5 Explained: I can explain the assumptions behind each normalization, when composition bias appears, and why count models take raw counts.

## References

[^mortazavi]: [[Mortazavi 2008 - Mapping and Quantifying Mammalian Transcriptomes by RNA-Seq]], *Nature Methods* 5:621-628 (RPKM).
[^wagner]: [[Wagner 2012 - Measurement of mRNA Abundance Using RNA-seq Data]], *Theory in Biosciences* 131:281-285 (RPKM inconsistent among samples; TPM).
[^anders2010]: [[Anders 2010 - Differential Expression Analysis for Sequence Count Data]], *Genome Biology* 11:R106 (size factors as the median of ratios to a geometric-mean pseudo-reference).
[^love]: [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]], *Genome Biology* 15:550 (negative binomial GLM with $\mu_{ij} = s_j q_{ij}$).
[^holmes]: [[Modern Statistics for Modern Biology (Holmes)]], material on count data from high-throughput sequencing (size factors, count-based differential expression).
