---
aliases:
  - Enhancer Element
  - Distal Regulatory Element
  - Cis-Regulatory Module
  - Élément amplificateur
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[DNA]]"
  - "[[Transcription]]"
  - "[[Promoter]]"
  - "[[Transcription Factor]]"
  - "[[Gene Regulation]]"
related:
  - "[[Chromatin]]"
  - "[[Sequence Motif]]"
  - "[[ChIP-Seq]]"
  - "[[ATAC-Seq]]"
  - "[[Hi-C]]"
  - "[[Histone Modification]]"
  - "[[Epigenomics]]"
  - "[[Expression Quantitative Trait Locus]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Genomic Interval Arithmetic]]"
  - "[[Random Walk]]"
projects: []
sources:
  - "[[Biology 2e (OpenStax)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Molecular Cell Biology (Lodish)]]"
  - "[[Banerji 1981 - Expression of a Beta-Globin Gene Is Enhanced by Remote SV40 DNA Sequences]]"
  - "[[Rao 2014 - A 3D Map of the Human Genome at Kilobase Resolution Reveals Principles of Chromatin Looping]]"
  - "[[Lieberman-Aiden 2009 - Comprehensive Mapping of Long-Range Interactions Reveals Folding Principles of the Human Genome]]"
  - "[[Johnson 2007 - Genome-Wide Mapping of in Vivo Protein-DNA Interactions]]"
  - "[[Buenrostro 2013 - Transposition of Native Chromatin for Fast and Sensitive Epigenomic Profiling]]"
  - "[[Ensembl]]"
---

# Enhancer

> [!abstract]
> An enhancer is a short stretch of DNA, often far from the gene it controls, where transcription factors gather to boost transcription from that gene's promoter; the DNA between them folds into a loop so that the two sites meet.

## Definition

An **enhancer** is a cis-regulatory DNA sequence that increases transcription from a promoter on the same DNA molecule, and can do so from a distance: upstream of the gene, downstream of it or inside an intron, in either orientation.[^lodish][^alberts] It is a cluster of binding sites for several [[Transcription Factor|transcription factors]]; the activators bound there act on the [[Promoter|promoter]] through proteins that bridge the two sites while the intervening DNA loops out.[^alberts][^os16] The element and its name come from a 1981 experiment in which a segment of SV40 viral DNA raised transcription of a linked β-globin gene about 200-fold.[^banerji]

## Why it matters

