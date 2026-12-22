---
aliases:
  - Count Table
  - Gene Count Matrix
  - Read Count Matrix
  - Read Summarization
  - Matrice de comptage
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Spliced Read Alignment]]"
  - "[[SAM Format]]"
  - "[[GFF Format]]"
  - "[[Gene]]"
  - "[[RNA Sequencing]]"
related:
  - "[[Count Normalization]]"
  - "[[Log Fold Change]]"
  - "[[Transcript Quantification]]"
  - "[[Pseudoalignment]]"
  - "[[Differential Expression Analysis]]"
  - "[[Genomic Interval Arithmetic]]"
  - "[[Mapping Quality]]"
  - "[[Paired-End Read]]"
  - "[[Duplicate Read]]"
  - "[[Sparse Matrix]]"
projects: []
sources:
  - "[[Liao 2014 - featureCounts - An Efficient General Purpose Program for Assigning Sequence Reads to Genomic Features]]"
  - "[[Anders 2015 - HTSeq - A Python Framework to Work with High-Throughput Sequencing Data]]"
  - "[[GA4GH hts-specs]]"
  - "[[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[Levin 2010 - Comprehensive Comparative Analysis of Strand-Specific RNA Sequencing Methods]]"
  - "[[Galaxy Training Network - Training Material]]"
---

# Count Matrix

> [!abstract]
> A count matrix is the table of how many reads (or fragments) of each sample were assigned to each gene: genes in rows, samples in columns, raw integers. It is built by overlapping alignments with the annotation, and every rule of that overlap decides which reads are counted and which are silently dropped.

## Definition

A **count matrix** $K$ has one row per gene $g$ and one column per sample $j$; $K_{gj}$ is the number of reads (fragments, for paired-end data) of sample $j$ assigned to gene $g$. It is produced by **read summarization**: each aligned read is compared with the exons of the annotation, grouped by gene (in the vocabulary of featureCounts, exons are **features** and genes **meta-features**), and assigned to one gene, or to none.[^liao][^htseq] Differential expression tools take these raw counts as input and model them directly, with sample-specific scaling factors, rather than normalized values.[^love][^holmes]

## Why it matters

- **The hand-off point** between sequence processing and statistics: everything before it is about reads and coordinates, everything after it about a matrix of counts ([[Count Normalization]], [[Differential Expression Analysis]]).
- **Silent losses.** Unmapped, multi-mapping, ambiguous and intergenic reads are not in the matrix. The counter's summary of discarded reads is a quality report: a low assignment rate points to a wrong strandedness setting, a wrong annotation, rRNA or DNA contamination.[^gtn]
- **Settings that change biology.** The strandedness option decides which of two overlapping antisense genes gets a read; the overlap mode decides whether a read spilling into an intron counts (Worked example).[^htseq][^levin]

## Core (L2)

### From alignments to counts

```mermaid
flowchart TD
    R["primary alignment of a read"] --> U{"mapped?"}
    U -->|no| X1["unmapped"]
    U -->|yes| M{"unique?<br/>(NH = 1)"}
    M -->|no| X2["multi-mapping"]
    M -->|yes| S["genes whose exons overlap<br/>the aligned blocks,<br/>on a compatible strand"]
    S --> N{"how many genes?"}
    N -->|0| X3["no feature<br/>(intron, intergenic, wrong strand)"]
    N -->|"more than 1"| X4["ambiguous"]
    N -->|1| G["+1 for that gene"]
```

