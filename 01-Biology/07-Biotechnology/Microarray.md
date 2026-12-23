---
aliases:
  - DNA Microarray
  - Expression Array
  - Oligonucleotide Array
  - SNP Array
  - Puce à ADN
tags:
  - type/technique
  - domain/biology
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Nucleic Acid Hybridization]]"
  - "[[Reverse Transcription]]"
  - "[[Gene Expression]]"
  - "[[Quantile]]"
related:
  - "[[RNA Sequencing]]"
  - "[[Quantitative Polymerase Chain Reaction]]"
  - "[[Log Fold Change]]"
  - "[[Batch Effect]]"
  - "[[Single Nucleotide Polymorphism]]"
  - "[[Copy Number Variation]]"
  - "[[Cell-Type Deconvolution]]"
projects: []
sources:
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Schena 1995 - Quantitative Monitoring of Gene Expression Patterns with a Complementary DNA Microarray]]"
  - "[[Irizarry 2003 - Exploration, Normalization, and Summaries of High Density Oligonucleotide Array Probe Level Data]]"
  - "[[Bolstad 2003 - A Comparison of Normalization Methods for High Density Oligonucleotide Array Data]]"
  - "[[LaFramboise 2009 - Single Nucleotide Polymorphism Arrays - A Decade of Biological, Computational and Technological Advances]]"
  - "[[Wang 2009 - RNA-Seq - A Revolutionary Tool for Transcriptomics]]"
  - "[[Brazma 2001 - Minimum Information About a Microarray Experiment]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
  - "[[Spellman 1998 - Comprehensive Identification of Cell Cycle-Regulated Genes of the Yeast Saccharomyces cerevisiae]]"
  - "[[Abbas 2009 - Deconvolution of Blood Microarray Data Identifies Cellular Activation Patterns in Systemic Lupus Erythematosus]]"
---

# Microarray

> [!abstract]
> A microarray measures, in one hybridization, how much of each of thousands of known sequences a sample contains: every spot holds one probe, and its fluorescence reports the labelled target that paired with it.

## Purpose

Which genes are on or off, and how much, in a tissue or condition, for thousands of genes at once (expression arrays); which alleles a person carries at many known variable sites (genotyping or SNP arrays).[^alberts][^laframboise]

## Why it matters

- **A large body of public data comes from arrays.** Expression studies of the late 1990s and 2000s, such as the yeast cell-cycle time courses, are array data; re-analysing them requires knowing what an intensity means.[^spellman]
- **Normalization, batch effects and reporting standards were worked out on arrays.** Quantile normalization, the diagnosis of batch effects and the MIAME checklist all come from microarray studies and carried over to sequencing ([[Quantile]], [[Batch Effect]]).[^bolstad][^leek][^brazma]
- **Genotyping arrays are still used** for genotyping and DNA-level inference at many known sites ([[Single Nucleotide Polymorphism]], [[Genome-Wide Association Study]]).[^laframboise]
- **It is the counterpoint to RNA-seq.** Knowing the biases of hybridization signals (background, cross-hybridization, saturation) is the best way to understand what [[RNA Sequencing]] counts improved and what they did not.[^wang]

## Principle

Each **feature** (spot) of the array carries many copies of one **probe** of known sequence at a known position. The sample's nucleic acids are labelled with a fluorescent dye and hybridized to the whole array; after washing, each feature's fluorescence measures how much labelled **target** paired with its probe ([[Nucleic Acid Hybridization]]).[^alberts] Two designs dominate:

| | Two-color (spotted cDNA) | One-color (high-density oligonucleotide) |
|---|---|---|
| Probe | cDNAs printed robotically on glass[^schena] | Short synthetic oligonucleotides; a gene is measured by a **probe set** of several probes[^irizarry] |
| Samples per array | Two, labelled with two dyes, hybridized together[^schena] | One |
| Raw readout | Two intensities per spot; their **ratio** compares the samples | One intensity per probe; samples are compared across arrays |
| Control of non-specific signal | Competition: both samples meet the same spot | Each perfect-match (PM) probe has a **mismatch (MM)** partner with its middle (13th) base changed, intended to measure non-specific binding[^irizarry] |

**Genotyping arrays** carry probes for the two alleles of each SNP: the relative intensity of the allele-A and allele-B signals gives the genotype.[^laframboise] By the same signal model, the total intensity reflects the number of copies of the region (Mathematical representation).

## Protocol overview

