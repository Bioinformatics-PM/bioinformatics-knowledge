---
aliases:
  - Somatic Variant
  - Germline Mutation
  - Germline versus Somatic
  - Mosaicism
  - Post-Zygotic Mutation
  - Driver Mutation
  - Passenger Mutation
  - Mutational Signature
  - Mutation somatique
  - Mosaïcisme
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Mutation]]"
  - "[[Point Mutation]]"
  - "[[Mitosis]]"
  - "[[Genotype]]"
  - "[[Mutation Rate]]"
  - "[[Binomial Distribution]]"
related:
  - "[[Cancer]]"
  - "[[Oncogene]]"
  - "[[Tumor Suppressor Gene]]"
  - "[[DNA Repair]]"
  - "[[Somatic Variant Calling]]"
  - "[[Somatic Variant Classification]]"
  - "[[Precision Oncology]]"
  - "[[Non-Negative Matrix Factorization]]"
  - "[[Trio Analysis]]"
  - "[[Genetic Disease]]"
  - "[[Structural Variant]]"
  - "[[Copy Number Variation]]"
projects: []
sources:
  - "[[Biology 2e (OpenStax)]]"
  - "[[An Introduction to Genetic Analysis (Griffiths)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Biesecker 2013 - A Genomic View of Mosaicism and Human Disease]]"
  - "[[Hanahan 2011 - Hallmarks of Cancer - The Next Generation]]"
  - "[[Vogelstein 2013 - Cancer Genome Landscapes]]"
  - "[[Alexandrov 2013 - Signatures of Mutational Processes in Human Cancer]]"
  - "[[Li 2017 - Standards and Guidelines for the Interpretation and Reporting of Sequence Variants in Cancer]]"
---

# Somatic Mutation

> [!abstract]
> A somatic mutation arises in a body cell after conception: it is copied into that cell's descendants, making the body a mosaic, but it is not passed to children; tumours are clones built from such mutations.

## Definition

A **germline mutation** is present in the gametes (or their precursors) and can be transmitted to offspring, where it is present in every cell. A **somatic mutation** arises in any other cell and is passed only to that cell's descendants within the same body; it is not inherited by offspring, but it can contribute to cancer.[^os14][^griffiths] Because it arises after fertilization (post-zygotically), a somatic mutation makes the individual a **mosaic**: an organism made of genetically distinct cell populations.[^biesecker]

## Why it matters

- **Cancer genomics.** Tumour sequencing aims at the mutations the tumour acquired, separated from the patient's inherited variants by comparing tumour and normal tissue ([[Somatic Variant Calling]]). Somatic variants are then tiered by clinical significance (tier I strong, II potential, III unknown, IV benign or likely benign), a scheme distinct from the germline one; germline findings in tumour sequencing fall back under germline rules.[^li]
- **Allele fractions are not 0, 0.5 or 1.** A somatic variant is carried by a fraction of the cells sampled, so its variant allele fraction (VAF) can take any value below 0.5. Germline callers that expect heterozygotes near 0.5 miss or misclassify it.
- **Mosaicism in disease and in healthy people.** Mosaic variants cause many conditions, and mosaicism is more common in normal individuals than once thought; sequencing and SNP arrays now detect it.[^biesecker]
- **Mutational processes.** The pattern of somatic substitutions in a tumour records the DNA damage and repair failures it went through ([[DNA Repair]]).[^alexandrov]

## Core (L2)

### Germline and somatic, side by side

| | Germline | Somatic |
|---|---|---|
| Arises in | a gamete or its precursors (or is inherited) | a body cell after fertilization |
| Cells carrying it | all cells of the offspring | the descendants of one cell: a clone |
| Transmitted to children | yes | no (unless the clone includes germ cells) |
| Expected VAF in a bulk sample (heterozygous, diploid) | 0.5 | $f/2$, $f$ = fraction of cells carrying it |
| Found by | comparing with a reference or with parents ([[Trio Analysis]]) | comparing two tissues of one person (tumour and normal) |

### Timing decides the extent of the mosaic

```mermaid
flowchart TD
  Z["Zygote"] --> A["Mutation in an early embryonic cell"]
  Z --> B["Unmutated sister cell"]
  A --> C["Many tissues mosaic<br/>(high cell fraction)"]
  A --> G["Germ-cell precursors mosaic:<br/>can reach several children"]
  B --> D["Adult stem cell"]
  D --> E["Late mutation:<br/>small clone, one tissue"]
  E --> T["Driver mutations + selection:<br/>clonal expansion, tumour"]
```

