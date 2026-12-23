---
aliases:
  - ncRNA
  - Noncoding RNA
  - Functional RNA
  - ARN non codant
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[RNA]]"
  - "[[Central Dogma]]"
  - "[[Transcription]]"
  - "[[Transfer RNA]]"
  - "[[Ribosome]]"
related:
  - "[[RNA Processing]]"
  - "[[MicroRNA]]"
  - "[[Gene Regulation]]"
  - "[[Epigenetics]]"
  - "[[RNA Secondary Structure]]"
  - "[[RNA Secondary Structure Prediction]]"
  - "[[Stochastic Context-Free Grammar]]"
  - "[[Open Reading Frame]]"
  - "[[Gene Annotation]]"
  - "[[Transcriptome]]"
  - "[[RNA Sequencing]]"
  - "[[Evolutionary Constraint]]"
projects: []
sources:
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Gerstein 2007 - What Is a Gene, Post-ENCODE]]"
  - "[[Nissen 2000 - The Structural Basis of Ribosome Activity in Peptide Bond Synthesis]]"
  - "[[Chan 2021 - tRNAscan-SE 2.0]]"
  - "[[Lee 1993 - The C. elegans Heterochronic Gene lin-4 Encodes Small RNAs]]"
  - "[[Derrien 2012 - The GENCODE v7 Catalog of Human Long Noncoding RNAs]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Gilbert 1986 - The RNA World]]"
---

# Non-Coding RNA

> [!abstract]
> A non-coding RNA is an RNA that does its job as RNA, without being translated into protein: building the ribosome, carrying amino acids, splicing other RNAs, guiding chemical modifications, silencing messages or organizing chromatin.

## Definition

A **non-coding RNA (ncRNA)** is a functional RNA molecule that is not translated into protein: the RNA itself is the gene's final product.[^alberts] Genomic definitions of the gene accordingly count RNA products as well as proteins.[^gerstein] The main classes are ribosomal RNA (rRNA), transfer RNA (tRNA), small nuclear RNA (snRNA), small nucleolar RNA (snoRNA), microRNA (miRNA) and long non-coding RNA (lncRNA).[^alberts][^lee][^derrien]

## Why it matters