```mermaid
flowchart LR
    A["RNA extraction<br/>(or genomic DNA)"] --> B["Reverse transcription<br/>and fluorescent labelling"]
    B --> C["Hybridization to the array<br/>(one or two samples)"]
    C --> D["Stringent washes"]
    D --> E["Laser scan:<br/>image per dye"]
    E --> F["Feature extraction:<br/>intensity per probe"]
    F --> G["Background, normalization,<br/>summarization (log2)"]
```

## Data produced

- **Images** (one per dye) and, per array, a table of **probe-level intensities**: one or two numbers per feature, from a background floor to the scanner's saturation ceiling.
- After preprocessing, a **gene × sample matrix of log2 expression values** (continuous, unlike the integer [[Count Matrix]] of RNA-seq), or for two-color arrays a matrix of log ratios.
- For genotyping arrays: per SNP and sample, two allele intensities, then a genotype call and a confidence.
- **Metadata**: the experimental design, array, samples, hybridization, measurement and normalization procedures must be described for the data to be interpretable (MIAME).[^brazma]

## Analysis

1. **Background correction.** Subtract the signal that does not come from specific pairing. At low intensity this matters most and is noisiest (Computational representation).
2. **Normalization** across arrays. Quantile normalization gives every array the same intensity distribution; among the methods compared by Bolstad and colleagues, this simplest "complete data" method performed favorably ([[Quantile]], Worked example).[^bolstad]
3. **Summarization** of a probe set into one value per gene and array. RMA (robust multi-array average) combines background-adjusted, normalized, log-transformed PM values with a model that removes probe-specific affinities, and ignores MM probes.[^irizarry]
4. **Two-color arrays**: per spot, $M = \log_2(R/G)$ and $A = \tfrac12\log_2(RG)$; the MA plot ([[Log Fold Change]]) shows dye effects, which normalization removes by centering $M$.
5. **Downstream**: differential expression between groups ([[Differential Expression Analysis]], [[Student's t-Test]] with [[Multiple Testing Correction]]), clustering, and genotype calling by clustering allele fractions.

## Mathematical representation

**Signal of one feature.** With target concentration $x$ and probe affinity $K_j$, the fraction of probe molecules occupied is the hybridization isotherm $\theta_j = \dfrac{K_j x}{1 + K_j x}$ ([[Nucleic Acid Hybridization#Mathematical representation]], with roles swapped: here the target is in solution). The intensity of probe $j$ on array $i$ is
$$I_{ij} = b_i + I_{\max}\,\theta_{ij} + \varepsilon_{ij},$$
with $b_i$ the background, $I_{\max}$ the intensity at full occupancy and $\varepsilon_{ij}$ the noise.

> [!tip] In plain words
> The brightness of a spot is a sum: a background glow that is always there, a signal proportional to the share of probes occupied, and random noise. Once nearly all probes are taken, more target hardly makes it brighter.

- **Linear range.** For $K_j x \ll 1$: $I_{ij} - b_i \approx I_{\max} K_j x_i$, so $\log_2(I_{ij} - b_i) \approx \log_2 I_{\max} + \log_2 K_j + \log_2 x_i$: a **probe effect** plus a **sample effect**, additive on the log scale. This is the structure of the RMA model, $y_{ij} = \mu_i + a_j + e_{ij}$ for one probe set, with $y_{ij}$ the log2 PM intensity, $\mu_i$ the expression on array $i$ and $a_j$ the affinity of probe $j$, fitted robustly (Exercise 3).[^irizarry]
- **Compression.** Outside the linear range, a true ratio $x_2/x_1$ appears as $(I_2 - b)/(I_1 - b) = \dfrac{x_2 (1 + K x_1)}{x_1 (1 + K x_2)} < x_2/x_1$: fold changes of highly expressed genes are underestimated.
- **Quantile normalization.** Let $q_{(r)i}$ be the $r$-th smallest value of array $i$ and $\bar q_{(r)} = \frac{1}{n}\sum_i q_{(r)i}$ over $n$ arrays. Each value of rank $r$ in its array is replaced by $\bar q_{(r)}$, so all arrays share the distribution $\bar q$.[^bolstad]
- **Two-color.** $M = \log_2 R - \log_2 G$, $A = \frac12(\log_2 R + \log_2 G)$; if most genes do not change, the median of $M$ should be 0, and $M - \mathrm{median}(M)$ removes a global dye effect.
- **Genotypes and copies.** With allele intensities $I_A$, $I_B$, the B allele fraction $\beta = I_B/(I_A + I_B)$ is near 0, ½ and 1 for AA, AB and BB, and $\log_2\big((I_A + I_B)/T_{\mathrm{ref}}\big)$ is near 0 for two copies and near $-1$ for one ($T_{\mathrm{ref}}$: the total expected for two copies).

## Computational representation

Standard library only; all parameters and intensities are invented:

```python
import math


def intensity(x: float, k: float, background: float = 50.0, i_max: float = 60000.0) -> float:
    """Spot intensity for target concentration x (pM) and probe affinity k (1/pM):
    background plus a saturating hybridization signal (Langmuir isotherm)."""
    return background + i_max * k * x / (1 + k * x)


def quantile_normalize(arrays: list[list[float]]) -> list[list[float]]:
    """Give every array the same distribution: the mean of the sorted arrays (no ties assumed)."""
    n = len(arrays[0])
    reference = [sum(sorted(a)[r] for a in arrays) / len(arrays) for r in range(n)]
    result = []
    for a in arrays:
        normalized = [0.0] * n
        for rank, i in enumerate(sorted(range(n), key=lambda i: a[i])):
            normalized[i] = reference[rank]
        result.append(normalized)
    return result


# Invented parameters: background 50, saturation 60,000, probe affinity 0.01 per pM
print("true 8-fold change -> observed log2 ratio (raw / background-subtracted)")
for x in (0.01, 1, 10, 100, 1000):
    lo, hi = intensity(x, 0.01), intensity(8 * x, 0.01)
    print(f"x = {x:>7} pM: I = {lo:6.0f} -> {hi:6.0f}  log2 {math.log2(hi / lo):.2f} / "
          f"{math.log2((hi - 50) / (lo - 50)):.2f}")
print("same target at 10 pM, two probes:", round(intensity(10, 0.01)), round(intensity(10, 0.001)))
print([[round(v, 2) for v in a] for a in quantile_normalize([[5, 2, 3, 4], [4, 1, 6, 2], [3, 4, 6, 8]])])
```

```text
true 8-fold change -> observed log2 ratio (raw / background-subtracted)
x =    0.01 pM: I =     56 ->     98  log2 0.81 / 3.00
x =       1 pM: I =    644 ->   4494  log2 2.80 / 2.90
x =      10 pM: I =   5505 ->  26717  log2 2.28 / 2.29
x =     100 pM: I =  30050 ->  53383  log2 0.83 / 0.83
x =    1000 pM: I =  54595 ->  59309  log2 0.12 / 0.12
same target at 10 pM, two probes: 5505 644
[[6.33, 2.0, 3.0, 4.67], [4.67, 2.0, 6.33, 3.0], [2.0, 3.0, 4.67, 6.33]]
```

![[microarray-probe-response-saturation.svg]]

A true eightfold change ($\log_2 8 = 3$) is seen fully only in a narrow window: near the floor it needs exact background subtraction (here the background is known; on a real array it is estimated, with noise), near the ceiling it is compressed to 0.12. Two probes for the same target differ eightfold in intensity because of affinity alone.

## Worked example

> [!example] Quantile normalization by hand (invented log2 intensities, 4 probes × 3 arrays)
> Arrays: $A_1 = (5, 2, 3, 4)$, $A_2 = (4, 1, 6, 2)$, $A_3 = (3, 4, 6, 8)$.
> 1. **Sort each array**: $(2, 3, 4, 5)$, $(1, 2, 4, 6)$, $(3, 4, 6, 8)$.
> 2. **Average by rank**: rank 1: $(2 + 1 + 3)/3 = 2$; rank 2: $(3 + 2 + 4)/3 = 3$; rank 3: $(4 + 4 + 6)/3 = 4.67$; rank 4: $(5 + 6 + 8)/3 = 6.33$.
> 3. **Put each value back at its rank**: in $A_1$, 5 has rank 4 → 6.33, 2 → 2, 3 → 3, 4 → 4.67: $(6.33, 2, 3, 4.67)$. Likewise $A_2 = (4.67, 2, 6.33, 3)$ and $A_3 = (2, 3, 4.67, 6.33)$, the last line of the code output.
> 4. **Read the result.** All arrays now have the same values, only in different orders: array-wide differences (brighter scan, more labelled material) are gone, ranks within each array are kept. Array 3 looked globally brighter; after normalization its probe 1 is the lowest of all, because it was the lowest within its own array.
> 5. **The assumption.** This is right only if the true distributions are the same, i.e. if most genes do not change between samples; a global shift of expression would be erased.[^bolstad]

## Limitations and biases

> [!warning] What the signal does not tell you
> - **Prior knowledge required.** Only sequences with a probe are measured: unknown transcripts, isoforms and variants are invisible.[^wang]
> - **Cross-hybridization and background.** Partly complementary targets also pair; non-specific signal raises the floor.[^wang] MM probes were designed to measure it, but RMA leaves them out.[^irizarry]
> - **Limited dynamic range.** Background at the bottom and saturation at the top compress fold changes at both ends.[^wang]
> - **Probe effects.** Intensity depends on probe affinity (sequence, GC content, secondary structure), so intensities of two genes on one array are not comparable; a SNP in the sample's target under a probe lowers its signal like a drop in expression ([[Nucleic Acid Hybridization#Stringency]]).
> - **Comparisons across experiments** need careful normalization,[^wang] and **batch effects** (processing date, operator, reagent lot) can be confounded with the biological groups.[^leek]
> - **Dye effects** in two-color designs: any difference between the two dyes' labelling or scanning shifts every ratio.

## Common misconceptions

> [!warning] "A brighter spot means a more highly expressed gene"
> Only for the same probe across arrays. Between probes, affinity can change intensity eightfold or more for the same target amount (Computational representation). Arrays measure relative changes, not absolute abundances.

> [!warning] "The log ratio is the fold change"
> It is the fold change only in the linear range. Near saturation, an eightfold induction can read as 1.1-fold (Exercise 4); confirm important changes with an independent method such as [[Quantitative Polymerase Chain Reaction|RT-qPCR]].

> [!warning] "Normalization removes all technical variation"
> Quantile normalization removes differences in the overall distribution. It cannot remove a batch effect that moves some genes and not others, nor separate batch from biology when the two are confounded in the design.[^leek]

## History and variants

- **1995: the cDNA microarray.** Schena, Shalon, Davis and Brown printed 45 *Arabidopsis* cDNAs on glass and compared two samples by two-color fluorescence hybridization.[^schena]
- **1998: genome-wide biology.** Microarray time courses of synchronized yeast cultures identified 800 cell cycle-regulated genes.[^spellman]
- **2001: reporting standards.** MIAME defined the minimum information needed to interpret array results.[^brazma]
- **2003: probe-level statistics.** Quantile normalization and RMA became the standard preprocessing of oligonucleotide arrays.[^bolstad][^irizarry]
- **2009: RNA-seq.** Sequencing is reviewed as giving more precise measurements of transcript and isoform levels than hybridization;[^wang] SNP arrays remain a genotyping platform.[^laframboise]

## Advanced (L3)

- **Robust summaries.** In the additive model $y_{ij} = \mu_i + a_j + e_{ij}$, one defective probe (a SNP under it, a scratch on the array) should not move $\mu_i$. Median polish fits the model with medians instead of means, so a single outlier barely changes the estimate (Exercise 3).
- **Batch effects as a design problem.** In high-throughput data, technical batches are often correlated with the groups being compared; correction cannot rescue a fully confounded design, which is why randomizing samples across batches matters more than any algorithm.[^leek]
- **Mixtures of cells.** A tissue's expression profile is a weighted sum of its cell types' profiles; with reference profiles, the weights can be estimated by least squares, which revealed cell-type activation patterns behind a blood signature in lupus ([[Cell-Type Deconvolution]]).[^abbas]
- **Arrays as copy-number detectors.** Because total intensity tracks copy number and allele fractions track heterozygosity, a run of SNPs with lower total intensity and no heterozygous calls suggests a deletion ([[Copy Number Variation]], Exercise 5).

## Exercises

> [!question] Exercise 1 (L2)
> On one array, gene X's probe set reads 12.1 (log2) and gene Y's 8.3. A colleague concludes that X is about 14 times more expressed than Y. What is wrong, and what comparison would be valid?

> [!success]- Solution
> The difference $2^{3.8} \approx 14$ mixes expression with probe affinity, cross-hybridization and background: the same amount of target gives very different intensities on different probes (5,505 against 644 in the Computational representation). Valid comparisons use the **same** probe set across arrays (X in condition 1 against X in condition 2), after normalization. For absolute abundance, use a calibrated method (standard curve in [[Quantitative Polymerase Chain Reaction]]) or, approximately, RNA-seq.

> [!question] Exercise 2 (L2)
> Invented two-color intensities for five genes, red (treated) and green (control): R = (1200, 300, 5000, 800, 15000), G = (600, 310, 5200, 3300, 14000). Compute $M$ and $A$, normalize $M$ by its median and interpret.

> [!success]- Solution
> $M_1 = \log_2(1200/600) = 1.0$, $A_1 = \tfrac12\log_2(1200 \times 600) = 9.73$; likewise $M = (1.0, -0.05, -0.06, -2.04, 0.1)$ and $A = (9.73, 8.25, 12.32, 10.67, 13.82)$. The median of $M$ is $-0.05$, so normalized $M = (1.05, 0.0, -0.01, -2.0, 0.15)$.
> Gene 1 is about twofold up ($M \approx 1$), gene 4 about fourfold down ($M \approx -2$), the others unchanged. The median is near 0 here, so normalization barely moves anything; with five genes the median is a fragile estimate of the dye effect, real arrays use thousands of spots. One array is one pair of samples: without replicates there is no test ([[Biological Replicate]]).

> [!question] Exercise 3 (L3, Python)
> Implement Tukey's median polish for a probes × arrays table of log2 PM intensities and apply it to the invented probe set below, where probe 4 has an outlier on array 3. Compare with the plain column means.

> [!success]- Solution
> ```python
> from statistics import median
>
>
> def median_polish(y: list[list[float]], n_iter: int = 10):
>     """Tukey median polish of a probes x arrays table: y = overall + probe + array + residual."""
>     r = [row[:] for row in y]
>     overall, probe, array = 0.0, [0.0] * len(r), [0.0] * len(r[0])
>     for _ in range(n_iter):
>         for i, row in enumerate(r):                      # sweep out probe (row) medians
>             med = median(row)
>             probe[i] += med
>             r[i] = [v - med for v in row]
>         med = median(array)
>         overall, array = overall + med, [v - med for v in array]
>         for j in range(len(array)):                      # sweep out array (column) medians
>             med = median(row[j] for row in r)
>             array[j] += med
>             for row in r:
>                 row[j] -= med
>         med = median(probe)
>         overall, probe = overall + med, [v - med for v in probe]
>     return overall, probe, array
>
>
> # invented log2 PM intensities, 5 probes x 3 arrays; probe 4 has an outlier on array 3
> y = [[7.1, 8.0, 9.1], [9.0, 9.9, 11.0], [6.2, 7.1, 8.3], [8.1, 9.0, 13.5], [7.6, 8.6, 9.5]]
> overall, probe, array = median_polish(y)
> print("median polish:", [round(overall + v, 2) for v in array])
> print("plain mean   :", [round(sum(row[j] for row in y) / len(y), 2) for j in range(3)])
> print("probe effects:", [round(v, 2) for v in probe])
> ```
> ```text
> median polish: [7.6, 8.5, 9.6]
> plain mean   : [7.6, 8.52, 10.28]
> probe effects: [-0.5, 1.4, -1.4, 0.5, 0.0]
> ```
> Every probe rises by about 1 log2 unit per array, except probe 4 on array 3 (+4.5). The mean is pulled up to 10.28; median polish gives 9.6, the value the other four probes agree on. The probe effects are the affinities $a_j$ of the model: they are estimated and removed, not mistaken for expression.

> [!question] Exercise 4 (L3)
> With the invented `intensity` model (affinity 0.01 pM⁻¹), what fold change does a true eightfold induction appear as, after exact background subtraction, at 100 pM and at 1,000 pM? What does this imply for the most highly expressed genes?

> [!success]- Solution
> From the compression formula, $(I_2 - b)/(I_1 - b) = 8 \cdot \dfrac{1 + Kx_1}{1 + 8Kx_1}$: at $Kx_1 = 1$ this is $8 \times 2/9 = 1.78$; at $Kx_1 = 10$, $8 \times 11/81 = 1.09$ (the code gives `1.78` and `1.09`). Background subtraction cannot undo saturation. Abundant transcripts show artificially small changes, so a "modest" change in a highly expressed gene may be large; check with RT-qPCR or RNA-seq.

> [!question] Exercise 5 (L3, Python)
> Invented allele intensities $(I_A, I_B)$ at six consecutive SNPs of one person: (5200, 300), (2700, 2500), (250, 4900), (2600, 200), (150, 2400), (2550, 120); two copies give a total of about 5,200. Call genotypes with $\beta < 0.2$ → AA, $\beta > 0.8$ → BB, else AB (a toy rule), compute the log2 total ratio, and interpret SNPs 4 to 6.

> [!success]- Solution
> ```python
> import math
>
> snps = [("SNP1", 5200, 300), ("SNP2", 2700, 2500), ("SNP3", 250, 4900),     # invented (A, B)
>         ("SNP4", 2600, 200), ("SNP5", 150, 2400), ("SNP6", 2550, 120)]
> reference_total = 5200
> for name, a_int, b_int in snps:
>     beta = b_int / (a_int + b_int)
>     call = "AA" if beta < 0.2 else "BB" if beta > 0.8 else "AB"
>     print(name, f"beta {beta:.2f}", call, f"log2 total ratio {math.log2((a_int + b_int) / reference_total):+.2f}")
> ```
> ```text
> SNP1 beta 0.05 AA log2 total ratio +0.08
> SNP2 beta 0.48 AB log2 total ratio +0.00
> SNP3 beta 0.95 BB log2 total ratio -0.01
> SNP4 beta 0.07 AA log2 total ratio -0.89
> SNP5 beta 0.94 BB log2 total ratio -1.03
> SNP6 beta 0.04 AA log2 total ratio -0.96
> ```
> SNPs 4-6 have half the total intensity (log2 ratio ≈ −1) and no heterozygous call: consistent with **one copy** of the region, a hemizygous deletion. The calls "AA" and "BB" there are really "A" and "B": genotype callers that assume two copies mislabel them. Three SNPs are too few for a confident call; real analyses segment long runs of SNPs ([[Copy Number Variation]]).

## Mastery checklist

- [ ] 1 Recognized: I can say what a feature, probe, probe set and target are, and what expression and SNP arrays measure.
- [ ] 2 Understood: I can explain two-color versus one-color designs, PM and MM probes, and why intensity depends on affinity, background and saturation.
- [ ] 3 Practiced: I can quantile normalize, compute M and A, fit median polish and call toy genotypes in Python.
- [ ] 4 Applied: I preprocessed a public array dataset (background, normalization, summarization) and tested differential expression with replicates.
- [ ] 5 Explained: I can explain the compression of fold changes, cross-hybridization, batch confounding and when to prefer RNA-seq or a SNP array today.

## References

[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), methods for manipulating DNA and RNA (hybridization, DNA microarrays).
[^schena]: [[Schena 1995 - Quantitative Monitoring of Gene Expression Patterns with a Complementary DNA Microarray]], *Science* 270(5235):467-470 (cDNAs printed on glass, two-color fluorescence hybridization, 45 *Arabidopsis* genes).
[^irizarry]: [[Irizarry 2003 - Exploration, Normalization, and Summaries of High Density Oligonucleotide Array Probe Level Data]], *Biostatistics* 4(2):249-264 (MM probes with the 13th base changed; RMA of background-adjusted, normalized, log-transformed PM values with probe affinities removed).
[^bolstad]: [[Bolstad 2003 - A Comparison of Normalization Methods for High Density Oligonucleotide Array Data]], *Bioinformatics* 19(2):185-193 (quantile normalization among complete-data methods).
[^laframboise]: [[LaFramboise 2009 - Single Nucleotide Polymorphism Arrays - A Decade of Biological, Computational and Technological Advances]], *Nucleic Acids Research* 37(13):4181-4193 (platforms, computational methods, applications).
[^wang]: [[Wang 2009 - RNA-Seq - A Revolutionary Tool for Transcriptomics]], *Nature Reviews Genetics* 10(1):57-63 (limitations of hybridization-based approaches compared with RNA-seq).
[^brazma]: [[Brazma 2001 - Minimum Information About a Microarray Experiment]], *Nature Genetics* 29(4):365-371.
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], *Nature Reviews Genetics* 11(10):733-739.
[^spellman]: [[Spellman 1998 - Comprehensive Identification of Cell Cycle-Regulated Genes of the Yeast Saccharomyces cerevisiae]], *Molecular Biology of the Cell* 9(12):3273-3297 (three synchronization methods, 800 cell cycle-regulated genes).
[^abbas]: [[Abbas 2009 - Deconvolution of Blood Microarray Data Identifies Cellular Activation Patterns in Systemic Lupus Erythematosus]], *PLoS ONE* 4(7):e6098.
