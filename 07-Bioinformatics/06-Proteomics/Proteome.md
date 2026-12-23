---
aliases:
  - Protein Complement
  - Proteomes
  - Protéome
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Protein]]"
  - "[[Gene]]"
  - "[[Genome]]"
  - "[[Gene Expression]]"
  - "[[Alternative Splicing]]"
  - "[[Post-Translational Modification]]"
related:
  - "[[Bottom-Up Proteomics]]"
  - "[[Mass Spectrometry]]"
  - "[[Transcriptome]]"
  - "[[Protein Inference]]"
  - "[[Proteogenomics]]"
  - "[[Label-Free Quantification]]"
  - "[[Modification Site Localization]]"
  - "[[Central Dogma]]"
projects: []
sources:
  - "[[Wilkins 1996 - From Proteins to Proteomes]]"
  - "[[Smith 2013 - Proteoform - A Single Term Describing Protein Complexity]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Biochemistry (Berg)]]"
  - "[[IHGSC 2004 - Finishing the Euchromatic Sequence of the Human Genome]]"
  - "[[Wang 2008 - Alternative Isoform Regulation in Human Tissue Transcriptomes]]"
  - "[[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]]"
  - "[[Li 2014 - System Wide Analyses Have Underestimated Protein Abundances]]"
  - "[[Human Protein Atlas]]"
  - "[[UniProt]]"
  - "[[Zhang 2013 - Protein Analysis by Shotgun-Bottom-Up Proteomics]]"
  - "[[Aebersold 2003 - Mass Spectrometry-Based Proteomics]]"
  - "[[NIST Atomic Weights and Isotopic Compositions]]"
---

# Proteome

> [!abstract]
> The proteome is the set of proteins present in a cell, tissue or organism at a given moment. Unlike the genome it changes with cell type and conditions, and one gene can yield many distinct protein molecules (proteoforms).

## Definition

The **proteome** is the protein complement expressed by a genome; Marc Wilkins and colleagues coined the word from PROTein and genOME, in print in 1996.[^wilkins] It is used at two scales: the proteins an organism's genome can encode, and the proteins actually present, with their amounts, in given cells under given conditions. The distinct molecular forms of the protein product of one gene are its **proteoforms**; they differ by genetic variation, by alternative splicing and by post-translational modifications.[^smith]

## Why it matters

- **The search space of proteomics is a proteome file.** Spectra are matched against protein sequences in [[FASTA Format]], usually the reference proteome of the organism from [[UniProt]], a non-redundant protein set per organism.[^uniprot] A sequence missing from that file cannot be identified ([[Peptide-Spectrum Match]], [[Proteogenomics]]).
- **Proteins are not mRNAs.** In mouse fibroblasts, mRNA levels explained about 41 % of the variance of protein levels ($R^2 \approx 0.41$), and translation was the dominant level of control;[^schwan] a reanalysis that corrected for measurement error raised the share to at least 56 %, possibly about 81 %.[^li2014] A [[Transcriptome]] is a proxy for the proteome, not a measurement of it ([[Gene Expression]], [[Coefficient of Determination]]).
- **Activity lives in proteoforms.** Phosphorylation switches enzymes on and off, and cleavage of an inactive precursor (a zymogen) activates digestive proteases such as trypsin.[^berg] Two samples with the same amount of a protein can differ in its activity.
- **Dynamic range dictates the experiment.** In human plasma, measured protein concentrations span 10 orders of magnitude, from 40 mg/ml for serum albumin to 4 pg/ml for interleukin-5, and mass spectrometry plasma data mostly come from albumin-depleted samples.[^hpa]

## Core (L2)

### Genome versus proteome

The cells of a multicellular organism carry essentially the same genome, but different cell types make different sets of proteins, because [[Gene Expression]] is controlled ([[Cell Differentiation]]).[^alberts] The proteome is therefore not one object per organism, but one per cell state.

| | Genome | Proteome |
|---|---|---|
| Alphabet | 4 nucleotides | 20 amino acids, plus modified residues |
| Across the cells of one organism | essentially constant | varies with cell type, time and conditions |
| Copies | set by ploidy | from zero to very many molecules per protein |
| Amplification | copied from a template ([[Polymerase Chain Reaction]]) | no copying from protein to protein ([[Central Dogma]]): what is in the sample is all there is |
| Units | genes: 20,000 to 25,000 protein-coding genes in human[^ihgsc] | proteoforms, often several per gene |

