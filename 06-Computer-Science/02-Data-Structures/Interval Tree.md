---
aliases:
  - Centered Interval Tree
  - Augmented Interval Tree
  - Arbre d'intervalles
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Genomic Coordinate System]]"
  - "[[BED Format]]"
  - "[[Binary Search]]"
  - "[[Binary Search Tree]]"
  - "[[Balanced Binary Search Tree]]"
  - "[[Sorting]]"
related:
  - "[[Genomic Interval Arithmetic]]"
  - "[[Genomic File Indexing]]"
  - "[[Heap]]"
  - "[[B-Tree]]"
  - "[[Database Index]]"
  - "[[GFF Format]]"
  - "[[Variant Annotation]]"
  - "[[Peak Calling]]"
projects:
  - "[[09-genome-browser]]"
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[Quinlan 2010 - BEDTools - A Flexible Suite of Utilities for Comparing Genomic Features]]"
  - "[[Layer 2012 - Binary Interval Search]]"
  - "[[GA4GH hts-specs]]"
---

# Interval Tree

> [!abstract]
> An interval tree stores a set of intervals so that all those overlapping a query interval are found in $O(\log n + k)$ time for $k$ results, instead of scanning all $n$; it is how genome browsers fetch the features of a window and how annotation tools intersect variants, reads and peaks with genes, and it must be weighed against simpler sorted arrays, binning indexes and sweeps over sorted files.

## Definition

An **interval tree** is a data structure over a set of intervals that answers **overlap queries** (every stored interval that overlaps a query interval) and **stabbing queries** (every interval containing a point). Two designs are classic:

- **Augmented balanced search tree** (dynamic). A red-black tree keyed by the low endpoint, in which each node also stores the maximum high endpoint of its subtree; the field is maintained during rotations, so insertion and deletion stay $O(\log n)$, and INTERVAL-SEARCH returns one stored interval overlapping the query, or none, in $O(\log n)$ time.[^clrs17] CLRS states it for closed intervals; the half-open version only changes the comparisons.
- **Centered interval tree** (static). Each node holds a center $c$ and the intervals containing $c$, sorted twice (by start and by end); the intervals entirely left of $c$ go to the left subtree, those entirely right to the right subtree. Built once in $O(n \log n)$, it uses $O(n)$ space and reports all $k$ overlaps in $O(\log n + k)$, as proved in Core below.

Genomic intervals are 0-based and half-open in BED ([[Genomic Coordinate System]]),[^bed] so in this note $[a, b)$ with $a < b$ overlaps $[s, e)$ if and only if $a < e$ and $s < b$.

## Why it matters

- **Annotation.** "Which genes does this variant, read or peak overlap?" is asked millions of times per analysis ([[Variant Annotation]], [[Peak Calling]]); `intersectBed`, the first BEDTools utility, returns the overlaps between two BED files.[^quinlan]
- **Genome browsers.** Each pan or zoom asks for the features in the visible window, a query that must answer in milliseconds whatever the chromosome size ([[09-genome-browser]]).
- **Counting versus reporting.** Coverage-like questions only need the **number** of overlaps, which two binary searches give without enumerating anything.[^layer]
- **Tool design.** BEDTools found overlaps with the UCSC binning scheme;[^quinlan] later tools sweep through sorted files.[^layer] Knowing the structures explains why some tools demand sorted input and why one huge interval can slow everything down.

## Core (L2)

![[interval-tree-centered-query.svg]]

### Two identities on half-open intervals

For a query $q = [s, e)$ and stored intervals $[a_i, b_i)$ with $a_i < b_i$:

1. **Decomposition.** An overlapping interval either starts at or before $s$, and then it overlaps if and only if it contains $s$ ($a_i \le s < b_i$), or it starts after $s$, and then it overlaps if and only if it starts before $e$ ($s < a_i < e$). The overlap set is the disjoint union of a stabbing set at $s$ and a run of starts in $(s, e)$.
2. **Counting.** $|\{i : a_i < e\}| - |\{i : b_i \le s\}|$ is the number of overlaps. The intervals with $a_i < e$ either overlap or end at or before $s$; and every interval with $b_i \le s$ also has $a_i < b_i \le s < e$, so it is among the first set. Subtracting removes exactly the non-overlapping ones. With the starts and the ends sorted separately, both counts are binary searches: $O(\log n)$ per query, the idea of Binary Interval Search.[^layer]