- **Aligned blocks only.** A spliced read covers its `M` blocks; the `N` gap over the intron is not overlap ([[Spliced Read Alignment]], [[SAM Format#CIGAR]]).
- **One read, one count.** A read touching two exons of the same gene is counted once for that gene, provided it overlaps no other gene.[^liao]
- **Ambiguous reads are dropped.** A read overlapping more than one gene is not counted by default in featureCounts (option `-O` counts it for every gene); the authors recommend not counting such reads in RNA-seq, because a fragment comes from one gene and the data cannot say which.[^liao]
- **Multi-mapping reads** (several alignments, `NH` greater than 1) are also left out by default in both tools, as the runs below show.[^samtags]

### Overlap modes: union and intersection

A read rarely sits exactly inside an exon. `htseq-count` formalizes the decision with $S(i)$, the set of genes whose exons cover aligned position $i$ of the read, and three modes:[^htseq]

| Mode | Gene set of the read | Read half in an exon, half in the intron |
|---|---|---|
| `union` (default) | $\bigcup_i S(i)$ | counted for the gene |
| `intersection-strict` | $\bigcap_i S(i)$ | no feature (some $S(i)$ is empty) |
| `intersection-nonempty` | $\bigcap_{i : S(i) \neq \emptyset} S(i)$ | counted for the gene |

In each mode the read is assigned if the set has exactly one gene, ambiguous if it has several, and "no feature" if it is empty.

### Strandedness

With a stranded library, a read can only come from a gene on the strand implied by the protocol; in a dUTP library read 1 is antisense to its gene ("reverse").[^levin][^gtn] The setting is `-s 0/1/2` in featureCounts and `-s no/yes/reverse` in `htseq-count`. Unstranded counting makes reads in antisense overlaps ambiguous; the wrong stranded setting sends most reads to "no feature" and swaps the reads of overlapping antisense genes (Computational representation).

## Advanced (L3)

- **Gene level hides isoforms.** Counting per gene avoids deciding between isoforms that share exons, but loses isoform switches; transcript-level abundances need a model of ambiguous reads ([[Transcript Quantification]], [[Pseudoalignment]]).
- **Systematic losses.** Genes with paralogs or processed pseudogenes lose their multi-mapping reads, and genes overlapping other genes lose their ambiguous reads, in every sample alike. Comparisons of one gene across samples survive this; comparisons between genes do not ([[Count Normalization]]).
- **Counting both ways.** Counting a multi-overlap read for every gene (`-O`) inflates totals: the gene counts then sum to more than the number of assigned reads (Exercise 4). Fractional or probabilistic assignment is the principled alternative, which leads to EM-based quantification.
- **Fragments, not reads.** For paired-end data, the two mates of a fragment are one observation; counting each mate doubles the counts and their apparent precision ([[Paired-End Read]]).
- **Shape of the matrix.** Columns sum to library sizes that differ between samples; most genes have small counts and a few very large ones; many entries are zero. Single-cell matrices are mostly zeros and are stored sparse ([[Sparse Matrix]], [[Single-Cell RNA Sequencing]]).

## Mathematical representation

- **Annotation.** For gene $g$, $U_g^{\sigma} \subset \mathbb{Z}$ is the union of its exon intervals, on strand $\sigma(g) \in \{+, -\}$.
- **Read.** A primary, uniquely mapped read $r$ has aligned blocks $B(r) = \bigcup_k [a_k, b_k]$ (from `M`, `=`, `X` operations) and an alignment strand $\rho(r)$.
- **Strand compatibility** for library type $\lambda$: $c_\lambda(g, r) = 1$ always if $\lambda = $ unstranded; $\sigma(g) = \rho(r)$ if forward; $\sigma(g) \ne \rho(r)$ if reverse.
- **Overlap sets.** $S_r(i) = \{ g : i \in U_g,\ c_\lambda(g, r) = 1 \}$ for $i \in B(r)$, and $O(r) = \bigcup_{i \in B(r)} S_r(i)$.
- **Assignment** (featureCounts default, `htseq-count` union): $a(r) = g$ if $O(r) = \{g\}$; ambiguous if $|O(r)| > 1$; no feature if $O(r) = \emptyset$.
- **Matrix and library size.** $K_{gj} = \sum_{r \in \text{sample } j} \mathbf{1}[a(r) = g]$, and $N_j = \sum_g K_{gj}$, the number of assigned reads, smaller than the number of sequenced reads. Under `-O`, $\sum_g K_{gj} = \sum_r |O(r)|$ over non-empty $O(r)$, which exceeds the number of assigned reads.

## Computational representation

Toy files, invented: a 4 kb chromosome with three genes, geneA (+, two exons), and geneB (−) and geneC (+) overlapping on opposite strands over 1301-1400; one sample of twelve 50-base reads from a reverse-stranded library, each chosen to fall in one category, and a second sample of seven reads.

```python
# Invented annotation: geneA (+, two exons), geneB (-) and geneC (+) overlapping on opposite strands.
GTF = [("geneA", "+", 101, 300), ("geneA", "+", 701, 900),
       ("geneB", "-", 1201, 1400), ("geneC", "+", 1301, 1500)]
with open("toy.gtf", "w") as f:
    for gene, strand, start, end in GTF:
        f.write(f'chrT\ttoy\texon\t{start}\t{end}\t.\t{strand}\t.\tgene_id "{gene}"; transcript_id "{gene}.1";\n')

# Invented reads of a reverse-stranded (dUTP-like) library: read 1 aligns opposite to its gene.
# (name, FLAG, POS, CIGAR, NH); FLAG 16 = reverse strand, 4 = unmapped, 256 = secondary alignment
SAMPLE1 = [
    ("r01", 16, 151, "50M", 1),            # geneA exon 1
    ("r02", 16, 271, "30M400N20M", 1),     # geneA, spliced across both exons
    ("r03", 16, 401, "50M", 1),            # geneA intron
    ("r04", 16, 281, "50M", 1),            # 20 bases in exon 1, 30 in the intron
    ("r05", 0, 1211, "50M", 1),            # geneB only
    ("r06", 16, 1321, "50M", 1),           # geneB/geneC overlap, read from geneC
    ("r07", 0, 1341, "50M", 1),            # geneB/geneC overlap, read from geneB
    ("r08", 16, 161, "50M", 2),            # multimapper: geneA ...
    ("r08", 272, 1451, "50M", 2),          # ... and geneC (secondary line)
    ("r09", 4, 0, "*", 0),                 # unmapped
    ("r10", 0, 2501, "50M", 1),            # intergenic
    ("r11", 16, 1451, "50M", 1),           # geneC only
    ("r12", 16, 801, "50M", 1),            # geneA exon 2
]
SAMPLE2 = [("s01", 16, 121, "50M", 1), ("s02", 16, 201, "50M", 1), ("s03", 16, 731, "50M", 1),
           ("s04", 0, 1221, "50M", 1), ("s05", 16, 1461, "50M", 1), ("s06", 16, 1401, "50M", 1),
           ("s07", 0, 3001, "50M", 1)]


def write_sam(path: str, records: list) -> None:
    with open(path, "w") as f:
        f.write("@HD\tVN:1.6\tSO:unsorted\n@SQ\tSN:chrT\tLN:4000\n")
        for name, flag, pos, cigar, nh in records:
            if flag & 4:
                f.write(f"{name}\t4\t*\t0\t0\t*\t*\t0\t0\t*\t*\n")
            else:
                mapq = 60 if nh == 1 else 1
                f.write(f"{name}\t{flag}\tchrT\t{pos}\t{mapq}\t{cigar}\t*\t0\t0\t*\t*\tNH:i:{nh}\n")


write_sam("sample1.sam", SAMPLE1)
write_sam("sample2.sam", SAMPLE2)
print(open("toy.gtf").read().splitlines()[0])
```

```text
chrT	toy	exon	101	300	.	+	.	gene_id "geneA"; transcript_id "geneA.1";
```

A counter in standard-library Python, implementing the rules above with the three overlap modes and three strandedness settings:

```python
import re
from collections import Counter


def parse_gtf(path: str) -> list[tuple[str, str, int, int]]:
    """(gene_id, strand, start, end) of each exon line, 1-based closed."""
    exons = []
    for line in open(path):
        c = line.rstrip("\n").split("\t")
        gene = re.search(r'gene_id "([^"]+)"', c[8]).group(1)
        exons.append((gene, c[6], int(c[3]), int(c[4])))
    return exons


def aligned_blocks(pos: int, cigar: str) -> list[tuple[int, int]]:
    """Reference intervals covered by M, = and X; N and D move along the reference without coverage."""
    blocks, ref = [], pos
    for n, op in re.findall(r"(\d+)([MIDNSHP=X])", cigar):
        n = int(n)
        if op in "M=X":
            blocks.append((ref, ref + n - 1))
            ref += n
        elif op in "DN":
            ref += n
    return blocks


def compatible(gene_strand: str, read_strand: str, stranded: str) -> bool:
    if stranded == "no":
        return True
    if stranded == "yes":
        return gene_strand == read_strand
    return gene_strand != read_strand                 # "reverse": read 1 antisense (dUTP)


def position_sets(blocks, read_strand, exons, stranded) -> list[set]:
    """S(i): the genes whose exons cover aligned position i, on a compatible strand."""
    return [{g for g, st, a, b in exons if a <= i <= b and compatible(st, read_strand, stranded)}
            for s, e in blocks for i in range(s, e + 1)]


def resolve(sets: list[set], mode: str) -> str:
    if mode == "union":
        genes = set().union(*sets)
    elif mode == "intersection-strict":
        genes = set.intersection(*sets)
    else:                                             # intersection-nonempty
        nonempty = [s for s in sets if s]
        genes = set.intersection(*nonempty) if nonempty else set()
    if not genes:
        return "__no_feature"
    return "__ambiguous" if len(genes) > 1 else genes.pop()


def count(sam_path: str, exons, stranded: str = "reverse", mode: str = "union") -> Counter:
    counts = Counter()
    for line in open(sam_path):
        if line.startswith("@"):
            continue
        c = line.rstrip("\n").split("\t")
        flag = int(c[1])
        if flag & 256:                                # secondary line of a read already seen
            continue
        if flag & 4:
            counts["__not_aligned"] += 1
            continue
        nh = int(re.search(r"NH:i:(\d+)", line).group(1))
        if nh > 1:
            counts["__alignment_not_unique"] += 1
            continue
        strand = "-" if flag & 16 else "+"
        sets = position_sets(aligned_blocks(int(c[3]), c[5]), strand, exons, stranded)
        counts[resolve(sets, mode)] += 1
    return counts


exons = parse_gtf("toy.gtf")
for stranded, mode in (("reverse", "union"), ("reverse", "intersection-strict"),
                       ("no", "union"), ("yes", "union")):
    print(f"{stranded:>7} {mode:<19}", dict(sorted(count("sample1.sam", exons, stranded, mode).items())))
```

```text
reverse union               {'__alignment_not_unique': 1, '__no_feature': 2, '__not_aligned': 1, 'geneA': 4, 'geneB': 2, 'geneC': 2}
reverse intersection-strict {'__alignment_not_unique': 1, '__no_feature': 3, '__not_aligned': 1, 'geneA': 3, 'geneB': 2, 'geneC': 2}
     no union               {'__alignment_not_unique': 1, '__ambiguous': 2, '__no_feature': 2, '__not_aligned': 1, 'geneA': 4, 'geneB': 1, 'geneC': 1}
    yes union               {'__alignment_not_unique': 1, '__no_feature': 8, '__not_aligned': 1, 'geneB': 1, 'geneC': 1}
```

**The same files through the real counters** (htseq-count 2.1.2, featureCounts 2.0.6 from Subread):

```bash
for m in union intersection-strict; do htseq-count -s reverse -m $m sample1.sam toy.gtf | paste -sd' '; done
htseq-count -s no -m union sample1.sam toy.gtf | paste -sd' '
```

```text
geneA	4 geneB	2 geneC	2 __no_feature	2 __ambiguous	0 __too_low_aQual	0 __not_aligned	1 __alignment_not_unique	1
geneA	3 geneB	2 geneC	2 __no_feature	3 __ambiguous	0 __too_low_aQual	0 __not_aligned	1 __alignment_not_unique	1
geneA	4 geneB	1 geneC	1 __no_feature	2 __ambiguous	2 __too_low_aQual	0 __not_aligned	1 __alignment_not_unique	1
```

```bash
featureCounts -s 2 -a toy.gtf -o fc_s2.txt sample1.sam sample2.sam
tail -n +2 fc_s2.txt | cut -f1,6-
awk '$2 + $3 > 0' fc_s2.txt.summary
```

```text
Geneid	Length	sample1.sam	sample2.sam
geneA	400	4	3
geneB	200	2	1
geneC	200	2	2
Assigned	8	6
Unassigned_Unmapped	1	0
Unassigned_MultiMapping	2	0
Unassigned_NoFeatures	2	1
```

With `-s 1` (forward, the wrong setting here), featureCounts assigned 2 reads, geneB 1 and geneC 1, and put 8 under `Unassigned_NoFeatures`, exactly as the toy counter. The Python counter and both tools agree on every category. One difference in bookkeeping: for the multimapper `r08`, `htseq-count` counts the read once, while featureCounts' summary counts both of its SAM lines. The matrix itself, from the toy counter:

```python
samples = ["sample1.sam", "sample2.sam"]
tables = [count(s, exons) for s in samples]
genes = sorted({g for g, *_ in exons})
print("gene_id\t" + "\t".join(samples))
for g in genes:
    print(g + "\t" + "\t".join(str(t[g]) for t in tables))
print("assigned\t" + "\t".join(str(sum(t[g] for g in genes)) for t in tables))
print("total reads\t" + "\t".join(str(sum(t.values())) for t in tables))
```

```text
gene_id	sample1.sam	sample2.sam
geneA	4	3
geneB	2	1
geneC	2	2
assigned	8	6
total reads	12	7
```

## Worked example

> [!example] Following four reads of sample 1 (reverse-stranded library)
> 1. **`r02`, CIGAR `30M400N20M` at 271.** Aligned blocks 271-300 and 701-720: both in geneA exons, the 400 skipped bases are ignored. $O = \{\text{geneA}\}$: one count for geneA, not two.
> 2. **`r04`, `50M` at 281.** Positions 281-300 have $S(i) = \{\text{geneA}\}$, positions 301-330 (intron) have $S(i) = \emptyset$. Union and intersection-nonempty give geneA; intersection-strict gives $\emptyset$, "no feature". That single read is the difference between geneA = 4 and geneA = 3 above.
> 3. **`r06`, FLAG 16 at 1321-1370.** Exons of geneB (−) and geneC (+) both cover it. Reverse-stranded: the read is on −, so its transcript is on +, geneC only. Unstranded: $O = \{\text{geneB}, \text{geneC}\}$, ambiguous, dropped. Forward (wrong): geneB, a misassignment.
> 4. **`r08`, `NH:i:2`.** Two equally good alignments: not counted, whatever the overlap.
> Assignment rate of sample 1 with the right settings: 8 of 12 reads (67 %); with `-s 1`: 2 of 12. A drop of that size on real data is the signature of a wrong strandedness setting.

## Common misconceptions

> [!warning] "A count matrix holds expression levels"
> It holds raw counts of assigned reads. Libraries differ in size and genes in length, so neither rows nor columns are comparable as such ([[Count Normalization]]). That is also why it is the right input for count models, which estimate their own scaling.[^love]

> [!warning] "Every read ends up in some gene"
> Reads that are unmapped, multi-mapping, ambiguous, intronic or intergenic are excluded; on the toy sample, 4 of 12. The counter's summary should be read and reported for every sample.[^liao][^htseq]

> [!warning] "A read in two overlapping genes is split between them"
> By default it is dropped as ambiguous; with `-O` it is counted fully for each gene, never split.[^liao]

> [!warning] "Strandedness only matters for antisense genes"
> A wrong stranded setting discards nearly all reads (2 of 12 assigned above). An unstranded setting on a stranded library loses only the reads of overlapping antisense genes, which is why the error can go unnoticed.

## Exercises

> [!question] Exercise 1 (L2)
> Under featureCounts defaults, classify each read: (a) a read whose blocks overlap only exons of geneX; (b) a spliced read whose two blocks are in exon 2 and exon 3 of geneX; (c) a read with `NH:i:3`; (d) a read overlapping geneX and geneY on the same strand; (e) a read entirely inside an intron of geneX.

> [!success]- Solution
> (a) geneX; (b) geneX, counted once; (c) unassigned, multi-mapping; (d) unassigned, ambiguity (counted for both with `-O`); (e) unassigned, no features.[^liao]

> [!question] Exercise 2 (L2)
> A 50-base read has $S(i) = \{A\}$ for its first 20 positions, $\emptyset$ for the next 10, and $\{A, B\}$ for the last 20. What does each `htseq-count` mode return? Check with `resolve`.

> [!success]- Solution
> Union $\{A, B\}$: ambiguous. Intersection-strict: $\emptyset$ because of the empty positions: no feature. Intersection-nonempty: $\{A\} \cap \{A, B\} = \{A\}$: gene A.
> ```python
> sets = [{"A"}] * 20 + [set()] * 10 + [{"A", "B"}] * 20
> print({m: resolve(sets, m) for m in ("union", "intersection-strict", "intersection-nonempty")})
> ```
> ```text
> {'union': '__ambiguous', 'intersection-strict': '__no_feature', 'intersection-nonempty': 'A'}
> ```

> [!question] Exercise 3 (L3)
> Invented assignment rates of one sample counted three ways: `-s 0` 71.8 %, `-s 1` 2.9 %, `-s 2` 70.6 %. What is the library type? Why is the unstranded rate slightly higher than the correct one, and why is it still the wrong choice?

> [!success]- Solution
> Reverse-stranded (dUTP-type): the forward setting assigns almost nothing. Unstranded counting accepts reads on either strand: it gains reads from antisense transcription and from genes on the other strand, and loses only reads in antisense overlaps (ambiguous). The extra reads are assigned to the wrong gene or come from antisense transcripts, so the counts of overlapping genes are contaminated: use the setting that matches the protocol, verified on the data.[^levin][^gtn]

> [!question] Exercise 4 (L3, Python)
> Write `count_all_overlaps`, which counts a uniquely mapped read for every gene it overlaps (the behaviour of featureCounts `-O`), and run it unstranded on sample 1. Compare the gene totals with the number of reads counted. featureCounts `-O -s 0` on the same file reports geneA 4, geneB 3, geneC 3 and `Assigned 8`.

> [!success]- Solution
> ```python
> def count_all_overlaps(sam_path: str, exons, stranded: str = "no") -> Counter:
>     """Union mode, but a read overlapping several genes adds 1 to each of them."""
>     counts = Counter()
>     for line in open(sam_path):
>         if line.startswith("@"):
>             continue
>         c = line.rstrip("\n").split("\t")
>         if int(c[1]) & (4 | 256) or c[-1] != "NH:i:1":   # unmapped, secondary, multimapper
>             continue
>         strand = "-" if int(c[1]) & 16 else "+"
>         for g in set().union(*position_sets(aligned_blocks(int(c[3]), c[5]), strand, exons, stranded)):
>             counts[g] += 1
>     return counts
>
>
> print(dict(sorted(count_all_overlaps("sample1.sam", exons).items())))
> ```
> ```text
> {'geneA': 4, 'geneB': 3, 'geneC': 3}
> ```
> Same as featureCounts. The genes sum to 10 while 8 reads were counted: `r06` and `r07` each count twice. Totals per sample are inflated, and the two overlapping genes become correlated by construction.

> [!question] Exercise 5 (L3)
> Two paralogs P1 and P2 are identical over 80 % of their exonic length and differ over the rest. Both are expressed at the same level. What fraction of their reads is lost as multi-mapping? How does it bias a comparison of P1 with a single-copy gene of the same length and expression, and a comparison of P1 between two samples?

> [!success]- Solution
> Reads falling entirely within the shared 80 % (a bit less than 80 % of reads, since reads overlapping the boundary can be placed uniquely) align equally well to both genes and are dropped: P1 keeps roughly a fifth of its reads. Against a single-copy gene, P1 looks about fivefold lower: between-gene comparisons are biased. Between samples, the loss is the same fraction in each sample, so the ratio for P1 is preserved, though with fewer reads and therefore more noise.[^samtags]

## Mastery checklist

- [ ] 1 Recognized: I can describe the layout of a count matrix and name featureCounts and htseq-count.
- [ ] 2 Understood: I can explain how a read is assigned, the overlap modes, strandedness settings, and every category of discarded reads.
- [ ] 3 Practiced: I can assign reads by hand and implement a counter that reproduces the tools on toy data.
- [ ] 4 Applied: I built a count matrix from real BAM files, read the summary of each sample, and verified the strandedness setting.
- [ ] 5 Explained: I can explain what gene-level counting loses (isoforms, ambiguous and multi-mapping reads) and when transcript-level quantification is needed.

## References

[^liao]: [[Liao 2014 - featureCounts - An Efficient General Purpose Program for Assigning Sequence Reads to Genomic Features]], *Bioinformatics* 30:923-930 (features and meta-features; multi-overlap reads; option `-O`; recommendation for RNA-seq).
[^htseq]: [[Anders 2015 - HTSeq - A Python Framework to Work with High-Throughput Sequencing Data]], *Bioinformatics* 31:166-169, with the `htseq-count` documentation (overlap modes).
[^samtags]: [[GA4GH hts-specs]], `SAMtags`: `NH`, number of reported alignments for the query.
[^love]: [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]], *Genome Biology* 15:550 (counts $K_{ij}$ modeled with size factors $s_j$).
[^holmes]: [[Modern Statistics for Modern Biology (Holmes)]], material on count data from high-throughput sequencing.
[^levin]: [[Levin 2010 - Comprehensive Comparative Analysis of Strand-Specific RNA Sequencing Methods]], *Nature Methods* 7:709-715.
[^gtn]: [[Galaxy Training Network - Training Material]], topic "Transcriptomics" ("Reference-based RNA-Seq data analysis": strandedness; "1: RNA-Seq reads to counts").