- **Gene finding by structure, not by codons.** ncRNA genes have no reading frame and no codon statistics, so protein gene finders cannot see them. Families with a conserved structure are searched with covariance models, as tRNAscan-SE does for tRNAs ([[Stochastic Context-Free Grammar]], [[RNA Secondary Structure]]).[^chan]
- **Annotation from transcripts.** lncRNAs are annotated mainly from transcript evidence: GENCODE v7 listed 9,277 manually annotated human lncRNA genes producing 14,880 transcripts.[^derrien] RNA-seq gene tables mix coding and non-coding genes; filter by gene type knowingly ([[Gene Annotation]]).
- **Library choice decides what you see.** Poly(A) selection keeps polyadenylated RNAs only ([[Messenger RNA#Advanced (L3)]]); the alternative, rRNA depletion, is covered in [[RNA Sequencing]].
- **Low and tissue-specific.** lncRNAs are expressed at lower levels than protein-coding genes and in more tissue-specific patterns, and about a third seem to have arisen in the primate lineage:[^derrien] detection needs depth and the right tissue, and conservation filters miss young genes ([[Evolutionary Constraint]]).

## Core (L2)

### Three ways to work without being translated

An RNA can **pair** with another nucleic acid, **fold** into a structure that binds or catalyzes, or **scaffold** proteins into a complex ([[RNA#Deeper (L2)]]). Most ncRNAs combine these.

```mermaid
flowchart TD
    N["non-coding RNA"] --> T["translation"]
    N --> P["RNA processing"]
    N --> R["regulation"]
    T --> RR["rRNA: ribosome structure,<br/>peptidyl transferase center"]
    T --> TR["tRNA: adaptor between<br/>codon and amino acid"]
    P --> SN["snRNA: splice-site recognition<br/>in the spliceosome"]
    P --> SO["snoRNA: guides chemical<br/>modification of rRNA"]
    R --> MI["miRNA: pairs with mRNA 3' UTRs,<br/>represses expression"]
    R --> LN["lncRNA: e.g. XIST coats<br/>the inactive X"]
```

### The classes

| Class | Size | What it does | Mechanism |
|---|---|---|---|
| rRNA | long (several kb for the largest) | structural and catalytic core of the ribosome | folding, catalysis |
| tRNA | short ([[Transfer RNA]]) | carries amino acids, reads codons | folding, pairing (anticodon) |
| snRNA | small | recognizes splice sites in the spliceosome | pairing, scaffold for snRNPs |
| snoRNA | small | guides 2'-O-methylation and pseudouridylation of rRNA | pairing with the target site |
| miRNA | about 22 nt | represses target mRNAs | pairing with 3' UTRs |
| lncRNA | at least 200 nt (annotation filter) | diverse: chromatin regulation, scaffolding | pairing, scaffold |

(After [^alberts][^lee][^derrien]; sizes of rRNAs in [[Ribosome]].)

- **rRNA.** The ribosome is built around rRNA, and its catalytic site is RNA: in the structure of the large subunit, only rRNA residues contact the substrates of peptide-bond formation, with no protein within about 18 Å.[^nissen] Details in [[Ribosome]].
- **tRNA.** The adaptor of the genetic code ([[Transfer RNA]], [[Genetic Code]]).
- **snRNA.** U1, U2, U4, U5 and U6 snRNAs, packed with proteins into snRNPs, recognize the 5' splice site and the branch point by base pairing and form the catalytic core of the spliceosome ([[RNA Processing#Splicing]]).[^alberts]
- **snoRNA.** In the nucleolus, snoRNAs base-pair with rRNA precursors and position enzymes that add a methyl group to the 2'-OH of specific riboses or convert specific uridines to pseudouridine: a guide sequence selects the site.[^alberts]
- **miRNA.** The first one was found in the nematode *C. elegans*: the gene *lin-4*, required for developmental timing, encodes no protein but small RNAs of about 22 and 61 nucleotides complementary to a repeated element in the 3' UTR of *lin-14* mRNA, suggesting that it represses *lin-14* translation by antisense pairing.[^lee] Biogenesis and target rules are in [[MicroRNA]] (L3).
- **lncRNA.** The best-known example is XIST, an RNA made from the X chromosome that will be inactivated: it spreads over that chromosome and triggers its condensation into heterochromatin ([[Chromatin]]).[^alberts] As a class, GENCODE lncRNAs tend to have two exons and to stay in the nucleus and on chromatin.[^derrien]
- **Others.** The RNA subunit of RNase P is catalytic, and telomerase carries an RNA that serves as the template for telomere repeats.[^alberts] That RNA can both carry information and catalyze reactions is the basis of the RNA world hypothesis.[^gilbert]

## Advanced (L3)

- **Structure is conserved more than sequence.** A base pair can change from G-C to A-U in a related species without breaking the structure, if both sides change. Such compensatory changes are a signature of functional RNA structure, detected as covariation between alignment columns, for example by their mutual information.[^durbin] Covariance models combine this pairing information with sequence profiles; tRNAscan-SE uses them, trained on tRNAs from thousands of genomes, to find and classify tRNA genes.[^chan]
- **"Non-coding" is an annotation hypothesis.** Long transcripts contain open reading frames by chance (Exercise 4), so a lncRNA is defined by the absence of convincing protein-coding evidence, not by the absence of ORFs ([[Open Reading Frame]], [[Genetic Code#Mathematical representation]]).
- **Many products per locus.** Genome-wide transcription maps found many non-coding transcripts and transcription across much of the genome, which strained the classical gene concept and motivated a product-based definition.[^gerstein] Being catalogued as a transcript is not the same as having a demonstrated function, which is why ncRNA annotations carry evidence levels.
- **Regulatory ncRNAs act by pairing.** Small regulatory RNAs read their targets by complementarity, so target search is a string problem with short words and many chance matches (Exercise 6, [[MicroRNA]]).

## Mathematical representation

**Covariation.** For alignment columns $i$ and $j$ over sequences, let $f_i(x)$ be the frequency of base $x$ in column $i$ and $f_{ij}(x, y)$ the frequency of the pair $(x, y)$. The mutual information
$$M_{ij} = \sum_{x, y} f_{ij}(x, y) \log_2 \frac{f_{ij}(x, y)}{f_i(x)\, f_j(y)}$$
is 0 when the columns vary independently and at most 2 bits for four bases. A conserved column has zero entropy and gives $M_{ij} = 0$ even if it is paired: covariation needs variation.[^durbin]

> [!tip] In plain words
> For each pair of letters, compare how often they appear together with what chance would give. Take the logarithm of that ratio, weight it by the pair's frequency, and add up. The total is large when knowing one column helps predict the other.

**Chance ORFs.** In a random sequence with uniform bases, a codon is ATG with probability $1/64$ and a stop with probability $3/64$. The expected number of ATG-initiated ORFs of at least $k$ codons on one strand of a transcript of length $L$ is approximately
$$E_k \approx L \cdot \frac{1}{64} \cdot \left(\frac{61}{64}\right)^{k-1},$$
ignoring edges and nested ATGs in the same frame.

> [!tip] In plain words
> Start from about $L$ possible starting points. Keep the 1 in 64 that are ATG, then the share whose next $k - 1$ codons contain no stop. Multiplying the three gives the number expected by luck alone.

**Chance seed matches.** A specific 7-nt word occurs at a given position with probability $4^{-7} = 1/16{,}384$, so a 3' UTR of length $U$ contains on average $U/16{,}384$ chance matches.

## Computational representation

Mutual information on an invented alignment of a hairpin with a 4-bp stem (positions 1-4 pair with 16-13) and an identical loop:

```python
import math
from collections import Counter
from itertools import combinations


def mutual_information(col_i: str, col_j: str) -> float:
    """MI (bits) between two alignment columns: sum f(x,y) log2 f(x,y) / (f(x) f(y))."""
    n = len(col_i)
    fi, fj, fij = Counter(col_i), Counter(col_j), Counter(zip(col_i, col_j))
    return sum(c / n * math.log2((c / n) / (fi[x] / n * fj[y] / n)) for (x, y), c in fij.items())


PAIR = str.maketrans("ACGU", "UGCA")
left = ["GCUA", "CCUG", "GAUC", "UCUA", "GGUC", "ACUG"]       # invented 5' halves of a 4-bp stem
loop = "UUCGAAAG"                                               # invented, identical in all species
aln = [s + loop + s.translate(PAIR)[::-1] for s in left]         # 3' half pairs with the 5' half
cols = ["".join(s[k] for s in aln) for k in range(len(aln[0]))]
print(aln[0], aln[1], len(aln[0]))
scores = sorted(((round(mutual_information(cols[i], cols[j]), 2), i + 1, j + 1)
                 for i, j in combinations(range(len(cols)), 2)), reverse=True)
print(scores[:7])
print("pair 3-14:", round(mutual_information(cols[2], cols[13]), 2), "| loop pair 5-6:", round(mutual_information(cols[4], cols[5]), 2))
```

```text
GCUAUUCGAAAGUAGC CCUGUUCGAAAGCAGG 16
[(1.79, 1, 16), (1.58, 4, 13), (1.25, 2, 15), (1.13, 13, 16), (1.13, 4, 16), (1.13, 1, 13), (1.13, 1, 4)]
pair 3-14: 0.0 | loop pair 5-6: 0.0
```

The three varying base pairs (1-16, 4-13, 2-15) rank first. Pair 3-14 is real but invisible (column 3 is always U), and pairs such as 1-4 score 1.13 by chance in only six sequences. Real methods use many sequences, correct for such background and require the pairs to form a consistent nested structure ([[RNA Secondary Structure Prediction]]).

## Worked example

> [!example] Mutual information of a compensatory pair, by hand (invented alignment)
> Column 1 reads G, C, G, U, G, A over the six sequences, and column 16 reads C, G, C, A, C, U: every pair is Watson-Crick (G-C, C-G, G-C, U-A, G-C, A-U).
> 1. **Frequencies.** Column 1: G 3/6, C 1/6, U 1/6, A 1/6. Column 16 is fully determined by column 1, so each observed pair has the frequency of its column-1 base.
> 2. **MI equals the entropy of column 1.** When $j$ is a function of $i$, $f_{ij}(x, y) = f_i(x)$ and $f_j(y) = f_i(x)$ for the observed pairs, so $M_{ij} = -\sum_x f_i(x) \log_2 f_i(x) = 0.5 \times 1 + 3 \times \tfrac{1}{6} \log_2 6 = 0.5 + 1.29 = 1.79$ bits.
> 3. **Interpretation.** Each species changed the base, yet the pair was kept: the sequence is not conserved but the structure is. A sequence-only alignment score would see column 1 as poorly conserved.

## Common misconceptions

> [!warning] "Non-coding means non-functional"
> rRNA, tRNA and snRNA are indispensable for translation and splicing,[^alberts][^nissen] and the first miRNA was found through a developmental defect.[^lee] What is true is that a catalogued transcript is not yet a demonstrated function.

> [!warning] "A non-coding RNA has no open reading frame"
> Long transcripts contain ORFs by chance (Exercise 4). "Non-coding" means no convincing evidence of a translated protein.

> [!warning] "Functional RNAs are small"
> rRNAs reach several kilobases ([[Ribosome]]), and lncRNAs are at least 200 nt by the definition used in annotation.[^derrien]

> [!warning] "ncRNA genes are found like protein genes"
> Without codons, gene finders rely on conserved structure (covariance models) and on transcript evidence.[^chan][^derrien]

## Exercises

> [!question] Exercise 1 (L2)
> Match each RNA to its function and dominant mechanism: (a) U1 snRNA; (b) 23S/28S rRNA; (c) a snoRNA; (d) lin-4; (e) XIST; (f) telomerase RNA.

> [!success]- Solution
> (a) Recognizes the 5' splice site, pairing. (b) Peptidyl transferase center of the ribosome, folding and catalysis.[^nissen] (c) Guides 2'-O-methylation or pseudouridylation of rRNA, pairing. (d) Represses *lin-14*, pairing with its 3' UTR.[^lee] (e) Inactivates one X chromosome by coating it, scaffold on chromatin. (f) Template for telomere repeats, pairing.[^alberts]

> [!question] Exercise 2 (L2)
> In the lin-4 study, which part of the *lin-14* mRNA is complementary to the lin-4 RNAs, and why does that location fit a regulator of translation rather than of transcription?

> [!success]- Solution
> A repeated element in the 3' UTR of *lin-14* mRNA.[^lee] The 3' UTR exists only in the mRNA, after transcription, and is a regulatory region for stability and translation ([[Messenger RNA#Deeper (L2)]]); a regulator of transcription would act on DNA, typically at the promoter or enhancers.

> [!question] Exercise 3 (L2)
> Using the GENCODE v7 description of lncRNAs, list two reasons why an RNA-seq experiment on one tissue may miss many lncRNA genes, and one reason why requiring conservation in mouse would remove many of them.

> [!success]- Solution
> They are expressed at lower levels than protein-coding genes (more depth needed) and more tissue-specifically (they may not be expressed in the sampled tissue).[^derrien] About a third seem to have arisen in the primate lineage, so they have no mouse counterpart.[^derrien]

> [!question] Exercise 4 (L3, Python)
> With the chance-ORF formula, compute the expected number of ATG-initiated ORFs of at least 100 codons on one strand of a 2,000-nt random transcript, of at least 30 codons on the same transcript, and of at least 100 codons on a 500-nt one.

> [!success]- Solution
> ```python
> q_stop, p_atg = 3 / 64, 1 / 64
> for L, k in ((2000, 100), (2000, 30), (500, 100)):
>     expected = L * p_atg * (1 - q_stop) ** (k - 1)
>     print(L, k, round(expected, 2))
> ```
> ```text
> 2000 100 0.27
> 2000 30 7.77
> 500 100 0.07
> ```
> A 2-kb lncRNA contains about 8 chance ORFs of 30 codons or more, and has a substantial chance (expected 0.27) of a 100-codon ORF. ORF length alone cannot decide coding status; conservation of the reading frame or ribosome profiling evidence is needed ([[Ribosome#Advanced (L3)]]).

> [!question] Exercise 5 (L3, Python)
> In the Computational representation, explain the three kinds of results: the top three pairs, the 1.13-bit pairs such as 1-4, and the 0 for pair 3-14. How would you make the analysis more reliable?

> [!success]- Solution
> The top three are the stem pairs whose bases vary with compensatory changes. Pairs like 1-4 are not paired, but with only six sequences two variable columns can co-vary by chance (in the invented data, columns 1 and 4 happen to vary together). Pair 3-14 is a real pair whose column is conserved: MI cannot detect it. More sequences, a correction for chance covariation, and the requirement that selected pairs form a nested structure (each position in at most one pair, no crossings) make the signal reliable.[^durbin]

> [!question] Exercise 6 (L3, Python)
> A miRNA's 7-nt seed must match its target perfectly. How many chance matches are expected in a 1,000-nt and in a 2,000-nt 3' UTR? Across 20,000 UTRs of 1,000 nt, how many chance targets would one miRNA have?

> [!success]- Solution
> ```python
> p7 = 1 / 4 ** 7
> for utr in (1000, 2000):
>     print(utr, round(utr * p7, 3), 4 ** 7)
> ```
> ```text
> 1000 0.061 16384
> 2000 0.122 16384
> ```
> About 0.06 and 0.12 per UTR, so about $20{,}000 \times 0.061 \approx 1{,}200$ chance targets genome-wide for one miRNA. Seed matching alone over-predicts; target prediction adds conservation and context ([[MicroRNA]]).

## Mastery checklist

- [ ] 1 Recognized: I can name rRNA, tRNA, snRNA, snoRNA, miRNA and lncRNA and give one function for each.
- [ ] 2 Understood: I can explain how ncRNAs work by pairing, folding and scaffolding, with lin-4, snRNAs, snoRNAs and XIST as examples.
- [ ] 3 Practiced: I can compute covariation (mutual information) on an alignment and chance ORF and seed-match expectations in Python.
- [ ] 4 Applied: I ran a structure-based ncRNA search (for example tRNAscan-SE) on a genome and inspected the gene types in a real annotation and RNA-seq table.
- [ ] 5 Explained: I can teach why ncRNA genes need structure-based detection, why "non-coding" is a hypothesis, and how library preparation shapes which ncRNAs are seen.

## References

[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of RNAs that are final products: rRNA and its processing in the nucleolus, snoRNA-guided modification of rRNA, snRNAs and snRNPs in splicing, ribozymes (RNase P), telomerase RNA, and XIST RNA in X-chromosome inactivation.
[^gerstein]: [[Gerstein 2007 - What Is a Gene, Post-ENCODE]], *Genome Research* 17:669-681.
[^nissen]: [[Nissen 2000 - The Structural Basis of Ribosome Activity in Peptide Bond Synthesis]], *Science* 289:920-930.
[^chan]: [[Chan 2021 - tRNAscan-SE 2.0]], *Nucleic Acids Research* 49:9077-9096.
[^lee]: [[Lee 1993 - The C. elegans Heterochronic Gene lin-4 Encodes Small RNAs]], *Cell* 75:843-854.
[^derrien]: [[Derrien 2012 - The GENCODE v7 Catalog of Human Long Noncoding RNAs]], *Genome Research* 22:1775-1789.
[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 10 "RNA structure analysis" (comparative analysis: covariation and mutual information, covariance models).
[^gilbert]: [[Gilbert 1986 - The RNA World]], *Nature* 319:618.