### Baselines: scan and sorted starts

- **Scan** all $n$ intervals: $O(n)$ per query, $O(nm)$ for $m$ queries. Fine for one query, hopeless for a genome-wide intersection.
- **Sorted starts plus maximum length.** Sort by start; let $L$ be the longest interval. An overlapping interval has $a_i < e$ and $b_i > s$, hence $a_i > s - L$: binary-search the window $(s - L, e)$ of starts and check each candidate's end. The cost is $O(\log n + \text{candidates})$, and the candidates are not bounded by $k$: one long interval inflates $L$ for every query. On the toy annotation below, the scan examines 504 candidates per 1 kb query for 77 results, and 11,055 after adding a single 2.5 Mb interval.

### The centered interval tree

**Construction.** Sort the intervals by start and take as center $c$ the start of the median interval. Partition:

| Group | Condition | Goes to |
|---|---|---|
| contains $c$ | $a \le c < b$ | this node, in two lists: by start ascending and by end descending |
| entirely left of $c$ | $b \le c$ | left subtree |
| entirely right of $c$ | $a > c$ | right subtree |

Every interval lands in exactly one node, so storage is $O(n)$. The node is never empty (the median interval contains its own start), and each side receives at most $\lfloor n/2 \rfloor$ intervals, because left intervals start before $c$ and right ones after it: the depth is at most $\lfloor \log_2 n \rfloor + 1$. Keeping the lists presorted, each level costs $O(n)$ and the build $O(n \log n)$; the short version below re-sorts at each node, $O(n \log^2 n)$.

**Query** $[s, e)$ at a node with center $c$:

| Case | Node intervals that overlap | Work at the node | Recurse into |
|---|---|---|---|
| $e \le c$ (query left of $c$) | those with $a < e$ (their $b > c \ge e > s$) | scan by start, stop at the first $a \ge e$ | left only |
| $s > c$ (query right of $c$) | those with $b > s$ (their $a \le c < s < e$) | scan by end, stop at the first $b \le s$ | right only |
| $s \le c < e$ (query contains $c$) | all of them | report the whole list | both |

In the first case the right subtree is skipped because its intervals start after $c \ge e$; in the second the left subtree is skipped because its intervals end at or before $c < s$. Each node visit costs $O(1 + \text{intervals reported there})$.

**Why $O(\log n + k)$.** Follow the path of nodes where the query does not contain the center: it is one root-to-leaf path. Once a node's center lies inside $[s, e)$, the search splits; in the left branch, every right subtree it enters holds intervals with $a > c_\text{child} \ge s$ and $b \le c < e$, entirely inside the query, so every node visited there reports at least its own (non-empty) list. The nodes that report nothing therefore lie on at most two root-to-leaf paths, $O(\log n)$ of them; all other visits are paid for by output: $O(\log n + k)$ in total (Exercise 3).

### The dynamic alternative

When intervals arrive and leave online, use the augmented balanced tree of CLRS ([[Balanced Binary Search Tree]]): key = start, field `max_end` = largest end in the subtree. At node $x$, if the left child exists and its `max_end` $> s$, the left subtree must contain an overlap if any node does; otherwise go right.[^clrs17] One overlap costs $O(\log n)$; all $k$ by searching, deleting the hit and repeating, then reinserting, cost $O((k + 1) \log n)$, so the static centered tree is the better choice for read-only annotation.

### Choosing

