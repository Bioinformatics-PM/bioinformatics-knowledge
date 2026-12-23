---
aliases:
  - Nucleosome
  - Euchromatin
  - Heterochromatin
  - Chromatine
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[DNA]]"
  - "[[Chromosome]]"
  - "[[Cell Nucleus]]"
  - "[[Protein]]"
  - "[[Gene Regulation]]"
related:
  - "[[Promoter]]"
  - "[[Enhancer]]"
  - "[[Transcription Factor]]"
  - "[[Histone Modification]]"
  - "[[DNA Methylation]]"
  - "[[Epigenetics]]"
  - "[[Epigenomics]]"
  - "[[ATAC-Seq]]"
  - "[[ChIP-Seq]]"
  - "[[Hi-C]]"
  - "[[Two-State Model]]"
  - "[[Principal Component Analysis]]"
projects: []
sources:
  - "[[Biology 2e (OpenStax)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Molecular Cell Biology (Lodish)]]"
  - "[[Luger 1997 - Crystal Structure of the Nucleosome Core Particle at 2.8 A Resolution]]"
  - "[[Buenrostro 2013 - Transposition of Native Chromatin for Fast and Sensitive Epigenomic Profiling]]"
  - "[[Lieberman-Aiden 2009 - Comprehensive Mapping of Long-Range Interactions Reveals Folding Principles of the Human Genome]]"
  - "[[Rao 2014 - A 3D Map of the Human Genome at Kilobase Resolution Reveals Principles of Chromatin Looping]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
---

# Chromatin

> [!abstract]
> Chromatin is DNA packed with proteins in the eukaryotic nucleus: wrapped around histone spools called nucleosomes, loosely in active euchromatin and tightly in silent heterochromatin, so that packaging decides which genes can be read.

## Definition

**Chromatin** is the complex of DNA and proteins that makes up eukaryotic chromosomes. Its repeating unit is the **nucleosome**: a core of eight histone proteins, two each of H2A, H2B, H3 and H4, around which 146 bp of DNA is wrapped in 1.65 left-handed turns, successive cores being joined by linker DNA.[^alberts][^luger] In the interphase nucleus, chromatin exists in two broad states: **euchromatin**, less condensed and containing most active genes, and **heterochromatin**, highly condensed and largely transcriptionally silent.[^alberts][^lodish]

## Why it matters

- **Access gates regulation.** Transcription factors and RNA polymerase must reach the DNA; active promoters and enhancers are depleted of nucleosomes ([[Promoter]], [[Enhancer]]).[^alberts] Accessibility is measured genome-wide by [[ATAC-Seq]], in which the Tn5 transposase inserts sequencing adaptors preferentially into accessible chromatin.[^buenrostro]
- **Fragment lengths carry nucleosomes.** Nucleosomes protect DNA in a regular repeat, so fragments from chromatin assays fall into size classes that reveal nucleosome positions (Computational representation).[^buenrostro]
- **Hard-to-map regions.** Permanently condensed heterochromatin, such as that around centromeres, is rich in repeated sequences;[^alberts] centromeres were among the regions completed only in the first gapless human assembly.[^nurk] Reads there map ambiguously ([[Repeat Masking]]).
- **The 3D genome.** Genome-wide contact maps separate open and closed chromatin into two spatial compartments,[^lieberman] the starting point of [[Hi-C]] analysis.
- **More layers on top.** Histone marks ([[Histone Modification]]) and DNA methylation ([[DNA Methylation]]) are profiled along the genome as chromatin states ([[Epigenomics]]).

## Core (L2)

![[chromatin-nucleosome-open-compact.svg]]

### The nucleosome

- **Core particle.** A histone octamer with 146 bp of DNA wrapped around it in 1.65 left-handed turns.[^alberts] The crystal structure at 2.8 Å showed how the octamer assembles and how the DNA forms a superhelix around it; the amino-terminal **tails** of the histones pass over and between the DNA gyres and contact neighbouring particles.[^luger]
- **Why histones bind any sequence.** Histones are small proteins rich in the positively charged amino acids lysine and arginine, which bind the negatively charged sugar-phosphate backbone; many of the histone-DNA contacts involve the backbone rather than the bases ([[Nucleic Acid]]).[^alberts]
- **The repeat.** Cores are joined by linker DNA, so a nucleosome occurs roughly every 200 bp; unfolded chromatin looks like beads on a string.[^alberts] The linker histone H1 binds at the linker and pulls nucleosomes together into more compact forms.[^alberts]
- **Nucleosomes move.** ATP-dependent chromatin-remodelling complexes slide nucleosomes along DNA or remove them, and enzymes add or remove chemical groups (acetyl, methyl, phosphate) on the histone tails, which loosens or tightens packing and creates binding sites for other proteins.[^alberts][^os16]