- **Regulation is not only next to the gene.** A promoter window around the TSS ([[Promoter#Why it matters]]) misses elements tens of kilobases away. Which gene a distal element controls is an analysis problem in its own right (Computational representation).
- **Enhancers are found by their chromatin, not by their sequence.** Their motifs are short and degenerate like any binding site ([[Sequence Motif]]), so candidates are mapped from experimental signals: bound factors by [[ChIP-Seq]],[^johnson] accessible DNA by [[ATAC-Seq]],[^buenrostro] contacts with promoters by [[Hi-C]].[^rao] Genome resources distribute the result as regulatory annotation.[^ensembl]
- **Variants that change expression, not protein.** Because an enhancer acts in cis, a variant inside it changes the expression of the allele on its own chromosome only (the cis-trans logic of [[Gene Regulation]]). This is what [[Expression Quantitative Trait Locus|eQTL]] analyses detect, and how a [[Genome-Wide Association Study|GWAS]] signal far from any coding sequence can still act on a gene.
- **Interval arithmetic.** Enhancer analyses overlap intervals, measure distances to TSSs and match loop anchors ([[BED Format]], [[Genomic Interval Arithmetic]]).

## Core (L2)

![[enhancer-promoter-dna-loop.svg]]

### What makes an element an enhancer

- **Discovery.** Banerji, Rusconi and Schaffner linked SV40 DNA to a rabbit β-globin gene and measured about 200 times more correctly initiated transcripts. The effect required the SV40 sequences in cis, did not depend on the viral origin of replication, and was associated with the virus's 72-bp repeat, which they named the enhancer.[^banerji]
- **Distance and orientation.** Enhancers stimulate transcription when placed thousands of base pairs from the start site, upstream, downstream or within an intron, and in either orientation.[^lodish][^alberts] Core promoter elements, by contrast, sit at fixed positions relative to +1 and set the direction of transcription ([[Promoter#Core (L2)]]).
- **Modules of binding sites.** An enhancer carries several binding sites, for activators and often for repressors, so its output depends on the combination of factors present in the cell: this is the combinatorial control of [[Gene Regulation#Core (L2)]].[^alberts]

### How it acts on the promoter

Activators bound at the enhancer recruit coactivators and the **Mediator** complex, which contacts the general transcription factors and RNA polymerase II assembled at the promoter; the DNA between the two sites loops out.[^alberts][^os16] Some coactivators remodel or modify chromatin, which helps keep the promoter accessible ([[Chromatin]], [[Transcription Factor#Core (L2)]]).[^alberts] The enhancer does not need to be close in sequence, only close in space: the Mathematical representation shows why a site on the same molecule meets the promoter far more often than a site on another molecule would.

### Which promoter? Insulators and modularity

- **Insulators** (boundary elements) placed between an enhancer and a promoter prevent the enhancer from acting on that promoter; they also stop the spread of condensed chromatin. They help each enhancer act on its own genes only.[^alberts]
- **One gene, many enhancers.** A gene expressed in several tissues or stages often has separate enhancers for each, so its regulatory region is modular: removing one module removes expression in one place only (Worked example).[^alberts]

| Feature | Promoter | Enhancer |
|---|---|---|
| Position | at the start site, fixed relative to +1 | upstream, downstream or in an intron, up to many kb away |
| Orientation | fixed: sets the direction of transcription | works in either orientation |
| Bound by | general transcription factors and RNA polymerase, plus proximal activators | gene-specific activators and repressors |
| Acts through | direct assembly of the transcription machinery | contact with the promoter machinery by DNA looping |

(After [^alberts][^lodish][^os16].)

## Advanced (L3)

- **Loops at genome scale.** Hi-C couples proximity ligation with sequencing to measure contacts between all pairs of loci.[^lieberman] In situ Hi-C maps of nine cell types, down to 1 kb resolution, identified about 10,000 loops; they frequently link promoters and enhancers, correlate with gene activation and are conserved across cell types and species. At loop anchors, binding sites for the factor CTCF lie mostly (more than 90 %) in convergent orientation, motifs facing each other.[^rao]
- **The nearest gene is a guess.** Because loops can skip genes, assigning an enhancer to its closest TSS is only a default; contact maps, eQTL associations and perturbation of the element give stronger evidence (Computational representation, Exercise 6).
- **Mapping candidates per cell type.** Enhancer activity depends on which factors the cell contains,[^alberts] so candidates are mapped in each cell type: open chromatin by ATAC-seq, where the Tn5 transposase inserts adaptors into accessible DNA,[^buenrostro] factor occupancy by ChIP-seq,[^johnson] and histone marks ([[Histone Modification]], [[Epigenomics]]).
- **Testing function.** The 1981 design (a candidate element linked to a test gene, and transcription measured) is the logic of reporter assays: binding and accessibility make a candidate, a change in transcription makes an enhancer.[^banerji]

## Mathematical representation

**Position relative to a gene.** For a gene with TSS at coordinate $g$ on strand $\sigma \in \{+1, -1\}$ and an enhancer with centre $c$, the signed distance in the gene's orientation is
$$d = \sigma\,(c - g),$$
negative upstream and positive downstream, consistent with the relative coordinates of [[Promoter#Mathematical representation]].

> [!tip] In plain words
> Subtract the gene's start from the enhancer's center, and flip the sign if the gene is on the minus strand. For a minus-strand gene starting at 1,000 and an enhancer at 1,500, $d$ is $-500$: the enhancer is upstream.

**Contact probability.** Model the chromatin between two sites separated by $s$ base pairs as a polymer and let $P(s)$ be the probability that the two sites touch. For an ideal chain ([[Random Walk]]) of $N \propto s$ segments of length $b$, the end-to-end vector $\mathbf{R}$ is approximately Gaussian,
$$p(\mathbf{R}) = \left(\frac{3}{2\pi N b^2}\right)^{3/2} \exp\!\left(-\frac{3\,|\mathbf{R}|^2}{2 N b^2}\right),$$
so the probability that $\mathbf{R}$ falls in a small contact volume $v$ around $\mathbf{0}$ is $P(s) \approx v\,(3/2\pi N b^2)^{3/2} \propto s^{-3/2}$. In general $P(s) \propto s^{-\alpha}$, a power law that decays slowly: going from 10 kb to 100 kb costs a factor $10^{\alpha}$, not an exponential. Hi-C maps measure $P(s)$ directly; Lieberman-Aiden and colleagues interpreted theirs with a fractal globule model rather than an equilibrium globule.[^lieberman] For two sites on **different** molecules, the contact probability does not depend on $s$ at all but on the concentration of the other molecule, which is why an enhancer acts in cis.

> [!tip] In plain words
> A map of where the far end of a random chain may lie: a bell in three dimensions, densest right at the start of the chain. A longer chain makes the bell wider and lower, so the two ends meet less often.

**Combinatorial logic (toy).** With activator level $a(x)$ and repressor levels $r_1(x), r_2(x)$ at position $x$ in a tissue, a threshold model of an enhancer's output is
$$\mathrm{on}(x) = [a(x) \ge \theta_a] \wedge [r_1(x) < \theta_1] \wedge [r_2(x) < \theta_2],$$
where $[\cdot]$ is 1 if the condition holds and the $\theta$ are thresholds. Real enhancers are graded ([[Hill Function]]), but the Boolean form captures how repressors carve a pattern out of a broad activator domain.

> [!tip] In plain words
> The sign ∧ means "and". The enhancer is on only where all three conditions hold at once: enough activator, little of the first repressor, little of the second. A single failed condition keeps it off.

## Computational representation

Enhancers, TSSs and loop anchors are intervals ([[BED Format]], 0-based half-open); a loop is a pair of anchor intervals. The sketch compares the nearest-gene rule with assignment through a measured contact:

```python
def center(iv: tuple[int, int]) -> int:
    """Midpoint of a 0-based half-open interval."""
    return (iv[0] + iv[1]) // 2


def overlaps(a: tuple[int, int], b: tuple[int, int]) -> bool:
    return a[0] < b[1] and b[0] < a[1]


def nearest_gene(pos: int, tss: dict[str, int]) -> str:
    """The proximity rule: the gene whose TSS is closest to pos."""
    return min(tss, key=lambda g: abs(tss[g] - pos))


def looped_genes(enh: tuple[int, int], loops, tss: dict[str, int]) -> list[str]:
    """Genes whose TSS lies in the anchor paired with an anchor overlapping the enhancer."""
    hits = set()
    for a, b in loops:
        for here, there in ((a, b), (b, a)):
            if overlaps(enh, here):
                hits |= {g for g, p in tss.items() if there[0] <= p < there[1]}
    return sorted(hits)


# invented toy chromosome: TSS positions, enhancers and one measured contact (loop)
tss = {"GENE_A": 100_000, "GENE_B": 160_000, "GENE_C": 400_000}
enhancers = {"enh1": (150_000, 150_600), "enh2": (300_000, 300_800)}
loops = [((149_000, 152_000), (398_000, 402_000))]

for name, iv in enhancers.items():
    c = center(iv)
    g = nearest_gene(c, tss)
    print(name, "nearest:", g, abs(tss[g] - c), "bp | looped:", looped_genes(iv, loops, tss))
```

```text
enh1 nearest: GENE_B 9700 bp | looped: ['GENE_C']
enh2 nearest: GENE_C 99600 bp | looped: []
```

`enh1` is 9.7 kb from GENE_B but contacts GENE_C, about 250 kb away; `enh2` has no measured contact, so only the default rule applies. Real pipelines use interval indexes instead of loops over all genes ([[Interval Tree]]).

## Worked example

> [!example] One stripe from one module: the *even-skipped* stripe 2 enhancer
> The Drosophila *even-skipped* (*eve*) gene is expressed in seven stripes along the early embryo. Its regulatory region is made of separate modules; the **stripe 2** module carries binding sites for the activators Bicoid and Hunchback and for the repressors Giant and Krüppel.[^alberts] Apply the threshold model with invented levels along the head-to-tail axis (H = high, L = low):
>
> | Position (% egg length) | Activators | Giant | Krüppel | Stripe 2 module |
> |---:|---|---|---|---|
> | 10 | H | H | L | off: repressed by Giant |
> | 25 | H | H | L | off: repressed by Giant |
> | 35 | H | L | L | **on** |
> | 50 | H | L | H | off: repressed by Krüppel |
> | 70 | L | L | L | off: no activation |
>
> 1. The activators alone would switch the module on over the whole anterior half.
> 2. Giant anteriorly and Krüppel centrally cut that domain down to one narrow band: **stripe 2**.
> 3. The other stripes come from other modules reading other combinations, so the gene's full pattern is the sum of independent enhancers acting on one promoter.[^alberts]

## Common misconceptions

> [!warning] "An enhancer regulates the nearest gene"
> Loops link enhancers to promoters that can be hundreds of kilobases away and skip intervening genes.[^rao] Nearest-gene assignment is a default to be checked, not a fact (Computational representation).

> [!warning] "The enhancer is the activator"
> The enhancer is DNA and acts in cis; the activators that bind it are proteins and act in trans.[^alberts] Deleting an enhancer affects only the gene copy on the same chromosome; losing an activator affects every copy of every gene it regulates.

> [!warning] "Far away means weak"
> Contact probability decays as a power law of distance, not exponentially (Mathematical representation), and looping brings distant sites together. Enhancers work from thousands of base pairs away.[^lodish][^alberts]

> [!warning] "Enhancers have a recognizable sequence"
> They are combinations of short, degenerate factor motifs, which also occur by chance everywhere ([[Transcription Factor#Advanced (L3)]]). That is why enhancers are mapped with binding, accessibility and contact data.[^johnson][^buenrostro]

## Exercises

> [!question] Exercise 1 (L2)
> For each property, say whether it describes a core promoter, an enhancer, or both: (a) works when inverted; (b) contains the transcription start site; (c) contains binding sites for gene-specific activators; (d) works from inside an intron 20 kb downstream; (e) must be on the same DNA molecule as the gene.

> [!success]- Solution
> (a) enhancer; (b) promoter; (c) both (proximal promoter elements and enhancers bind activators); (d) enhancer; (e) both, since both are cis-acting.[^alberts][^lodish]

> [!question] Exercise 2 (L2)
> A reporter gene with a minimal promoter is tested in cultured cells with a candidate enhancer placed (a) 5 kb upstream, inverted; (b) in the reporter's intron; (c) on a separate plasmid, transfected together with the reporter. Predict which constructs raise transcription if the candidate is a true enhancer.

> [!success]- Solution
> (a) and (b): enhancers work at a distance, upstream or in introns, and in either orientation.[^lodish] (c) should not: the SV40 enhancer acted only in cis,[^banerji] and a separate plasmid is a different molecule, so contacts with the promoter are rare (Mathematical representation).

> [!question] Exercise 3 (L2)
> In the *eve* stripe 2 logic of the Worked example, predict the stripe after (a) deleting the Krüppel binding sites from the stripe 2 module; (b) deleting the whole stripe 2 module. Does (b) affect the other stripes?

> [!success]- Solution
> (a) Repression on the posterior side is lost, so the stripe extends posteriorly as far as the activators reach. (b) Stripe 2 disappears; the other stripes remain, because they are driven by other modules: the regulatory region is modular.[^alberts]

> [!question] Exercise 4 (L3, Python)
> Implement the toy threshold model with invented profiles along the axis $x \in [0, 100]$: Bicoid $e^{-x/20}$, Hunchback $1/(1 + e^{(x-50)/4})$, Giant $1/(1 + e^{(x-28)/2})$ plus a posterior band, Krüppel a band centred at 50 %. Switch the module on when Bicoid + Hunchback > 0.8 and both repressors are below 0.3. Where is the stripe, and where in a *giant* mutant?

> [!success]- Solution
> ```python
> import math
>
> def gauss(x, mu, sd):
>     return math.exp(-0.5 * ((x - mu) / sd) ** 2)
>
> def stripe2_on(x: float, giant_present: bool = True) -> bool:
>     """Toy logic: enough activator AND little of either repressor (all profiles invented)."""
>     bicoid = math.exp(-x / 20)                        # anterior gradient
>     hunchback = 1 / (1 + math.exp((x - 50) / 4))      # anterior plateau, drops near 50 %
>     giant = (1 / (1 + math.exp((x - 28) / 2)) + gauss(x, 80, 6)) * giant_present
>     kruppel = gauss(x, 50, 5)                         # central band
>     return bicoid + hunchback > 0.8 and giant < 0.3 and kruppel < 0.3
>
> for g in (True, False):
>     on = [x for x in range(101) if stripe2_on(x, g)]
>     print("giant" if g else "giant mutant", on[0], "to", on[-1], "% egg length")
> ```
> ```text
> giant 30 to 42 % egg length
> giant mutant 0 to 42 % egg length
> ```
> In the model, Giant sets the anterior border and Krüppel the posterior one; without Giant the module is on everywhere anterior to Krüppel. The prediction depends entirely on the invented profiles: it shows the logic, not real positions.

> [!question] Exercise 5 (L3)
> Using $P(s) \propto s^{-\alpha}$, by what factor is contact less likely at 100 kb and at 1 Mb than at 10 kb, for an ideal chain ($\alpha = 3/2$) and for $\alpha = 1$? What does it suggest about enhancers 1 Mb away?

> [!success]- Solution
> $(s/10\,\text{kb})^{\alpha}$: for $\alpha = 3/2$, 31.6 at 100 kb and 1,000 at 1 Mb; for $\alpha = 1$, 10 and 100. Slower decay leaves distant contacts frequent enough to matter, and specific loops (bridged by proteins) are more frequent than this background.[^rao] An enhancer 1 Mb away is plausible, but its target must be shown, not assumed.

> [!question] Exercise 6 (L3)
> A disease-associated variant lies in `enh1` of the Computational representation. A report names GENE_B as the causal gene "because it is closest". List three kinds of evidence that would support GENE_C instead, and what each would show.

> [!success]- Solution
> (1) A contact map in the relevant cell type showing a loop between `enh1` and the GENE_C promoter, as in the toy data.[^rao] (2) An eQTL: the variant's alleles associated with GENE_C expression, not GENE_B ([[Expression Quantitative Trait Locus]]). (3) A perturbation: deleting or silencing `enh1` lowers GENE_C expression and leaves GENE_B unchanged. Accessibility or binding at `enh1` ([[ATAC-Seq]], [[ChIP-Seq]]) shows that the element is active, not which gene it controls.

## Mastery checklist

- [ ] 1 Recognized: I can define an enhancer and name the properties that distinguish it from a promoter.
- [ ] 2 Understood: I can explain cis action, looping through Mediator and coactivators, insulators and modular enhancers, with the SV40 and *eve* examples.
- [ ] 3 Practiced: I can assign enhancers to genes by distance and by loop anchors, and model combinatorial logic and contact probability in Python.
- [ ] 4 Applied: I took enhancer candidates from public accessibility or ChIP-seq data, assigned them to genes with a contact map and compared with nearest-gene assignment.
- [ ] 5 Explained: I can teach why enhancer-gene assignment is hard, what each data type proves, and why a noncoding variant can act through an enhancer.

## References

[^banerji]: [[Banerji 1981 - Expression of a Beta-Globin Gene Is Enhanced by Remote SV40 DNA Sequences]], *Cell* 27:299-308.
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of gene regulatory sequences and transcriptional control in eukaryotes: regulatory elements acting at a distance, DNA looping, Mediator and coactivators, insulators, combinatorial control and the modular regulatory region of the Drosophila *eve* gene (stripe 2 module).
[^lodish]: [[Molecular Cell Biology (Lodish)]], 4th ed. (2000), treatment of enhancers: activity at a distance, upstream, downstream or within introns, in either orientation.
[^os16]: [[Biology 2e (OpenStax)]], ch. 16 "Gene Expression" (eukaryotic transcriptional regulation: enhancers, and DNA bending that brings enhancer-bound activators to the promoter).
[^rao]: [[Rao 2014 - A 3D Map of the Human Genome at Kilobase Resolution Reveals Principles of Chromatin Looping]], *Cell* 159:1665-1680.
[^lieberman]: [[Lieberman-Aiden 2009 - Comprehensive Mapping of Long-Range Interactions Reveals Folding Principles of the Human Genome]], *Science* 326:289-293.
[^johnson]: [[Johnson 2007 - Genome-Wide Mapping of in Vivo Protein-DNA Interactions]], *Science* 316:1497-1502.
[^buenrostro]: [[Buenrostro 2013 - Transposition of Native Chromatin for Fast and Sensitive Epigenomic Profiling]], *Nature Methods* 10:1213-1218.
[^ensembl]: [[Ensembl]], regulatory annotation.