| Method | Build | Query | Updates | Best for |
|---|---|---|---|---|
| Scan | none | $O(n)$ | $O(1)$ | one-off queries |
| Sorted starts + max length | $O(n \log n)$ | $O(\log n + \text{candidates})$ | rebuild | intervals of similar length (reads) |
| Sorted starts and ends (BITS) | $O(n \log n)$ | $O(\log n)$, count only | rebuild | coverage-style counts[^layer] |
| Centered interval tree | $O(n \log n)$ | $O(\log n + k)$ | rebuild | static annotation in memory |
| Augmented balanced BST | $O(n \log n)$ | one hit $O(\log n)$ | $O(\log n)$[^clrs17] | intervals inserted and deleted online |
| Binning index | $O(n)$ | candidate bins, one range per level | append | indexes of sorted files on disk ([[Genomic File Indexing]]) |
| Sweep over two sorted lists | the sorts | $O((n + m) \log(n + m) + K)$ for all $K$ pairs | none | whole-file intersections (Exercise 4) |

## Advanced (L3)

- **What tools do.** BEDTools found overlaps with the genome-binning approach of the UCSC Genome Browser.[^quinlan] Binning is inefficient for counting, because every interval in each candidate bin must be enumerated; BITS counts with binary searches instead, and recent versions of BEDTools and BEDOPS sweep linearly through pre-sorted datasets while maintaining an auxiliary structure of the intervals in progress.[^layer] That is why "sort your BED files first" unlocks the fastest modes: a sweep reads each file once.
- **Per chromosome.** Coordinates are only comparable within one sequence: build one tree (or one sorted array) per chromosome name, and treat name mismatches (`chr1` versus `1`) as a data-cleaning step ([[BED Format]]).
- **Empty intervals.** An insertion point is the empty interval $[p, p)$. The predicate $a < e \wedge s < b$ says that $[5, 5)$ overlaps $[3, 8)$ although it covers no base, and the tree above assumes $a < b$. Store such features separately, or widen them by one base by a documented convention; tools differ here, which makes empty intervals a classic source of disagreement between pipelines ([[Genomic Coordinate System]]).
- **Locality and memory.** Python tuples cost tens of bytes each; for tens of millions of reads, keep starts and ends in NumPy arrays and use the sorted-array methods, or sweep, rather than building millions of tree nodes.
- **Relatives.** The binning scheme can be read as a fixed-shape tree over coordinates ([[Genomic File Indexing]]); a [[B-Tree]] or a [[Database Index]] orders a single key, which is why overlap on two coordinates needs one of the structures above.

## Mathematical representation

- Intervals $I = \{[a_i, b_i)\}_{i=1}^{n}$ with integers $a_i < b_i$; query $q = [s, e)$, $s < e$.
- Overlap: $[a_i, b_i) \cap [s, e) \ne \emptyset \iff a_i < e \wedge s < b_i$.
- Stabbing set $S(x) = \{i : a_i \le x < b_i\}$; overlap set $O(q) = S(s) \sqcup \{i : s < a_i < e\}$.
- Count: $|O(q)| = |\{i : a_i < e\}| - |\{i : b_i \le s\}|$.
- Centered tree: depth $h \le \lfloor \log_2 n \rfloor + 1$, storage $\Theta(n)$, query $O(h + k)$, build $O(n \log n)$.

## Computational representation

The centered tree, the two sorted-array methods and the toy gene set of the figure:

```python
from bisect import bisect_left, bisect_right
import random

class CenteredIntervalTree:
    """Static interval tree over half-open intervals [start, end) with start < end.
    Each node: a center c (the median start of its intervals), the intervals containing c
    sorted by start (ascending) and by end (descending), and subtrees for the intervals
    lying entirely left (end <= c) or entirely right (start > c) of c."""
    def __init__(self, intervals):
        ivs = sorted(intervals)
        self.center = ivs[len(ivs) // 2][0]
        c = self.center
        here = [iv for iv in ivs if iv[0] <= c < iv[1]]
        left = [iv for iv in ivs if iv[1] <= c]
        right = [iv for iv in ivs if iv[0] > c]
        self.by_start = here                                  # already sorted by start
        self.by_end = sorted(here, key=lambda iv: -iv[1])
        self.left = CenteredIntervalTree(left) if left else None
        self.right = CenteredIntervalTree(right) if right else None

    def query(self, qs, qe, out=None, stats=None):
        """All stored intervals overlapping [qs, qe); stats counts nodes visited and intervals examined."""
        out = [] if out is None else out
        stats = {"nodes": 0, "examined": 0} if stats is None else stats
        stats["nodes"] += 1
        c = self.center
        if qe <= c:                       # query left of c: node intervals overlap iff start < qe
            for iv in self.by_start:
                stats["examined"] += 1
                if iv[0] >= qe:
                    break
                out.append(iv)
            if self.left:
                self.left.query(qs, qe, out, stats)
        elif qs > c:                      # query right of c: node intervals overlap iff end > qs
            for iv in self.by_end:
                stats["examined"] += 1
                if iv[1] <= qs:
                    break
                out.append(iv)
            if self.right:
                self.right.query(qs, qe, out, stats)
        else:                             # qs <= c < qe: every node interval contains c, so overlaps
            stats["examined"] += len(self.by_start)
            out.extend(self.by_start)
            for child in (self.left, self.right):
                if child:
                    child.query(qs, qe, out, stats)
        return out, stats

    def depth(self):
        return 1 + max(self.left.depth() if self.left else 0, self.right.depth() if self.right else 0)

def overlaps(a, b):
    """Half-open intervals overlap iff each starts before the other ends."""
    return a[0] < b[1] and b[0] < a[1]

class SortedStarts:
    """Intervals sorted by start; queries scan the starts in (qs - max_len, qe)."""
    def __init__(self, intervals):
        self.ivs = sorted(intervals)
        self.starts = [s for s, _, *_ in self.ivs]
        self.max_len = max(e - s for s, e, *_ in self.ivs)
    def query(self, qs, qe):
        i = bisect_right(self.starts, qs - self.max_len)      # earlier starts end before qs
        j = bisect_left(self.starts, qe)                      # later starts begin after the query
        return [iv for iv in self.ivs[i:j] if iv[1] > qs], j - i

class OverlapCounter:
    """Binary Interval Search idea: |overlaps| = #(start < qe) - #(end <= qs), two binary searches."""
    def __init__(self, intervals):
        self.starts = sorted(s for s, _, *_ in intervals)
        self.ends = sorted(e for _, e, *_ in intervals)
    def count(self, qs, qe):
        return bisect_left(self.starts, qe) - bisect_right(self.ends, qs)

genes = [(2_000, 18_000, "g1"), (10_000, 30_000, "g2"), (25_000, 40_000, "g3"), (33_000, 36_000, "g4"),
         (45_000, 70_000, "g5"), (52_000, 58_000, "g6"), (62_000, 90_000, "g7"), (80_000, 95_000, "g8")]  # toy (invented)
tree = CenteredIntervalTree(genes)
def show(node, label="root", indent=0):
    print(" " * indent + f"{label}: c = {node.center}, {[iv[2] for iv in node.by_start]}")
    for name, child in (("L", node.left), ("R", node.right)):
        if child:
            show(child, name, indent + 2)
show(tree)
for q in [(28_000, 34_000), (55_000, 55_001)]:
    hits, stats = tree.query(*q)
    print(q, sorted(iv[2] for iv in hits), stats, OverlapCounter(genes).count(*q))
```

```text
root: c = 45000, ['g5']
  L: c = 25000, ['g2', 'g3']
    L: c = 2000, ['g1']
    R: c = 33000, ['g4']
  R: c = 62000, ['g7']
    L: c = 52000, ['g6']
    R: c = 80000, ['g8']
(28000, 34000) ['g2', 'g3', 'g4'] {'nodes': 3, 'examined': 4} 3
(55000, 55001) ['g5', 'g6'] {'nodes': 3, 'examined': 3} 2
```

Randomized test against brute force on an invented annotation of 50,000 intervals (lengths log-uniform from 100 bp to 100 kb) over 10 Mb, with 2,000 queries of 1 kb, then the same annotation plus one 2.5 Mb interval:

```python
rng = random.Random(11)
G = 10_000_000
def toy_annotation(n):
    """Invented intervals: lengths log-uniform between 100 bp and 100 kb."""
    out = []
    for i in range(n):
        s = rng.randrange(G)
        out.append((s, min(G, s + int(10 ** rng.uniform(2, 5))), i))
    return out
ann = toy_annotation(50_000)
queries = [(s, s + 1_000) for s in (rng.randrange(G - 1_000) for _ in range(2_000))]
T, S, C = CenteredIntervalTree(ann), SortedStarts(ann), OverlapCounter(ann)
tot = {"k": 0, "nodes": 0, "examined": 0, "scan": 0}
for qs, qe in queries:
    truth = sorted(iv for iv in ann if overlaps(iv, (qs, qe)))
    hits, st = T.query(qs, qe)
    hits2, scanned = S.query(qs, qe)
    assert sorted(hits) == truth == sorted(hits2) and C.count(qs, qe) == len(truth)
    tot["k"] += len(truth); tot["nodes"] += st["nodes"]; tot["examined"] += st["examined"]; tot["scan"] += scanned
print("depth", T.depth(), {k: round(v / len(queries), 1) for k, v in tot.items()})

ann2 = ann + [(1_000_000, 3_500_000, -1)]       # add one 2.5 Mb interval (invented)
S2, T2 = SortedStarts(ann2), CenteredIntervalTree(ann2)
scan2 = sum(S2.query(qs, qe)[1] for qs, qe in queries) / len(queries)
nodes2 = sum(T2.query(qs, qe)[1]["nodes"] for qs, qe in queries) / len(queries)
print("with one long interval: sorted-starts scan", round(scan2, 1), "tree nodes", round(nodes2, 1))
```

```text
depth 16 {'k': 76.8, 'nodes': 15.2, 'examined': 90.2, 'scan': 504.0}
with one long interval: sorted-starts scan 11055.4 tree nodes 15.2
```

All three methods agree with brute force on every query. Per query, the tree visits 15 nodes and examines 90 intervals to report 77, within its depth bound ($\lfloor \log_2 50{,}000 \rfloor + 1 = 16$); the sorted-starts scan examines 504 candidates, and 11,055 once a single long interval sets $L = 2.5$ Mb, while the tree is unaffected.

## Worked example

> [!example] Which toy genes overlap the peak $[28{,}000, 34{,}000)$? (figure, toy data)
> 1. **Root**, $c = 45{,}000$: $e = 34{,}000 \le c$, the query lies left of the center. Scan the node list by start: g5 starts at $45{,}000 \ge e$, stop with nothing reported. Go left only: g6, g7, g8 start after $45{,}000$ and cannot overlap.
> 2. **Node** $c = 25{,}000$: $s = 28{,}000 > c$, the query lies right of it. Scan by decreasing end: g3 ends at $40{,}000 > s$, report; g2 ends at $30{,}000 > s$, report; list exhausted. Go right only: g1, in the left subtree, ends at $18{,}000 \le 25{,}000 < s$.
> 3. **Node** $c = 33{,}000$: $s \le c < e$, the query contains the center, so g4 overlaps: report it. No children.
> 4. **Result**: g2, g3, g4 after 3 node visits and 4 intervals examined (output above). Check with the counting identity: starts $< 34{,}000$ are g1 to g4 (4), ends $\le 28{,}000$ only g1 (1): $4 - 1 = 3$.
> 5. **A variant** at 0-based position 55,000 (1-based 55,001) is the interval $[55{,}000, 55{,}001)$: the root (query right of 45,000) reports g5 by its end, the node $c = 62{,}000$ (query left of it) reports nothing and goes left, and node $c = 52{,}000$ reports g6: the variant lies in g5 and g6.

## Common misconceptions