A mutation in one of the two cells of the first cleavage could end up in about half of the body's cells; one arising later, in a smaller fraction; one in an adult stem cell, in a single small clone. If the mutated lineage includes germ-cell precursors, a parent who looks unaffected can transmit the same "new" variant to several children (germline or gonadal mosaicism), which breaks the usual assumption that a de novo variant will not recur in siblings ([[Pedigree Analysis]]). A child's post-zygotic mutation, conversely, appears in a trio as a de novo variant with a low allele fraction ([[Mutation Rate]]).

### Cancer as somatic evolution

A tumour is a clone: the descendants of one cell that accumulated somatic mutations and was selected for growth.[^alberts] The capabilities it acquires are summarized as hallmarks (sustained proliferative signaling, evasion of growth suppressors, resistance to cell death, replicative immortality, angiogenesis, invasion and metastasis), and **genome instability** is an enabling characteristic: it generates the genetic diversity on which selection acts.[^hanahan] Most somatic mutations in a tumour are **passengers**, with no selective growth advantage; a typical tumour carries two to eight **driver** mutations, in genes such as [[Oncogene|oncogenes]] and [[Tumor Suppressor Gene|tumour suppressors]].[^vogelstein]

## Advanced (L3)

### The mutational landscape of tumours

Across tumours of one type, a few genes are mutated in a high percentage of cases ("mountains") and a much larger number only rarely ("hills").[^vogelstein] In common solid tumours (colon, breast, brain, pancreas), an average of 33 to 66 genes carry subtle somatic mutations; about 140 genes are known whose intragenic mutations can drive tumorigenesis, and they converge on 12 signaling pathways that regulate three core processes: cell fate, cell survival and genome maintenance.[^vogelstein] Two tumours of the same type can therefore share almost no driver gene and still disrupt the same pathways, which is why results are aggregated by pathway as well as by gene.

### Clonal and subclonal mutations

Let a tumour sample have **purity** $\pi$ (fraction of tumour cells) and a heterozygous mutation be present in a fraction $c$ of the tumour cells, its **cancer cell fraction** (CCF). In a copy-neutral diploid region the expected VAF is $\pi c / 2$. Clonal mutations ($c = 1$), present in the founding cell, cluster at $\pi/2$; subclonal ones, acquired later in one branch, fall below. Copy-number changes alter this relation ([[Copy Number Variation]]), so CCF estimation combines VAF with copy number.

### Mutational signatures

Somatic substitutions are commonly classified by their trinucleotide context: the mutated base is written as a pyrimidine (C or T, reverse-complementing the context otherwise), giving 6 substitution types × 4 five-prime bases × 4 three-prime bases = 96 classes. Each mutational process leaves a characteristic spectrum, its **signature**, and a tumour's catalogue is a mixture of them. From 4,938,362 somatic mutations in 7,042 cancers, Alexandrov and colleagues extracted more than 20 distinct signatures: some associated with age at diagnosis, known mutagenic exposures or defects of DNA maintenance, one attributed to the APOBEC family of cytidine deaminases and present in many cancer types, many without known cause; they also described **kataegis**, clusters of hypermutation in small regions.[^alexandrov] Extraction factorizes a non-negative matrix of catalogues into signatures and exposures ([[Non-Negative Matrix Factorization]]).

## Frontier (M1)

Two directions dominate. **Fitting** known signatures to a new tumour, a non-negative least-squares problem (Computational representation), is used to infer exposures and repair defects from a single genome; it requires choosing the reference catalogue, since later studies extended and renumbered the original signatures.[^alexandrov] **Mosaicism in normal tissues** is measured by deep and single-cell sequencing: low-fraction clones are frequent in healthy people,[^biesecker] which makes "somatic" no longer synonymous with "cancer" and complicates both tumour-only calling and germline calling at low VAF.

## Mathematical representation

**Read counts.** At a site with depth $n$, the ALT read count is $X \sim \mathrm{Binomial}(n, v)$ ([[Binomial Distribution]]), where the true allele fraction is

$$v = \frac{\pi\, c\, m}{\pi\, N_T + 2(1 - \pi)},$$

with $\pi$ the purity, $c$ the cancer cell fraction, $m$ the number of mutated copies per tumour cell and $N_T$ the tumour copy number at the locus; for a copy-neutral heterozygous mutation ($N_T = 2$, $m = 1$), $v = \pi c / 2$. In a non-tumour mosaic, $v = f/2$ for a fraction $f$ of cells.

