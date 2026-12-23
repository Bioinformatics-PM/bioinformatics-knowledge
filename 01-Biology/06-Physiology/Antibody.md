---
aliases:
  - Immunoglobulin
  - Ig
  - Anticorps
  - Immunoglobuline
  - B Cell Receptor
  - BCR
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - domain/chemistry
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Protein]]"
  - "[[Protein Structure]]"
  - "[[Adaptive Immunity]]"
  - "[[Lymphocyte]]"
related:
  - "[[V(D)J Recombination]]"
  - "[[Immune Repertoire]]"
  - "[[T Cell Receptor]]"
  - "[[Protein Domain]]"
  - "[[Alternative Splicing]]"
  - "[[Innate Immunity]]"
  - "[[Ligand Binding]]"
  - "[[Somatic Mutation]]"
  - "[[Multiple Sequence Alignment]]"
  - "[[Shannon Entropy]]"
  - "[[Drug Discovery]]"
  - "[[Flow Cytometry]]"
projects: []
sources:
  - "[[Janeway's Immunobiology (Murphy)]]"
  - "[[Anatomy and Physiology 2e (OpenStax)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Lefranc 2003 - IMGT Unique Numbering for Immunoglobulin and T Cell Receptor Variable Domains and Ig Superfamily V-like Domains]]"
---

# Antibody

> [!abstract]
> An antibody is a Y-shaped protein made by B cells: two identical heavy chains and two identical light chains whose variable tips form two identical antigen-binding sites, while the constant stem, which comes in five classes (IgM, IgD, IgG, IgA, IgE), decides what happens to the antigen once it is bound.

## Definition

An **antibody**, or **immunoglobulin (Ig)**, is a glycoprotein produced by B cells, displayed on their surface as the antigen-binding part of the **B cell receptor** and secreted in large amounts by plasma cells. Its basic unit has two identical **heavy chains** and two identical **light chains** joined by disulfide bonds. The **variable regions** at the amino-terminal ends of both chains form the antigen-binding sites; the **constant region** of the heavy chain defines the **isotype** (class) and the effector functions.[^jw][^ap]

## Why it matters

- **Repertoire sequencing.** Antibody variable regions are assembled from gene segments in each B cell and later mutated, so BCR repertoires are read as sequences; the heavy-chain CDR3 is the usual barcode of a clone ([[V(D)J Recombination]], [[Immune Repertoire]]).[^jw]
- **Numbering schemes.** CDR lengths differ between antibodies, so positions are compared through a numbering: the IMGT unique numbering puts the same structural position at the same number in every variable domain, and tools convert between it and older schemes such as Kabat and Chothia.[^imgt]
- **Drugs and reagents.** Monoclonal antibodies are both therapeutics (for example anti-CD20 against B cell lymphomas, anti-TNF in rheumatoid arthritis) and the reagents behind [[Flow Cytometry]], immunoassays and multimodal single-cell methods ([[Drug Discovery]]).[^jw]
- **Isotype from sequence.** The heavy-chain constant gene used by a B cell (IGHM, IGHG1, IGHA1...) can be read from its transcripts, so RNA-seq of B cells reports class switching directly.

## Core (L2)

![[antibody-igg-domain-structure.svg]]

### Four chains, two functions