> [!warning] "Sorting by start and binary search find all overlaps in $O(\log n + k)$"
> The binary search bounds the starts, not the ends: without the ends, an interval starting long before the query may still reach into it. The max-length trick restores correctness but not the bound (11,055 candidates for 77 results above); a tree or the counting identity is needed.

> [!warning] "An interval tree is a binary search tree on the starts"
> A plain search tree on starts has the same blind spot. It needs the subtree `max_end` augmentation,[^clrs17] or the centered layout, to prune whole subtrees safely.

> [!warning] "INTERVAL-SEARCH lists the overlaps"
> The textbook procedure returns one overlapping interval, or none.[^clrs17] Listing all of them needs a full pruned traversal or repeated search and deletion.

> [!warning] "Overlap is `a <= e and s <= b`"
> That is the closed-interval test. Applied to half-open BED intervals it reports adjacent features, $[10, 20)$ and $[20, 30)$, as overlapping ([[Genomic Coordinate System]]).

## Exercises

> [!question] Exercise 1 (L2)
> With the toy genes, count the overlaps of $[28{,}000, 34{,}000)$ and of $[40{,}000, 45{,}000)$ using only the counting identity. Is g5, $[45{,}000, 70{,}000)$, an overlap of the second query?

> [!success]- Solution
> First query: $4 - 1 = 3$ (Worked example). Second: starts $< 45{,}000$ are g1, g2, g3, g4 (4); ends $\le 40{,}000$ are 18,000, 30,000, 40,000 and 36,000 (4): $4 - 4 = 0$. g5 starts exactly at 45,000, the query's excluded end: adjacent, not overlapping. g3 ends at 40,000, the query's included start: it covers base 39,999 only, outside the query. Half-open arithmetic needs no $\pm 1$ here.

> [!question] Exercise 2 (L2)
> Trace the query $[40{,}000, 50{,}000)$ on the tree of the figure: which nodes are visited, which case applies at each, and what is reported?

> [!success]- Solution
> Root ($c = 45{,}000$): $s \le c < e$, report g5, recurse both ways. Node 25,000: $s > c$, scan by end: g3 ends at $40{,}000 \le s$, stop; go right. Node 33,000: $s > c$, g4 ends at $36{,}000 \le s$, stop. Node 62,000: $e \le c$, g7 starts at $62{,}000 \ge e$, stop; go left. Node 52,000: $e \le c$, g6 starts at $52{,}000 \ge e$, stop. Five nodes visited for one result (g5): the two boundary paths cost $O(\log n)$ even when $k$ is small. Running `tree.query(40_000, 50_000)` gives `['g5'] {'nodes': 5, 'examined': 5}`, and the counting identity gives 1.

> [!question] Exercise 3 (L3)
> Prove that a query visits at most $2h + k$ nodes in a centered interval tree of depth $h$, and derive the $O(\log n + k)$ bound.

> [!success]- Solution
> Call a visited node **reporting** if it reports at least one interval. While the query lies entirely on one side of the centers, the search follows one path; it splits only at the first node $v$ whose center lies in $[s, e)$, which reports its whole non-empty list. In $v$'s left subtree every center is below $c_v < e$, so a visited node $u$ either has $s \le c_u$ (the query contains $c_u$: it reports its whole list and recurses both ways) or $s > c_u$ (it goes right only). When $s \le c_u$, the right subtree of $u$ holds intervals with $a > c_u \ge s$ and $b \le c_v < e$, entirely inside the query, so every node visited there reports. The remaining visited nodes are those met by following, from $v$'s left child, the direction of $s$ (left when $s \le c_u$, right when $s > c_u$): a single downward path, and only its nodes can fail to report. Symmetrically in $v$'s right subtree; above $v$ the search is a single path too. Non-reporting nodes: at most $2h$; reporting nodes: at most $k$ (each reports at least one distinct interval). The work at a node is $O(1 + \text{reported})$, so the total is $O(h + k)$, and $h \le \lfloor \log_2 n \rfloor + 1$ because each child holds at most half the intervals of its parent.

