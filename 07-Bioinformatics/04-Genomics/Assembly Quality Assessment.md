---
aliases:
  - Assembly Evaluation
  - Assembly QC
  - Genome Assembly Quality Control
  - Évaluation de la qualité d'un assemblage
tags:
  - type/technique
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Genome Assembly]]"
  - "[[Quantile]]"
  - "[[Sequence Alignment]]"
  - "[[Ortholog]]"
related:
  - "[[Lander-Waterman Model]]"
  - "[[De Bruijn Graph]]"
  - "[[K-mer Spectrum]]"
  - "[[Scaffolding]]"
  - "[[Long-Read Assembly]]"
  - "[[Structural Variant]]"
  - "[[Repeat Masking]]"
  - "[[Gene Annotation]]"
  - "[[Divide and Conquer]]"
projects: []
sources:
  - "[[Gurevich 2013 - QUAST - Quality Assessment Tool for Genome Assemblies]]"
  - "[[Simão 2015 - BUSCO - Assessing Genome Assembly and Annotation Completeness with Single-Copy Orthologs]]"
  - "[[Lander 2001 - Initial Sequencing and Analysis of the Human Genome]]"
  - "[[Galaxy Training Network - Training Material]]"
---

# Assembly Quality Assessment

> [!abstract]
> Assembly quality assessment scores a draft genome on three independent questions: is it in long pieces (contiguity), are the pieces joined correctly (correctness), and are the expected genes there (completeness)?

## Purpose

An assembler always returns contigs, whether the reads allowed a faithful reconstruction or not ([[Genome Assembly]]). Assessment decides whether a draft is good enough to annotate, publish or compare, and which of several assemblies (assemblers, parameters, read types) to keep. No single number answers this: contiguity statistics, alignment to a reference and conserved-gene searches measure different failure modes.[^quastpaper][^busco]

## Why it matters

- **Choosing between assemblies.** The Galaxy "Genome Assembly Quality Control" tutorial assembles one yeast strain with two long-read assemblers and shows that one of them is problematic, something that the statistics of the assembly alone would not have revealed without a reference.[^gtnqc]
- **Everything downstream inherits the errors.** A misjoin looks like a [[Structural Variant]]; a missing region looks like a gene loss; a duplicated region inflates gene families. [[Gene Annotation]] is only as complete as the assembly it runs on.
- **Reporting.** Genome papers and databases summarize assemblies with contiguity (N50 and relatives) and gene completeness (BUSCO); reading those numbers critically is part of reusing any public genome.[^busco]

## Principle

### Contiguity: Nx, NGx, Lx, auN

