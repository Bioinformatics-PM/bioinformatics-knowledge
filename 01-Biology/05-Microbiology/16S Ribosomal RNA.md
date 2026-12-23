---
aliases:
  - 16S rRNA
  - 16S rRNA gene
  - SSU rRNA
  - Small-Subunit Ribosomal RNA
  - ARN ribosomique 16S
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Ribosome]]"
  - "[[Bacteria]]"
  - "[[Archaea]]"
  - "[[RNA]]"
  - "[[Tree of Life]]"
related:
  - "[[Microbial Taxonomy]]"
  - "[[Microbial Ecology]]"
  - "[[Microorganism]]"
  - "[[Phylogenetic Tree]]"
  - "[[Taxonomic Classification]]"
  - "[[Amplicon Sequencing]]"
  - "[[Amplicon Sequence Variant]]"
  - "[[Metagenomics]]"
  - "[[Polymerase Chain Reaction]]"
  - "[[Multiple Sequence Alignment]]"
  - "[[Shannon Entropy]]"
  - "[[IUPAC Nucleotide Code]]"
  - "[[Non-Coding RNA]]"
projects: []
sources:
  - "[[Woese 1977 - Phylogenetic Structure of the Prokaryotic Domain]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Johnson 2019 - Evaluation of 16S rRNA Gene Sequencing for Species and Strain-Level Microbiome Analysis]]"
  - "[[Kim 2014 - Towards a Taxonomic Coherence Between Average Nucleotide Identity and 16S rRNA Gene Sequence Similarity]]"
  - "[[Lloyd 2018 - Phylogenetically Novel Uncultured Microbial Cells Dominate Earth Microbiomes]]"
  - "[[Hug 2016 - A New View of the Tree of Life]]"
---

# 16S Ribosomal RNA

> [!abstract]
> The 16S rRNA gene is the barcode of prokaryotes: every bacterium and archaeon carries it, its conserved stretches let one pair of primers amplify it from anything, and the variable stretches in between say which organism it came from.

## Definition

**16S ribosomal RNA** is the RNA of the small (30S) subunit of the prokaryotic [[Ribosome]], about 1,540 nucleotides long in bacteria.[^alberts] Its gene (*rrs*, part of the *rrn* operon) is used as a **phylogenetic marker**: a locus present in every cell, with the same function everywhere, whose sequence differences measure evolutionary distance.[^woese] The eukaryotic counterpart in the cytosolic ribosome is the 18S rRNA (about 1,900 nt).[^alberts]

## Why it matters

- **It is how the three domains were found.** Woese and Fox compared small-subunit rRNA across organisms and recovered three primary lines of descent, including the then unsuspected archaebacteria.[^woese] Molecular phylogeny of microbes starts here ([[Tree of Life]], [[Archaea]]).
- **It is the cheapest census of a community.** One PCR with "universal" primers, one sequencing run, and a sample of soil, seawater or gut contents yields a taxonomic profile without culturing anything ([[Amplicon Sequencing]], [[Microbial Ecology]]). This matters because an estimated 81 % of microbial cells belong to genera with no cultured representative.[^lloyd]
- **It decides the data you work with.** The choice of variable region sets the length of your reads, the resolution of your taxonomy and the reference database you can use ([[Taxonomic Classification]], [[Amplicon Sequence Variant]]).[^johnson]
- **It defines a species boundary you will apply.** Two prokaryotes below about 98.65 % 16S identity are usually different species,[^kim] a threshold that appears in every classifier's output ([[Microbial Taxonomy]]).

## Core (L2)

### Why this molecule and not another

A good phylogenetic marker must be **universal** (present in every organism to be compared), **functionally constant** (so sequence changes are not confounded by changes of job), **rarely transferred** between lineages, and **long enough** to carry signal but short enough to sequence. The small-subunit rRNA satisfies all four: it is the structural and catalytic core of the decoding site of the ribosome, so most of the molecule cannot change without killing the cell.[^alberts][^woese]

### Conserved and variable regions