> [!question] Exercise 4 (L3, Python)
> Intersect a whole file of toy peaks with the toy genes, both sorted by start, in one sweep: keep, for each file, a min-heap of the ends of its active intervals. Check the pairs against brute force and give the complexity.

> [!success]- Solution
> ```python
> import heapq, random
> def sweep_join(a, b):
>     """All overlapping pairs between two lists of half-open intervals, each sorted by start.
>     One merged pass by start; each side keeps a min-heap of the active intervals' ends."""
>     active = ([], [])                                  # heaps of (end, interval) for a and b
>     pairs, i, j = [], 0, 0
>     while i < len(a) or j < len(b):
>         if j == len(b) or (i < len(a) and a[i][0] <= b[j][0]):
>             side, iv, i = 0, a[i], i + 1
>         else:
>             side, iv, j = 1, b[j], j + 1
>         other = active[1 - side]
>         while other and other[0][0] <= iv[0]:          # ended before iv starts: never overlaps again
>             heapq.heappop(other)
>         for _, ov in other:                            # everything still active overlaps iv
>             pairs.append((iv, ov) if side == 0 else (ov, iv))
>         heapq.heappush(active[side], (iv[1], iv))
>     return pairs
>
> rng = random.Random(2)
> peaks = sorted((s, s + rng.randint(200, 2_000), f"p{n}") for n, s in enumerate(rng.sample(range(100_000), 40)))  # toy (invented)
> pairs = sweep_join(peaks, sorted(genes))
> brute = [(p, g) for p in peaks for g in sorted(genes) if overlaps(p, g)]
> print(len(pairs), sorted(pairs) == sorted(brute), sorted((p[2], g[2]) for p, g in pairs)[:6])
> # 54 True [('p0', 'g1'), ('p1', 'g1'), ('p1', 'g2'), ('p10', 'g2'), ('p10', 'g3'), ('p11', 'g7')]
> ```
> When an interval starts at position $x$, every active interval of the other file started at or before $x$, so it overlaps exactly when its end exceeds $x$; the heap pops, by smallest end first, those ending at or before $x$, which cannot overlap any later interval either. Each interval is pushed and popped at most once, $O((n + m) \log(n + m))$, and each reported pair costs $O(1)$: $O((n + m) \log(n + m) + K)$ for $K$ pairs, with memory proportional to the active intervals only, which is what sorted-input modes of interval tools exploit ([[Heap]]).

## Mastery checklist

- [ ] 1 Recognized: I can state the overlap and stabbing queries and the half-open overlap test.
- [ ] 2 Understood: I can explain the counting identity, the three query cases of the centered tree, and why sorted starts alone are not enough.
- [ ] 3 Practiced: I can build the centered tree, prove its $O(\log n + k)$ bound, and test it, the sorted-array methods and a sweep against brute force.
- [ ] 4 Applied: in [[09-genome-browser]] I fetch the annotation and variant features of the visible window with an interval index, and I checked my overlaps against a reference tool on real BED files.
- [ ] 5 Explained: I can choose between tree, sorted arrays, binning and sweep for a given workload (static or dynamic, count or report, in memory or on disk), and explain empty-interval and coordinate pitfalls.

## References

[^clrs17]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 17 "Augmenting Data Structures", section 17.3 "Interval trees": red-black tree keyed by low endpoint with the subtree maximum of high endpoints, $O(\lg n)$ insertion, deletion and INTERVAL-SEARCH (one overlapping interval), closed intervals.
[^quinlan]: [[Quinlan 2010 - BEDTools - A Flexible Suite of Utilities for Comparing Genomic Features]], *Bioinformatics* 26(6):841-842: aim of the suite, `intersectBed`, the UCSC genome-binning approach.
[^layer]: [[Layer 2012 - Binary Interval Search]], arXiv:1208.3407: counting intersections by binary search; binning inefficient for counting; sweeps over pre-sorted data in recent BEDTools and BEDOPS.
[^bed]: [[GA4GH hts-specs]], `BEDv1`: 0-based, half-open coordinates (`chromStart`, `chromEnd`).