### Where the diversity comes from

```mermaid
flowchart LR
    G["Gene<br/>(one locus)"] --> T1["Transcript 1"]
    G --> T2["Transcript 2<br/>(alternative splicing)"]
    V["Coding variant<br/>(second allele)"] -.-> S1
    T1 --> S1["Protein sequence 1"]
    T2 --> S2["Protein sequence 2"]
    S1 --> F1["Proteoform 1a<br/>unmodified"]
    S1 --> F2["Proteoform 1b<br/>phosphorylated"]
    S1 --> F3["Proteoform 1c<br/>cleaved, acetylated"]
    S2 --> F4["Proteoform 2a"]
```

1. **Alternative splicing.** 92-94 % of human genes are alternatively spliced,[^wang08] and isoforms can differ in protein domains, as in membrane-bound versus secreted antibodies ([[Alternative Splicing]]).[^alberts]
2. **Genetic variation.** A [[Missense Mutation]] carried by one [[Allele]] gives a heterozygous cell two versions of the sequence; proteoforms include such genetic differences.[^smith]
3. **Post-translational modifications.** Covalent changes after [[Translation]], such as phosphorylation, acetylation, glycosylation or proteolytic cleavage ([[Post-Translational Modification]]).[^berg][^alberts]

Smith and Kelleher proposed the single word "proteoform" for all these forms because "isoform" was used inconsistently (IUPAC reserves it for genetic differences).[^smith]

### Counting proteoforms

If a sequence has $n$ independent sites that are either modified or not, it has $2^n$ modification states: 10 phosphosites alone give $2^{10} = 1024$ combinations ([[Combinatorics]]). Multiply by the isoforms and alleles, and one gene can in principle give hundreds of proteoforms (Worked example). Cells make only part of these combinations, just as genes produce far fewer isoforms than their exon combinations allow.

### Abundance

A proteome is described by amounts (molecules per cell, or concentrations), not only by a list, and the amounts span many orders of magnitude (10 in plasma).[^hpa] An instrument that fragments the most intense ions first, as data-dependent acquisition does,[^aebersold] sees the abundant end of the proteome first ([[Mass Spectrometry]]).

## Advanced (L3)

### What bottom-up proteomics can and cannot see

[[Bottom-Up Proteomics]] digests proteins into peptides before measuring them.[^zhang] Each peptide covers a short stretch, so the link between modifications on different peptides of one molecule is lost: a mixture of unmodified and doubly phosphorylated molecules gives exactly the same peptide-level occupancies as a mixture of two singly phosphorylated forms (Computational representation). Peptides shared by several isoforms add an assignment problem ([[Protein Inference]]). Top-down proteomics analyzes intact proteins instead,[^zhang] which keeps each molecule's combination of modifications, though an intact mass alone has its own blind spots (Exercise 4).

### The database is a model of the proteome

A reference proteome is a curated, non-redundant protein set,[^uniprot] not the proteome of the sample: it lacks the sample's variants, unannotated isoforms and modifications. Each modification searched for multiplies the candidate peptides, and each extra candidate is one more chance of a random match that [[Target-Decoy Approach|false discovery rate control]] must pay for. Building sample-specific databases from genome and transcriptome data is the aim of [[Proteogenomics]].

### A dynamic object

Steady-state protein amounts reflect synthesis and degradation. Measuring both for more than 5,000 genes, Schwanhäusser and colleagues found mRNA and protein half-lives uncorrelated.[^schwan] Comparing proteomes between samples is the job of [[Label-Free Quantification]] and [[Label-Based Quantification]].

## Mathematical representation

- **Proteoform.** For a gene $g$, let $S_g$ be its protein sequences (isoforms and alleles) and, for a sequence $s$, $\mathcal{M}_s$ its possible modification states (sets of (position, modification) pairs). A proteoform is a triple $f = (g, s, \mu)$ with $s \in S_g$ and $\mu \in \mathcal{M}_s$.
- **Proteome of a sample.** An abundance function $c : \mathcal{F} \to \mathbb{R}_{\ge 0}$ over the set $\mathcal{F}$ of proteoforms (for example, molecules per cell). Its support $\{f : c(f) > 0\}$ is the qualitative proteome. Two cell types share the genome but not $c$.
- **Upper bound per gene.** If sequence $s$ has $n_s$ sites and site $j$ can carry one of $m_{sj}$ modifications or none,
$$|\mathcal{F}_g| \le \sum_{s \in S_g} \prod_{j=1}^{n_s} (1 + m_{sj}).$$
  > [!tip] In plain words
  > Each site has one more state than its possible modifications, because it can also stay bare. Multiply the states of all the sites (Π), then add up over the sequences of the gene. Three sites with one possible modification each allow at most 8 forms.
