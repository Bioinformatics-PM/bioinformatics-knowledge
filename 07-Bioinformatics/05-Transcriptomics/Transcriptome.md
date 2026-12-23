---
aliases:
  - Transcriptomes
  - Expression Profile
  - Reference Transcriptome
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Gene Expression]]"
  - "[[Transcription]]"
  - "[[Messenger RNA]]"
  - "[[Non-Coding RNA]]"
  - "[[RNA Processing]]"
  - "[[Alternative Splicing]]"
  - "[[Omics]]"
related:
  - "[[Genome]]"
  - "[[Gene Regulation]]"
  - "[[Cell Differentiation]]"
  - "[[Cell Type]]"
  - "[[RNA Sequencing]]"
  - "[[Count Matrix]]"
  - "[[Count Normalization]]"
  - "[[Gene Annotation]]"
  - "[[Transcript Quantification]]"
  - "[[Cell-Type Deconvolution]]"
  - "[[Single-Cell RNA Sequencing]]"
  - "[[RNA Velocity]]"
projects: []
sources:
  - "[[Wang 2009 - RNA-Seq - A Revolutionary Tool for Transcriptomics]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Conesa 2016 - A Survey of Best Practices for RNA-Seq Data Analysis]]"
  - "[[IHGSC 2004 - Finishing the Euchromatic Sequence of the Human Genome]]"
  - "[[Wang 2008 - Alternative Isoform Regulation in Human Tissue Transcriptomes]]"
  - "[[Derrien 2012 - The GENCODE v7 Catalog of Human Long Noncoding RNAs]]"
  - "[[Mortazavi 2008 - Mapping and Quantifying Mammalian Transcriptomes by RNA-Seq]]"
  - "[[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]]"
  - "[[Ensembl]]"
  - "[[La Manno 2018 - RNA Velocity of Single Cells]]"
  - "[[Luecken 2019 - Current Best Practices in Single-Cell RNA-Seq Analysis - A Tutorial]]"
---

# Transcriptome

> [!abstract]
> The transcriptome is the set of RNA molecules present in a cell or tissue at a given moment, with their quantities: a readout of which genes are in use, which changes with cell type, condition and time while the genome stays the same.

## Definition

The **transcriptome** is the complete set of transcripts in a cell, and their quantities, for a specific developmental stage or physiological condition.[^wang09] It contains protein-coding messenger RNAs, each possibly in several isoforms, and non-coding RNAs ([[Messenger RNA]], [[Non-Coding RNA]], [[Alternative Splicing]]). The word is used in two senses that bioinformaticians must keep apart:

- the **reference transcriptome**: the catalog of transcript models an organism is known to make, distributed as a versioned annotation (transcript structures in [[GFF Format]], transcript sequences in FASTA);[^ensembl]
- a **measured transcriptome**: the abundance of each transcript in one sample, estimated from an assay such as [[RNA Sequencing]] and stored as a column of a [[Count Matrix]].

## Why it matters

- **It is what RNA-seq samples.** Every expression dataset is a sample of a transcriptome, read through a library protocol, an aligner and an annotation ([[RNA Sequencing]], [[Spliced Read Alignment]], [[Count Matrix]]).
- **Its composition dictates the protocol.** Ribosomal RNA typically makes up more than 90 % of the total RNA of a cell and mRNA only 1 to 2 %, so libraries must enrich mRNA or deplete rRNA before sequencing.[^conesa]
- **Its composition distorts the numbers.** Sequencing measures shares of a fixed total: a few very abundant transcripts, or a change in cell-type proportions, shift the apparent level of every other gene ([[Count Normalization]], Advanced).
- **The reference is an input file.** Aligners, counters and quantifiers take the annotation as a parameter; changing its release changes the transcripts that can be found and counted ([[Gene Annotation]], [[Transcript Quantification]]).[^ensembl]

## Core (L2)

### What is in a transcriptome