> [!tip] In plain words
> Mutated copies divided by all copies. Only a share $c$ of the cancer cells has the mutation, on $m$ copies each. With 80 % cancer cells, half of them mutated on 1 copy out of 2, that is 0.4 out of 2, or 20 %.

- **Presence test**: with sequencing error rate $\varepsilon$, the variant is supported if $P(X \ge x \mid n, \varepsilon) < \alpha$.
- **Germline-heterozygote test**: a variant is unlikely to be germline heterozygous if $P(X \le x \mid n, 1/2)$ is tiny.
- **Signatures**: a catalogue $\mathbf{m} \in \mathbb{N}^{96}$ is modelled as $\mathbf{m} \approx S\mathbf{e}$, with $S \in \mathbb{R}_{\ge 0}^{96 \times K}$ (columns sum to 1) and exposures $\mathbf{e} \ge 0$. Fitting known $S$: $\min_{\mathbf{e} \ge 0} \lVert \mathbf{m} - S\mathbf{e} \rVert_2$. Extraction from many tumours: $M \approx S E$ with both unknown.

## Computational representation

Classify sites of an invented tumour-normal pair with binomial tail tests and estimate CCF; map substitutions to pyrimidine-centred classes; fit exposures to two invented signatures with non-negative least squares (NumPy and SciPy).

```python
from math import comb

import numpy as np
from scipy.optimize import nnls


def p_at_least(k: int, n: int, p: float) -> float:
    """Binomial upper tail P(X >= k), X ~ Binomial(n, p)."""
    return sum(comb(n, i) * p ** i * (1 - p) ** (n - i) for i in range(k, n + 1))


def classify(t_alt, t_dp, n_alt, n_dp, err=0.01, alpha=1e-3, purity=0.6):
    """Tumour-normal call at one site: is the ALT allele present beyond sequencing error?"""
    in_tumour = p_at_least(t_alt, t_dp, err) < alpha
    in_normal = p_at_least(n_alt, n_dp, err) < alpha
    if in_normal:
        return "germline", round(n_alt / n_dp, 2)
    if in_tumour:
        ccf = min(1.0, 2 * (t_alt / t_dp) / purity)          # copy-neutral, heterozygous
        flag = " (ALT reads in normal)" if n_alt else ""
        return f"somatic, CCF ~ {ccf:.2f}{flag}", round(t_alt / t_dp, 2)
    return "not supported", round(t_alt / t_dp, 2)


# Invented tumour-normal pair, tumour purity 0.6: (tumour ALT, depth, normal ALT, depth)
sites = {"s1": (30, 60, 28, 55), "s2": (18, 80, 0, 50), "s3": (3, 70, 0, 45),
         "s4": (45, 50, 40, 42), "s5": (25, 100, 3, 60)}
for name, reads in sites.items():
    print(name, *classify(*reads))

# Mutational spectrum: pyrimidine-centred substitution classes
COMP = str.maketrans("ACGT", "TGCA")


def channel(trinuc: str, alt: str) -> str:
    """'TCA' + 'T' -> 'T[C>T]A'; purine centres are reverse-complemented."""
    if trinuc[1] in "AG":
        trinuc, alt = trinuc.translate(COMP)[::-1], alt.translate(COMP)
    return f"{trinuc[0]}[{trinuc[1]}>{alt}]{trinuc[2]}"


print(channel("TCA", "T"), channel("TGA", "A"), channel("ACG", "T"))

# Exposures to two invented signatures over the 6 substitution types (real analyses use 96)
types = ["C>A", "C>G", "C>T", "T>A", "T>C", "T>G"]
S = np.array([[0.05, 0.05, 0.70, 0.05, 0.10, 0.05],     # signature X: C>T rich
              [0.60, 0.10, 0.10, 0.05, 0.10, 0.05]]).T  # signature Y: C>A rich
catalogue = np.array([47, 14, 147, 12, 27, 13])          # invented counts, 260 mutations
exposure, residual = nnls(S, catalogue)
print({k: round(float(v), 1) for k, v in zip("XY", exposure)}, round(float(residual), 1))
```

```text
s1 germline 0.51
s2 somatic, CCF ~ 0.75 0.23
s3 not supported 0.04
s4 germline 0.95
s5 somatic, CCF ~ 0.83 (ALT reads in normal) 0.25
T[C>T]A T[C>T]A A[C>T]G
{'X': 201.1, 'Y': 61.1} 2.6
```

