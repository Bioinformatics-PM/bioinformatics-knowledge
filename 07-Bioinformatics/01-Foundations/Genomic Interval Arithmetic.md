---
aliases:
  - Interval Arithmetic
  - Genome Arithmetic
  - Genomic Range Operations
  - Interval Set Operations
  - bedtools operations
  - Arithmétique des intervalles génomiques
tags:
  - type/concept
  - domain/bioinformatics
  - domain/computer-science
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Genomic Coordinate System]]"
  - "[[BED Format]]"
  - "[[Set]]"
  - "[[Sorting]]"
related:
  - "[[Interval Tree]]"
  - "[[Genomic File Indexing]]"
  - "[[GFF Format]]"
  - "[[VCF Format]]"
  - "[[SAM Format]]"
  - "[[Sequencing Coverage]]"
  - "[[Jaccard Index]]"
  - "[[Permutation Test]]"
projects:
  - "[[09-genome-browser]]"
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Quinlan 2010 - BEDTools - A Flexible Suite of Utilities for Comparing Genomic Features]]"
  - "[[Layer 2012 - Binary Interval Search]]"
  - "[[Bioinformatics Data Skills (Buffalo)]]"
  - "[[GA4GH hts-specs]]"
  - "[[Sequence Ontology GFF3 Specification]]"
---

# Genomic Interval Arithmetic

> [!abstract]
> Genomic interval arithmetic treats a set of features (peaks, exons, reads, variants) as a set of bases on the genome and answers questions with set operations: which features overlap, what is their union, what is left after removing a mask, how many times is each base covered.

## Definition

**Genomic interval arithmetic** is the family of operations on collections of intervals on chromosomes: the overlap test between two records, and the set operations on the bases they cover, namely **intersection**, **union** (merge), **difference** (subtract) and **complement**, plus **coverage** (how many records cover each base) and **nearest feature**. BEDTools packaged these operations as composable command-line tools for features in BED and GFF files and alignments in BAM files;[^quinlan] the same operations on "genomic ranges" exist in R and Python libraries.[^buffalo] Intervals are 0-based and half-open, as in [[BED Format]].[^bed]

## Why it matters

- **Most annotation questions are overlaps.** Which [[ChIP-Seq]] peaks fall in promoters, which variants hit exons, which reads cover the capture targets of an [[Exome Sequencing]] panel: each is an intersection between two interval files.[^quinlan]
- **Masking and filtering.** Removing peaks in a blacklist, or keeping only callable regions, is a subtraction; reporting "genes with no peak" is a record-level anti-join.
- **Coverage.** Depth and breadth of [[Sequencing Coverage]] are computed by sweeping the alignments of a [[SAM Format|BAM]] file over the target intervals.
- **Silent errors.** Two subtly different questions ("how many peaks overlap a gene?" and "how many bases of peaks lie in genes?") give different numbers from the same files, and a 1-based GFF or VCF coordinate used as if it were BED shifts every answer by one base.

## Core (L2)

![[genomic-interval-set-operations.svg]]

### Two views: records and bases

An interval file can be read in two ways, and every operation belongs to one of them:

- **Record view.** Each line is an object with a name. Questions return records or pairs of records: "peaks that overlap at least one gene", "pairs (peak, gene) that overlap". Overlapping records stay separate, and one record can pair with several.
- **Base view.** The file is the set of bases covered by at least one line. Questions return new intervals: the union (merge), the bases in both files, the bases of A outside B. Names and duplicates disappear.

The figure shows both: depth counts records (the p1-p2 overlap counts twice), while merge, intersection, difference and complement act on bases.

### The overlap test

Two intervals on the same chromosome, $[a, b)$ and $[c, d)$ with $a < b$ and $c < d$, share at least one base if and only if

$$a < d \quad \text{and} \quad c < b,$$

and the shared part is $[\max(a, c), \min(b, d))$, of length $\max(0, \min(b, d) - \max(a, c))$. **Book-ended** intervals, where $b = c$, share no base: $[100, 200)$ ends at base 200 (1-based) and $[200, 300)$ starts at base 201.[^bed] They are contiguous, so their union is the single interval $[100, 300)$.

> [!tip] In plain words
> Each interval must start before the other one ends. $[10, 20)$ and $[15, 30)$ overlap, because 10 is before 30 and 15 is before 20. If one condition fails, one interval lies entirely before the other.