The same genome gives different transcriptomes ([[Gene Expression#Core (L1)]]); what they are made of is set by the classes of RNA a cell produces and keeps:

| Component | Order of magnitude | Consequence for data |
|---|---|---|
| Ribosomal RNA | more than 90 % of total RNA[^conesa] | removed or avoided by the library protocol ([[RNA Sequencing]]) |
| mRNA | 1 to 2 % of total RNA[^conesa]; 20,000 to 25,000 human protein-coding genes[^ihgsc] | the usual target of expression studies |
| mRNA isoforms | 92 to 94 % of human genes alternatively spliced[^wang08] | more transcripts than genes; reads shared between isoforms ([[Transcript Quantification]]) |
| Long non-coding RNAs | 9,277 manually annotated human lncRNA genes, 14,880 transcripts (GENCODE v7); lower expression and more tissue-specific than protein-coding genes[^derrien] | many genes with few reads; strong tissue patterns |

Abundances span a wide range: in the first mouse RNA-seq transcriptomes, detection was linear over five orders of magnitude, measured with spiked-in RNA standards.[^mortazavi] A handful of highly expressed genes therefore takes a large share of any sample (Computational representation).

### Why it changes with cell type

The cells of a multicellular organism differ because they synthesize and accumulate different sets of RNA and protein molecules, without changing the sequence of their DNA. Many genes are expressed in all cell types, others only in specialized ones ([[Cell Differentiation]], [[Cell Type]]).[^alberts] The differences are not only which genes are on: across human tissues, most alternative splicing and alternative polyadenylation events vary in their isoform ratios, and the variation between tissues is two- to threefold larger than between individuals.[^wang08] Two tissues can express the same gene and still have different transcriptomes because they make different isoforms of it ([[RNA Processing]]).

### Why it changes with condition and time

A cell changes the expression of its genes in response to signals from outside ([[Gene Regulation]], [[Transcription Factor]]).[^alberts] The level of each RNA is a balance between synthesis and degradation, both measured gene by gene for more than 5,000 mouse genes.[^schwan] That balance has a consequence for any snapshot: after a change in transcription, an unstable mRNA reaches its new level within a few half-lives, a stable one lags for hours (Mathematical representation). The transcriptome at one time point is thus a mixture of recent and older states.

```mermaid
flowchart LR
    G["genome<br/>(same in every cell)"] --> PX["regulatory state<br/>of cell type X"]
    G --> PY["regulatory state<br/>of cell type Y"]
    S["signal, treatment,<br/>time"] --> PX
    PX --> TX["transcriptome X<br/>(genes, isoforms, levels)"]
    PY --> TY["transcriptome Y"]
    TX --> B["bulk tissue:<br/>mixture of X and Y"]
    TY --> B
    B --> L["RNA-seq library:<br/>selected fraction (poly(A) or rRNA-depleted)"]
    L --> C["counts per gene:<br/>relative shares"]
```

## Advanced (L3)

- **The reference is incomplete.** Sequencing the mouse transcriptome revealed transcripts from previously unknown genes, $1.45 \times 10^5$ distinct splice junctions and 3,500 genes with one or more alternate internal splices.[^mortazavi] Annotations are versioned and keep growing; a read that falls outside every annotated transcript is not necessarily noise ([[Gene Annotation]], [[Transcriptome Assembly]]).[^ensembl]
- **A bulk sample is a mixture.** A tissue's transcriptome is the sum of its cells' transcriptomes. If the proportion of a cell type changes, the shares of its marker genes change although no cell changed its expression (Worked example). Separating "cells changed" from "cell proportions changed" is the problem of [[Cell-Type Deconvolution]].
- **RNA is not protein.** mRNA levels explain only part of the variation of protein levels (a coefficient of determination of about 0.41 in mouse fibroblasts), so a transcriptome is a proxy of the proteome, not a copy ([[Gene Expression#Advanced (L3)]]).[^schwan]
- **Nascent RNA is part of it.** Unspliced pre-mRNA is present too: common single-cell protocols yield 15 to 25 % unspliced reads.[^lamanno] Intronic reads are thus expected, and protocols that keep non-polyadenylated RNA see more of them ([[RNA Sequencing]]).

## Frontier (M1)

- **One transcriptome per cell.** Single-cell RNA-seq measures a sparse transcriptome for each cell, so cell types are found from the data instead of being dissected; it brings its own quality control and normalization steps ([[Single-Cell RNA Sequencing]], [[Single-Cell Quality Control]]).[^luecken]
- **Direction, not only state.** Unspliced ($u$) and spliced ($s$) counts of a gene follow $du/dt = \alpha - \beta u$ and $ds/dt = \beta u - \gamma s$; the sign of $ds/dt$ estimated from one snapshot says whether the gene is being induced or repressed, a prediction on a time scale of hours ([[RNA Velocity]], Exercise 5).[^lamanno]
- **Position.** Measuring transcriptomes in tissue coordinates adds space to cell type and state ([[Spatial Transcriptomics]]).

## Mathematical representation

- Let $\mathcal{T}$ be the set of annotated transcripts, $\mathcal{G}$ the set of genes and $\gamma : \mathcal{T} \to \mathcal{G}$ the map from a transcript to its gene. The transcriptome of sample $j$ is a vector $m_j \in \mathbb{N}^{\mathcal{T}}$, where $m_{tj}$ is the number of molecules of transcript $t$.
- Gene-level abundance: $m_{gj} = \sum_{t : \gamma(t) = g} m_{tj}$. Relative abundance: $\pi_{tj} = m_{tj} / \sum_{k} m_{kj}$, so $\sum_t \pi_{tj} = 1$. Sequencing estimates $\pi$, not $m$ ([[Count Normalization]]).
- Expressed set: $E_j = \{ g : m_{gj} \ge \theta \}$ for a detection threshold $\theta$. Overlap of two cell types: Jaccard index $|E_X \cap E_Y| / |E_X \cup E_Y|$.
- **Kinetics.** With synthesis rate $k_s$ and degradation rate constant $k_d$, $\dfrac{dm}{dt} = k_s - k_d m$. The steady state is $m^* = k_s / k_d$, and from an initial level $m_0$,
$$m(t) = m^* + (m_0 - m^*)\, e^{-k_d t}, \qquad t_{1/2} = \frac{\ln 2}{k_d}.$$
After a change of $k_s$, the remaining gap $m(t) - m^*$ halves every half-life: 75 % of the change is done after $2\,t_{1/2}$, whatever the size of the change.
  > [!tip] In plain words
  > The amount moves toward its steady level $m^*$, fast at first, then more and more slowly, because the gap melts away exponentially. The pace depends only on the degradation rate $k_d$: a molecule that breaks down fast also adapts fast.
- **Mixture.** For a tissue with a fraction $w$ of cells of type $X$ (molecules per cell $m_X$, total $M_X = \sum_g m_{gX}$) and $1 - w$ of type $Y$, the bulk share of gene $g$ is
$$\pi_g(w) = \frac{w\, m_{gX} + (1 - w)\, m_{gY}}{w M_X + (1 - w) M_Y},$$
which depends on $w$ even when $m_X$ and $m_Y$ do not change.
  > [!tip] In plain words
  > Count the molecules of gene $g$ from both cell types, then divide by all the molecules. With half of each type, 10 copies out of 100 in one and 10 out of 900 in the other: 10 out of 500 on average, or 2 %.

## Computational representation

A transcriptome is a table from transcript to gene and abundance; the gene level is a group-by. Standard-library Python on invented molecule counts for two cell types:

```python
import math
from collections import defaultdict

# Invented transcript-level abundances (molecules per cell) in two cell types X and Y.
# transcript -> (gene, molecules in X, molecules in Y)
TRANSCRIPTS = {
    "hk1-201": ("hk1", 300, 280),
    "hk1-202": ("hk1", 20, 40),
    "hk2-201": ("hk2", 150, 160),
    "x1-201": ("x1", 900, 0),
    "x2-201": ("x2", 60, 2),
    "y1-201": ("y1", 0, 700),
    "y1-202": ("y1", 0, 150),
    "lnc1-201": ("lnc1", 5, 0),
}


def gene_level(transcripts: dict, column: int) -> dict:
    """Sum the isoforms of each gene (column 0 = X, 1 = Y)."""
    genes = defaultdict(int)
    for gene, *abundance in transcripts.values():
        genes[gene] += abundance[column]
    return dict(genes)


def shares(abundance: dict) -> dict:
    total = sum(abundance.values())
    return {k: round(v / total, 3) for k, v in abundance.items()}


def expressed(abundance: dict, threshold: int = 1) -> set:
    return {k for k, v in abundance.items() if v >= threshold}


def n_genes_for(abundance: dict, fraction: float = 0.5) -> int:
    """Smallest number of genes whose molecules reach `fraction` of the total."""
    total, acc = sum(abundance.values()), 0
    for i, v in enumerate(sorted(abundance.values(), reverse=True), start=1):
        acc += v
        if acc >= fraction * total:
            return i


X, Y = gene_level(TRANSCRIPTS, 0), gene_level(TRANSCRIPTS, 1)
print("X", X, "total", sum(X.values()))
print("Y", Y, "total", sum(Y.values()))
print("shares X", shares(X))
eX, eY = expressed(X), expressed(Y)
print("expressed in both:", sorted(eX & eY), "| Jaccard", round(len(eX & eY) / len(eX | eY), 2))
print("genes for half of the molecules: X", n_genes_for(X), "| Y", n_genes_for(Y))
```

```text
X {'hk1': 320, 'hk2': 150, 'x1': 900, 'x2': 60, 'y1': 0, 'lnc1': 5} total 1435
Y {'hk1': 320, 'hk2': 160, 'x1': 0, 'x2': 2, 'y1': 850, 'lnc1': 0} total 1332
shares X {'hk1': 0.223, 'hk2': 0.105, 'x1': 0.627, 'x2': 0.042, 'y1': 0.0, 'lnc1': 0.003}
expressed in both: ['hk1', 'hk2', 'x2'] | Jaccard 0.5
genes for half of the molecules: X 1 | Y 1
```

Gene `hk1` has the same total in both cell types (320 molecules) but not the same isoform mix (300 + 20 versus 280 + 40): a gene-level table hides that difference. One gene holds more than half of each transcriptome, the situation in which shares mislead (Advanced).

## Worked example

> [!example] A marker "goes down" while no cell changes
> Use the two invented cell types above and a tissue made of a fraction $w$ of $X$ cells. Nothing changes inside the cells; only $w$ changes, from 0.7 to 0.4.
> 1. **Bulk share of `x1` at $w = 0.7$:** numerator $0.7 \times 900 + 0.3 \times 0 = 630$; denominator $0.7 \times 1435 + 0.3 \times 1332 = 1404.1$; share $0.449$.
> 2. **At $w = 0.4$:** $360 / (574 + 799.2) = 0.262$.
> 3. **Apparent change:** $\log_2(0.262 / 0.449) = -0.78$, a 1.7-fold "down-regulation" ([[Log Fold Change]]).
> 4. **A housekeeping-like gene** `hk2` (150 and 160 molecules per cell) moves from 0.109 to 0.114, $\log_2$ ratio $+0.06$: essentially unchanged.
> ```python
> def bulk_share(gene: str, w: float) -> float:
>     num = w * X[gene] + (1 - w) * Y[gene]
>     den = w * sum(X.values()) + (1 - w) * sum(Y.values())
>     return num / den
>
>
> for gene in ("x1", "hk2"):
>     a, b = bulk_share(gene, 0.7), bulk_share(gene, 0.4)
>     print(gene, "share at 70 % X:", round(a, 3), "| at 40 % X:", round(b, 3),
>           "| apparent log2 FC:", round(math.log2(b / a), 2))
> ```
> ```text
> x1 share at 70 % X: 0.449 | at 40 % X: 0.262 | apparent log2 FC: -0.78
> hk2 share at 70 % X: 0.109 | at 40 % X: 0.114 | apparent log2 FC: 0.06
> ```
> A biopsy richer in another cell type looks like a change in gene regulation. Recording tissue composition, or estimating it, belongs to the design of any bulk experiment ([[Sequencing Experiment Design]]).

## Common misconceptions

> [!warning] "The transcriptome is the list of expressed genes"
> It is a set of transcripts **with quantities**. A gene list loses the levels, the isoforms (`hk1` above) and the non-coding RNAs, which are exactly what differs between many tissues.[^wang09][^wang08]

> [!warning] "Different cell types have different genes"
> They have the same genome and use it differently; what differs is which RNAs and proteins they make and accumulate.[^alberts] A gene absent from a tissue's data is not absent from its genome.

> [!warning] "RNA-seq measures the transcriptome as it is in the cell"
> It measures a library built from a selected fraction of the RNA (poly(A)-selected or rRNA-depleted), and only relative shares of that library ([[RNA Sequencing]], [[Count Normalization]]).[^conesa] Absolute numbers of molecules per cell need spike-in standards or other calibration.[^mortazavi]

> [!warning] "A transcriptome snapshot shows the current regulatory state"
> Levels lag behind changes in synthesis by a few half-lives, so stable mRNAs still reflect the past ([[Messenger RNA]]); unspliced reads give part of the missing time information (Frontier).[^schwan][^lamanno]

## Exercises

> [!question] Exercise 1 (L2)
> A library is made from total RNA without any enrichment and sequenced to 30 million reads. Using the proportions of the Core table, how many reads come from mRNA, and how many from rRNA at least?

> [!success]- Solution
> mRNA is 1 to 2 % of total RNA, so 0.3 to 0.6 million reads; rRNA is more than 90 %, so more than 27 million reads.[^conesa] Under these proportions, enrichment or depletion multiplies the useful depth by roughly fifty or more for the same sequencing cost ([[RNA Sequencing]]).

> [!question] Exercise 2 (L2)
> Transcription of two genes stops at $t = 0$. mRNA A has a half-life of 30 min, mRNA B of 8 h. What fraction of each remains after 2 h? Which one will a time course at 2 h report as changed?

> [!success]- Solution
> With $k_s = 0$, $m(t) = m_0\, 2^{-t / t_{1/2}}$. A: $2^{-4} = 6.25\,\%$ remains; B: $2^{-0.25} \approx 84\,\%$. At 2 h, A looks strongly down and B almost unchanged, although both genes were switched off at the same moment.

> [!question] Exercise 3 (L2, Python)
> Invented gene counts: g1 5, g2 40, g3 350, g4 30, g5 15, g6 10, g7 450, g8 100. How many genes account for 50 % and for 90 % of the molecules?

> [!success]- Solution
> Sort decreasingly and accumulate: 450 (45 %), then 350 (80 %), then 100 (90 %). With `n_genes_for` from the Computational representation:
> ```python
> counts = {"g1": 5, "g2": 40, "g3": 350, "g4": 30, "g5": 15, "g6": 10, "g7": 450, "g8": 100}
> print("ex3:", n_genes_for(counts, 0.5), n_genes_for(counts, 0.9), sum(counts.values()))
> ```
> ```text
> ex3: 2 3 1000
> ```
> Two genes out of eight make half of the sample: any change in them moves the shares of all the others.

> [!question] Exercise 4 (L3)
> Synthesis of an mRNA doubles at $t = 0$ (steady state from 100 to 200 molecules). Compute $m(t)$ at 1, 2, 4 and 8 h for half-lives of 1 h and 10 h, and explain what a single 4 h sample would show.

> [!success]- Solution
> From $m(t) = 200 - 100\, e^{-k_d t}$ with $k_d = \ln 2 / t_{1/2}$:
> ```python
> def level(t: float, m0: float, m_star: float, half_life: float) -> float:
>     kd = math.log(2) / half_life
>     return m_star + (m0 - m_star) * math.exp(-kd * t)
>
>
> for hl in (1, 10):
>     traj = [round(level(t, 100, 200, hl)) for t in (1, 2, 4, 8)]
>     print(f"half-life {hl:>2} h: m at 1, 2, 4, 8 h =", traj)
> ```
> ```text
> half-life  1 h: m at 1, 2, 4, 8 h = [150, 175, 194, 200]
> half-life 10 h: m at 1, 2, 4, 8 h = [107, 113, 124, 143]
> ```
> At 4 h the unstable mRNA shows almost the full twofold change ($\log_2 1.94 = 0.96$), the stable one only $\log_2 1.24 = 0.31$: the same regulatory event gives very different fold changes depending on mRNA stability.

> [!question] Exercise 5 (M1)
> In the model $ds/dt = \beta u - \gamma s$ with $\beta = 1\ \mathrm{h^{-1}}$ and $\gamma = 0.5\ \mathrm{h^{-1}}$, two cells have $(u, s) = (10, 10)$ and $(2, 20)$. For each, give the sign of $ds/dt$, the steady state $s^*$ for its current $u$, and the interpretation.

> [!success]- Solution
> Cell 1: $ds/dt = 10 - 5 = +5$; $s^* = \beta u / \gamma = 20 > 10$: the gene is being induced, spliced mRNA is rising. Cell 2: $ds/dt = 2 - 10 = -8$; $s^* = 4 < 20$: the gene is being repressed. A high ratio of unspliced to spliced RNA marks induction, a low one repression, which is the idea behind [[RNA Velocity]].[^lamanno]

## Mastery checklist

- [ ] 1 Recognized: I can define the transcriptome and tell the reference transcriptome from a measured one.
- [ ] 2 Understood: I can explain why transcriptomes differ between cell types (genes, isoforms) and over time (synthesis, degradation), with the orders of magnitude of its components.
- [ ] 3 Practiced: I can aggregate transcripts to genes, compute shares and expressed-set overlaps, and solve the kinetic and mixture models.
- [ ] 4 Applied: on a public RNA-seq dataset, I identified the genes that dominate each sample and checked whether composition differences could explain a "differential" gene.
- [ ] 5 Explained: I can explain what a measured transcriptome cannot tell (absolute numbers, protein levels, cell proportions) and which assays address each gap.

## References

[^wang09]: [[Wang 2009 - RNA-Seq - A Revolutionary Tool for Transcriptomics]], *Nature Reviews Genetics* 10:57-63 (definition of the transcriptome).
[^ensembl]: [[Ensembl]], evidence-based gene and transcript models, versioned by release.
[^conesa]: [[Conesa 2016 - A Survey of Best Practices for RNA-Seq Data Analysis]], *Genome Biology* 17:13 (rRNA more than 90 % of total RNA, mRNA 1 to 2 %).
[^ihgsc]: [[IHGSC 2004 - Finishing the Euchromatic Sequence of the Human Genome]], *Nature* 431:931-945 (20,000 to 25,000 protein-coding genes).
[^wang08]: [[Wang 2008 - Alternative Isoform Regulation in Human Tissue Transcriptomes]], *Nature* 456:470-476.
[^derrien]: [[Derrien 2012 - The GENCODE v7 Catalog of Human Long Noncoding RNAs]], *Genome Research* 22:1775-1789.
[^mortazavi]: [[Mortazavi 2008 - Mapping and Quantifying Mammalian Transcriptomes by RNA-Seq]], *Nature Methods* 5:621-628 (abstract: RNA standards, linear range over five orders of magnitude, splice counts, previously unknown genes).
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of the control of gene expression (cell types differ by the RNAs and proteins they make from the same genome; responses to extracellular signals).
[^schwan]: [[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]], *Nature* 473:337-342.
[^lamanno]: [[La Manno 2018 - RNA Velocity of Single Cells]], *Nature* 560:494-498.
[^luecken]: [[Luecken 2019 - Current Best Practices in Single-Cell RNA-Seq Analysis - A Tutorial]], *Molecular Systems Biology* 15:e8746.