s1 and s4 are in the normal at VAF about 0.5 and 1: germline heterozygous and homozygous. s2 is absent from the normal and, at purity 0.6, carried by about three quarters of the tumour cells: subclonal. s3 (3 reads of 70) is not distinguishable from sequencing error at this threshold. s5 passes but has 3 ALT reads in the normal: tumour cells contaminating the normal sample, or a mosaic variant, to inspect before reporting. `TCA>T` and `TGA>A` fall in the same class because they are the same event read on opposite strands. The catalogue is explained by about 201 mutations of signature X and 61 of Y.

## Worked example

> [!example] Reading VAFs in a tumour-normal pair (invented)
> Tumour purity estimated at 0.8. Three variants absent from the normal tissue have tumour VAFs 0.40, 0.39 and 0.12, all in copy-neutral regions.
>
> 1. **Clonal expectation**: $\pi/2 = 0.40$. The first two variants have CCF $\approx 2 \times 0.40 / 0.8 = 1.0$ and $0.98$: clonal, present in the founding cell.
> 2. **Third variant**: CCF $= 2 \times 0.12 / 0.8 = 0.30$: subclonal, present in about 30 % of tumour cells, acquired later in one branch.
> 3. **Interpretation**: a driver among the clonal mutations is shared by all tumour cells, a better treatment target than a subclonal one; a subclonal resistance mutation may expand under therapy.
> 4. **Caveat**: in a region where the tumour has lost the other allele, a clonal mutation would show VAF $0.8 / (0.8 + 2 \times 0.2) = 0.67$; copy number must be checked before concluding.

## Common misconceptions

> [!warning] "Somatic mutations are only about cancer"
> Every cell division can introduce mutations ([[DNA Replication]]), and mosaic variants cause non-cancer disorders and are common in healthy people.[^biesecker]

> [!warning] "A de novo variant in a child cannot recur in a sibling"
> If it arose in a parent's germ-cell precursors (gonadal mosaicism), several gametes carry it, and siblings can inherit the same variant although both parents test negative in blood.

> [!warning] "Every mutation in a tumour helps the tumour"
> Most are passengers carried along by clonal expansion; a typical tumour has only two to eight drivers.[^vogelstein] Recurrence across tumours, not presence in one, is the main evidence for a driver.

> [!warning] "A somatic variant has VAF 0.5 like a heterozygote"
> Its VAF is $\pi c / 2$ in a copy-neutral region: purity, subclonality and copy number all lower or shift it. A VAF of 0.2 can be a clonal mutation in an impure sample or a subclonal one in a pure sample.

## Exercises

> [!question] Exercise 1 (L2)
> For each case, say whether the mutation can be transmitted to children: (a) a UV-induced mutation in a skin cell; (b) a mutation in a spermatogonium; (c) a mutation in one cell of a two-cell embryo; (d) a mutation in a tumour of the liver.

> [!success]- Solution
> (a) No: somatic, confined to that skin clone. (b) Yes: germline, carried by the sperm descending from that spermatogonium. (c) Possibly: the descendants of that cell form roughly half of the body, and they may include germ-cell precursors. (d) No: somatic.[^os14]

> [!question] Exercise 2 (L2)
> In a model where every cell divides synchronously and all cells contribute equally to the adult, a mutation arises in one of the 8 cells after the third cleavage. What fraction of cells carries it, and what VAF do you expect in blood if blood descends proportionally from all 8 cells?

> [!success]- Solution
> $f = 1/8$, so VAF $= f/2 = 1/16 \approx 0.06$. Real embryos do not contribute equally to every tissue, so the VAF varies between tissues, one of the signatures of mosaicism.

> [!question] Exercise 3 (L2)
> A tumour of purity 0.5 shows a mutation at VAF 0.25 and another at VAF 0.10, both copy-neutral and absent from the normal. Compute their CCFs and interpret.

> [!success]- Solution
> CCF $= 2 \times \text{VAF} / \pi$: 1.0 and 0.4. The first is clonal, present in every tumour cell; the second subclonal, in 40 % of tumour cells.

> [!question] Exercise 4 (L3, Python)
> In blood from a child with a suspected disorder, a variant shows 9 ALT reads out of 60. Using `p_at_least`, test whether this is compatible with (a) a germline heterozygote and (b) sequencing error at 1 %. What does it suggest?