### The operations

| Operation | View | Result on A and B | bedtools name[^quinlan] |
|---|---|---|---|
| overlap pairs | record | every pair $(r_A, r_B)$ that shares a base | `intersect` |
| A with / without overlap | record | the A records that overlap (or do not overlap) any B record | `intersect` |
| merge | base | union of A as disjoint intervals | `merge` |
| intersection | base | bases in A and in B | `intersect` |
| subtract | base | bases in A not in B | `subtract` |
| complement | base | bases of the genome not in A (needs chromosome lengths) | `complement` |
| coverage | both | depth at each base, or covered fraction of each A record by B | `coverage` |
| closest | record | for each A record, the nearest B record, overlapping or not | `closest` |

The utilities were designed to be chained with each other and with Unix commands.[^quinlan] Option names change between releases; the semantics in this table are what to check in the documentation of the version you run.

### Sort first, then sweep

With both files sorted by chromosome then start, which the BED recommendations ask for,[^bed] most operations become one pass over each file: merge walks the sorted list and extends the current interval while the next one starts at or before its end; intersection advances two pointers; coverage sweeps $+1$ at each start and $-1$ at each end. Recent versions of BEDTools and BEDOPS sweep through pre-sorted inputs this way, keeping only the intervals in progress,[^layer] which is why tools ask for sorted files and why two files must use the same chromosome order. Overlap queries against a fixed annotation use an [[Interval Tree]] or a binning index instead ([[Genomic File Indexing]]).

### Mixing coordinate conventions

GFF3 start and end are 1-based and closed,[^gff] VCF `POS` is 1-based,[^vcf] BED is 0-based half-open.[^bed] Convert everything to half-open before any operation ([[Genomic Coordinate System]]):

- GFF feature `start..end` → $[\text{start} - 1, \text{end})$;
- VCF record at `POS` with reference allele `REF` → $[\text{POS} - 1, \text{POS} - 1 + |\text{REF}|)$, so a SNV is a 1-base interval and a deletion spans all its reference bases.

## Advanced (L3)

- **Cost.** Comparing every pair is $O(nm)$. Sorting costs $O((n + m)\log(n + m))$, after which merge, intersection, subtraction and coverage are linear in input plus output. Reporting overlap pairs cannot beat the output size $k$, which reaches $nm$ when every interval overlaps every other (all $[0, 1000)$, say): tools are output-sensitive at best. Counting overlaps is cheaper than listing them, by binary search on sorted starts and ends.[^layer] Streaming over sorted files keeps memory proportional to the intervals in progress, not to the file.[^layer]
- **Strand and fractions.** Real questions add conditions: same strand (a transcript and an antisense read do not "overlap" for stranded RNA-seq), a minimum overlap length, or a minimum fraction of each interval. **Reciprocal overlap** requires the shared length to be at least a fraction $f$ of both intervals, so a small call inside a large one does not count as the same event (Exercise 5).
- **Similarity of two tracks.** The base-level [[Jaccard Index]] $|A \cap B| / |A \cup B|$ summarizes how much two interval sets share. Whether an overlap is *more than expected* is a separate, statistical question: the answer depends on a null model that places intervals at random while respecting their lengths, chromosomes and unmappable regions, usually by shuffling ([[Permutation Test]]). A naive null that allows intervals in gaps of the assembly inflates significance.

## Mathematical representation

- A chromosome of length $L_c$ has bases $\{0, \dots, L_c - 1\}$ (0-based). A record $r = (c, s, e)$ with $0 \le s < e \le L_c$ denotes the base set $I_r = \{s, \dots, e - 1\}$, of size $e - s$.
- A file $A$ (a multiset of records) has base set $\beta(A) = \bigcup_{r \in A} I_r$. **Normal form**: $\beta(A)$ is written uniquely as a sorted list of disjoint intervals $[s_1, e_1), [s_2, e_2), \dots$ with $e_i < s_{i+1}$ (strictly: touching intervals are joined). Merge computes it.
- Base operations: $A \cap B := \beta(A) \cap \beta(B)$, $A \setminus B := \beta(A) \setminus \beta(B) = \beta(A) \cap \overline{\beta(B)}$, $\overline{A} := G \setminus \beta(A)$ with $G$ the genome. Hence $|\beta(A)| = |A \cap B| + |A \setminus B|$.
- Overlap relation $r \sim r' \iff c = c' \wedge s < e' \wedge s' < e$. Record semi-join: $\{r \in A : \exists r' \in B, r \sim r'\}$; anti-join: its complement in $A$.
- Coverage: $d_A(x) = |\{r \in A : x \in I_r\}|$. Breadth at threshold $k$ on a target $T$: $|\{x \in T : d(x) \ge k\}| / |T|$; mean depth $\frac{1}{|T|}\sum_{x \in T} d(x)$. $d_A$ is piecewise constant, changing only at the starts and ends of records.