Selection does not act uniformly along the molecule. Positions involved in the universal core structure are almost invariant; loops facing outwards tolerate substitutions. The result is a mosaic: about 1,500 bp containing nine **hypervariable regions**, conventionally V1 to V9, interspersed with highly conserved stretches.[^johnson]

![[16s-rrna-gene-variable-regions.svg]]

The two kinds of region do complementary jobs:

| Region type | Property | Use |
|---|---|---|
| Conserved | Almost identical across Bacteria and Archaea | Primer binding sites (one primer pair amplifies the gene from an unknown organism); anchors for [[Multiple Sequence Alignment]] |
| Variable | Accumulate substitutions and short indels | Carry the taxonomic signal that distinguishes genera and species |

This is the whole trick of amplicon surveys: **amplify with the conserved parts, identify with the variable parts**.[^johnson]

### The workflow it supports

```mermaid
flowchart LR
    S["Sample<br/>(soil, gut, water)"] --> D["Extract total DNA"]
    D --> P["PCR with universal primers<br/>on conserved regions"]
    P --> Q["Sequence the amplicons"]
    Q --> C["Cluster (OTU) or denoise (ASV)"]
    C --> T["Compare with a reference database<br/>→ taxonomic profile"]
```

Short-read platforms cannot cover 1,500 bp, so they target a sub-region: V4, V3-V4 or V1-V2 are common choices. Long reads cover the whole gene.[^johnson]

### What the identity numbers mean

Pairwise identity of 16S sequences is compared with thresholds calibrated on genomes: about **98.65 % identity** separates species, a value chosen to agree with the genomic criterion of 95-96 % average nucleotide identity.[^kim] The older habit of clustering reads at **97 % identity** into operational taxonomic units (OTUs) is therefore coarser than a species: one OTU can hold several species.[^kim][^johnson]

## Advanced (L3)