- **Chains.** An IgG molecule is about 150 kDa: two heavy chains of about 50 kDa and two light chains of about 25 kDa. Each light chain is either **κ** or **λ**; one antibody has two identical light chains of one type, never one of each.[^jw]
- **Domains.** Each chain is a string of **immunoglobulin domains** of about 110 amino acids, each folded into a sandwich of two β-sheets held by a disulfide bond (the Ig fold, see [[Protein Structure]] and [[Protein Domain]]). A light chain has one variable (VL) and one constant (CL) domain; an IgG heavy chain has one variable (VH) and three constant domains (CH1, CH2, CH3), with a flexible **hinge** between CH1 and CH2.[^jw]
- **Two antigen-binding sites.** VH and VL pair at each arm tip to form one site; the molecule is bivalent and the two sites are identical.[^jw]
- **Fragments name the functions.** Papain cleaves IgG at the hinge into two **Fab** fragments (antigen binding) and one **Fc** fragment (it crystallizes); pepsin cuts below the hinge disulfides, leaving one bivalent **F(ab')₂**. The Fc part carries the effector functions: binding to **Fc receptors** on phagocytes and NK cells, and to the complement protein C1q ([[Innate Immunity]]).[^jw]

### Variable and constant regions

- **Hypervariable loops.** Variability between antibodies is concentrated in three short **complementarity-determining regions** (CDR1, CDR2, CDR3) of each V domain, separated by four more conserved **framework regions** (FR1 to FR4). The CDRs are loops at the tip of the domain; the six CDRs of VH and VL together form the antigen-binding surface (paratope).[^jw]
- **CDR3 is the most diverse**, because it is encoded across the junctions where gene segments were joined ([[V(D)J Recombination]]).[^jw]
- **Constant regions** do not touch the antigen. The heavy-chain constant region, encoded by one of several constant genes, sets the isotype.[^jw]
- **Membrane or secreted.** The same B cell can make a membrane-bound form (the B cell receptor, anchored by a transmembrane tail) and a secreted form with the same variable region; the two differ at the carboxy terminus of the heavy chain and are produced by alternative processing of the heavy-chain RNA ([[Alternative Splicing]]).[^jw][^alberts]

### The five isotypes

| Isotype | Heavy chain | Form | Main roles |
|---|---|---|---|
| IgM | μ | Membrane monomer on naive B cells; pentamer with J chain when secreted | First antibody of a primary response; strong complement activation |
| IgD | δ | Mostly membrane, with IgM, on naive B cells | B cell receptor; little in serum |
| IgG | γ (IgG1 to IgG4 in humans) | Monomer | Most abundant in serum; neutralization, opsonization, complement; crosses the placenta |
| IgA | α (IgA1, IgA2) | Monomer in serum; dimer with J chain and secretory component in secretions | Protection of mucosal surfaces; in milk |
| IgE | ε | Monomer, very low in serum | Binds Fc receptors on mast cells and basophils; defense against parasites, allergy |

Sources for the table: [^jw][^ap]. IgM and IgE have four constant domains and no hinge.[^jw]

## Advanced (L3)

### Class switching and affinity maturation

Activated B cells, mostly with T cell help, can replace the constant region while keeping the variable region: **class switch recombination** joins the rearranged VDJ exon to a downstream constant gene and **deletes** the DNA in between. Cytokines from helper T cells bias which isotype is chosen. In germinal centers the same cells undergo **somatic hypermutation** of their V regions, and selection for binding raises affinity over the response; both processes are initiated by the enzyme AID ([[Adaptive Immunity]], [[Somatic Mutation]]).[^jw] In humans the heavy-chain constant genes lie in the order IGHM, IGHD, IGHG3, IGHG1, IGHA1, IGHG2, IGHG4, IGHE, IGHA2, so a switch can only move downstream (Exercise 4).[^jw]

### Sequence anatomy and numbering

The heavy-chain V domain is encoded by three gene segments (IGHV, IGHD, IGHJ), a light-chain V domain by two (IGKV and IGKJ, or IGLV and IGLJ).[^jw] The **IMGT unique numbering** gives every variable domain of antibodies and T cell receptors, of any species of jawed vertebrate, the same frame of positions:[^imgt]

| Region | FR1 | CDR1 | FR2 | CDR2 | FR3 | CDR3 | FR4 |
|---|---|---|---|---|---|---|---|
| IMGT positions | 1-26 | 27-38 | 39-55 | 56-65 | 66-104 | 105-117 | 118-128 |

- **Anchors**: 1st cysteine at 23, conserved tryptophan at 41, a hydrophobic residue at 89, 2nd cysteine at 104 (the two cysteines form the domain's disulfide bond), and J-region phenylalanine or tryptophan at 118.[^imgt]
- **Gaps and insertions**: a CDR shorter than its interval leaves unoccupied positions at the top of the loop; a CDR3 longer than 13 residues gets extra positions (111.1, 112.1, ...).[^imgt]
- **Why it matters**: the CDR3 is bounded by Cys104 and Trp/Phe118, so its extraction and its length, the main features of repertoire analyses, depend on placing these anchors correctly. Other schemes number differently and draw CDR boundaries elsewhere: always state which one was used.[^imgt]

### Affinity and avidity

**Affinity** is the strength of one binding site for one epitope ([[Ligand Binding]]); **avidity** is the overall strength of a multivalent interaction. A pentameric IgM has ten binding sites: its individual sites are often of low affinity, but binding several epitopes at once on a repetitive surface makes it hold firmly. Multivalency also controls effector functions: C1q must bind at least two Fc regions close together, which one pentameric IgM provides alone but IgG achieves only when several molecules sit side by side on the antigen.[^jw]

## Frontier (M1)

- **Monoclonal antibodies.** Fusing a single antibody-producing B cell with a tumor cell gives a hybridoma that secretes one antibody indefinitely; mouse antibodies are then humanized by grafting their CDRs onto human frameworks, or human antibodies are obtained directly, which reduces immune reactions against the drug.[^jw] CDR grafting is a numbering problem: the framework-CDR boundaries must be placed correctly.
- **Computation on antibodies.** Numbering-based alignments let tools compare CDRs across antibodies, cluster clones in repertoires, and model or design binding loops. The heavy-chain CDR3 is encoded largely at the junctions between gene segments, with no single germline template, so it is the part that germline-based numbering and modeling can least infer ([[Protein Structure Prediction]], [[Immune Repertoire]]).

## Mathematical representation

- **Stoichiometry**: IgG $= \mathrm{H}_2\mathrm{L}_2$, mass $\approx 2 \times 50 + 2 \times 25 = 150$ kDa; valence $v = 2$ for IgG, $v = 10$ for pentameric IgM, $v = 4$ for dimeric secretory IgA.
- **Numbering**: a numbering is a map $\nu$ from the residues of a V domain to positions in $\{1, \dots, 128\}$ (plus insertion codes), increasing along the chain, with $\nu$ fixed at the anchors (23, 41, 104, 118). The region of a residue $r$ is the interval containing $\nu(r)$, and the length of CDR $k$ is the number of occupied positions in its interval.
- **Variability**: for a set of numbered sequences, the per-position Shannon entropy ([[Shannon Entropy]])
$$H_p = -\sum_{a} f_{p,a} \log_2 f_{p,a},$$
where $f_{p,a}$ is the frequency of symbol $a$ (amino acid or gap) at position $p$, is low in frameworks and high in CDRs.
  > [!tip] In plain words
  > For each position, measure how mixed the symbols are across the antibodies. Always the same amino acid gives 0; four equally common ones give 2 bits. The minus sign is there because logarithms of fractions are negative.
- **Binding**: one site at antigen concentration $c$ is occupied with probability $\theta = c/(c + K_D)$ ([[Ligand Binding]]); in the crude model of $v$ independent sites, at least one is bound with probability $1 - (1 - \theta)^v$.

## Computational representation

An IMGT-gapped V domain is a string of 128 characters with `-` for unoccupied positions, as numbering tools output. The code builds four invented heavy-chain V domains (frameworks loosely shaped like real ones, CDRs made up), places CDRs with gaps at the top of the loops (simplified to the center), checks the anchors, extracts the CDRs and measures variability per region.

```python
import math
from collections import Counter

# IMGT unique numbering of a V domain: regions and conserved anchor positions
REGIONS = [("FR1", 1, 26), ("CDR1", 27, 38), ("FR2", 39, 55), ("CDR2", 56, 65),
           ("FR3", 66, 104), ("CDR3", 105, 117), ("FR4", 118, 128)]
ANCHORS = {23: "C", 41: "W", 104: "C", 118: "FW"}   # 1st-CYS, CONSERVED-TRP, 2nd-CYS, J-PHE/J-TRP


def place(cdr: str, start: int, end: int) -> str:
    """Fill a CDR into its IMGT positions, leaving gaps at the top of the loop (centre; simplified)."""
    size = end - start + 1
    if len(cdr) > size:
        raise ValueError(f"{len(cdr)} residues > {size} positions: insertion codes needed")
    left = (len(cdr) + 1) // 2
    return cdr[:left] + "-" * (size - len(cdr)) + cdr[left:]


def build(fr1, cdr1, fr2, cdr2, fr3, cdr3, fr4) -> str:
    """IMGT-gapped V domain: one character per position 1..128 ('-' = unoccupied)."""
    seq = fr1 + place(cdr1, 27, 38) + fr2 + place(cdr2, 56, 65) + fr3 + place(cdr3, 105, 117) + fr4
    assert len(seq) == 128, len(seq)
    return seq


def regions(gapped: str) -> dict[str, str]:
    """Ungapped residues of each region."""
    return {name: gapped[a - 1:b].replace("-", "") for name, a, b in REGIONS}


def anchors_ok(gapped: str) -> bool:
    return all(gapped[p - 1] in allowed for p, allowed in ANCHORS.items())


def mutate(s: str, changes: dict[int, str]) -> str:
    """Change residues at 1-based positions within a framework string."""
    chars = list(s)
    for pos, aa in changes.items():
        chars[pos - 1] = aa
    return "".join(chars)


# Invented heavy-chain V domains: frameworks loosely shaped like real ones, CDRs made up
FR1 = "EVKLQESGPGLVTPGRSMKLSVCAVS"            # 26 positions, C at 23
FR2 = "IHWFRQTPEKRLEWIGT"                     # 17 positions, W at 41
FR3 = "YADNPSLKDRVTISKDTSKNQVTLRLNSVTAEDTAVYYC"  # 39 positions, L at 89, C at 104
FR4 = "WGPGTKVTVSS"                           # 11 positions, W at 118
toy = {
    "ab1": build(FR1, "GRTLSEHW", FR2, "ISHGDSNT", FR3, "ARHPEYSSGWLD", FR4),
    "ab2": build(mutate(FR1, {3: "Q", 13: "K"}), "GFKVNDYS", FR2, "IRSKAYG", FR3, "AKVGTNYLM", FR4),
    "ab3": build(FR1, "GDSVTSNSA", mutate(FR2, {5: "V"}), "TYYRSKWY", mutate(FR3, {12: "S"}),
                 "ARENQWLVPAMDV", FR4),
    "ab4": build(mutate(FR1, {10: "A"}), "GGSISSGGYS", FR2, "VFHTGRT", FR3, "ARQTPLWGEPF",
                 mutate(FR4, {3: "Q"})),
}
for name, seq in toy.items():
    r = regions(seq)
    print(name, anchors_ok(seq), r["CDR1"], r["CDR2"], r["CDR3"], len(r["CDR3"]))
print(toy["ab1"][100:120])        # positions 101-120 around CDR3


def entropy(column: str) -> float:
    """Shannon entropy (bits) of one alignment column, gaps counted as a symbol."""
    n = len(column)
    return -sum(c / n * math.log2(c / n) for c in Counter(column).values())


columns = ["".join(s[p] for s in toy.values()) for p in range(128)]
for name, a, b in REGIONS:
    h = [entropy(columns[p - 1]) for p in range(a, b + 1)]
    print(f"{name:5s} mean entropy {sum(h) / len(h):.2f} bits")
```

```text
ab1 True GRTLSEHW ISHGDSNT ARHPEYSSGWLD 12
ab2 True GFKVNDYS IRSKAYG AKVGTNYLM 9
ab3 True GDSVTSNSA TYYRSKWY ARENQWLVPAMDV 13
ab4 True GGSISSGGYS VFHTGRT ARQTPLWGEPF 11
VYYCARHPEY-SSGWLDWGP
FR1   mean entropy 0.09 bits
CDR1  mean entropy 1.15 bits
FR2   mean entropy 0.05 bits
CDR2  mean entropy 1.40 bits
FR3   mean entropy 0.02 bits
CDR3  mean entropy 1.55 bits
FR4   mean entropy 0.07 bits
```

Positions 101-120 of `ab1` show the anchors framing CDR3: `C` at 104, the 12-residue CDR3 with one gap at the loop top, then `W` at 118. The entropy profile reproduces, on four toy sequences, the classic picture of variability concentrated in the three CDRs. Real numbering tools align each sequence to germline profiles to find the anchors ([[Multiple Sequence Alignment]]); the fixed frameworks here only make the example readable.

## Worked example

> [!example] Reading an antibody from its parts
> A secreted antibody is found in breast milk, is a dimer, and carries a J chain and a secretory component.
> 1. **Isotype**: a dimer with J chain and secretory component in a secretion is **secretory IgA**.[^jw]
> 2. **Chains**: 4 heavy chains (α) and 4 light chains, all κ or all λ within each monomer.
> 3. **Valence**: 2 sites per monomer, so $v = 4$.
> 4. **Variable region**: identical in all four arms if the antibody comes from one clone; its heavy-chain V domain is a VDJ rearrangement, its CDR3 lies between Cys104 and Trp118 in IMGT numbering.[^imgt]
> 5. **History**: the cell switched from IGHM to IGHA1 or IGHA2, deleting the constant genes in between; an IgA-switched clone can still switch to IgG2, IgG4, IgE or IgA2 if they lie downstream of the gene it expresses, never back to IgM.[^jw]

## Common misconceptions

> [!warning] "The Fc region binds the antigen"
> Only the variable domains, through their CDR loops, contact the antigen. The Fc region binds the host's Fc receptors and complement.[^jw]

> [!warning] "A class switch changes the antibody's specificity"
> Switching replaces the heavy-chain constant region and keeps the same VDJ, so the specificity is unchanged; affinity changes come from somatic hypermutation.[^jw]

> [!warning] "CDR boundaries are a fact of nature"
> CDRs are defined by a numbering scheme. IMGT, Kabat and Chothia place boundaries differently, so CDR lengths and sequences from different tools are not interchangeable.[^imgt]

## Exercises

> [!question] Exercise 1 (L2)
> IgG is digested with papain or with pepsin. Which products bind antigen, which can still cross-link two antigen molecules, and which bind Fc receptors?

> [!success]- Solution
> Papain: two Fab (each binds antigen, monovalent, cannot cross-link) and one Fc (binds Fc receptors, no antigen binding). Pepsin: one F(ab')₂, bivalent, which binds and can cross-link antigen but has lost the Fc functions.[^jw]

> [!question] Exercise 2 (L2)
> Which isotype: (a) first made in a primary response; (b) protects a newborn through the placenta; (c) dominant in mucosal secretions and milk; (d) sensitizes mast cells in allergy; (e) co-expressed with IgM on naive B cells?

> [!success]- Solution
> (a) IgM; (b) IgG; (c) secretory IgA; (d) IgE; (e) IgD.[^jw]

> [!question] Exercise 3 (L3, Python)
> Using `place`, `build` and `regions`, (a) extract the CDRs of `ab3` and check its anchors; (b) try to place the 15-residue CDR3 `ARDYYGSGSYYNFDY` and explain the error; (c) how would IMGT number it?

> [!success]- Solution
> (a) `regions(toy["ab3"])` gives CDR1 `GDSVTSNSA`, CDR2 `TYYRSKWY`, CDR3 `ARENQWLVPAMDV` (13 residues, filling 105-117 exactly), and `anchors_ok` returns `True`.
> (b)
> ```python
> try:
>     place("ARDYYGSGSYYNFDY", 105, 117)
> except ValueError as err:
>     print("ValueError:", err)
> # ValueError: 15 residues > 13 positions: insertion codes needed
> ```
> (c) IMGT keeps positions 105-117 and adds insertion positions at the top of the loop (111.1, 112.1, ...) for the two extra residues, so a fixed 128-character string cannot represent it: real tools store numbered residues as (position, insertion code) pairs.[^imgt]

> [!question] Exercise 4 (L3, Python)
> With the human constant-gene order IGHM, IGHD, IGHG3, IGHG1, IGHA1, IGHG2, IGHG4, IGHE, IGHA2, write `switch(current, target, locus)` that returns the deleted genes and the remaining locus. Switch IGHM → IGHG1, then IGHG1 → IGHA1, then try IGHA1 → IGHG3.

> [!success]- Solution
> ```python
> IGHC = ["IGHM", "IGHD", "IGHG3", "IGHG1", "IGHA1", "IGHG2", "IGHG4", "IGHE", "IGHA2"]
>
> def switch(current, target, locus):
>     """Class switch recombination deletes the constant genes between the expressed one and the target."""
>     if target not in locus:
>         raise ValueError(f"{target} is no longer in the locus: deleted by an earlier switch")
>     i, j = locus.index(current), locus.index(target)
>     if j <= i:
>         raise ValueError(f"{target} lies upstream of {current}")
>     return locus[i:j], locus[:i] + locus[j:]
>
> deleted, remaining = switch("IGHM", "IGHG1", IGHC)
> print("deleted:", deleted, "remaining:", remaining)
> deleted2, remaining2 = switch("IGHG1", "IGHA1", remaining)
> print("then deleted:", deleted2, "remaining:", remaining2)
> try:
>     switch("IGHA1", "IGHG3", remaining2)
> except ValueError as err:
>     print("ValueError:", err)
> # deleted: ['IGHM', 'IGHD', 'IGHG3'] remaining: ['IGHG1', 'IGHA1', 'IGHG2', 'IGHG4', 'IGHE', 'IGHA2']
> # then deleted: ['IGHG1'] remaining: ['IGHA1', 'IGHG2', 'IGHG4', 'IGHE', 'IGHA2']
> # ValueError: IGHG3 is no longer in the locus: deleted by an earlier switch
> ```
> Because switching deletes DNA, it is irreversible and ordered: the isotypes a clone can still use are those downstream of the one it expresses. In repertoire data, members of one clone expressing IGHG1 and IGHA1 are consistent with a G1 → A1 sequence, never the reverse.

> [!question] Exercise 5 (M1, Python)
> At an antigen concentration of $K_D/10$, compute the probability that at least one site is bound for valences 1, 2 and 10 under the independent-site model. Why does this model underestimate real avidity?

> [!success]- Solution
> ```python
> theta = 0.1 / (0.1 + 1.0)          # occupancy of one site at [antigen] = K_D / 10
> for n in (1, 2, 10):
>     print(n, round(1 - (1 - theta) ** n, 3))
> # 1 0.091 / 2 0.174 / 10 0.614
> ```
> Valence alone raises the chance of being attached from 9 % to 61 %. Real avidity is stronger: once one arm is bound to a surface, the other arms are held next to neighboring epitopes, so they rebind quickly and the whole molecule rarely detaches at once. The sites are not independent, which is why low-affinity pentameric IgM binds repetitive microbial surfaces so well.[^jw]

## Mastery checklist

- [ ] 1 Recognized: I can draw an IgG with its chains, domains, Fab, Fc and hinge, and name the five isotypes.
- [ ] 2 Understood: I can explain variable versus constant regions, CDRs and frameworks, membrane versus secreted forms, class switching and avidity.
- [ ] 3 Practiced: I can extract CDRs from IMGT-numbered sequences, compute per-position variability and model class switching in code.
- [ ] 4 Applied: I can number real antibody or BCR sequences with a standard tool and analyze CDR3s and isotypes in repertoire data.
- [ ] 5 Explained: I can teach how antibody structure, gene organization and numbering schemes connect immunology, structural biology and repertoire bioinformatics.

## References

[^jw]: [[Janeway's Immunobiology (Murphy)]], 10th ed. (2022): antibody structure (heavy and light chains, about 150, 50 and 25 kDa, κ and λ light chains, immunoglobulin domains and the Ig fold, hinge, papain and pepsin fragments, Fab and Fc), hypervariable regions and frameworks, CDR3 at the gene-segment junctions, membrane and secreted forms by alternative RNA processing, the five isotypes and their properties, IgG subclasses, J chain and secretory component, Fc receptors and C1q, avidity of IgM, class switch recombination and its deletion, AID, somatic hypermutation, order of the human heavy-chain constant genes, heavy- and light-chain gene segments, hybridomas, humanized and therapeutic monoclonal antibodies (anti-CD20, anti-TNF).
[^ap]: [[Anatomy and Physiology 2e (OpenStax)]], lymphatic and immune system chapter: antibody structure and the five antibody classes.
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of the adaptive immune system (membrane-bound and secreted antibody produced from the same gene by alternative RNA processing).
[^imgt]: [[Lefranc 2003 - IMGT Unique Numbering for Immunoglobulin and T Cell Receptor Variable Domains and Ig Superfamily V-like Domains]], *Developmental and Comparative Immunology* 27:55-77, with the region boundaries, conserved positions, gap and insertion rules of the IMGT scientific chart.