## Computational representation

Standard-library implementations on invented data (7 records on two toy chromosomes). Records are tuples `(chrom, start, end, name)`, as read from a BED file ([[BED Format]]); every base operation returns the normal form.

```python
from collections import defaultdict
from itertools import groupby

def merge(ivs):
    """Normal form: sorted, disjoint, non-touching (chrom, start, end) intervals."""
    out = []
    for c, s, e, *_ in sorted(ivs):
        if out and out[-1][0] == c and s <= out[-1][2]:   # overlapping or book-ended
            out[-1][2] = max(out[-1][2], e)
        else:
            out.append([c, s, e])
    return [tuple(x) for x in out]

def intersect(a, b):
    """Bases in both sets, by a two-pointer sweep over the two normal forms."""
    a, b, i, j, out = merge(a), merge(b), 0, 0, []
    while i < len(a) and j < len(b):
        (ca, sa, ea), (cb, sb, eb) = a[i], b[j]
        if ca != cb:
            i, j = (i + 1, j) if ca < cb else (i, j + 1)
            continue
        s, e = max(sa, sb), min(ea, eb)
        if s < e:
            out.append((ca, s, e))
        i, j = (i + 1, j) if ea < eb else (i, j + 1)
    return out

def complement(ivs, sizes):
    """Bases of the genome (chrom -> length) not in ivs."""
    by = defaultdict(list)
    for c, s, e in merge(ivs):
        by[c].append((s, e))
    out = []
    for c in sorted(sizes):
        cur = 0
        for s, e in by[c]:
            if s > cur:
                out.append((c, cur, s))
            cur = e
        if cur < sizes[c]:
            out.append((c, cur, sizes[c]))
    return out

def subtract(a, b, sizes):
    """A \\ B = A intersected with the complement of B."""
    return intersect(a, complement(b, sizes))

def depth(ivs):
    """Coverage as (chrom, start, end, depth) pieces with depth >= 1: a sweep over +1/-1 events."""
    ev, out, d, prev = defaultdict(int), [], 0, None
    for c, s, e, *_ in ivs:
        ev[c, s] += 1; ev[c, e] -= 1
    for c, x in sorted(k for k, v in ev.items() if v):     # depth is 0 between chromosomes
        if d > 0:
            out.append((c, prev, x, d))
        d, prev = d + ev[c, x], x
    return out

def overlap_pairs(a, b):
    """Record pairs sharing at least one base: sort both, sweep A, keep the B records still open."""
    out, b_by = [], defaultdict(list)
    for r in sorted(b):
        b_by[r[0]].append(r)
    for c, group in groupby(sorted(a), key=lambda r: r[0]):
        bs, j, active = b_by[c], 0, []
        for ra in group:
            while j < len(bs) and bs[j][1] < ra[2]:
                active.append(bs[j]); j += 1
            active = [rb for rb in active if rb[2] > ra[1]]   # ended before ra: gone for good
            out.extend((ra[3], rb[3]) for rb in active if rb[1] < ra[2])
    return out

size = lambda ivs: sum(e - s for _, s, e, *_ in ivs)

SIZES = {"chr1": 1000, "chr2": 500}                       # invented genome file
A = [("chr1", 100, 250, "p1"), ("chr1", 200, 300, "p2"), ("chr1", 600, 700, "p3"),
     ("chr2", 50, 120, "p4")]                                                # invented peaks
B = [("chr1", 0, 150, "g1"), ("chr1", 280, 650, "g2"), ("chr2", 300, 400, "g3")]  # invented genes

print("merge(A)     ", merge(A))
print("A & B        ", intersect(A, B))
print("A - B        ", subtract(A, B, SIZES))
print("complement(A)", complement(A, SIZES))
print("depth(A)     ", depth(A))
pairs = overlap_pairs(A, B)
hit = {p for p, _ in pairs}
print("pairs", pairs, "| with overlap", sorted(hit), "| without", [r[3] for r in A if r[3] not in hit])
inter, union = size(intersect(A, B)), size(merge(A + B))
print("bases |A|", size(merge(A)), "|B|", size(merge(B)), "|A&B|", inter, "|AuB|", union,
      "Jaccard", round(inter / union, 3))

import random                                               # check against brute force
rng = random.Random(7)
ra, rb = ([("chr1", s, s + rng.randint(1, w), f"{t}{i}") for i, s in enumerate(rng.sample(range(1000), n))]
          for t, n, w in (("a", 200, 50), ("b", 150, 80)))
brute = {(x[3], y[3]) for x in ra for y in rb if x[1] < y[2] and y[1] < x[2]}
print("sweep == brute force:", set(overlap_pairs(ra, rb)) == brute, len(brute), "pairs | |A| = |A&B| + |A-B|:",
      size(merge(ra)) == size(intersect(ra, rb)) + size(subtract(ra, rb, {"chr1": 1100})))
```