- **Dynamic range** in orders of magnitude: $D = \log_{10}(c_{\max}/c_{\min})$ ([[Logarithm]]).
- **What bottom-up measures.** The occupancy of site $j$, $\theta_j = \sum_{f : j \in \mu_f} c(f) \,/\, \sum_{f} c(f)$. The map $c \mapsto (\theta_1, \dots, \theta_n)$ is not injective: many proteoform mixtures give the same occupancies.

## Computational representation

Proteoforms as (sequence, frozenset of modified sites) pairs, a mixture as a dictionary from proteoform to fraction, and the two views a mass spectrometer can take: site occupancies (bottom-up) or intact mass shifts (top-down). The phosphoryl group HPO₃ is added from NIST atomic masses.[^nist-aw]

```python
from itertools import product
from math import prod

PHOSPHO = 1.00782503223 + 30.97376199842 + 3 * 15.99491461957   # HPO3, NIST atomic masses


def proteoform_bound(isoforms: dict[str, list[int]], alleles: int = 1) -> int:
    """Upper bound on proteoforms: each site of each isoform independently takes one of 1 + m states."""
    return alleles * sum(prod(1 + m for m in sites) for sites in isoforms.values())


def enumerate_proteoforms(sites: list[str]) -> list[frozenset]:
    """All on/off combinations of binary modification sites."""
    return [frozenset(s for s, on in zip(sites, states) if on)
            for states in product((False, True), repeat=len(sites))]


gene = {"isoform-1": [1, 1, 1, 1, 1],      # invented: N-terminal acetylation + 4 phosphosites
        "isoform-2": [1, 1, 1]}            # skips the exon carrying two of the phosphosites
print("bound, 1 allele:", proteoform_bound(gene), "| 2 coding alleles:", proteoform_bound(gene, alleles=2))
forms = enumerate_proteoforms(["S10", "T40"])
print([sorted(f) for f in forms], "mass shifts:", sorted({round(len(f) * PHOSPHO, 3) for f in forms}))


def site_occupancy(mixture: dict[frozenset, float], site: str) -> float:
    """What a bottom-up experiment sees: the fraction of molecules modified at one site."""
    return sum(frac for form, frac in mixture.items() if site in form)


def intact_masses(mixture: dict[frozenset, float]) -> dict[float, float]:
    """What a top-down experiment sees: intact mass shifts and their fractions."""
    out = {}
    for form, frac in mixture.items():
        shift = round(len(form) * PHOSPHO, 3)
        out[shift] = out.get(shift, 0) + frac
    return out


A = {frozenset(): 0.5, frozenset({"S10", "T40"}): 0.5}            # invented mixture A
B = {frozenset({"S10"}): 0.5, frozenset({"T40"}): 0.5}            # invented mixture B
for name, mix in (("A", A), ("B", B)):
    print(name, {s: site_occupancy(mix, s) for s in ("S10", "T40")}, intact_masses(mix))
```

```text
bound, 1 allele: 40 | 2 coding alleles: 80
[[], ['T40'], ['S10'], ['S10', 'T40']] mass shifts: [0.0, 79.966, 159.933]
A {'S10': 0.5, 'T40': 0.5} {0.0: 0.5, 159.933: 0.5}
B {'S10': 0.5, 'T40': 0.5} {79.966: 1.0}
```

Mixtures A and B are biologically different (in A, the two sites are always modified together), yet their site occupancies are identical: a bottom-up experiment cannot tell them apart. The intact masses can.

## Worked example

> [!example] The proteoforms of an invented gene
> Gene X (invented) has two isoforms. Isoform 1 has an N-terminal acetylation site and four phosphosites; isoform 2 skips the exon that carries two of the phosphosites. The person is heterozygous for a missense variant.
> 1. **Isoform 1**: 5 binary sites, $2^5 = 32$ modification states.
> 2. **Isoform 2**: 3 binary sites, $2^3 = 8$.
> 3. **Alleles**: each state exists on both sequences, $2 \times (32 + 8) = 80$ possible proteoforms from one gene (`proteoform_bound` above).
> 4. **What is measured.** A bottom-up experiment reports, at best, one occupancy per site and some isoform-specific peptides: about ten numbers, which cannot say which of the 80 forms are present. A genome-scale count of genes ([[Gene]]) is therefore a floor, not an estimate, of proteome size.

