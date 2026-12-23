---
aliases:
  - Splice-Aware Alignment
  - Spliced Alignment
  - RNA-seq Read Alignment
  - Alignement épissé
tags:
  - type/algorithm
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Read Mapping]]"
  - "[[RNA Processing]]"
  - "[[SAM Format]]"
  - "[[Suffix Array]]"
  - "[[RNA Sequencing]]"
related:
  - "[[Seed and Extend]]"
  - "[[Burrows-Wheeler Transform]]"
  - "[[Alternative Splicing]]"
  - "[[Count Matrix]]"
  - "[[Pseudoalignment]]"
  - "[[Mapping Quality]]"
  - "[[Reverse Transcription]]"
  - "[[GFF Format]]"
  - "[[Paired-End Read]]"
  - "[[Long-Read Alignment]]"
projects: []
sources:
  - "[[Dobin 2013 - STAR - Ultrafast Universal RNA-Seq Aligner]]"
  - "[[Kim 2019 - Graph-Based Genome Alignment and Genotyping with HISAT2 and HISAT-Genotype]]"
  - "[[GA4GH hts-specs]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Mortazavi 2008 - Mapping and Quantifying Mammalian Transcriptomes by RNA-Seq]]"
  - "[[Galaxy Training Network - Training Material]]"
  - "[[Li 2011 - RSEM - Accurate Transcript Quantification from RNA-Seq Data]]"
---

# Spliced Read Alignment

> [!abstract]
> Spliced read alignment places RNA-seq reads on the genome even when they cross an exon-exon junction: the read is split into pieces that align to consecutive exons, and the intron between them is recorded as a skipped region.

## Problem

- **Input**: reads from cDNA of spliced RNA ([[FASTQ Format]], [[RNA Sequencing]]); a reference genome ([[FASTA Format]]), indexed beforehand; parameters such as the minimum and maximum intron length.
- **Output**: one or more alignments per read in [[SAM Format]], where a read crossing a junction is written as aligned blocks separated by an `N` operation of the CIGAR, plus a table of the junctions found and the reads supporting each.
- **Biological use**: gene-level counting ([[Count Matrix]]), discovery and quantification of splice junctions ([[Alternative Splicing]]), visual checks of exon coverage in a genome browser, variant detection in expressed genes. Mapping splice-crossing reads is how the first mouse transcriptomes detected $1.45 \times 10^5$ distinct splices directly.[^mortazavi]

## Intuition

A cDNA has no introns ([[Reverse Transcription]]), but the genome does. A 60-base read whose first 15 bases come from the end of exon 1 and whose last 45 come from the start of exon 2 matches the genome in two pieces, 800 bases apart. An unspliced aligner either clips 15 bases or fails ([[Read Mapping]]). A splice-aware aligner looks for exact matches of read pieces ("seeds"), then joins pieces that are collinear, on the same strand and separated by a plausible intron.[^dobin] Two pieces of evidence make the join credible: the intron length, and its ends, because nearly all introns start with GU and end with AG in the RNA, GT and AG in the genomic DNA ([[RNA Processing]]).[^alberts]

![[spliced-read-alignment-cigar.svg]]

The hard case is a short **overhang**: when only a few bases sit on one side of the junction, they match thousands of places in a genome by chance. Two strategies handle it:

- **STAR** searches the **maximal mappable prefix** (MMP) of the read, the longest prefix that matches the genome exactly, in an uncompressed suffix array, then repeats the search only on the unmapped rest of the read; seeds are clustered by genomic proximity and stitched.[^dobin]
- **HISAT2** uses **hierarchical indexing**: a global index of the whole genome to anchor the long part of the read, and 55,172 small overlapping local indexes in which a short piece can be placed without competing with the whole genome; all are graph FM indexes that also contain known variants.[^kim2019]

## Mathematical formulation