```text
merge(A)      [('chr1', 100, 300), ('chr1', 600, 700), ('chr2', 50, 120)]
A & B         [('chr1', 100, 150), ('chr1', 280, 300), ('chr1', 600, 650)]
A - B         [('chr1', 150, 280), ('chr1', 650, 700), ('chr2', 50, 120)]
complement(A) [('chr1', 0, 100), ('chr1', 300, 600), ('chr1', 700, 1000), ('chr2', 0, 50), ('chr2', 120, 500)]
depth(A)      [('chr1', 100, 200, 1), ('chr1', 200, 250, 2), ('chr1', 250, 300, 1), ('chr1', 600, 700, 1), ('chr2', 50, 120, 1)]
pairs [('p1', 'g1'), ('p2', 'g2'), ('p3', 'g2')] | with overlap ['p1', 'p2', 'p3'] | without ['p4']
bases |A| 370 |B| 620 |A&B| 120 |AuB| 870 Jaccard 0.138
sweep == brute force: True 1736 pairs | |A| = |A&B| + |A-B|: True
```

Chromosome names are compared as strings, so `chr10` sorts before `chr2`: harmless as long as every function sorts the same way, fatal if one file is sorted in another order and a streaming tool trusts it. `subtract` is written as an intersection with the complement, the identity of the Mathematical representation. The pair sweep is quadratic in the worst case through its `active` list; [[Interval Tree]] gives structures with guaranteed bounds.

## Worked example

> [!example] Coverage of one capture target (invented reads)
> Target exon `chr1 100 200`; five reads `[90,140) [110,160) [120,170) [150,210) [180,230)`. Questions: is every base covered, what fraction reaches 2× and 3×, what is the mean depth? With the functions of the Computational representation:
> ```python
> target = [("chr1", 100, 200, "exon1")]
> reads = [("chr1", s, e, f"r{i}") for i, (s, e) in
>          enumerate([(90, 140), (110, 160), (120, 170), (150, 210), (180, 230)], 1)]
> on_target = [(ts, te, d) for c, s, e, d in depth(reads)
>              for _, ts, te in intersect(target, [(c, s, e)])]
> print("depth on target", on_target)
> L = size(target)
> breadth = {k: sum(e - s for s, e, d in on_target if d >= k) / L for k in (1, 2, 3)}
> print("breadth >=1,2,3:", breadth, "| mean depth", sum((e - s) * d for s, e, d in on_target) / L)
> ```
> ```text
> depth on target [(100, 110, 1), (110, 120, 2), (120, 140, 3), (140, 150, 2), (150, 160, 3), (160, 170, 2), (170, 180, 1), (180, 200, 2)]
> breadth >=1,2,3: {1: 1.0, 2: 0.8, 3: 0.3} | mean depth 2.1
> ```
> 1. **Sweep.** Ten events (five starts, five ends) cut the line into pieces of constant depth; clipping them to the target keeps eight pieces.
> 2. **Breadth.** All 100 bases are covered; 80 reach depth 2 (all but `[100,110)` and `[170,180)`); 30 reach depth 3.
> 3. **Mean depth.** $(10 \cdot 1 + 10 \cdot 2 + 20 \cdot 3 + 10 \cdot 2 + 10 \cdot 3 + 10 \cdot 2 + 10 \cdot 1 + 20 \cdot 2)/100 = 2.1$. The reads' total length on target is also 210 bases: mean depth equals aligned bases on target divided by target length, which is how pipelines compute it without the sweep.