N50 is the length-weighted median of contig lengths ([[Quantile#N50: a length-weighted median]]),[^lander] and it can be inflated by discarding short contigs (Exercise 4 of [[Quantile]]). Its relatives fix specific weaknesses:[^quast]

| Metric | Denominator | Counted pieces | Needs a reference? |
|---|---|---|---|
| Nx (N50 for $x = 50$) | assembly length | contigs | no |
| NGx | **reference genome** length | contigs | yes (or an estimated genome size) |
| Lx, LGx | as above | **number** of contigs needed to reach $x$ % | as above |
| NAx, NGAx | as above | **aligned blocks**: contigs cut at misassemblies, unaligned bases removed | yes |
| auN | assembly length | contigs, every one weighted (area under the Nx curve) | no |

The QUAST manual recommends auN over N50 when one number must summarize contiguity, because it is more stable and less affected by jumps in contig lengths (Exercise 5).[^quast]

### Correctness: alignment to a reference

With a reference genome of the same or a close species, the contigs are aligned to it (Minimap2 in the current QUAST pipeline, Nucmer in the 2013 version).[^quast][^quastpaper] A **misassembly** is a breakpoint inside a contig where the left and right flanking sequences align inconsistently: more than 1 kbp apart or overlapping by more than 1 kbp, on different strands, or on different chromosomes.[^quast]

![[assembly-misassembly-types.svg]]

QUAST names the three cases **relocation**, **translocation** and **inversion**. Smaller inconsistencies (a gap or overlap between 200 bp, taken as the maximum indel length, and 1 kbp, on the same strand and chromosome) are **local misassemblies**, counted separately.[^quast] The same alignments give base-level error rates (mismatches and indels per 100 kbp, where true SNPs and sequencing errors are not distinguished), the **genome fraction** (percentage of reference bases covered by at least one alignment) and the **duplication ratio** (aligned assembly bases divided by aligned reference bases; above 1 when repeat copies are overestimated or contigs overlap).[^quast]

### Completeness: conserved single-copy genes

BUSCO searches an assembly (or an annotation) for genes expected in one copy: groups of orthologs from OrthoDB that are single-copy in at least 90 % of the species of a lineage ([[Ortholog]]). Each searched gene is reported as **complete** (single-copy or **duplicated**), **fragmented** or **missing**, written C[S, D], F, M with $n$ the number of genes searched.[^busco] The motivation was explicit: N50-like measures say nothing about gene content.[^busco]

## Protocol overview

```mermaid
flowchart LR
    A["assembly FASTA<br/>(contigs or scaffolds)"] --> C["contiguity<br/>Nx, Lx, auN"]
    A --> R{"reference<br/>available?"}
    R -- yes --> Q["align to reference<br/>misassemblies, NGA50,<br/>genome fraction, duplication"]
    R -- no --> K["k-mers of the reads<br/>(reference-free)"]
    A --> B["BUSCO with a lineage set<br/>C[S,D], F, M"]
    C & Q & K & B --> D["compare assemblies<br/>on a common denominator"]
```

Typical tools: QUAST for contiguity and reference-based correctness, BUSCO for completeness, a k-mer tool such as Merqury when no reference exists; the Galaxy tutorial runs all three on the same assemblies.[^gtnqc]

## Data produced

- A **metrics table**, one column per assembly: total length, number of contigs, Nx, NGx, Lx, auN, and with a reference the misassembly counts, genome fraction, duplication ratio, NGAx, mismatch and indel rates; optionally gene counts from a built-in gene finder (GeneMarkS for prokaryotes, GeneMark-ES for eukaryotes).[^quast]
- A **misassembly report**: for every breakpoint, its type and the two alignments around it.[^quast]
- A **BUSCO short summary** (C, S, D, F, M percentages and $n$) and the list of missing genes.[^busco][^gtnqc]

## Analysis

1. **Compare on a common denominator.** NGx uses the genome size, so discarding short contigs cannot raise it; quote the same lineage set and the same reference for every assembly.
2. **Read contiguity together with correctness.** A higher NG50 with more misassemblies may only reflect aggressive joining; NGA50 counts only correctly joined sequence (Exercise 3).
3. **Read completeness as a profile.** High M or F with good contiguity points to missing or erroneous sequence (frameshifting indels break genes into fragments); high D in a haploid or collapsed-diploid assembly points to the same region assembled twice, because by construction these genes are rarely duplicated.
4. **Check the unexplained.** Fully unaligned contigs may be contamination, organelles or sequence absent from the reference.

## Advanced (L3)

**A misassembly is relative to a reference.** The reference comes from another individual or strain, so a real inversion or translocation between the two genomes is reported as a misassembly. QUAST can match breakpoints to structural variants supplied by the user, and it flags misassemblies possibly caused by transposable elements as natural differences rather than errors; both are excluded from the main count.[^quast] Breakpoints at scaffold gaps (at least 10 consecutive `N`) are counted as scaffold misassemblies, distinct from contig misassemblies, because the error lies in [[Scaffolding]], not in the contig sequence.[^quast]

**Thresholds scale with genomes.** The 1 kbp extensive-misassembly threshold becomes 7 kbp in QUAST-LG, the version for large genomes; the original design targeted genomes below about one hundred megabases.[^quast]

**Gene sets have a phylogenetic bias.** BUSCO is calibrated on the species in OrthoDB: it can underestimate the completeness of a genome from a poorly represented group, and lineages with extensive gene loss, such as microsporidia, score low even when assembled well.[^gtnqc]

## Frontier (M1)

**Reference-free evaluation with k-mers.** Merqury compares the k-mers of an assembly with those of unassembled high-accuracy reads: assembly k-mers absent from the reads reveal base errors, read k-mers absent from the assembly reveal missing sequence, and with parental reads (trios) it measures haplotype-specific completeness, phase blocks and switch errors.[^gtnqc] The logic links to the [[K-mer Spectrum]]: under independent errors, a k-mer is correct only if all its $k$ bases are, which converts the fraction of unsupported k-mers into a per-base error rate and a Phred-scaled quality value (Exercise 6). QUAST also reports a k-mer completeness against the reference: the percentage of the reference's unique k-mers found in the assembly.[^quast]

## Mathematical representation

Let contig lengths be sorted $\ell_{(1)} \ge \ell_{(2)} \ge \dots \ge \ell_{(m)}$, with assembly length $T = \sum_i \ell_i$ and reference length $G$.

- $\mathrm{N}x = \ell_{(j^*)}$ with $j^* = \min\{ j : \sum_{i \le j} \ell_{(i)} \ge \tfrac{x}{100} T\}$, and $\mathrm{L}x = j^*$. NGx and LGx replace $T$ by $G$; they are undefined when $T < \tfrac{x}{100} G$.
- **auN.** The Nx curve $x \mapsto \mathrm{N}x$ is a step function: contig $i$ holds the fraction $\ell_i / T$ of the bases and has height $\ell_i$, so the area under it is $\mathrm{auN} = \sum_i \ell_i \cdot \frac{\ell_i}{T} = \frac{\sum_i \ell_i^2}{\sum_i \ell_i}$, the length of the contig containing a uniformly random assembled base, on average. A small change in one contig changes auN slightly but can move N50 to another contig.
- **Aligned blocks.** Cut each contig at its extensive breakpoints and drop unaligned bases: block lengths $b_1, \dots, b_q$; NGA50 applies the NG50 formula to them.
- **Genome fraction and duplication.** With $A_{\mathrm{ref}} \subseteq$ reference positions covered by at least one alignment and $A_{\mathrm{asm}}$ the number of aligned assembly bases, $\mathrm{GF} = |A_{\mathrm{ref}}| / G$ and $\mathrm{DR} = A_{\mathrm{asm}} / |A_{\mathrm{ref}}|$.
- **BUSCO.** With counts $S, D, F, M$ over $n = S + D + F + M$ genes, $C = (S + D)/n$.

## Computational representation

A self-contained evaluator on an invented assembly of 8 contigs aligned to an invented 1 Mb reference with two chromosomes (0-based, half-open coordinates). The breakpoint rule follows the QUAST criteria in simplified form: one inconsistency value per junction, compared with the 1 kbp and 200 bp thresholds.

```python
from collections import defaultdict

def nx(lengths, x=50, total=None):
    """(Nx, Lx); with total = genome size it gives (NGx, LGx). None if never reached."""
    total = sum(lengths) if total is None else total
    acc = 0
    for rank, length in enumerate(sorted(lengths, reverse=True), start=1):
        acc += length
        if 100 * acc >= x * total:
            return length, rank
    return None, None

def aun(lengths):
    """Area under the Nx curve: sum(l^2) / sum(l)."""
    return sum(l * l for l in lengths) / sum(lengths)

# Invented alignments of contigs to an invented reference (0-based, half-open):
# contig: [(q_start, q_end, chrom, r_start, r_end, strand), ...] sorted by q_start
GENOME = {"chrA": 600_000, "chrB": 400_000}
CONTIG_LEN = {"c1": 420_000, "c2": 250_000, "c3": 180_000, "c4": 90_000,
              "c5": 45_000, "c6": 15_000, "c7": 6_000, "c8": 20_000}
ALN = {
    "c1": [(0, 300_000, "chrA", 0, 300_000, "+"), (300_000, 420_000, "chrB", 0, 120_000, "+")],
    "c2": [(0, 150_000, "chrA", 300_000, 450_000, "+"), (150_000, 250_000, "chrA", 455_000, 555_000, "+")],
    "c3": [(0, 100_000, "chrB", 120_000, 220_000, "+"), (100_000, 180_000, "chrB", 220_000, 300_000, "-")],
    "c4": [(0, 40_000, "chrB", 309_600, 349_600, "+"), (40_000, 90_000, "chrB", 350_000, 400_000, "+")],
    "c5": [(0, 45_000, "chrA", 555_000, 600_000, "+")],
    "c6": [(0, 15_000, "chrA", 290_000, 305_000, "+")],       # extra copy of a region
    "c7": [],                                                  # unaligned (contaminant?)
    "c8": [(0, 8_000, "chrA", 100_000, 108_000, "+"), (8_000, 20_000, "chrA", 480_000, 492_000, "+")],
}
EXTENSIVE, LOCAL = 1_000, 200        # QUAST default thresholds (bp)

def breakpoint(a, b):
    """Classify the junction between consecutive alignments a, b of one contig."""
    if a[2] != b[2]:
        return "translocation"
    if a[5] != b[5]:
        return "inversion"
    contig_gap = b[0] - a[1]
    ref_gap = b[3] - a[4] if a[5] == "+" else a[3] - b[4]
    d = abs(ref_gap - contig_gap)            # how far the right flank is from where it should be
    return "relocation" if d > EXTENSIVE else "local" if d > LOCAL else None

def evaluate(contig_len, aln, genome):
    events, blocks, covered = defaultdict(int), [], defaultdict(list)
    aligned_asm = 0
    for contig, hits in aln.items():
        block = 0
        for i, h in enumerate(hits):
            if i and (kind := breakpoint(hits[i - 1], h)):
                events[kind] += 1
                if kind != "local":                 # extensive: start a new aligned block
                    blocks.append(block)
                    block = 0
            block += h[1] - h[0]
            aligned_asm += h[1] - h[0]
            covered[h[2]].append((h[3], h[4]))
        if block:
            blocks.append(block)
    ref_aligned = 0
    for ivs in covered.values():                     # union of reference intervals
        end = -1
        for s, e in sorted(ivs):
            s = max(s, end)
            if e > s:
                ref_aligned += e - s
                end = e
    G = sum(genome.values())
    lengths = list(contig_len.values())
    return {"total": sum(lengths), "N50/L50": nx(lengths), "NG50/LG50": nx(lengths, total=G),
            "NGA50/LGA50": nx(blocks, total=G), "auN": round(aun(lengths)),
            "misassemblies": dict(events),
            "genome_fraction_%": round(100 * ref_aligned / G, 2),
            "duplication_ratio": round(aligned_asm / ref_aligned, 4),
            "unaligned_contigs": [c for c, h in aln.items() if not h]}

for k, v in evaluate(CONTIG_LEN, ALN, GENOME).items():
    print(f"{k:20s} {v}")

def busco_summary(status):
    """status: one of 'S', 'D', 'F', 'M' per searched BUSCO gene."""
    n = len(status)
    pct = {c: 100 * status.count(c) / n for c in "SDFM"}
    return (f"C:{pct['S'] + pct['D']:.1f}%[S:{pct['S']:.1f}%,D:{pct['D']:.1f}%],"
            f"F:{pct['F']:.1f}%,M:{pct['M']:.1f}%,n:{n}")

print(busco_summary("S" * 176 + "D" * 8 + "F" * 6 + "M" * 10))   # invented statuses
```

Output:

```text
total                1026000
N50/L50              (250000, 2)
NG50/LG50            (250000, 2)
NGA50/LGA50          (120000, 3)
auN                  274938
misassemblies        {'translocation': 1, 'relocation': 2, 'inversion': 1, 'local': 1}
genome_fraction_%    98.5
duplication_ratio    1.0355
unaligned_contigs    ['c7']
C:92.0%[S:88.0%,D:4.0%],F:3.0%,M:5.0%,n:200
```

Real evaluators add what this sketch leaves out: ambiguous alignments of repeat contigs, scaffold gaps, and many alignments per contig resolved into the best consistent set.[^quast]

## Worked example

> [!example] Reading the report of the invented assembly
> 1. **Contiguity looks good.** 1,026 kb assembled for a 1,000 kb genome; N50 = NG50 = 250 kb, reached with 2 contigs.
> 2. **Correctness lowers it.** Four extensive misassemblies: c1 joins chrA to chrB (translocation), c3 flips its second half (inversion), c2 and c8 jump along chrA (relocations). Cutting at these breakpoints leaves blocks of 300, 150, 120, 100, ... kb: NGA50 = 120 kb, less than half the NG50. The 400 bp jump in c4 is only a local misassembly and does not cut the contig.
> 3. **Coverage and redundancy.** 98.5 % of the reference is covered; the duplication ratio of 1.036 is the excess of aligned over covered bases (35 kb): c6 is a second copy of chrA 290-305 kb, and both pieces of c8 repeat regions already in c1 and c2. Contig c7 aligns nowhere: check it for contamination before discarding it.
> 4. **Completeness.** In the invented BUSCO run, 92 % of 200 genes are complete, 4 % of them duplicated, which would be consistent with redundant contigs such as c6.
> 5. **Verdict.** Before annotating, split the four misjoined contigs or reassemble; a high N50 alone would have hidden all of this.

## Limitations and biases

> [!warning] Every axis has a blind spot
> - **Contiguity** ignores correctness: joining contigs at random raises N50 and NG50 (Exercise 3).
> - **Reference-based** metrics need a close reference and confuse real structural differences with errors; they are blind in regions absent from the reference.[^quast]
> - **BUSCO** samples a few hundred to a few thousand conserved genes (about 2,100 for yeast in the Galaxy tutorial): it is silent about repeats, non-coding regions and lineage-specific genes, and biased by the species in OrthoDB.[^busco][^gtnqc]
> - **k-mer** methods need accurate reads and assume errors are independent across bases.

## Common misconceptions

> [!warning] "The assembly with the highest N50 is the best"
> N50 rewards joins, correct or not, and depends on its denominator. Compare NG50 or NGA50 on the same genome size, together with misassemblies and completeness.

> [!warning] "Every misassembly reported by QUAST is an assembly error"
> The reference is another genome. Inversions, translocations and transposable-element insertions that differ between strains appear as misassemblies; confirm with reads spanning the breakpoint or a second reference.[^quast]

> [!warning] "BUSCO 98 % complete means the genome is 98 % complete"
> It means 98 % of a set of conserved single-copy genes were found complete. Repeats, centromeres and fast-evolving genes are not sampled.[^busco]

## History and variants

The N50 length was defined for the draft human genome as the largest length $L$ such that half of all nucleotides lie in contigs of size at least $L$.[^lander] QUAST (2013) gathered contiguity and reference-based metrics in one tool, with or without a reference, so that it also serves previously unsequenced species; it aligned contigs with Nucmer from MUMmer 3.23.[^quastpaper] QUAST-LG extended it to large genomes, and current versions align with Minimap2 and report auN and k-mer metrics.[^quast] BUSCO (2015) added gene-content completeness from OrthoDB single-copy orthologs, for assemblies and annotations.[^busco] k-mer evaluation against the reads (Merqury) removed the need for a reference.[^gtnqc]

## Exercises

> [!question] Exercise 1 (L2)
> Contigs of 80, 60, 40, 30, 20, 10 and 10 kb (invented). Compute N50 and L50, then NG50 and LG50 for an expected genome size of 300 kb. Why are they different?

> [!success]- Solution
> Total 250 kb, half 125: running sums 80, 140, so N50 = 60 kb, L50 = 2. Half of 300 kb is 150: running sums 80, 140, 180, so NG50 = 40 kb, LG50 = 3. The assembly is shorter than the genome (50 kb missing or collapsed), and only NG50 sees it. `nx([80, 60, 40, 30, 20, 10, 10])` returns `(60, 2)` and `nx(..., total=300)` returns `(40, 3)`.

> [!question] Exercise 2 (L2)
> A haploid fungal assembly reports, in BUSCO notation, C:96.0%[S:81.0%,D:15.0%],F:1.5%,M:2.5%,n:758 (invented). Which number is suspicious and what would you check?

> [!success]- Solution
> D = 15 %: about 114 genes that are single-copy in at least 90 % of the lineage appear twice.[^busco] A real duplication of that many conserved genes is unlikely; more likely the assembly contains the same regions twice (unmerged haplotypes in a heterozygous isolate, or overlapping contigs). Check the duplication ratio against a reference, the coverage of the duplicated contigs (half depth suggests separated haplotypes) and the [[K-mer Spectrum]] for heterozygosity.

> [!question] Exercise 3 (L2, Python)
> An honest assembly of a 1,000 kb genome has contigs of 240, 230, 180, 150, 100 and 100 kb (invented). An aggressive assembler wrongly joins the 230 and 180 kb contigs. Compute NG50 for both assemblies and NGA50 for the aggressive one, using `nx` from the code above.

> [!success]- Solution
> ```python
> honest = [240, 230, 180, 150, 100, 100]
> joined = [240, 410, 150, 100, 100]           # 230 + 180 joined at a misassembly
> print(nx(honest, total=1000), nx(joined, total=1000))   # NG50 honest, NG50 joined
> # (180, 3) (240, 2)
> ```
> The wrong join raises NG50 from 180 to 240 kb. NGA50 cuts the joined contig back at its breakpoint, so its blocks are the honest contigs and NGA50 = 180 kb: the apparent gain was entirely an error.

> [!question] Exercise 4 (L3)
> An *Arabidopsis* accession is assembled and compared with the Col-0 reference. QUAST reports one inversion misassembly of 1.2 Mb. Give two ways to decide whether it is an assembly error or a real inversion between accessions.

> [!success]- Solution
> (1) Map the accession's own long reads, or read pairs, to the assembly: if many reads span the breakpoint continuously, the assembled junction exists in the genome; an error would show a coverage drop or clipped reads there. (2) Compare with an independent assembly or a second reference of a related accession, or supply known structural variants so the evaluator matches the breakpoint to them; QUAST then counts it as a structural variation, not a misassembly.[^quast] Real inversions are expected between accessions ([[Structural Variant]]).

> [!question] Exercise 5 (L3, Python)
> Two invented assemblies of 1,000 kb: `a = [300, 199, 101, 100, 100, 100, 100]` and `b = [300, 201, 99, 100, 100, 100, 100]` (kb). Compute N50 and auN. What does this show?

> [!success]- Solution
> ```python
> a = [300, 199, 101, 100, 100, 100, 100]
> b = [300, 201, 99, 100, 100, 100, 100]
> print(nx(a), nx(b), round(aun(a), 1), round(aun(b), 1))
> # (101, 3) (201, 2) 179.8 180.2
> ```
> Moving 2 kb between two contigs doubles N50 (101 → 201 kb) because the half-way point jumps from one contig to the next, while auN moves by 0.2 %. N50 is a single quantile of a step function; auN integrates the whole curve, which is why the QUAST manual prefers it as a one-number summary.[^quast]

> [!question] Exercise 6 (M1)
> A k-mer evaluation finds that a fraction $f$ of the assembly's $k$-mers never occur in the reads. Assuming independent base errors at rate $e$ and reads that contain every true k-mer, derive $e$ and the quality value $\mathrm{QV} = -10 \log_{10} e$. Evaluate for $f = 10^{-3}$ and $10^{-5}$, with $k = 21$ and $31$.

> [!success]- Solution
> A k-mer is correct with probability $(1 - e)^k = 1 - f$, so $e = 1 - (1 - f)^{1/k} \approx f / k$.
> ```python
> import math
> for f in (1e-3, 1e-5):
>     for k in (21, 31):
>         e = 1 - (1 - f) ** (1 / k)
>         print(f, k, f"{e:.3g}", round(-10 * math.log10(e), 1))
> # 0.001 21 4.76e-05 43.2
> # 0.001 31 3.23e-05 44.9
> # 1e-05 21 4.76e-07 63.2
> # 1e-05 31 3.23e-07 64.9
> ```
> QV 43 means about one error per 21 kb. The estimate is only as good as its assumptions: a true k-mer missing from the reads (low coverage, sequencing bias) is counted as an error, and errors clustered in homopolymers are not independent.

## Mastery checklist

- [ ] 1 Recognized: I can name the three axes (contiguity, correctness, completeness) and one metric for each.
- [ ] 2 Understood: I can explain NG50 versus N50 versus NGA50, the three misassembly types, and the BUSCO categories C, S, D, F, M.
- [ ] 3 Practiced: I can compute Nx, Lx, auN, aligned blocks, genome fraction and duplication ratio in Python and interpret a BUSCO summary.
- [ ] 4 Applied: I ran QUAST and BUSCO on two real assemblies of the same genome (for example the Galaxy tutorial data) and chose one with written reasons.
- [ ] 5 Explained: I can teach why each metric can be gamed or misread, how real structural differences masquerade as misassemblies, and when a k-mer evaluation is the only option.

## References

[^quastpaper]: [[Gurevich 2013 - QUAST - Quality Assessment Tool for Genome Assemblies]], *Bioinformatics* 29(8):1072-1075: evaluation with and without a reference, Nucmer alignments, use for previously unsequenced species.
[^quast]: [[Gurevich 2013 - QUAST - Quality Assessment Tool for Genome Assemblies]], QUAST 5.3.0 manual, section 3.1 "Metrics" (3.1.1 summary metrics, 3.1.2 misassemblies): Nx, NGx, Lx, auN, NAx and NGAx, misassembly and local misassembly criteria, genome fraction, duplication ratio, k-mer metrics, QUAST-LG threshold.
[^busco]: [[Simão 2015 - BUSCO - Assessing Genome Assembly and Annotation Completeness with Single-Copy Orthologs]], *Bioinformatics* 31(19):3210-3212: OrthoDB single-copy ortholog sets, C, D, F, M notation, motivation.
[^lander]: [[Lander 2001 - Initial Sequencing and Analysis of the Human Genome]], *Nature* 409:860-921, definition of the N50 length of an assembly.
[^gtnqc]: [[Galaxy Training Network - Training Material]], topic "Assembly", tutorial "Genome Assembly Quality Control" (QUAST, BUSCO and Merqury on two yeast assemblies; BUSCO bias for groups poorly represented in OrthoDB).