- **Read and genome.** A read $r = r_1 \dots r_n$, a genome $G$ of length $|G|$. An exact seed is a triple $(q, p, \ell)$ with $r[q, q + \ell) = G[p, p + \ell)$ (0-based, half-open).
- **MMP.** For a read offset $q$, $\mathrm{MMP}(q) = \max\{\ell : r[q, q + \ell) \text{ occurs in } G\}$. The sequential search computes $q_1 = 0$, $\ell_1 = \mathrm{MMP}(q_1)$, then $q_2 = q_1 + \ell_1$, and so on until the read is covered.[^dobin]
- **Spliced alignment.** Seeds $(q_1, p_1, \ell_1), (q_2, p_2, \ell_2)$ with $q_2 = q_1 + \ell_1$ (contiguous in the read) are joined by an intron of length
$$L = p_2 - (p_1 + \ell_1), \qquad L_{\min} \le L \le L_{\max}.$$
The CIGAR is $\ell_1\mathtt{M}\,L\,\mathtt{N}\,\ell_2\mathtt{M}$, POS is $p_1 + 1$, and the reference span is $\ell_1 + L + \ell_2$; in SAM, `N` is a region skipped on the reference, which for mRNA-to-genome alignment represents an intron.[^samfields]
  > [!tip] In plain words
  > The first piece of the read stops at one place in the genome and the second one starts further on: the distance between them is the intron. With 40 bases placed at 1,000 and the rest at 1,540, the intron is 500 bases long.
- **Motif.** On the + strand, the intron reads $G[p_1 + \ell_1, p_1 + \ell_1 + 2) = \mathtt{GT}$ and $G[p_2 - 2, p_2) = \mathtt{AG}$; a gene on the − strand shows the reverse complement on the + strand, $\mathtt{CT}\dots\mathtt{AC}$. The motif, not the read orientation, tells the transcript strand.
- **Chance matches.** A random $k$-mer is expected about $2|W| / 4^k$ times in a window $W$ (both strands). For the human genome, $|W| = 3.1 \times 10^9$; for one of 55,172 local windows, about $3.1 \times 10^9 / 55{,}172 \approx 56{,}000$ (ignoring overlaps). Placing a short overhang uniquely needs $k \approx 20$ against the whole genome but $k \approx 12$ in a local window (Exercise 2).

## Algorithm

A simplified seed-and-stitch aligner, close to STAR's first phase:

```text
SPLICED-ALIGN(read r, genome G with suffix array SA):
    q ← 0; seeds ← []
    while q < |r|:
        (ℓ, positions) ← MMP(r[q..], SA)            # binary search, narrowing one base at a time
        if ℓ ≥ min_seed and |positions| = 1:
            seeds.append((q, positions[0], ℓ))
        q ← q + max(ℓ, 1)
    cluster seeds by chromosome, strand and distance ≤ L_max
    for consecutive seeds s, t in a cluster:
        L ← t.p − (s.p + s.ℓ)
        if L > 0: emit s.ℓ M, L N               # intron; check the GT-AG motif, shift if ambiguous
    emit the last block; soft-clip (S) unaligned ends
    score each candidate alignment; report the best (and other equally good ones, with NH)
```