## Common misconceptions

> [!warning] "Overlap counts and base counts answer the same question"
> "3 of 4 peaks overlap genes" (record view) and "120 of 370 peak bases lie in genes" (base view) come from the same files. A peak touching a gene by one base counts fully in the first and almost nothing in the second. State which view a number comes from.

> [!warning] "Book-ended intervals overlap"
> `[100,200)` and `[200,300)` share no base in half-open coordinates.[^bed] They are adjacent, so a merge of the base set must join them, but an overlap test must not report them. Tools expose this as an option; check its default.

> [!warning] "Merging the input is a harmless clean-up"
> Merging changes the record view: two peaks become one, names are lost, and a peak that did not overlap a mask can be discarded with the neighbour it was merged with (Exercise 3). Merge when the question is about bases, not records.

> [!warning] "GFF or VCF positions can go straight into a BED operation"
> GFF and VCF are 1-based;[^gff][^vcf] used as BED, every feature moves one base to the right, and SNVs at the edge of an exon are classified wrongly. Convert first ([[Genomic Coordinate System]]).

## Exercises

> [!question] Exercise 1 (L2)
> For each pair, say whether the intervals share a base and give the shared length: (a) `[100,200)` and `[150,400)`; (b) `[100,200)` and `[200,300)`; (c) `[100,200)` and `[199,300)`; (d) `[100,200)` and `[120,130)`.

> [!success]- Solution
> Apply $a < d$ and $c < b$, then $\min(b, d) - \max(a, c)$. (a) yes, 50. (b) no: $c = 200 = b$, book-ended. (c) yes, 1 (base 199, i.e. base 200 in 1-based terms). (d) yes, 10: containment is a special case of overlap.

> [!question] Exercise 2 (L2)
> A GFF3 exon spans `1001..1200`. A VCF has a SNV at `POS 1200` (REF `G`) and a deletion at `POS 1199` with `REF CTG`. Convert all three to half-open intervals and decide which variants touch the exon. Which answer changes if you forget to convert the exon?

> [!success]- Solution
> Exon $[1000, 1200)$. SNV $[1199, 1200)$: inside (last exon base). Deletion $[1198, 1201)$: overlaps (2 of its 3 reference bases are exonic). Used unconverted as BED, the exon becomes $[1001, 1200)$, which still contains both here; but a SNV at `POS 1001`, i.e. $[1000, 1001)$, would fall outside it. Off-by-one errors bite at the edges, where splice-site variants are.

> [!question] Exercise 3 (L2, Python)
> Peaks `a [10,20)`, `b [15,40)`, `c [60,70)`, `d [90,95)` on chr1 (length 100); blacklist `[35,65)`. Report the peaks with no blacklist overlap, then repeat after merging the peaks first, then give the bases kept by `subtract`.

> [!success]- Solution
> Reusing `merge`, `overlap_pairs` and `subtract` from the Computational representation:
> ```python
> peaks = [("chr1", 10, 20, "a"), ("chr1", 15, 40, "b"), ("chr1", 60, 70, "c"), ("chr1", 90, 95, "d")]
> blacklist = [("chr1", 35, 65, "x")]
> hit = {p for p, _ in overlap_pairs(peaks, blacklist)}
> print("kept peaks:", [r[3] for r in peaks if r[3] not in hit])
> merged = [(c, s, e, f"m{i}") for i, (c, s, e) in enumerate(merge(peaks), 1)]
> hit_m = {p for p, _ in overlap_pairs(merged, blacklist)}
> print("merged:", merged, "kept:", [r[3] for r in merged if r[3] not in hit_m])
> print("bases kept by subtract:", subtract(peaks, blacklist, {"chr1": 100}))
> ```
> ```text
> kept peaks: ['a', 'd']
> merged: [('chr1', 10, 40, 'm1'), ('chr1', 60, 70, 'm2'), ('chr1', 90, 95, 'm3')] kept: ['m3']
> bases kept by subtract: [('chr1', 10, 35), ('chr1', 65, 70), ('chr1', 90, 95)]
> ```
> Peak `a` is clean, but merging fused it with `b`, which touches the blacklist, so the merged record is dropped and `a` is lost. `subtract` answers a third question: it trims instead of dropping, keeping parts of `b` and `c`.

