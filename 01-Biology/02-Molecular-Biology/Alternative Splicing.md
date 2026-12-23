---
aliases:
  - AS
  - Splice Variant
  - Transcript Isoform
  - Isoform
  - Épissage alternatif
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[RNA Processing]]"
  - "[[Gene]]"
  - "[[Messenger RNA]]"
  - "[[Transcription]]"
related:
  - "[[Gene Regulation]]"
  - "[[Promoter]]"
  - "[[Gene Annotation]]"
  - "[[Spliced Read Alignment]]"
  - "[[Transcript Quantification]]"
  - "[[Pseudoalignment]]"
  - "[[Count Normalization]]"
  - "[[Differential Splicing Analysis]]"
  - "[[Expectation-Maximization Algorithm]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Nonsense-Mediated Decay]]"
  - "[[Frameshift Mutation]]"
  - "[[Variant Annotation]]"
projects:
  - "[[09-genome-browser]]"
sources:
  - "[[Biology 2e (OpenStax)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Wang 2008 - Alternative Isoform Regulation in Human Tissue Transcriptomes]]"
  - "[[Carninci 2006 - Genome-Wide Analysis of Mammalian Promoter Architecture and Evolution]]"
  - "[[Gerstein 2007 - What Is a Gene, Post-ENCODE]]"
  - "[[Wang 2009 - RNA-Seq - A Revolutionary Tool for Transcriptomics]]"
  - "[[Li 2011 - RSEM - Accurate Transcript Quantification from RNA-Seq Data]]"
  - "[[Ensembl]]"
---

# Alternative Splicing

> [!abstract]
> Alternative splicing lets one gene make several different mRNAs by joining its exons in different combinations, so a gene is really a family of transcripts; that is why "how much is this gene expressed?" often has to become "how much of each transcript?".

## Definition

**Alternative splicing** is the production of different mature mRNAs from the same pre-mRNA by the use of different combinations of splice sites, so that one gene yields several **transcript isoforms**, which may encode different proteins.[^alberts][^os16] Together with alternative transcription start sites and alternative cleavage and polyadenylation sites, it makes the transcript, rather than the gene, the unit of expression.[^carninci][^wang08]

## Why it matters

- **It is the rule, not the exception.** Reads mapped to exon-exon junctions in 15 human tissues and cell lines showed that 92-94 % of human genes undergo alternative splicing, about 86 % with a minor isoform at a frequency of 15 % or more.[^wang08]
- **Annotation is transcript-based.** Genome resources model a gene as a set of transcripts, each with its own exons and coding sequence ([[Ensembl]], [[Gene Annotation]], [[GFF Format]]);[^ensembl] a variant can be exonic in one isoform and intronic in another ([[Variant Annotation]]).
- **What is a gene?** Gerstein and colleagues proposed defining a gene as the union of genomic sequences encoding a coherent set of potentially overlapping functional products: isoforms are why such a definition is needed.[^gerstein]
- **Quantification is ambiguous.** Many reads are compatible with several isoforms; methods must share them out with a statistical model (Advanced).[^rsem] RNA-seq was adopted partly because it measures isoform levels more precisely than earlier methods.[^wang09]

## Core (L2)

### Patterns

![[alternative-splicing-event-types.svg]]

- **Exon skipping** (cassette exon): an exon is included in one isoform and skipped in another.
- **Alternative 5' or 3' splice site**: two competing sites at one end of an intron lengthen or shorten the adjacent exon.
- **Mutually exclusive exons**: one of two exons is included, never both.
- **Intron retention**: an intron is kept in the mature RNA.

(Patterns after [^alberts].) Two related mechanisms change the transcript **ends**: alternative promoters, common in mammalian genes and often giving alternative protein N-termini,[^carninci] and alternative cleavage and polyadenylation sites, which change the 3' UTR or the last exon.[^wang08] Isoforms of one gene can combine several events.

### How the choice is regulated

Splicing choices are controlled by RNA-binding proteins that act near the competing sites. In **negative control**, a repressor bound to the pre-mRNA blocks access of the splicing machinery to a site; in **positive control**, an activator helps the machinery use a site it would otherwise ignore. Because these regulators differ between cell types, so do the isoforms.[^alberts]