- **Resolution has a ceiling, and the sub-region lowers it.** In silico, short sub-regions classify less precisely than the full gene; V4 performed worst, with 56 % of amplicons failing to match their sequence of origin confidently at species level.[^johnson] Two distinct species can share an identical V4 and differ elsewhere in the gene. Any species-level claim from a V4 survey should be read as a hypothesis.
- **One genome, several 16S sequences.** The *rrn* operon is usually present in several copies per genome, and the copies are not always identical; such intragenomic copy variants are common in taxa isolated from the human gut.[^johnson] Two consequences: a single genome can produce several distinct amplicon sequences (inflating apparent diversity), and read counts are proportional to copy number, not to cell number, so abundances need copy-number correction (Exercise 3).
- **OTUs versus ASVs.** Clustering at a fixed identity hides sequencing errors inside clusters but also merges real variants and is not comparable between studies. Denoising methods infer the exact sequences present and their error profile instead, giving [[Amplicon Sequence Variant|amplicon sequence variants]] that are reusable across studies.[^johnson]
- **16S is not a genome.** Identical 16S does not imply identical biology: pathogenic and harmless *E. coli* strains share the gene while differing by hundreds of genes acquired horizontally ([[Horizontal Gene Transfer]], [[Pathogen]]). Conversely, trees from concatenated protein markers now supersede 16S trees at genome scale: Hug and colleagues used 16 ribosomal proteins across 3,083 genomes.[^hug]
- **Blind spots.** Viruses have no ribosomes and no rRNA gene, so phages are invisible to 16S surveys ([[Virus]], [[Bacteriophage]]); microbial eukaryotes carry 18S instead, so they need their own primers ([[Microorganism#Why it matters]]).[^alberts]

## Mathematical representation

Let an aligned column of a [[Multiple Sequence Alignment]] of $n$ sequences be $c \in (\Sigma \cup \{-\})^n$ with $\Sigma = \{A, C, G, T\}$ and $-$ a gap. Conservation is measured by the column's [[Shannon Entropy]]

$$H(c) = -\sum_{x \in \Sigma \cup \{-\}} f_x \log_2 f_x, \qquad f_x = \frac{\#\{i : c_i = x\}}{n},$$

with $H = 0$ for an invariant column and $H = \log_2 5 \approx 2.32$ bits at most. Variable regions are maximal runs of columns whose local mean entropy exceeds a threshold; conserved regions are the complement, and primers are designed there.

> [!tip] In plain words
> Entropy measures how mixed the column is. A column with a single letter scores 0; half A and half G scores 1 bit; more letters, more evenly spread, score higher. The minus sign is there because logarithms of fractions are negative.

**Pairwise identity** of two aligned sequences $a, b$ of aligned length $L$ is

$$\mathrm{id}(a, b) = \frac{100}{|P|}\sum_{i \in P} \mathbf{1}[a_i = b_i], \qquad P \subseteq \{1, \dots, L\},$$

where $P$ is the set of columns counted. The choice of $P$ is a convention and changes the number: ignoring columns with a gap gives a higher identity than counting gaps as mismatches (Worked example). Reported identities are comparable only under the same convention.

> [!tip] In plain words
> Go through the counted columns, score 1 when the two letters match and 0 when they do not, add up, and turn the total into a percentage. With 45 matches in 50 columns, the identity is 90 %.

**From identity to distance.** Identity is not additive along a tree: multiple substitutions at the same site hide each other. With $p = 1 - \mathrm{id}/100$ the observed difference per site, the Jukes-Cantor correction gives the expected number of substitutions per site

$$d = -\tfrac{3}{4}\ln\!\left(1 - \tfrac{4}{3}p\right),$$

which is close to $p$ for small $p$ (99 % identity: $p = 0.010$, $d = 0.0101$) and inflates it as sequences diverge (90 % identity: $p = 0.10$, $d = 0.107$). Distances, not raw identities, go into a [[Phylogenetic Tree]].

> [!tip] In plain words
> The logarithm adds back the changes hidden by later changes at the same site. The more the sequences differ, the more is hidden: a difference of 50 % stands for about 0.82 changes per site. From 75 % on, the correction no longer has an answer.

## Computational representation

16S sequences live in FASTA files, aligned against a curated reference alignment whose columns are comparable across all prokaryotes. Two operations carry most of the work: locating variable regions in an alignment, and computing identity under an explicit gap convention.

```python
import math
from collections import Counter

ALIGNMENT = {  # invented toy alignment, '-' = gap, 48 columns
    "taxon_A": "ACGTTGCAGGTC" "AATCGGTACTTG" "GGATCCATTGCA" "TTAGCAAGACCA",
    "taxon_B": "ACGTTGCAGGTC" "AATCGCTACTTG" "GGATCCATTGCA" "TTAGCAAGACCA",
    "taxon_C": "ACGTTGCAGGTC" "AGTCGATAC-TG" "GGATCCATTGCA" "TCAGCTTGAC-A",
    "taxon_D": "ACGTTGCAGGTC" "GCTAGATTCATG" "GGATCCATTGCA" "CCGGCTTAATCA",
    "taxon_E": "ACGTTGCAGGTC" "GCTTGATTCATG" "GGATCCATTGTA" "CCGGATTAATCA",
}


def column_entropy(column: str) -> float:
    """Shannon entropy (bits) of one alignment column, the gap counted as a fifth symbol."""
    n = len(column)
    return -sum(c / n * math.log2(c / n) for c in Counter(column).values())


def variable_regions(seqs: list[str], window: int = 6, cutoff: float = 0.5):
    """Maximal runs of windows whose mean entropy exceeds cutoff, as 0-based half-open intervals."""
    h = [column_entropy("".join(col)) for col in zip(*seqs)]
    mean = [sum(h[i:i + window]) / window for i in range(len(h) - window + 1)]
    regions, start = [], None
    for i, m in enumerate(mean + [0.0]):
        if m > cutoff and start is None:
            start = i
        elif m <= cutoff and start is not None:
            regions.append((start, i - 1 + window))
            start = None
    return h, regions


def identity(a: str, b: str, gaps: str = "ignore") -> float:
    """Percent identity of two aligned sequences.
    gaps="ignore": columns with a gap are skipped; gaps="count": they count as mismatches."""
    cols = [(x, y) for x, y in zip(a, b) if not (x == "-" and y == "-")]
    if gaps == "ignore":
        cols = [(x, y) for x, y in cols if x != "-" and y != "-"]
    return 100 * sum(x == y for x, y in cols) / len(cols)


seqs = list(ALIGNMENT.values())
h, regions = variable_regions(seqs)
print("".join("*" if x == 0 else ("." if x < 1 else ":") for x in h))
print(regions)
a, c = ALIGNMENT["taxon_A"], ALIGNMENT["taxon_C"]
print(round(identity(a, c), 1), round(identity(a, c, gaps="count"), 1))
```

```text
************.:*:*:*.*:************.*...*....*..*
[(10, 23), (33, 48)]
89.1 85.4
```

The `*` columns (zero entropy) are where a universal primer could sit; the two detected regions are the toy's "variable regions". The same two sequences are 89.1 % or 85.4 % identical depending only on how gaps are counted: tools must state the convention.

## Worked example

> [!example] Clustering toy amplicons at 97 % and at 100 %
> Five invented amplicons of 120 nt, with read counts, derived from two "organisms" (`r1` and `r4`) by a few substitutions. Greedy clustering sorts by abundance and joins each read to the first centroid within the threshold ([[Hamming Distance]] on equal-length sequences).
>
> | Read | Counts | Identity to `r1` |
> |---|---:|---:|
> | r1 | 500 | 100.00 % |
> | r2 | 40 | 99.17 % |
> | r3 | 25 | 97.50 % |
> | r4 | 300 | 93.33 % |
> | r5 | 12 | 92.50 % |
>
> At **97 %**: `{r1: [r1, r2, r3], r4: [r4, r5]}`, two OTUs, which matches the two organisms but also swallows `r3`, a genuine 3-substitution variant.
> At **100 %** (exact sequences, the ASV logic): five units, one per distinct sequence, including `r2` and `r5`, which could be PCR or sequencing errors rather than biology.
> Neither output is "the truth": the first trades resolution for robustness to error, the second needs an error model to tell variants from artefacts.[^johnson] Reporting which one was used is part of reporting the result.

## Common misconceptions

> [!warning] "16S sequencing tells you which species are present"
> It tells you which reference sequences are closest. Below the species threshold the gene often cannot separate close relatives, and a short sub-region is weaker still: in silico, 56 % of V4 amplicons failed to match their own source confidently at species level.[^johnson] Report genus-level results unless the data justify more.

> [!warning] "Read counts are cell counts"
> They are counts of gene copies that amplified. Genomes differ in *rrn* copy number, primers have mismatches, and PCR amplifies unevenly, so a 16S profile is a relative, biased composition ([[Microbial Ecology]]).[^johnson]

> [!warning] "The universal primers are universal"
> They are consensus sequences over the conserved regions, and lineages with mismatched primer sites are under-amplified or missed entirely, which is one reason surveys of the same sample with different primers disagree.[^johnson]

> [!warning] "A 16S tree is the tree of the organisms"
> One gene gives one gene tree. Genome-scale phylogenies use many concatenated markers, and they revise the picture: the Hug tree used 16 ribosomal proteins across 3,083 genomes, over a third of them from uncultivated organisms.[^hug]

## Exercises

> [!question] Exercise 1 (L2)
> Why can a single primer pair amplify the 16S gene of an organism nobody has ever cultured, while the resulting sequence still identifies it? Which property of the gene does each half of that sentence use?

> [!success]- Solution
> Amplification uses the **conserved** regions: the primer sites are nearly invariant across Bacteria and Archaea, so they exist in a genome whose sequence is unknown.[^johnson] Identification uses the **variable** regions in between, which differ between taxa.[^woese] A marker without conserved regions could not be amplified blindly; one without variable regions would amplify but say nothing.

> [!question] Exercise 2 (L2)
> Two 16S sequences are 99.2 % identical, two others 97.4 %. What can you say about each pair at species level, and what cannot you say?

> [!success]- Solution
> The second pair is below 98.65 %, so they are very likely different species.[^kim] The first pair is above the threshold: the test does not separate them, which is not evidence that they are the same species, only that 16S cannot tell. Deciding requires genome comparison ([[Microbial Taxonomy]]).

> [!question] Exercise 3 (L2, computational)
> A sample yields 7,000 reads assigned to taxon X and 3,000 to taxon Y (invented). X has 7 copies of the *rrn* operon per genome, Y has 1. Give the raw relative abundance of X and the copy-number-corrected one.

> [!success]- Solution
> ```python
> reads_x, copies_x, reads_y, copies_y = 7000, 7, 3000, 1
> cx, cy = reads_x / copies_x, reads_y / copies_y
> print(round(reads_x / (reads_x + reads_y), 2), round(cx / (cx + cy), 2))
> ```
> Output: `0.7 0.25`. Raw reads make X dominant (70 %); corrected for copy number, X is the minority (25 %). Copy-number correction needs the copy number of the taxon, which is known only for organisms with sequenced genomes, so the correction is itself uncertain.[^johnson]

> [!question] Exercise 4 (L3, Python)
> Degenerate primers are written in the [[IUPAC Nucleotide Code]]. Write `primer_sites(primer, seq, max_mismatch)` returning the 0-based positions where a degenerate primer matches, and run it on the invented primer `GTGYCAGCMG` against the invented target `TTGTGCCAGCAGCCAAGTGTCAGCCGCTTGTGACAGCAGA`, with 0 and with 1 allowed mismatch.

> [!success]- Solution
> ```python
> IUPAC = {"A": "A", "C": "C", "G": "G", "T": "T", "R": "AG", "Y": "CT", "S": "CG",
>          "W": "AT", "K": "GT", "M": "AC", "B": "CGT", "D": "AGT", "H": "ACT",
>          "V": "ACG", "N": "ACGT"}
>
>
> def primer_sites(primer: str, seq: str, max_mismatch: int = 0):
>     """0-based positions where primer (IUPAC) matches seq with at most max_mismatch mismatches."""
>     hits = []
>     for i in range(len(seq) - len(primer) + 1):
>         window = seq[i:i + len(primer)]
>         mm = sum(b not in IUPAC[p] for p, b in zip(primer, window))
>         if mm <= max_mismatch:
>             hits.append((i, window, mm))
>     return hits
>
>
> primer, target = "GTGYCAGCMG", "TTGTGCCAGCAGCCAAGTGTCAGCCGCTTGTGACAGCAGA"
> print(primer_sites(primer, target), primer_sites(primer, target, 1))
> ```
> Output: `[(2, 'GTGCCAGCAG', 0), (16, 'GTGTCAGCCG', 0)]` then the same two plus `(29, 'GTGACAGCAG', 1)`. The degenerate positions `Y` and `M` let one oligonucleotide match two lineages exactly; the third site needs a mismatch, and such a lineage amplifies less efficiently or not at all, the mechanism behind primer bias.[^johnson]

> [!question] Exercise 5 (L3, Python)
> Four invented species share a 60-nt "gene" made of three 20-nt regions R1, R2, R3. Count how many of the 6 species pairs each region distinguishes, and compare with the full gene. What does the result say about choosing a sub-region?

> [!success]- Solution
> ```python
> from itertools import combinations
>
> FULL = {  # invented: four species, three 20-nt regions each
>     "sp1": "AACCGGTTAACCGGTTAACC" "GATTACAGATTACAGATTAC" "TTGGCCAATTGGCCAATTGG",
>     "sp2": "AACCGGTTAACCGGTTAACC" "GATTACAGATTACAGATTAC" "TTGGCCAATTGGCCAATTGA",
>     "sp3": "AACCGGTTAACCGGTTAACC" "GATTACAGATCACAGATTAC" "TTGGCCAATTGGCCAATTGG",
>     "sp4": "AACCGGTTAACCGGTAAACC" "GATTACAGATCACAGATTAC" "TTGGCCAATTGGCCAATTGG",
> }
> REGIONS = {"R1": (0, 20), "R2": (20, 40), "R3": (40, 60), "full": (0, 60)}
> pairs = list(combinations(FULL, 2))
> for r, (s, e) in REGIONS.items():
>     resolved = sum(FULL[x][s:e] != FULL[y][s:e] for x, y in pairs)
>     print(r, f"{resolved}/{len(pairs)} pairs resolved")
> ```
> Output: `R1 3/6`, `R2 4/6`, `R3 3/6`, `full 6/6`. Every sub-region loses pairs, and which pairs are lost differs between regions: sp1 and sp2 are identical outside R3, sp1 and sp3 outside R2. Only the whole gene separates all four, the same ordering found in real data, where short sub-regions classify worse than the full-length gene.[^johnson]

> [!question] Exercise 6 (L3)
> A survey reports "*Escherichia coli* at 4 % relative abundance" from V4 reads of a gut sample. Give three distinct reasons this statement is stronger than the data support, each naming the step that introduces the problem.

> [!success]- Solution
> 1. **Resolution.** V4 often cannot separate species, let alone strains, within *Enterobacteriaceae*; the honest label is a genus or family.[^johnson] 2. **Quantification.** The 4 % is a fraction of amplicon reads, affected by *rrn* copy number and primer bias, not a fraction of cells.[^johnson] 3. **Compositionality.** Relative abundances are constrained to sum to 1, so a change in one taxon changes all the others; the figure cannot be read as an absolute amount without a separate measurement ([[Microbial Ecology]]). A fourth, if the claim is clinical: pathogenic and commensal *E. coli* differ by accessory genes the 16S gene does not carry ([[Pathogen]]).

## Mastery checklist

- [ ] 1 Recognized: I can say what the 16S rRNA gene is and why it is used as a marker.
- [ ] 2 Understood: I can explain the division into conserved and variable regions and how an amplicon survey uses each.
- [ ] 3 Practiced: I can measure column conservation in an alignment, compute identity under an explicit gap convention and cluster toy amplicons at a threshold.
- [ ] 4 Applied: I processed a real 16S dataset into a taxonomic profile and reported its resolution and biases honestly.
- [ ] 5 Explained: I can teach why 16S resolution has a ceiling, what copy-number and primer bias do to abundances, and when to move from 16S to genomes ([[Microbial Taxonomy]], [[Metagenomics]]).

## References

[^woese]: [[Woese 1977 - Phylogenetic Structure of the Prokaryotic Domain]], *PNAS* 74:5088-5090 (small-subunit rRNA as a universal marker; three primary lines of descent).
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of the ribosome (bacterial 30S subunit with 16S rRNA of about 1,540 nt; eukaryotic 40S with 18S rRNA of about 1,900 nt).
[^johnson]: [[Johnson 2019 - Evaluation of 16S rRNA Gene Sequencing for Species and Strain-Level Microbiome Analysis]], *Nature Communications* 10:5029 (gene of about 1,500 bp with nine hypervariable regions and conserved universal-primer sites; short-read sub-regions such as V4, V3-V4 and V1-V2; 56 % of V4 amplicons unresolved at species level in silico; intragenomic copy variants common in human gut taxa).
[^kim]: [[Kim 2014 - Towards a Taxonomic Coherence Between Average Nucleotide Identity and 16S rRNA Gene Sequence Similarity]], *IJSEM* 64:346-351 (98.65 % 16S identity as species threshold, matching 95-96 % ANI).
[^lloyd]: [[Lloyd 2018 - Phylogenetically Novel Uncultured Microbial Cells Dominate Earth Microbiomes]], *mSystems* 3(5):e00055-18 (about 81 % of microbial cells in genera without cultured representatives).
[^hug]: [[Hug 2016 - A New View of the Tree of Life]], *Nature Microbiology* 1:16048 (tree from 16 concatenated ribosomal proteins across 3,083 genomes).