Real aligners add what this sketch leaves out: seeds from both ends of the read and from both strands, extension through mismatches and indels, mate pairs, scoring that rewards canonical motifs, and a rescue of short overhangs (locally in HISAT2's case).[^dobin][^kim2019]

## Complexity

| | Time | Space |
|---|---|---|
| MMP search in a suffix array (this note) | $O(\log \lvert G \rvert)$ comparisons per extension step, each $O(\ell)$ characters; at most $n$ steps per read | $\lvert G \rvert$ integers for the suffix array |
| Uncompressed suffix array (STAR's design) | fast: direct access to sorted suffixes[^dobin] | one integer per genome position: $3.1 \times 10^9$ positions at 4 to 8 bytes is 12 to 25 GB |
| BWT-based index (HISAT2's FM indexes) | backward search, $O(\ell)$ steps per match | about 2 bits per base plus sampled positions ([[Burrows-Wheeler Transform]]) |

The naive suffix array built below by sorting suffixes costs $O(|G|^2 \log |G|)$ character comparisons in the worst case; real indexers use linear or $O(|G| \log |G|)$ constructions ([[Suffix Array]]).

## Implementation

A toy genome (invented): a 4 kb chromosome `chrT` with one + strand gene of three exons and two GT-AG introns, 306 reads of 60 bases taken from its spliced transcript (six named reads and 300 random ones, half of them reverse-complemented). The block writes the FASTA and FASTQ files used by the real aligners below.

```python
import random

COMP = str.maketrans("ACGT", "TGCA")
rng = random.Random(88)
g = [rng.choice("ACGT") for _ in range(4000)]          # invented chromosome chrT
EXONS = [(501, 700), (1501, 1650), (2401, 2700)]       # 1-based exons of the + strand gene toyG
INTRONS = [(701, 1500), (1651, 2400)]
for s, e in INTRONS:                                    # canonical GT...AG intron ends
    g[s - 1], g[s] = "G", "T"
    g[e - 2], g[e - 1] = "A", "G"
for (s, e), _ in zip(EXONS, INTRONS):                   # avoid ambiguous junctions (see Exercise 3)
    if g[e - 1] == "G":
        g[e - 1] = "C"
for (s, e), _ in zip(EXONS[1:], INTRONS):
    if g[s - 1] == "G":
        g[s - 1] = "C"
genome = "".join(g)
tx = "".join(genome[s - 1:e] for s, e in EXONS)        # spliced transcript, 650 nt
reads = {name: tx[off:off + 60] for name, off in
         {"r_exon1": 20, "r_j1_30_30": 170, "r_j1_15_45": 185, "r_j1_05_55": 195,
          "r_j2_20_40": 330, "r_exon3": 500}.items()}
for i in range(300):                                    # random 60-nt reads, either strand
    off = rng.randrange(0, len(tx) - 60 + 1)
    seq = tx[off:off + 60]
    reads[f"rand{i:03d}"] = seq.translate(COMP)[::-1] if rng.random() < 0.5 else seq
with open("toy_genome.fa", "w") as fa:
    fa.write(">chrT\n" + "\n".join(genome[i:i + 60] for i in range(0, len(genome), 60)) + "\n")
with open("toy_reads.fq", "w") as fq:
    for name, seq in reads.items():
        fq.write(f"@{name}\n{seq}\n+\n{'I' * len(seq)}\n")
print(len(genome), len(tx), len(reads), genome[695:705], genome[1495:1505])
```

```text
4000 650 306 CACCTGTTTA GCGAGATCGT
```

Exon 1 ends `CACCT`, intron 1 starts `GT`; intron 1 ends `AG`, exon 2 starts `ATCGT`. The aligner: suffix array, MMP by binary search, sequential seeds, stitching, and a local rescue of a short clipped prefix.

```python
from bisect import bisect_left


def suffix_array(text: str) -> list[int]:
    """Naive suffix array: start positions of the suffixes in lexicographic order."""
    return sorted(range(len(text)), key=lambda i: text[i:])


def narrow(sa: list[int], text: str, prefix: str, lo: int, hi: int) -> tuple[int, int]:
    """Sub-interval of sa[lo:hi] whose suffixes start with `prefix`."""
    keys = [text[sa[m]:sa[m] + len(prefix)] for m in range(lo, hi)]   # sorted, like sa[lo:hi]
    a = bisect_left(keys, prefix)
    b = a
    while b < len(keys) and keys[b] == prefix:
        b += 1
    return lo + a, lo + b


def mmp(read: str, sa: list[int], text: str) -> tuple[int, list[int]]:
    """Maximal mappable prefix: longest prefix of `read` present in `text`, and where."""
    lo, hi, k = 0, len(sa), 0
    while k < len(read):
        nlo, nhi = narrow(sa, text, read[:k + 1], lo, hi)
        if nlo == nhi:
            break
        lo, hi, k = nlo, nhi, k + 1
    return k, sorted(sa[lo:hi])


def seeds(read: str, sa: list[int], text: str, min_len: int = 12) -> list[tuple[int, int, int]]:
    """Sequential MMP search on the unmapped rest of the read: (read offset, 0-based pos, length)."""
    i, found = 0, []
    while i < len(read):
        k, pos = mmp(read[i:], sa, text)
        if k >= min_len and len(pos) == 1:
            found.append((i, pos[0], k))
        i += max(k, 1)
    return found


def stitch(found: list, text: str, read_len: int, max_intron: int = 5000):
    """Join collinear seeds; a genome gap between consecutive seeds is an intron (N)."""
    cigar, motifs = [], []
    if found[0][0] > 0:
        cigar.append(f"{found[0][0]}S")
    for (q1, p1, l1), (q2, p2, l2) in zip(found, found[1:]):
        gap = p2 - (p1 + l1)
        assert q2 == q1 + l1 and 0 < gap <= max_intron, "not a simple spliced pair"
        cigar.append(f"{l1}M{gap}N")
        motifs.append(text[p1 + l1:p1 + l1 + 2] + "-" + text[p2 - 2:p2])
    q, p, l = found[-1]
    cigar.append(f"{l}M")
    if q + l < read_len:
        cigar.append(f"{read_len - q - l}S")
    return found[0][1] + 1, "".join(cigar), motifs          # POS is 1-based, as in SAM


def rescue_prefix(read: str, anchor: int, clip: int, text: str, max_intron: int = 5000) -> list[int]:
    """Local search of a short clipped prefix upstream of its anchor, GT-AG introns only."""
    hits = []
    for start in range(max(0, anchor - max_intron - clip), anchor - clip):
        end = start + clip                                   # first intron base, 0-based
        if (text[start:end] == read[:clip] and text[end:end + 2] == "GT"
                and text[anchor - 2:anchor] == "AG"):
            hits.append(start)
    return hits


sa = suffix_array(genome)
for name in ("r_j1_30_30", "r_j1_15_45", "r_j2_20_40", "r_j1_05_55"):
    s = seeds(reads[name], sa, genome)
    print(name, s, "->", stitch(s, genome, len(reads[name])))
k, pos = mmp(reads["r_j1_05_55"], sa, genome)
print("r_j1_05_55: MMP from offset 0 =", k, "bases at", len(pos), "positions")
print("local rescue of its first 5 bases:", rescue_prefix(reads["r_j1_05_55"], 1500, 5, genome))
```

```text
r_j1_30_30 [(0, 670, 30), (30, 1500, 30)] -> (671, '30M800N30M', ['GT-AG'])
r_j1_15_45 [(0, 685, 15), (15, 1500, 45)] -> (686, '15M800N45M', ['GT-AG'])
r_j2_20_40 [(0, 1630, 20), (20, 2400, 40)] -> (1631, '20M750N40M', ['GT-AG'])
r_j1_05_55 [(6, 1501, 54)] -> (1502, '6S54M', [])
r_j1_05_55: MMP from offset 0 = 6 bases at 2 positions
local rescue of its first 5 bases: [695]
```

The three reads with long enough overhangs are split correctly. For `r_j1_05_55`, the first MMP is 6 bases long and found at 2 other places: it is useless as a seed and even swallows the first base of exon 2, so the toy clips 6 bases. Searching the 5-base prefix only in the 5 kb upstream of the anchor, with the GT-AG constraint, finds the single correct placement (0-based 695, 1-based 696 to 700).

**The same files through real aligners** (HISAT2 2.2.1 and STAR 2.7.11b, default parameters apart from the small STAR index required by a 4 kb genome; named reads only, a few fields kept):

```bash
hisat2-build -q toy_genome.fa hs_idx
hisat2 -x hs_idx -U toy_reads.fq -S hisat2.sam 2> hisat2.log
grep -v "^@" hisat2.sam | awk '$1 !~ /^rand/' | cut -f1-6,12-
```

```text
r_exon1	0	chrT	521	60	60M	AS:i:0	XN:i:0	XM:i:0	XO:i:0	XG:i:0	NM:i:0	MD:Z:60	YT:Z:UU	NH:i:1
r_j1_30_30	0	chrT	671	60	30M800N30M	AS:i:0	XN:i:0	XM:i:0	XO:i:0	XG:i:0	NM:i:0	MD:Z:60	YT:Z:UU	XS:A:+	NH:i:1
r_j1_15_45	0	chrT	686	60	15M800N45M	AS:i:0	XN:i:0	XM:i:0	XO:i:0	XG:i:0	NM:i:0	MD:Z:60	YT:Z:UU	XS:A:+	NH:i:1
r_j1_05_55	0	chrT	696	60	5M800N55M	AS:i:0	XN:i:0	XM:i:0	XO:i:0	XG:i:0	NM:i:0	MD:Z:60	YT:Z:UU	XS:A:+	NH:i:1
r_j2_20_40	0	chrT	1631	60	20M750N40M	AS:i:0	XN:i:0	XM:i:0	XO:i:0	XG:i:0	NM:i:0	MD:Z:60	YT:Z:UU	XS:A:+	NH:i:1
r_exon3	0	chrT	2551	60	60M	AS:i:0	XN:i:0	XM:i:0	XO:i:0	XG:i:0	NM:i:0	MD:Z:60	YT:Z:UU	NH:i:1
```

```bash
STAR --runMode genomeGenerate --genomeDir star_idx --genomeFastaFiles toy_genome.fa \
     --genomeSAindexNbases 5 --outFileNamePrefix star_idx/
STAR --genomeDir star_idx --readFilesIn toy_reads.fq --outFileNamePrefix star_ \
     --outSAMstrandField intronMotif
grep -v "^@" star_Aligned.out.sam | awk '$1 !~ /^rand/' | cut -f1-6,12-
cat star_SJ.out.tab
```

```text
r_exon1	0	chrT	521	255	60M	NH:i:1	HI:i:1	AS:i:59	nM:i:0
r_j1_30_30	0	chrT	671	255	30M800N30M	NH:i:1	HI:i:1	AS:i:58	nM:i:0	XS:A:+
r_j1_15_45	0	chrT	686	255	15M800N45M	NH:i:1	HI:i:1	AS:i:58	nM:i:0	XS:A:+
r_j1_05_55	0	chrT	1501	255	5S55M	NH:i:1	HI:i:1	AS:i:54	nM:i:0
r_j2_20_40	0	chrT	1631	255	20M750N40M	NH:i:1	HI:i:1	AS:i:58	nM:i:0	XS:A:+
r_exon3	0	chrT	2551	255	60M	NH:i:1	HI:i:1	AS:i:59	nM:i:0
chrT	701	1500	1	1	0	26	0	30
chrT	1651	2400	1	1	0	26	0	29
```

Both tools agree with the toy on every read except the 5-base overhang, which HISAT2 split and STAR clipped (`5S55M`, POS 1501). The junction table has one line per intron, with its first and last base exactly as designed (701-1500 and 1651-2400) and 26 reads each. Counting overhangs in the reads explains the 26:

```python
def junction_overhangs(reads: dict, tx: str, junction: int, read_len: int = 60) -> list[int]:
    """Shorter side, in bases, of each read crossing a junction at transcript offset `junction`."""
    out = []
    for seq in reads.values():
        off = tx.find(seq)
        if off < 0:
            off = tx.find(seq.translate(COMP)[::-1])
        left, right = junction - off, off + read_len - junction
        if left > 0 and right > 0:
            out.append(min(left, right))
    return sorted(out)


for j in (200, 350):
    o = junction_overhangs(reads, tx, j)
    print(f"junction at {j}: {len(o)} reads, {sum(m >= 6 for m in o)} with >= 6 bases each side; shortest {o[:5]}")
```

```text
junction at 200: 31 reads, 26 with >= 6 bases each side; shortest [1, 2, 5, 5, 5]
junction at 350: 29 reads, 26 with >= 6 bases each side; shortest [1, 3, 5, 7, 8]
```

In this run, STAR split every read with at least 6 bases on each side of the junction and none with 5 or fewer: short overhangs are lost, which biases junction counts down for short exons and short reads.

## Worked example

> [!example] Reading the alignment of `r_j1_15_45` by hand
> 1. **Seeds.** The MMP from read offset 0 is 15 bases, unique, at 0-based 685: genome 686-700 (1-based), the end of exon 1. The MMP of the rest (offset 15) is 45 bases at 0-based 1500: genome 1501-1545.
> 2. **Gap.** $L = 1500 - (685 + 15) = 800$ bases, within the allowed intron lengths.
> 3. **Motif.** Genome bases 701-702 are `GT` and 1499-1500 are `AG`: a canonical + strand intron, so `XS:A:+` even if the read itself had mapped to the reverse strand (Exercise 4).
> 4. **SAM.** POS 686, CIGAR `15M800N45M`. Query length $15 + 45 = 60$ = read length; reference span $15 + 800 + 45 = 860$; last aligned base $686 + 860 - 1 = 1545$ ([[SAM Format#CIGAR]]).
> 5. **Counting consequence.** The read overlaps exons 1 and 2 of the same gene: a counter assigns it once to that gene, and the 800 skipped bases do not count as overlap with the intron ([[Count Matrix]]).

## Limitations

> [!warning] Where spliced alignment goes wrong
> - **Short overhangs** are clipped or placed on a wrong exon: above, STAR lost the reads with 5 bases or fewer across a junction. Longer reads and paired ends reduce the problem ([[Paired-End Read]]).
> - **Ambiguous junctions.** When the last bases of an exon equal the last bases of the intron (or the first bases of the next exon equal those of the intron), the same read aligns equally well with the junction at several positions; the motif decides (Exercise 3).
> - **Look-alikes.** Processed pseudogenes and paralogs attract reads: an unspliced copy of a spliced gene gives an alignment without a gap, and repeated genes give several equally good alignments, reported with `NH` greater than 1 ([[Reverse Transcription#Errors and look-alikes]], [[Mapping Quality]]).[^samtags]
> - **Non-canonical introns** are rarer and harder to accept without strong evidence; scoring favors GT-AG.
> - **Genomic DNA contamination and pre-mRNA** produce intronic reads that align unspliced; they are real signal for some questions and noise for others ([[Transcriptome#Advanced (L3)]]).

### Common misconceptions

> [!warning] "`N` in a CIGAR means unknown bases"
> In a CIGAR, `N` is a skipped region of the reference (an intron for RNA-seq), not the IUPAC `N` of a sequence. It consumes reference positions but no read bases.[^samfields]

> [!warning] "A read on the reverse strand comes from a gene on the − strand"
> FLAG 16 says how the read aligned; the transcript strand of a spliced read comes from the intron motif (`XS` above), and for stranded libraries from the protocol ([[RNA Sequencing#Strandedness]]).

> [!warning] "MAPQ 255 means a perfect alignment, and 60 is lower"
> MAPQ conventions differ between aligners: for the same unique alignments, STAR wrote 255 and HISAT2 60 in the runs above. Compare MAPQ only within one aligner's output ([[Mapping Quality]]).

## Variants and successors

- **Pseudoalignment** skips base-level alignment and only asks which transcripts a read is compatible with, much faster for quantification ([[Pseudoalignment]], [[Transcript Quantification]]).
- **Alignment to transcript sequences** instead of the genome, then quantification by an EM algorithm, also works for species without a sequenced genome, using a de novo assembled transcriptome.[^rsem]
- **Graph references.** HISAT2 searches the human genome together with more than 14.5 million known variants and their haplotypes, so reads carrying common alternative alleles are not penalized as mismatches.[^kim2019]
- **Long reads** span many junctions at once and need aligners built for high error rates and long gaps ([[Long-Read Alignment]]).
- **In practice**, training material organizes reference-based analysis as "reads to counts": spliced alignment to the genome, then counting per gene ([[Count Matrix]]).[^gtn]

## Advanced (L3)

- **Why local indexes work.** With $|W| \approx 56{,}000$, a 12-mer has $2 |W| / 4^{12} \approx 0.007$ expected chance matches, against about 370 in the whole genome: hierarchical indexing turns an unplaceable overhang into a unique one, provided the anchor is right (Exercise 2).[^kim2019]
- **Why sequential MMP search is fast.** Searching only the unmapped rest of the read, instead of all maximal exact matches, gives a few long seeds per read; a read without errors that crosses one junction needs about two MMP searches.[^dobin]
- **Junction placement as an optimization.** Among the equally scoring placements of a junction, aligners choose the one with a canonical motif; tools that compare junctions across samples must apply the same rule, or the same junction will appear at shifted coordinates.
- **Strand and library type.** With an unstranded library, the motif is the only source of the transcript strand for a spliced read; unspliced reads get no strand, which matters for genes that overlap on opposite strands ([[Count Matrix]]).

## Exercises

> [!question] Exercise 1 (L2)
> A read has POS 10,001 and CIGAR `35M2500N65M`. Give its query length, reference span, last aligned base, the coordinates of both aligned blocks and of the intron (1-based, inclusive). Which genome bases should read `GT` if the gene is on the + strand?

> [!success]- Solution
> Query length $35 + 65 = 100$; span $35 + 2500 + 65 = 2600$; last base $10{,}001 + 2600 - 1 = 12{,}600$. Block 1: 10,001-10,035; intron: 10,036-12,535 (2,500 bases); block 2: 12,536-12,600. The intron should start with `GT` at 10,036-10,037 and end with `AG` at 12,534-12,535.

> [!question] Exercise 2 (L2)
> Using $2|W|/4^k$, find the smallest $k$ for which a random $k$-mer is expected fewer than 0.01 times in the human genome ($3.1 \times 10^9$) and in one local window ($3.1 \times 10^9 / 55{,}172$). What does it mean for a read with a 12-base overhang?

> [!success]- Solution
> Solve $4^k > 2|W| / 0.01$:
> ```python
> import math
>
> for L, label in ((3.1e9, "genome"), (3.1e9 / 55_172, "local window")):
>     k = math.ceil(math.log(2 * L / 0.01, 4))
>     print(label, "k =", k, "expected hits", round(2 * L / 4 ** k, 4))
> ```
> ```text
> genome k = 20 expected hits 0.0056
> local window k = 12 expected hits 0.0067
> ```
> A 12-base overhang is hopeless against the whole genome (about 370 chance matches) but almost always unique within the window around its anchor, which is the point of hierarchical indexing.[^kim2019]

> [!question] Exercise 3 (L3)
> A genome reads `...ACCAG|GTAAGT......TTTCAG|GTCCA...`, where `|` marks the annotated exon-intron boundaries (exon 1 ends `ACCAG`, the intron is `GTAAGT...TTTCAG`, exon 2 starts `GTCCA`). A read contains `ACCAGGTCCA`. Find all placements of the junction that align the read without mismatch, the intron motif of each, and the one an aligner should report.

> [!success]- Solution
> The read is exon 1's `ACCAG` + exon 2's `GTCCA`. Splitting after read base 5 gives the annotated intron, motif `GT-AG`. Splitting after base 6 (`ACCAGG` | `TCCA`) works because the intron's first base G equals exon 2's first base G: the intron shifts right by one and reads `TA...GG`. Splitting after base 4 (`ACCA` | `GGTCCA`) works because exon 1's last base G equals the intron's last base G: the intron shifts left by one and reads `GG...CA`. All three have identical matches; only the first is canonical, so it is reported. Junction coordinates are therefore defined only up to such shifts unless a motif rule is applied.

> [!question] Exercise 4 (L3, Python)
> Extend the toy aligner: try a read and its reverse complement, report FLAG 0 or 16, POS, CIGAR and the transcript strand from the intron motifs (`GT-AG` gives +, `CT-AC` gives −, otherwise `?`). Run it on `r_j1_15_45`, on its reverse complement, and on the unspliced `r_exon3`.

> [!success]- Solution
> ```python
> def splice_strand(motifs: list[str]) -> str:
>     """Transcript strand implied by intron motifs read on the + strand of the genome."""
>     if motifs and all(m == "GT-AG" for m in motifs):
>         return "+"
>     if motifs and all(m == "CT-AC" for m in motifs):
>         return "-"
>     return "?"
>
>
> def align(read: str) -> tuple[int, int, str, str]:
>     """Try the read, then its reverse complement: (FLAG, POS, CIGAR, XS strand)."""
>     for flag, seq in ((0, read), (16, read.translate(COMP)[::-1])):
>         found = seeds(seq, sa, genome)
>         if found:
>             pos, cigar, motifs = stitch(found, genome, len(seq))
>             return flag, pos, cigar, splice_strand(motifs)
>     return 4, 0, "*", "?"
>
>
> r = reads["r_j1_15_45"]
> print(align(r), align(r.translate(COMP)[::-1]), align(reads["r_exon3"]))
> ```
> ```text
> (0, 686, '15M800N45M', '+') (16, 686, '15M800N45M', '+') (0, 2551, '60M', '?')
> ```
> The reverse-complemented read gets FLAG 16 but the same coordinates and the same transcript strand: the motif belongs to the genome, not to the read. An unspliced read carries no motif, hence `?`, as in the real outputs where only spliced reads have `XS`.

> [!question] Exercise 5 (L3)
> A gene has an intronless processed pseudogene elsewhere in the genome, identical over the exons. What will the aligners do with (a) a read inside one exon, (b) a read crossing an exon-exon junction? How does it bias the gene's count?

> [!success]- Solution
> (a) The read matches the gene and the pseudogene equally well: two alignments, `NH:i:2`, low MAPQ; counters that discard multi-mapping reads lose it.[^samtags] (b) It aligns contiguously to the pseudogene (no penalty for an intron) and with a gap to the gene; scoring can prefer the ungapped pseudogene alignment. Both effects move reads away from the parent gene, so its count is underestimated ([[Count Matrix]], [[Reverse Transcription#Errors and look-alikes]]).

## Mastery checklist

- [ ] 1 Recognized: I can state the spliced alignment problem and name STAR and HISAT2.
- [ ] 2 Understood: I can explain MMP seed search and stitching, hierarchical local indexes, the role of GT-AG motifs, and the `N` operation.
- [ ] 3 Practiced: I can decode spliced CIGARs by hand and run the toy aligner, including strand and short-overhang rescue.
- [ ] 4 Applied: I aligned a real RNA-seq sample with STAR or HISAT2, inspected junction tables and spliced reads in a genome browser, and checked the alignment statistics.
- [ ] 5 Explained: I can explain the failure modes (short overhangs, ambiguous junctions, pseudogenes, multimappers) and when pseudoalignment or long-read alignment is the better choice.

## References

[^dobin]: [[Dobin 2013 - STAR - Ultrafast Universal RNA-Seq Aligner]], *Bioinformatics* 29:15-21 (sequential MMP search in uncompressed suffix arrays, seed clustering and stitching).
[^kim2019]: [[Kim 2019 - Graph-Based Genome Alignment and Genotyping with HISAT2 and HISAT-Genotype]], *Nature Biotechnology* 37:907-915 (hierarchical graph FM index: global index plus 55,172 local indexes; more than 14.5 million variants).
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), treatment of RNA splicing (splice-site consensus, nearly invariant GU and AG intron ends).
[^mortazavi]: [[Mortazavi 2008 - Mapping and Quantifying Mammalian Transcriptomes by RNA-Seq]], *Nature Methods* 5:621-628 (splices detected by mapping splice-crossing reads).
[^samfields]: [[GA4GH hts-specs]], `SAMv1`, §1.4 "The alignment section: mandatory fields": CIGAR operations (`N`, skipped region from the reference; an intron for mRNA-to-genome alignment).
[^samtags]: [[GA4GH hts-specs]], `SAMtags`: `NH`, number of reported alignments for the query.
[^rsem]: [[Li 2011 - RSEM - Accurate Transcript Quantification from RNA-Seq Data]], *BMC Bioinformatics* 12:323.
[^gtn]: [[Galaxy Training Network - Training Material]], topic "Transcriptomics" ("Reference-based RNA-Seq data analysis", "1: RNA-Seq reads to counts").