- **Sex determination in *Drosophila*** is a cascade of regulated splicing: a protein made only in females changes the splicing of the next gene's pre-mRNA, whose product changes the splicing of the next one ([[Gene Regulation#From chromatin to protein degradation]]).[^alberts]
- **Tissues differ more than people do.** Most alternative splicing and alternative polyadenylation events vary between tissues, while variation between individuals is about two- to threefold smaller.[^wang08]

### Consequences for the product

- **Protein domains.** Included or skipped exons add or remove protein segments. In B cells, a change in RNA processing switches antibody production from a membrane-bound form to a secreted form, which lacks the membrane-anchoring segment.[^alberts]
- **Reading frame.** An exon whose length is not a multiple of 3 shifts the frame of everything downstream when it is skipped ([[Frameshift Mutation]], [[Transcription#Advanced (L3)]]); the new frame often meets a premature stop, which can trigger [[Nonsense-Mediated Decay]].
- **UTRs.** Isoforms that differ only in their UTRs make the same protein but can differ in stability, localization or translation ([[Messenger RNA#Advanced (L3)]]).
- **Counting.** One gene, many transcripts: gene, transcript and protein counts are different numbers, and the number of possible combinations grows multiplicatively with the number of alternative events (Mathematical representation).

## Advanced (L3)

### Annotation

- A gene in an annotation release is a set of transcript models, each supported by its own evidence; releases add and remove transcripts, so the release must be recorded with every analysis.[^ensembl]
- **Gene-level summaries hide isoform changes.** Counting all reads of a gene treats it as one molecule. If expression switches from a long to a short isoform, the read count and the number of molecules can move in different directions, because reads are proportional to molecules times length (Exercise 5).
- **Which isoform for a variant?** Consequence predictions differ between isoforms; a report must state which transcript was used.

### Quantification

- **Ambiguous reads.** A read inside an exon shared by several isoforms is compatible with all of them. RSEM models RNA-seq reads with a generative model and estimates isoform abundances with the expectation-maximization (EM) algorithm, keeping reads that map to several genes or isoforms instead of discarding them; gene-level estimates are sums over isoforms.[^rsem]
- **Unique reads alone mislead.** The number of reads unique to an isoform depends on its abundance **and** on the size of its unique region (an exon versus a single junction), so ratios of unique reads are biased (Computational representation).
- **Lengths.** Longer transcripts produce more fragments per molecule; molecule fractions are recovered by dividing by effective length ([[Count Normalization]]).
- **Event level.** For a single cassette exon, the inclusion level $\psi$ (percent spliced in) is estimated from junction reads (Mathematical representation), the quantity compared between conditions in [[Differential Splicing Analysis]].

These ideas are developed as algorithms in [[Spliced Read Alignment]], [[Pseudoalignment]] and [[Transcript Quantification]].

## Mathematical representation

**Combinations.** If a gene has $k$ independent cassette exons and one group of $m$ mutually exclusive exons, the number of possible isoforms is $2^k \cdot m$; with several independent groups of sizes $m_1, m_2, \dots$, it is $\prod_j m_j$ (a cassette exon is a group of size 2: in or out). Annotations list far fewer, because not all combinations are made.

**Isoform likelihood.** Let $T$ be the transcripts of a gene, $\tilde\ell_t$ the effective length of $t$ (the number of possible read start positions), and $\alpha_t$ the fraction of reads coming from $t$, with $\sum_t \alpha_t = 1$. Read $r$ is compatible with the set $C_r \subseteq T$. If a read from $t$ starts uniformly among its $\tilde\ell_t$ positions,
$$\mathcal{L}(\alpha) = \prod_{r} \sum_{t \in C_r} \frac{\alpha_t}{\tilde\ell_t}.$$

> [!tip] In plain words
> For each read, add up (Σ) the chances of getting it from every transcript that could have produced it. Then multiply over all reads (Π). The best mix $\alpha$ is the one that makes this product largest.

**EM algorithm** ([[Expectation-Maximization Algorithm]]). Alternate:
$$\text{E-step: } z_{rt} = \frac{\alpha_t/\tilde\ell_t}{\sum_{u \in C_r} \alpha_u/\tilde\ell_u} \ (t \in C_r), \qquad \text{M-step: } \alpha_t \leftarrow \frac{1}{N} \sum_r z_{rt},$$
where $N$ is the number of reads; reads with the same $C_r$ can be grouped and counted once. The molecule fraction of $t$ is
$$\tau_t = \frac{\alpha_t/\tilde\ell_t}{\sum_u \alpha_u/\tilde\ell_u}, \qquad \mathrm{TPM}_t = 10^6\,\tau_t.$$

> [!tip] In plain words
> Two steps take turns. First, split each ambiguous read between its possible transcripts, in proportion to the current estimates. Then set each transcript's share to the average of what it received. Repeat until the numbers stop moving: the fit never gets worse on the way.
>
> For the same number of molecules, a long transcript yields more reads than a short one. Dividing by the length removes this advantage; dividing by the total turns the results into shares. TPM is the same share, counted per million molecules.

**Inclusion level.** For a cassette exon with $I$ reads on its two inclusion junctions and $S$ reads on the single skipping junction,
$$\hat\psi = \frac{I/2}{I/2 + S},$$
the factor 2 correcting for inclusion being observable at two junctions, skipping at one.

> [!tip] In plain words
> The estimated share of transcripts that keep the exon: half of the inclusion reads, divided by that half plus the skipping reads. With $I = 60$ and $S = 10$, that is 30 out of 40, or 75 %.

## Computational representation

Reads grouped by compatibility class, the EM above, and the comparison with a "unique reads only" estimate:

```python
def em_isoforms(classes: dict[frozenset, int], length: dict[str, float], n_iter: int = 200) -> dict[str, float]:
    """EM estimate of read fractions alpha_t from reads grouped by compatible transcript sets."""
    tx = sorted(length)
    alpha = {t: 1 / len(tx) for t in tx}
    n = sum(classes.values())
    for _ in range(n_iter):
        expected = {t: 0.0 for t in tx}
        for compat, count in classes.items():              # E-step: share each class
            w = {t: alpha[t] / length[t] for t in compat}
            total = sum(w.values())
            for t in compat:
                expected[t] += count * w[t] / total
        alpha = {t: expected[t] / n for t in tx}           # M-step
    return alpha


def tpm(alpha: dict[str, float], length: dict[str, float]) -> dict[str, float]:
    """Molecule fractions (x 1e6): read fractions divided by length, renormalized."""
    rate = {t: alpha[t] / length[t] for t in alpha}
    s = sum(rate.values())
    return {t: round(1e6 * r / s) for t, r in rate.items()}


# invented toy gene: exons E1 (200 nt), E2 (100 nt), E3 (300 nt); 50-nt reads
# effective length = number of possible read starts = transcript length - 50 + 1
length = {"T1_incl": 600 - 49, "T2_skip": 500 - 49}  # E1+E2+E3 and E1+E3
classes = {frozenset({"T1_incl"}): 60,               # reads touching E2
           frozenset({"T2_skip"}): 20,               # reads across the E1-E3 junction
           frozenset({"T1_incl", "T2_skip"}): 320}   # reads inside E1 or E3
alpha = em_isoforms(classes, length)
print({t: round(a, 3) for t, a in alpha.items()}, tpm(alpha, length))

naive = 60 / (60 + 20)
print("unique-read share of T1:", naive)


def psi(inclusion_junction_reads: int, skipping_junction_reads: int) -> float:
    """Inclusion level of a cassette exon: two inclusion junctions, one skipping junction."""
    inc = inclusion_junction_reads / 2
    return inc / (inc + skipping_junction_reads)


print("psi:", round(psi(30, 10), 3))
```

```text
{'T1_incl': 0.55, 'T2_skip': 0.45} {'T1_incl': 500525, 'T2_skip': 499475}
unique-read share of T1: 0.75
psi: 0.6
```

The toy counts were invented to match equal numbers of molecules of the two isoforms. EM recovers it (TPM about 500,000 each), whereas unique reads suggest that T1 makes 75 % of the gene, because T1's unique region (exon E2 and its junctions) is much larger than T2's (one junction).

## Worked example

> [!example] One EM iteration by hand (same invented data)
> Start with $\alpha_{T1} = \alpha_{T2} = 0.5$; effective lengths 551 and 451.
> 1. **E-step for the shared class.** Weights $0.5/551$ and $0.5/451$; T1's share is $\dfrac{1/551}{1/551 + 1/451} = \dfrac{451}{1002} = 0.450$. Of the 320 shared reads, $144.0$ go to T1 and $176.0$ to T2.
> 2. **Unique classes** go entirely to their transcript: T1 gets $60 + 144.0 = 204.0$, T2 gets $20 + 176.0 = 196.0$.
> 3. **M-step.** $\alpha_{T1} = 204.0/400 = 0.510$, $\alpha_{T2} = 0.490$.
> 4. **Iterate.** The code converges to $\alpha_{T1} = 0.55$. Converting to molecules, $\tau_{T1} \propto 0.55/551$ and $\tau_{T2} \propto 0.45/451$, which are equal: same number of molecules, more reads from the longer isoform.

## Common misconceptions

> [!warning] "One gene, one protein"
> Most human genes produce several isoforms,[^wang08] and isoforms can differ in protein domains, as in membrane-bound versus secreted antibodies.[^alberts]

> [!warning] "Alternative splicing is a rare curiosity"
> 92-94 % of human genes undergo it.[^wang08] Assuming one transcript per gene is the exception that needs justification.

> [!warning] "Reads unique to an isoform measure its abundance"
> Their number also depends on the size of the unique region. In the toy data, unique reads say 75 % T1 while the molecules are 50/50 (Computational representation).

> [!warning] "Gene-level counts are safe when isoforms change"
> Read counts are proportional to molecules times length; a switch between isoforms of different lengths can leave the gene's read count unchanged while the number of molecules changes (Exercise 5).

## Exercises

> [!question] Exercise 1 (L2)
> Name the event: (a) isoform 1 has exons 1-2-3-4, isoform 2 has 1-2-4; (b) isoform 1 has exons 1-2a-3, isoform 2 has 1-2b-3, never both 2a and 2b; (c) the two isoforms differ only in the end of exon 2, which is 30 nt longer in isoform 1; (d) isoform 2 contains the sequence between exons 2 and 3.

> [!success]- Solution
> (a) exon skipping (cassette exon 3); (b) mutually exclusive exons; (c) alternative 5' splice site of intron 2 (the end of the exon upstream of the intron moves); (d) intron retention.[^alberts]

> [!question] Exercise 2 (L2)
> A cassette exon has 18 and 12 reads on its two inclusion junctions and 10 on the skipping junction. Estimate $\psi$. What would you get by forgetting the factor 2, and why is that wrong?

> [!success]- Solution
> $I = 30$, $\hat\psi = 15/(15 + 10) = 0.6$ (the `psi` function above). Without the factor 2, $30/40 = 0.75$: inclusion would be counted twice per molecule, once per junction, while skipping is counted once.

> [!question] Exercise 3 (L2)
> A gene has three independent cassette exons and three alternative first exons (one per promoter). How many isoforms are possible? With one more independent group of two mutually exclusive exons?

> [!success]- Solution
> $2^3 \times 3 = 24$, then $24 \times 2 = 48$. Annotations of real genes list far fewer, because exon choices are coordinated and not all combinations are made: possible is not observed.

> [!question] Exercise 4 (L3, Python)
> With `em_isoforms` and `tpm` above, re-run the toy example with 20, 5 and then 0 reads unique to T2 (other classes unchanged, 2,000 iterations). Explain why T2 is not estimated at zero even with no unique reads.

> [!success]- Solution
> ```python
> for t2_unique in (20, 5, 0):
>     cl = {frozenset({"T1_incl"}): 60, frozenset({"T2_skip"}): t2_unique,
>           frozenset({"T1_incl", "T2_skip"}): 320}
>     a = em_isoforms(cl, length, n_iter=2000)
>     print(t2_unique, {t: round(x, 3) for t, x in a.items()}, tpm(a, length))
> ```
> ```text
> 20 {'T1_incl': 0.55, 'T2_skip': 0.45} {'T1_incl': 500525, 'T2_skip': 499475}
> 5 {'T1_incl': 0.713, 'T2_skip': 0.287} {'T1_incl': 670462, 'T2_skip': 329538}
> 0 {'T1_incl': 0.87, 'T2_skip': 0.13} {'T1_incl': 845625, 'T2_skip': 154375}
> ```
> T1's 60 unique reads fix its read density per position; the shared region holds more reads than T1 alone would put there, and the model attributes the excess to T2. The estimate is driven by coverage, not by unique reads only, which is also why it is sensitive to uneven coverage in real data.

> [!question] Exercise 5 (L3, Python)
> A gene has a 3,000-nt and a 1,000-nt isoform. Invented read counts: condition 1, 900 (long) and 300 (short); condition 2, 300 and 900. Compare the gene's read count, the fraction of long-isoform molecules, and the number of molecules (reads / length) in each condition.

> [!success]- Solution
> ```python
> L = {"iso_long": 3000, "iso_short": 1000}
> c1 = {"iso_long": 900, "iso_short": 300}
> c2 = {"iso_long": 300, "iso_short": 900}
> for name, c in (("cond1", c1), ("cond2", c2)):
>     reads = sum(c.values())
>     molecules = {t: c[t] / L[t] for t in c}
>     frac_long = molecules["iso_long"] / sum(molecules.values())
>     print(name, reads, round(frac_long, 2), round(sum(molecules.values()), 2))
> ```
> ```text
> cond1 1200 0.5 0.6
> cond2 1200 0.1 1.0
> ```
> Same gene-level read count (1,200), but the long isoform falls from 50 % to 10 % of molecules and the number of molecules rises by two thirds. A gene-level test sees nothing; transcript-level quantification sees an isoform switch and a change in molecule number.

> [!question] Exercise 6 (L3)
> A variant lies 40 nt inside exon 5 of isoform A of a gene. Isoform B skips exon 5. The variant creates a stop codon in isoform A. What is its consequence for each isoform, and what would you check before calling it a loss-of-function variant?

> [!success]- Solution
> In A it is a nonsense variant; in B the position is intronic, so the protein made from B is unaffected. Check (1) which isoforms are expressed in the relevant tissue and at what level, since isoform use varies between tissues;[^wang08] (2) whether the stop in A is likely to trigger [[Nonsense-Mediated Decay]] (its position relative to the last exon junction); (3) whether B can provide the gene's function. A consequence annotated on a single "canonical" transcript can miss all of this.

## Mastery checklist

- [ ] 1 Recognized: I can define alternative splicing, isoform, and the basic event types.
- [ ] 2 Understood: I can explain positive and negative splicing control, tissue specificity, and the consequences of isoforms for proteins, UTRs and reading frames.
- [ ] 3 Practiced: I can compute $\psi$, count possible isoforms, and estimate isoform fractions with an EM in Python.
- [ ] 4 Applied: I quantified a public RNA-seq sample at transcript level, compared gene- and transcript-level results for a gene with an isoform switch, and viewed its junction reads in a genome browser ([[09-genome-browser]]).
- [ ] 5 Explained: I can teach why unique reads and gene-level counts mislead, what the EM does, and why variant consequences depend on the isoform.

## References

[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of post-transcriptional controls: patterns of alternative RNA splicing, negative and positive control of splicing, the *Drosophila* sex-determination cascade, and the switch from membrane-bound to secreted antibody by a change in RNA processing.
[^os16]: [[Biology 2e (OpenStax)]], ch. 16 "Gene Expression" (alternative RNA splicing as post-transcriptional control).
[^wang08]: [[Wang 2008 - Alternative Isoform Regulation in Human Tissue Transcriptomes]], *Nature* 456:470-476.
[^carninci]: [[Carninci 2006 - Genome-Wide Analysis of Mammalian Promoter Architecture and Evolution]], *Nature Genetics* 38:626-635.
[^gerstein]: [[Gerstein 2007 - What Is a Gene, Post-ENCODE]], *Genome Research* 17:669-681.
[^wang09]: [[Wang 2009 - RNA-Seq - A Revolutionary Tool for Transcriptomics]], *Nature Reviews Genetics* 10:57-63.
[^rsem]: [[Li 2011 - RSEM - Accurate Transcript Quantification from RNA-Seq Data]], *BMC Bioinformatics* 12:323.
[^ensembl]: [[Ensembl]], evidence-based gene and transcript models, versioned by release.