### Euchromatin and heterochromatin

| Feature | Euchromatin | Heterochromatin |
|---|---|---|
| Condensation in interphase | less condensed | highly condensed |
| Genes | most active genes | few genes; genes placed in it are usually silenced |
| Typical regions | gene-rich chromosome arms | around centromeres and at telomeres; whole chromosomes in some cells, such as the inactive X of female mammals |
| Regulatory DNA | nucleosome-free promoters and enhancers, accessible to factors | regular, compact nucleosome arrays bound by compacting proteins |

(After [^alberts][^lodish].)

- **Heterochromatin spreads and is inherited.** In Drosophila, a gene moved next to heterochromatin by a chromosome rearrangement is silenced in some cells and active in others, and each state is passed on to daughter cells, giving a variegated pattern (**position-effect variegation**).[^alberts] Heterochromatin proteins bind modified histones and recruit enzymes that modify the neighbouring nucleosomes, so a condensed state can propagate along the fibre until a barrier stops it; it is the model case of [[Epigenetics]].[^alberts]
- **Opening chromatin for transcription.** Activators recruit remodelling complexes and histone acetyltransferases ([[Transcription Factor#Core (L2)]]); active promoters become nucleosome-free and hypersensitive to DNase I digestion ([[Promoter#Core (L2)]]).[^alberts] When a gene is to be transcribed, its nucleosomes move apart or are modified so that the DNA can be reached.[^os16]

## Advanced (L3)

- **Accessibility assays.** In ATAC-seq the Tn5 transposase integrates adaptors into accessible chromatin, while steric hindrance makes insertion less likely in compact chromatin; with 500 to 50,000 cells, one experiment reveals open chromatin, the footprints of DNA-binding proteins and the positions of individual nucleosomes.[^buenrostro] Two insertions in the same nucleosome-free region give a short fragment; insertions on both sides of one or more nucleosomes give longer fragments near multiples of the repeat (Mathematical representation).
- **A two-state view of a buried site.** A factor binding site wrapped in a nucleosome can be modelled as either wrapped or exposed, with only the exposed state bindable ([[Two-State Model]]). The occupancy then drops with the free energy of unwrapping (Exercise 4): nucleosome positions change which motifs are actually available ([[Transcription Factor#Advanced (L3)]]).
- **Compartments and loops.** Hi-C contact maps show that open and closed chromatin segregate spatially into two genome-wide compartments.[^lieberman] At kilobase resolution, contacts also form about 10,000 loops, often between promoters and enhancers, and the inactive X chromosome folds into two large domains.[^rao]
- **Chromatin in sequencing data.** Repeat-rich heterochromatin lowers mappability, and its sequence was missing from references until the gapless assembly added centromeres and other repeat-rich regions.[^nurk] Coverage gaps there reflect the reference and the reads, not necessarily biology.

## Frontier (M1)

**Compartments as a linear-algebra problem.** Two loci in the same compartment share contact partners, so after dividing each contact count by the average count at that genomic distance, their rows of the contact map are correlated. The leading eigenvector of the correlation matrix ([[Principal Component Analysis]]) then splits loci into two groups by its sign, and accessibility or gene density tells which group is the open one (Exercise 6). The polymer interpretation of such maps, from the fractal globule of the first Hi-C paper[^lieberman] to loop-anchored domains,[^rao] is the subject of [[Hi-C]].

## Mathematical representation

**Repeat and counts.** With nucleosome repeat $R$ bp (core $c = 146$ bp plus linker $\ell = R - c$), a stretch of $G$ bp holds about $G/R$ nucleosomes and a fraction $c/R$ of its DNA is in cores. Each superhelical turn holds $c / 1.65 \approx 88.5$ bp.

**Fragment classes.** If cuts fall in linkers, a fragment of length $L$ spans about
$$n(L) = \begin{cases} 0 & L < c \\ 1 + \left\lfloor \dfrac{L - c}{R} \right\rfloor & L \ge c \end{cases}$$
nucleosomes: $n = 0$ is a nucleosome-free fragment. This is a toy rule; analysis tools choose their own length thresholds.

> [!tip] In plain words
> Below the length of one core, count none. From there, count one, plus one more for each full repeat $R$ that fits in the remaining length: the half brackets mean "round down". With $c = 146$ and $R = 200$, a 400 bp fragment counts 2.

**Site exposure.** Let a buried site be wrapped (W) or exposed (E), with unwrapping free energy $\Delta G$ (in units of $k_B T$), and let a factor at concentration $C$ with dissociation constant $K_d$ bind only E. With $x = C/K_d$ and the [[Boltzmann Distribution|Boltzmann weights]] $1$ (W), $K = e^{-\Delta G}$ (E) and $Kx$ (E with factor bound):
$$p_{\text{exp}} = \frac{K}{1 + K} = \frac{1}{1 + e^{\Delta G}}, \qquad \theta = \frac{Kx}{1 + K + Kx} = \frac{p_{\text{exp}}\, x}{1 + p_{\text{exp}}\, x}.$$

> [!tip] In plain words
> Without the factor, the site is open only a fraction $p_{\text{exp}}$ of the time. The usual occupancy curve applies, with $x$ scaled down by that fraction: a site open 1 % of the time needs 100 times more factor for the same occupancy.

The nucleosome acts as if it divided the factor's affinity by $1/p_{\text{exp}}$.

## Computational representation

Fragments are intervals; their length distribution is the first diagnostic of a chromatin accessibility library. The toy rule above, applied to invented fragment lengths from a promoter window and from a background window:

```python
CORE, REPEAT = 146, 200           # bp of core DNA and nucleosome repeat


def nucleosomes_spanned(length: int) -> int:
    """Rough number of nucleosomes protecting a fragment cut in linkers (toy rule)."""
    return 0 if length < CORE else 1 + (length - CORE) // REPEAT


# invented ATAC-seq-like fragment lengths (bp) from a TSS window and from a background window
tss_window = [48, 55, 61, 66, 70, 73, 80, 88, 95, 190, 205, 212, 395]
background = [62, 185, 192, 198, 204, 210, 221, 380, 396, 402, 410, 590, 610]

for name, frags in (("TSS", tss_window), ("background", background)):
    classes = [nucleosomes_spanned(L) for L in frags]
    counts = {k: classes.count(k) for k in sorted(set(classes))}
    print(name, counts, "nucleosome-free fraction:", round(classes.count(0) / len(classes), 2))

genome_bp = 2 * 3.055e9           # diploid human genome
print(f"{genome_bp / REPEAT:.2e} nucleosomes; core fraction {CORE / REPEAT:.2f}; bp per turn {CORE / 1.65:.1f}")
```

```text
TSS {0: 9, 1: 3, 2: 1} nucleosome-free fraction: 0.69
background {0: 1, 1: 6, 2: 4, 3: 2} nucleosome-free fraction: 0.08
3.06e+07 nucleosomes; core fraction 0.73; bp per turn 88.5
```

The genome size is the haploid T2T value doubled.[^nurk] A real analysis plots the full length histogram and counts insertion sites (fragment ends), not fragments, in windows ([[ATAC-Seq]]).

## Worked example

> [!example] Reading nucleosomes from fragment lengths (invented data)
> Five fragments from one locus have lengths 66, 190, 212, 395 and 610 bp. Take $c = 146$, $R = 200$.
> 1. **66 bp** $< 146$: $n = 0$, both cuts in the same nucleosome-free stretch.
> 2. **190 bp**: $1 + \lfloor 44/200 \rfloor = 1$; **212 bp**: $1 + \lfloor 66/200 \rfloor = 1$: one nucleosome between the cuts.
> 3. **395 bp**: $1 + \lfloor 249/200 \rfloor = 2$; **610 bp**: $1 + \lfloor 464/200 \rfloor = 3$.
> 4. **Interpretation.** In the Computational representation, 9 of 13 fragments at the TSS are nucleosome-free against 1 of 13 in the background: the promoter is open, as expected of an active promoter.[^alberts] With a single sample this is a description, not a test: real comparisons use many windows and replicates.

## Common misconceptions

> [!warning] "Heterochromatin is junk that contains no genes"
> It contains few active genes, but genes placed in it are silenced rather than absent, and an entire inactive X chromosome, with all its genes, is heterochromatic.[^alberts]

> [!warning] "Nucleosomes sit at fixed positions"
> Remodelling complexes slide and evict nucleosomes, and tails are modified and unmodified, so positions and compaction change with cell type and signals.[^alberts][^os16]

> [!warning] "Euchromatin means transcribed"
> Euchromatin contains the active genes, but transcription of any one gene still requires its activators; accessible chromatin is a precondition, not a proof of expression.[^alberts]

> [!warning] "Histones recognize DNA sequence like transcription factors do"
> Histones contact DNA largely through its backbone and through positive charges, which is why nearly any sequence can be wrapped.[^alberts] Transcription factors read the edges of the bases in the grooves ([[DNA#Deeper (L2)]]).

## Exercises

> [!question] Exercise 1 (L2)
> With a 146-bp core, what is the linker length for repeats of 165, 190, 200 and 240 bp, and how many nucleosomes fit in a 2-kb window in each case?

> [!success]- Solution
> Linker $= R - 146$: 19, 44, 54 and 94 bp. Nucleosomes $= 2000/R$: 12.1, 10.5, 10.0 and 8.3. Linker DNA ranges from a few base pairs up to about 80,[^alberts] so a single repeat value is an approximation.

> [!question] Exercise 2 (L2)
> Classify as euchromatin or heterochromatin, with one reason: (a) DNA around a centromere; (b) the promoter of a gene active in every cell; (c) the inactive X of a female mammal; (d) a reporter gene inserted next to centromeric DNA, active in some cells only.

> [!success]- Solution
> (a) Heterochromatin: permanently condensed, repeat-rich. (b) Euchromatin: active, nucleosome-free promoter. (c) Heterochromatin, condensed in that cell only. (d) Position-effect variegation: heterochromatin spreads into the reporter in some cells, and each state is inherited by their descendants.[^alberts]

> [!question] Exercise 3 (L2)
> Histone H3 and H4 are rich in lysine and arginine. Explain why this suits a protein that must bind every sequence of a genome, and predict the effect of acetylating lysines in the tails.

> [!success]- Solution
> Positive side chains bind the uniformly negative phosphate backbone regardless of the base sequence.[^alberts] Acetylation removes the positive charge of lysine ([[Amino Acid]]), weakening tail interactions with DNA and with neighbouring nucleosomes, which loosens packing; acetylated histones are associated with accessible, active chromatin ([[Histone Modification]]).[^alberts][^os16]

> [!question] Exercise 4 (L3, Python)
> A factor binds its free site at $C = 10\,K_d$. With the site exposure model, compute $p_{\text{exp}}$ and occupancy $\theta$ for $\Delta G = 0, 2, 4, 6\ k_BT$.

> [!success]- Solution
> ```python
> import math
>
> def p_exposed(dG_kT: float) -> float:
>     """Probability that a nucleosomal site is unwrapped, two-state model, dG in units of kT."""
>     return 1 / (1 + math.exp(dG_kT))
>
> def occupancy(c_over_kd: float, dG_kT: float) -> float:
>     """TF occupancy when binding requires the exposed state: K_eff = p_exposed * c/Kd."""
>     k = p_exposed(dG_kT) * c_over_kd
>     return k / (1 + k)
>
> for dG in (0.0, 2.0, 4.0, 6.0):
>     print(dG, round(p_exposed(dG), 4), round(occupancy(10, dG), 3))
> ```
> ```text
> 0.0 0.5 0.833
> 2.0 0.1192 0.544
> 4.0 0.018 0.152
> 6.0 0.0025 0.024
> ```
> A free site would be occupied at $10/11 = 0.91$. Each extra $k_BT$ of wrapping energy divides the effective affinity by about $e$: at $6\,k_BT$ the site is almost never bound. Remodellers that move the nucleosome, or factors that bind cooperatively, overcome this barrier.

> [!question] Exercise 5 (L3)
> An ATAC-seq peak is present at a promoter in liver samples and absent in brain samples. What can you conclude, and what can you not?

> [!success]- Solution
> In liver, the promoter is accessible to Tn5, hence nucleosome-depleted in a substantial fraction of cells;[^buenrostro] in brain it is not. You cannot conclude that the gene is transcribed in liver (accessibility is necessary, not sufficient), nor that all liver cell types share the peak (bulk tissue mixes cell types), nor which factor keeps it open (that needs ChIP-seq or footprints).

> [!question] Exercise 6 (M1, Python)
> Build a toy contact map of 10 loci with hidden labels `AABBAABBBA`: contacts decay as $1/d$ with distance $d$ and are doubled within a label, plus 10 % noise. Divide by the mean contact at each distance, correlate the rows and take the leading eigenvector. Does its sign recover the labels?

> [!success]- Solution
> ```python
> import numpy as np
>
> rng = np.random.default_rng(0)
> labels = np.array(list("AABBAABBBA"))       # invented hidden compartment of 10 loci
> n = len(labels)
> d = np.abs(np.subtract.outer(np.arange(n), np.arange(n))) + 1
> same = (labels[:, None] == labels[None, :])
> contacts = (d ** -1.0) * np.where(same, 2.0, 1.0)      # distance decay, x2 within a compartment
> contacts *= rng.uniform(0.9, 1.1, size=(n, n))
> contacts = (contacts + contacts.T) / 2
> expected = np.array([np.diag(contacts, k).mean() for k in range(n)])
> oe = contacts / expected[np.abs(np.subtract.outer(np.arange(n), np.arange(n)))]
> corr = np.corrcoef(oe)
> w, v = np.linalg.eigh(corr)
> pc1 = v[:, -1]
> print("".join("+" if x > 0 else "-" for x in pc1), "".join(labels))
> ```
> ```text
> --++--+++- AABBAABBBA
> ```
> The signs split the loci exactly into the two hidden groups (`-` = A, `+` = B here). The sign of an eigenvector is arbitrary, so real analyses orient it with an independent signal such as gene density or accessibility. Without the distance normalization, the decay with $d$ would dominate the correlations.

## Mastery checklist

- [ ] 1 Recognized: I can describe the nucleosome (octamer, 146 bp, linker) and define euchromatin and heterochromatin.
- [ ] 2 Understood: I can explain why histones bind any sequence, how remodelling and tail modifications open or close chromatin, and how heterochromatin spreads.
- [ ] 3 Practiced: I can count nucleosomes, classify fragment lengths, model site exposure and split a toy contact map into compartments in Python.
- [ ] 4 Applied: I plotted the fragment-length distribution and TSS enrichment of a public ATAC-seq dataset and related peaks to annotated promoters.
- [ ] 5 Explained: I can teach what accessibility, contact and mark data each reveal about chromatin, and what they cannot prove about transcription.

## References

[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of chromosomal DNA and its packaging in chromatin: histones and the nucleosome core particle (146 nucleotide pairs, 1.65 turns), the nucleosome repeat and histone H1, chromatin remodelling and histone tail modifications, heterochromatin and position effects, the inactive X chromosome, and chromatin at active promoters.
[^lodish]: [[Molecular Cell Biology (Lodish)]], 4th ed. (2000), treatment of chromatin structure (euchromatin and heterochromatin), as a cross-check.
[^os16]: [[Biology 2e (OpenStax)]], ch. 16 "Gene Expression" (eukaryotic epigenetic gene regulation: nucleosomes, histone and DNA modifications, access to DNA for transcription).
[^luger]: [[Luger 1997 - Crystal Structure of the Nucleosome Core Particle at 2.8 A Resolution]], *Nature* 389:251-260.
[^buenrostro]: [[Buenrostro 2013 - Transposition of Native Chromatin for Fast and Sensitive Epigenomic Profiling]], *Nature Methods* 10:1213-1218.
[^lieberman]: [[Lieberman-Aiden 2009 - Comprehensive Mapping of Long-Range Interactions Reveals Folding Principles of the Human Genome]], *Science* 326:289-293.
[^rao]: [[Rao 2014 - A 3D Map of the Human Genome at Kilobase Resolution Reveals Principles of Chromatin Looping]], *Cell* 159:1665-1680.
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], *Science* 376:44-53.