## Common misconceptions

> [!warning] "One gene, one protein"
> Alternative splicing, coding variants and modifications give several proteoforms per gene,[^smith][^wang08] and proteolytic processing changes the protein itself, as when a zymogen is cut into an active enzyme.[^berg]

> [!warning] "The proteome is fixed, like the genome"
> The genome is essentially the same in every cell; the proteome depends on cell type, time and conditions.[^alberts] A proteome is always the proteome *of* a sample.

> [!warning] "mRNA levels give protein levels"
> They explain part of the variation (about 41 % in the original estimate, at least 56 % after correction for measurement error).[^schwan][^li2014] Translation and degradation rates differ from gene to gene.

> [!warning] "The UniProt proteome file is the proteome of my sample"
> It is a non-redundant reference set for the organism.[^uniprot] Most of its proteins may be absent or undetectable in a given sample, and the sample may contain variants and modifications the file does not list.

## Exercises

> [!question] Exercise 1 (L2)
> A gene has three isoforms. Isoform 1 has 2 phosphosites; isoform 2 has 3 sites, one of which can carry either of two different modifications (or none); isoform 3 has no modifiable site. Give the upper bound on its proteoforms for one allele.

> [!success]- Solution
> Isoform 1: $2^2 = 4$. Isoform 2: $2 \times 2 \times 3 = 12$ (the site with two possible modifications has three states). Isoform 3: 1. Total $4 + 12 + 1 = 17$ proteoforms at most.

> [!question] Exercise 2 (L2)
> Plasma concentrations range from 40 mg/ml (albumin) to 4 pg/ml (interleukin-5).[^hpa] Compute the dynamic range in orders of magnitude. If an analysis could only cover 4 orders of magnitude below its most abundant protein (an assumed figure), which proteins would it miss, and why do plasma studies deplete albumin first?

> [!success]- Solution
> $40 \text{ mg/ml} = 4 \times 10^{-2}$ g/ml and $4 \text{ pg/ml} = 4 \times 10^{-12}$ g/ml, so $D = \log_{10}(10^{10}) = 10$ orders. With 4 orders below albumin, everything under $4 \times 10^{-6}$ g/ml (4 µg/ml) is out of reach: the last 6 orders, where cytokines such as interleukin-5 sit. Removing albumin (and other abundant proteins) lowers $c_{\max}$, which moves the window down towards rarer proteins.

> [!question] Exercise 3 (L2)
> Schwanhäusser and colleagues report $R^2 \approx 0.41$ between mRNA and protein levels.[^schwan] Give the correlation coefficient and the share of protein-level variance not explained by mRNA. What does this imply for using RNA-seq to rank proteins by abundance?

> [!success]- Solution
> $r = \sqrt{0.41} = 0.64$; $1 - 0.41 = 0.59$, so 59 % of the variance of protein levels is not explained by mRNA levels in that dataset ([[Coefficient of Determination]]). Rankings agree broadly but individual genes can be far off: high mRNA with low protein (slow translation, fast degradation) and the reverse both occur. The corrected estimate (at least 56 % explained) narrows, but does not close, the gap.[^li2014]

> [!question] Exercise 4 (L3, Python)
> Three phosphosites S10, T40, S55 (invented) are on different tryptic peptides. With `site_occupancy` and `intact_masses` from above, compare mixture C (half unmodified, half modified at all three sites), D (half S10 only, half T40 + S55) and E (half S10 + T40, half S55). Which pairs can bottom-up occupancies separate? Which can intact masses separate? What would separate the rest?