> [!question] Exercise 4 (L3)
> Prove that the normal form of a base set is unique, and that $|\beta(A)| = |A \cap B| + |A \setminus B|$. Why must merge join book-ended intervals for uniqueness to hold?

> [!success]- Solution
> Let $S$ be a finite set of integers. Its maximal runs of consecutive integers are determined by $S$ alone (a run starts at $x \in S$ with $x - 1 \notin S$ and ends at the first $y \notin S$ after it), and the normal form lists exactly these runs as $[x, y)$; any other list of disjoint intervals with $e_i < s_{i+1}$ covering $S$ must also consist of maximal runs, since two intervals of the list cannot be adjacent. If book-ended intervals were allowed, $\{100, \dots, 299\}$ could be written as $[100, 300)$ or $[100, 200), [200, 300)$: not unique. For sizes, $\beta(A)$ is the disjoint union of $\beta(A) \cap \beta(B)$ and $\beta(A) \setminus \beta(B)$. The code checks this identity on 200 random intervals.

> [!question] Exercise 5 (L3)
> Two structural variant callers report deletions. Decide which pairs are "the same event" under 50 % reciprocal overlap: `[1000,5000)` vs `[1200,5200)`; `[1000,5000)` vs `[3000,4000)`; `[1000,2000)` vs `[1990,3000)`. Why is a one-sided criterion (50 % of either call) not enough?

> [!success]- Solution
> Reciprocal fraction $= \min(o/|x|, o/|y|)$ with $o$ the shared length. (1) $o = 3800$: $\min(3800/4000, 3800/4000) = 0.95$, same event. (2) $o = 1000$: $\min(1000/4000, 1000/1000) = 0.25$, different. (3) $o = 10$: $0.01$, different. In (2) the small call lies entirely inside the large one: 100 % of the small call overlaps, so a one-sided rule would match a 1 kb deletion with a 4 kb deletion. Taking the minimum of the two fractions prevents it.

## Mastery checklist

- [ ] 1 Recognized: I can name the bedtools operations and say for each whether it works on records or on bases.
- [ ] 2 Understood: I can state the half-open overlap test, explain book-ended intervals, and convert GFF and VCF positions to half-open intervals.
- [ ] 3 Practiced: I implemented merge, intersection, complement, subtraction and coverage by sweeps over sorted intervals and tested them against brute force.
- [ ] 4 Applied: I computed target coverage of real alignments and annotated real peaks or variants with genes in [[10-genomic-pipeline]], and served overlap queries in [[09-genome-browser]].
- [ ] 5 Explained: I can explain why record and base counts differ, why tools require sorted input, the output-size bound, reciprocal overlap, and why overlap significance needs a carefully chosen null.

## References

[^quinlan]: [[Quinlan 2010 - BEDTools - A Flexible Suite of Utilities for Comparing Genomic Features]], *Bioinformatics* 26(6):841-842: comparison, manipulation and annotation of features in BED and GFF, comparison of BAM alignments with them, tools combined with each other and with Unix commands.
[^layer]: [[Layer 2012 - Binary Interval Search]], arXiv:1208.3407: counting intersections by binary search on sorted coordinates; sweeps over pre-sorted inputs in recent BEDTools and BEDOPS.
[^buffalo]: [[Bioinformatics Data Skills (Buffalo)]], 1st ed. (2015), genomic ranges (chapter not verified).
[^bed]: [[GA4GH hts-specs]], `BEDv1`: 0-based half-open coordinates ("Coordinates") and sorting ("Recommended practice").
[^vcf]: [[GA4GH hts-specs]], `VCFv4.5`: `POS` is 1-based.
[^gff]: [[Sequence Ontology GFF3 Specification]], columns 4 and 5: 1-based start and end, start ≤ end.