> [!success]- Solution
> ```python
> print(f"{1 - p_at_least(10, 60, 0.5):.2e}")   # P(X <= 9 | het):    1.54e-08
> print(f"{p_at_least(9, 60, 0.01):.2e}")       # P(X >= 9 | error):  9.33e-09
> ```
>
> Both are rejected: 9/60 = 0.15 is far too low for a heterozygote and far too high for error. The likely explanation is a mosaic variant carried by about 30 % of blood cells ($f = 2 \times 0.15$), a post-zygotic mutation. Confirmation would come from deeper sequencing or another tissue; in a trio it would have been flagged by a low-VAF filter ([[Mutation Rate]]).[^biesecker]

> [!question] Exercise 5 (L3, Python)
> Using `channel`, map `GGT>T`, `CCT>A` and `AGA>C` to pyrimidine-centred classes, and verify by counting that there are 96 classes. Why collapse a substitution and its reverse complement into one class?

> [!success]- Solution
> `A[C>A]C`, `C[C>A]T` and `T[C>G]T`. Classes: 6 pyrimidine substitutions (C>A, C>G, C>T, T>A, T>C, T>G) × 4 × 4 flanking bases = 96. A G>T change on one strand is a C>A change on the other: the DNA double helix does not say which strand "mutated", so both readings describe one event, and keeping both would split the same process into two halves.

> [!question] Exercise 6 (M1, Python)
> Add a third invented signature Z = `[0.1, 0.1, 0.2, 0.2, 0.2, 0.2]` (flat) to `S` and refit the same catalogue. Compare the exposures and residual with the two-signature fit, and discuss the risk of fitting too many signatures.

> [!success]- Solution
> ```python
> S3 = np.column_stack([S, [0.1, 0.1, 0.2, 0.2, 0.2, 0.2]])
> e3, r3 = nnls(S3, catalogue)
> print([round(float(v), 1) for v in e3], round(float(r3), 1))
> # [201.1, 61.1, 0.0] 2.6
> ```
>
> Here Z receives no exposure and the residual stays at 2.6: X and Y already explain the catalogue, and nothing supports process Z. In general the residual can only stay equal or decrease when a signature is added, because the smaller solution remains available, so a small decrease is not evidence either: with noisy catalogues and many candidate signatures, some counts end up assigned to processes that never acted. Signature fitting therefore restricts the candidate set (by tissue, known exposures) and asks whether an added signature improves the fit beyond what noise would; the choice of reference catalogue matters too.[^alexandrov]

## Mastery checklist

- [ ] 1 Recognized: I can define germline and somatic mutations, mosaicism, drivers and passengers.
- [ ] 2 Understood: I can explain how timing sets the extent of a mosaic, why tumours are clones, and how purity and subclonality shape VAF.
- [ ] 3 Practiced: I can classify tumour-normal sites with binomial tests, estimate CCF, and map substitutions to the 96 classes in Python.
- [ ] 4 Applied: on a real tumour-normal VCF, I separate germline from somatic calls, flag contamination and interpret VAF clusters with copy number.
- [ ] 5 Explained: I can teach the mutational landscape of tumours, how signatures are extracted and fitted and their pitfalls, and why mosaicism matters for germline genetics.

## References

[^os14]: [[Biology 2e (OpenStax)]], ch. 14 "DNA Structure and Function" (mutations: germline and somatic).
[^griffiths]: [[An Introduction to Genetic Analysis (Griffiths)]], 7th ed. (2000), treatment of gene mutation: somatic and germinal mutation.
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of cancer as a microevolutionary process: clonal origin of tumours, accumulation of somatic mutations and selection.
[^biesecker]: [[Biesecker 2013 - A Genomic View of Mosaicism and Human Disease]], *Nature Reviews Genetics* 14(5):307-320: definition, detection, prevalence in normal individuals.
[^hanahan]: [[Hanahan 2011 - Hallmarks of Cancer - The Next Generation]], *Cell* 144(5):646-674: the six hallmarks and genome instability as an enabling characteristic.
[^vogelstein]: [[Vogelstein 2013 - Cancer Genome Landscapes]], *Science* 339(6127):1546-1558: mountains and hills, 33 to 66 mutated genes, about 140 driver genes, two to eight drivers per tumour, 12 pathways.
[^alexandrov]: [[Alexandrov 2013 - Signatures of Mutational Processes in Human Cancer]], *Nature* 500:415-421: 4,938,362 mutations from 7,042 cancers, more than 20 signatures, APOBEC, kataegis; the 96-class trinucleotide classification as usually described; later catalogues extend and renumber the signatures.
[^li]: [[Li 2017 - Standards and Guidelines for the Interpretation and Reporting of Sequence Variants in Cancer]], *The Journal of Molecular Diagnostics* 19(1):4-23: four-tier system; germline findings.