> [!success]- Solution
> ```python
> sites = ["S10", "T40", "S55"]
> C = {frozenset(sites): 0.5, frozenset(): 0.5}
> D = {frozenset({"S10"}): 0.5, frozenset({"T40", "S55"}): 0.5}
> E = {frozenset({"S10", "T40"}): 0.5, frozenset({"S55"}): 0.5}
> for name, mix in (("C", C), ("D", D), ("E", E)):
>     print(name, [site_occupancy(mix, s) for s in sites], intact_masses(mix))
> ```
>
> ```text
> C [0.5, 0.5, 0.5] {239.899: 0.5, 0.0: 0.5}
> D [0.5, 0.5, 0.5] {79.966: 0.5, 159.933: 0.5}
> E [0.5, 0.5, 0.5] {159.933: 0.5, 79.966: 0.5}
> ```
>
> Occupancies are identical for all three: bottom-up separates none of them. Intact masses separate C from D and E, but D and E have the same masses (one form with one phosphate, one with two). Only fragmenting the intact molecules, which locates the modifications on each form, separates D from E ([[Tandem Mass Spectrometry]], [[Modification Site Localization]]).

> [!question] Exercise 5 (L3)
> A colleague proposes to search spectra against all UniProt isoforms, all known coding variants and ten variable modifications at once, "to see the whole proteome". Give two consequences for the analysis.

> [!success]- Solution
> (1) The number of candidate peptides per spectrum grows multiplicatively (each modifiable residue multiplies the forms of a peptide), so searches are slower. (2) More candidates mean more chances that a wrong peptide scores well by chance; with false discovery rate control, the score threshold rises and true identifications with moderate scores are lost ([[Target-Decoy Approach]]). A targeted alternative is a sample-specific database ([[Proteogenomics]]) and a short list of modifications justified by the biology.

## Mastery checklist

- [ ] 1 Recognized: I can define proteome and proteoform and name three sources of proteoform diversity.
- [ ] 2 Understood: I can explain why the proteome varies between cells with the same genome, and why mRNA levels only partly predict protein levels.
- [ ] 3 Practiced: I can bound the number of proteoforms of a gene and show in Python that different proteoform mixtures give the same site occupancies.
- [ ] 4 Applied: I downloaded a reference proteome from UniProt, counted its entries and compared them with the gene count of the organism.
- [ ] 5 Explained: I can explain what bottom-up and top-down proteomics can and cannot see of a proteome, and why database size is a trade-off.

## References

[^wilkins]: [[Wilkins 1996 - From Proteins to Proteomes]], *Bio/Technology* 14:61-65 (the term "proteome", protein complement of a genome).
[^smith]: [[Smith 2013 - Proteoform - A Single Term Describing Protein Complexity]], *Nature Methods* 10:186-187 (definition of proteoform; inconsistent use of "isoform").
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of the control of gene expression (different cell types make different proteins from the same genome), of alternative splicing (membrane-bound versus secreted antibodies) and of protein modification.
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of regulatory strategies: covalent modification (phosphorylation, acetylation, glycosylation) and proteolytic activation of zymogens such as trypsinogen.
[^ihgsc]: [[IHGSC 2004 - Finishing the Euchromatic Sequence of the Human Genome]], *Nature* 431:931-945: 20,000 to 25,000 protein-coding genes.
[^wang08]: [[Wang 2008 - Alternative Isoform Regulation in Human Tissue Transcriptomes]], *Nature* 456:470-476 (92-94 % of human genes alternatively spliced).
[^schwan]: [[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]], *Nature* 473:337-342, and its 2013 corrigendum ($R^2 \approx 0.41$; translational control; uncorrelated half-lives; more than 5,000 genes).
[^li2014]: [[Li 2014 - System Wide Analyses Have Underestimated Protein Abundances]], *PeerJ* 2:e270 (at least 56 %, possibly about 81 %, of protein variation explained by mRNA).
[^hpa]: [[Human Protein Atlas]], blood proteome pages: immunoassay concentrations from 40 mg/ml (albumin) to 4 pg/ml (interleukin-5), 10 orders of magnitude; mass spectrometry plasma data mostly from albumin-depleted samples.
[^uniprot]: [[UniProt]], "UniProt: the Universal Protein Knowledgebase in 2025", *Nucleic Acids Research* 53:D609-D617 (non-redundant reference proteomes; Swiss-Prot and TrEMBL).
[^zhang]: [[Zhang 2013 - Protein Analysis by Shotgun-Bottom-Up Proteomics]], *Chemical Reviews* 113:2343-2394 (bottom-up, middle-down and top-down strategies).
[^aebersold]: [[Aebersold 2003 - Mass Spectrometry-Based Proteomics]], *Nature* 422:198-207 (data-dependent acquisition).
[^nist-aw]: [[NIST Atomic Weights and Isotopic Compositions]]: relative atomic masses of ¹H, ¹⁶O and ³¹P.
