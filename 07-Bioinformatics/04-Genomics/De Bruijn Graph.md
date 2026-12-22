---
aliases:
  - DBG
  - De Bruijn Graph Assembly
  - K-mer Graph
  - Graphe de de Bruijn
tags:
  - type/concept
  - domain/bioinformatics
  - domain/computer-science
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[K-mer]]"
  - "[[Eulerian Path]]"
  - "[[Directed Graph]]"
  - "[[Genome Assembly]]"
  - "[[Hash Table]]"
  - "[[Reverse Complement]]"
related:
  - "[[Overlap-Layout-Consensus]]"
  - "[[Hamiltonian Path]]"
  - "[[K-mer Spectrum]]"
  - "[[Lander-Waterman Model]]"
  - "[[De Bruijn Sequence]]"
  - "[[Graph Representation]]"
  - "[[Paired-End Read]]"
  - "[[Transcriptome Assembly]]"
  - "[[Pangenome]]"
  - "[[Bloom Filter]]"
projects: []
sources:
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Pevzner 2001 - An Eulerian Path Approach to DNA Fragment Assembly]]"
  - "[[Zerbino 2008 - Velvet - Algorithms for De Novo Short Read Assembly Using De Bruijn Graphs]]"
  - "[[Miller 2010 - Assembly Algorithms for Next-Generation Sequencing Data]]"
---

# De Bruijn Graph

> [!abstract]
> A de Bruijn graph cuts every read into k-mers and links each k-mer's first $k-1$ letters to its last $k-1$ letters; the genome becomes a walk that uses every k-mer, found without ever comparing reads with each other, and the choice of $k$ trades repeat resolution against coverage and errors.

## Definition

For a collection of k-mers, typically all k-mers of a set of reads, the **de Bruijn graph** has one node for each distinct $(k-1)$-mer and one directed edge for each k-mer, from its prefix $(k-1)$-mer to its suffix $(k-1)$-mer.[^compeau] A genome whose k-mers are all present, each with its multiplicity, is spelled by a path that uses every edge exactly once: an [[Eulerian Path]], found in linear time.[^compeau][^pevzner] Read data also give each edge a **count**, the number of times its k-mer was seen. (Some texts and tools put k-mers on the nodes, joined by $(k-1)$-letter overlaps; the genome then visits nodes rather than edges, so check the convention, see [[Eulerian Path#Common misconceptions]].)

## Why it matters

- **Short-read assembly.** Pevzner, Tang and Waterman recast fragment assembly as an Eulerian path problem in a de Bruijn graph, as an alternative to overlap-layout-consensus;[^pevzner] Velvet built a short-read assembler on this graph,[^zerbino] and the de Bruijn approach is one of the two paradigms reviewed for next-generation reads.[^miller]
- **No pairwise overlaps.** The graph is built in one pass of k-mer counting ([[Hash Table]]); its size is bounded by the number of distinct k-mers, not by the number of reads ([[Overlap-Layout-Consensus]] must compare reads).
- **One parameter to understand.** $k$ is the first parameter a user of a de Bruijn assembler sets; this note is about what it controls.
- **Reused structure.** The same graph underlies [[Transcriptome Assembly]], k-mer based variant graphs and [[Pangenome]] representations.

## Core (L2)

### From reads to a graph

A read of length $L$ contributes its $L - k + 1$ k-mers; the graph is the union over all reads, with counts. For error-free reads of a genome without repeats, the distinct k-mers number about $G - k + 1$ whatever the coverage: more reads raise the counts, not the size. The theory of Eulerian paths (degree conditions, the linear-time algorithm, the effect of a repeat) is in [[Eulerian Path]]; here the question is what real reads do to it.

### Unitigs, not one Eulerian path

Real data never meet the conditions for a unique Eulerian path: coverage leaves some k-mers unseen, counts are noisy so multiplicities are unknown, errors add false k-mers, and repeats create several valid paths. Assemblers therefore report the parts that are certain: the **maximal non-branching paths**, chains of nodes with one edge in and one edge out, called **unitigs** (contigs, in Compeau and Pevzner's treatment of contig generation).[^compeau] Each unitig is a stretch of genome that every Eulerian path must contain.

### Choosing k

| | Small $k$ | Large $k$ |
|---|---|---|
| Repeats | every repeat of length $\ge k - 1$ shares a node: branching | repeats shorter than $k - 1$ disappear |
| k-mer coverage $c_k = c(L - k + 1)/L$ | high | low: k-mers go unseen, the graph breaks ([[Lander-Waterman Model]]) |
| One sequencing error | spoils at most $k$ k-mers; a given k-mer is error-free with probability $(1 - \varepsilon)^k$, high | the same error spoils more k-mers; fewer error-free k-mers |
| Upper limit | | $k \le L$ |

A repeat whose copies have different flanks makes the graph branch exactly when some node, a $(k-1)$-mer, lies entirely inside it, i.e. when $r \ge k - 1$ (Mathematical representation). Above that, the repeat no longer exists for the graph. The simulation below (invented genome with a 60 bp repeat, error-free reads, $L = 100$, $c = 30$) shows the whole trade-off:

| $k$ | $c_k$ | unitigs | what happens |
|---:|---:|---:|---|
| 11 | 27.0 | 26 | random 10-mers recur by chance in 4.9 kb: spurious branchings |
| 21 to 61 | 24 to 12 | 4 | only the repeat branches; its unitig is 66 bp |
| 67 | 10.2 | 3 | $k - 1 = 66$: the repeat is now one node |
| 68 | 9.9 | 1 | the genome is a single unitig |
| 81 | 6.0 | 5 | k-mers start to go unseen |
| 95 | 1.8 | 202 | coverage gaps everywhere ($N e^{-c_k} \approx 244$ predicted) |

The repeat behaves as 66 bp, not 60: by chance its two copies are followed and preceded by the same 3 bases, so the identical stretch is longer than the inserted one. Real repeats are measured by their identical extent, not by their annotation.

**Odd k.** For odd $k$ no k-mer equals its own reverse complement (a reverse palindrome has even length, [[DNA#Mathematical representation]]), so when both strands are merged into canonical k-mers, no k-mer is its own partner. This is a reason to prefer odd $k$.

## Advanced (L3)

### Errors: tips and bubbles

A substitution at position $i$ of a read changes the $k$ k-mers covering it (fewer near the read ends). These erroneous k-mers form a short path that leaves the true path:

- if the read holds at least $k - 1$ correct bases on both sides of the error ($k - 1 \le i \le L - k$, 0-based), the path rejoins the true one: a **bubble** of $k$ edges;
- otherwise it starts or ends in a node seen nowhere else: a dead-end **tip**.

Erroneous k-mers are usually seen once or twice, so they also stand out in the [[K-mer Spectrum]]. Velvet removes tips, merges bubbles with its "Tour Bus" algorithm and cuts low-coverage connections.[^zerbino] A simple count cutoff already removes most of the damage (Exercise 4): in the simulation, 0.5% errors inflate 4,854 true 31-mers to 19,901 distinct k-mers and 1,482 unitigs; keeping k-mers seen at least 3 times brings it back to 4 unitigs. The cost: true k-mers seen fewer than 3 times are lost too (21 here).

### Bubbles that are not errors

The two haplotypes of a diploid genome differ at heterozygous sites, and each difference also makes a bubble, with each branch at about half the coverage. Popping it keeps one allele; keeping both branches keeps the haplotypes ([[Genome Assembly#Advanced (L3)]]).

### Both strands and read pairs

Reads come from both strands ([[Shotgun Sequencing]]). Either the graph contains each k-mer and its [[Reverse Complement]], so every contig appears twice, once per strand, or each node stands for a $(k-1)$-mer and its reverse complement together, with edges recording which orientation they use. Cutting reads into k-mers discards the linkage carried by the rest of the read, and by its mate: read pairs restore long-range constraints that can carry contigs across repeats longer than $k$ ([[Paired-End Read]], [[Scaffolding]]); Velvet obtained long contigs from very short paired reads alone.[^zerbino]

### Memory

Distinct k-mers, not reads, set the memory, and errors dominate them (four times the true count in Exercise 4). Counting first and discarding rare k-mers, or storing the k-mer set in a probabilistic structure ([[Bloom Filter]]), keeps genome-scale graphs in memory ([[Graph Representation]]).

## Mathematical representation

- **Graph.** For a multiset $K$ of k-mers with counts $m(w)$: $V = \{w_{1..k-1}, w_{2..k} : w \in K\}$ and one edge $w_{1..k-1} \to w_{2..k}$ per distinct $w$, weighted $m(w)$. A path $v_0 \to v_1 \to \dots \to v_\ell$ spells $v_0\, v_1[k-1] \cdots v_\ell[k-1]$, of length $\ell + k - 1$.[^compeau]
- **Unitig.** A node $v$ is **simple** if $\deg^-(v) = \deg^+(v) = 1$. A unitig is a maximal path whose internal nodes are all simple.
- **Repeat condition.** Let $R$, $|R| = r$, occur twice with different preceding bases and different following bases. A node lies inside a copy iff $k - 1 \le r$; then both copies traverse it, entering from different nodes and leaving to different nodes: in- and out-degree 2. If $k - 1 > r$, every node touching a copy contains a flanking base, so the copies share no node.
- **Coverage and errors.** With coverage $c$, the k-mer coverage is $c_k = c(L - k + 1)/L$. With per-base error rate $\varepsilon$, a k-mer occurrence is error-free with probability $(1 - \varepsilon)^k$, so about $N(L - k + 1)\big(1 - (1 - \varepsilon)^k\big)$ k-mer occurrences are erroneous, most of them distinct.
- **Error geometry.** In a read of length $L$, an error at 0-based position $i$ makes a bubble iff $k - 1 \le i \le L - k$, i.e. at $L - 2k + 2$ of the $L$ positions, and a tip elsewhere.
- **Odd k.** If $w = \mathrm{rc}(w)$ with $|w| = k$ odd, the middle base $w_{(k+1)/2}$ would equal its own complement, impossible.

## Computational representation

A dictionary of counts is the graph ([[Graph Representation]]); successors are found by slicing. The unitig routine follows Compeau and Pevzner's maximal non-branching paths, plus isolated cycles.

```python
import math
import random
from collections import Counter, defaultdict


def kmer_counts(reads, k):
    """Edges of the de Bruijn graph with their multiplicities (k-mer -> count)."""
    return Counter(r[i:i + k] for r in reads for i in range(len(r) - k + 1))


def unitigs(kmers):
    """Maximal non-branching paths of the graph whose edges are the given k-mers."""
    succ, indeg = defaultdict(list), Counter()
    for km in kmers:
        succ[km[:-1]].append(km[1:])
        indeg[km[1:]] += 1
    nodes = set(succ) | set(indeg)

    def simple(v):                      # exactly one edge in and one edge out
        return indeg[v] == 1 and len(succ[v]) == 1

    paths, used = [], set()
    for v in nodes:
        if simple(v):
            continue
        for w in succ[v]:               # start a path on every edge leaving a branching node
            path, x = v + w[-1], w
            used.add((v, w))
            while simple(x):
                y = succ[x][0]
                used.add((x, y))
                path, x = path + y[-1], y
            paths.append(path)
    for v in nodes:                     # isolated cycles made only of simple nodes
        if simple(v) and (v, succ[v][0]) not in used:
            path, x = v, v
            while (x, succ[x][0]) not in used:
                y = succ[x][0]
                used.add((x, y))
                path, x = path + y[-1], y
            paths.append(path)
    return paths


def sample_reads(genome, n, L, error_rate, rng):
    reads = []
    for _ in range(n):
        s = rng.randrange(len(genome) - L + 1)
        reads.append("".join(b if rng.random() >= error_rate else rng.choice([x for x in "ACGT" if x != b])
                             for b in genome[s:s + L]))
    return reads


# ---- choice of k on error-free reads ----
rng = random.Random(3)
repeat = "".join(rng.choices("ACGT", k=60))
chunks = ["".join(rng.choices("ACGT", k=1600)) for _ in range(3)]
genome = chunks[0] + repeat + chunks[1] + repeat + chunks[2]     # invented, 4,920 bp
L, cov = 100, 30
reads = sample_reads(genome, cov * len(genome) // L, L, 0.0, rng)
print(f"genome {len(genome)} bp, {len(reads)} reads")
print("  k  c_k   distinct k-mers  unitigs  shortest  longest  genome = one unitig")
for k in (11, 21, 41, 61, 67, 68, 81, 95):
    km = kmer_counts(reads, k)
    paths = unitigs(km)
    print(f"{k:3d} {cov * (L - k + 1) / L:5.1f} {len(km):12d} {len(paths):9d} {min(map(len, paths)):9d} "
          f"{max(map(len, paths)):8d}  {genome in paths}")
```

```text
genome 4920 bp, 1476 reads
  k  c_k   distinct k-mers  unitigs  shortest  longest  genome = one unitig
 11  27.0         4852        26        11     1218  False
 21  24.0         4854         4        66     1634  False
 41  18.0         4854         4        66     1674  False
 61  12.0         4854         4        66     1714  False
 67  10.2         4854         3      1663     1726  False
 68   9.9         4853         1      4920     4920  True
 81   6.0         4828         5       103     1498  False
 95   1.8         4059       202       100      176  False
```

With $k$ from 21 to 61 the four unitigs are: start to repeat, the repeat (66 bp), the segment between the copies, and repeat to end. At $k = 68$ the graph is a single path and spells the genome. At $k = 95$ only 4,059 of the genome's 4,826 95-mers were seen.

## Worked example

> [!example] One error makes a bubble (invented reads, $k = 4$)
> Three reads `CCAGCTTACG` and one read with an error, `CCAGCGTACG` (T → G at position 5).
>
> ```python
> true_reads = ["CCAGCTTACG"] * 3
> err_read = "CCAGCGTACG"                        # T -> G at position 5 (invented)
> counts = kmer_counts(true_reads + [err_read], 4)
> print(sorted(counts.items()))
> print(sorted(unitigs(counts)))
> ```
>
> ```text
> [('AGCG', 1), ('AGCT', 3), ('CAGC', 4), ('CCAG', 4), ('CGTA', 1), ('CTTA', 3), ('GCGT', 1), ('GCTT', 3), ('GTAC', 1), ('TACG', 4), ('TTAC', 3)]
> ['AGCGTAC', 'AGCTTAC', 'CCAGC', 'TACG']
> ```
>
> ```mermaid
> flowchart LR
>     CCA -->|"CCAG ×4"| CAG -->|"CAGC ×4"| AGC
>     AGC -->|"AGCT ×3"| GCT -->|"GCTT ×3"| CTT -->|"CTTA ×3"| TTA -->|"TTAC ×3"| TAC
>     AGC -.->|"AGCG ×1"| GCG -.->|"GCGT ×1"| CGT -.->|"CGTA ×1"| GTA -.->|"GTAC ×1"| TAC
>     TAC -->|"TACG ×4"| ACG
> ```
>
> 1. **Shared k-mers.** The error is at position 5, at least $k - 1 = 3$ bases from both ends, so the first and last k-mers of the error read (`CCAG`, `CAGC`, `TACG`) are correct and counted 4 times.
> 2. **The bubble.** The $k = 4$ k-mers covering position 5 differ: `AGCG GCGT CGTA GTAC`, each seen once, form a second path from `AGC` to `TAC`, parallel to the true path (count 3).
> 3. **Unitigs.** `AGC` and `TAC` now branch, so the graph splits into four unitigs, two of which are the alternative branches `AGCTTAC` and `AGCGTAC`.
> 4. **Repair.** Removing k-mers seen once (or popping the bubble towards its heavier branch) leaves `CCAGCTTACG` as a single unitig. Had the error been at position 9 (the last base), only `TACG` would change, into a one-edge tip from `TAC`.

## Common misconceptions

> [!warning] "The assembler outputs the Eulerian path"
> With repeats there are many Eulerian paths and nothing in the k-mers chooses between them; with errors and gaps there is none. Assemblers report unitigs and contigs, the parts common to all valid walks.

> [!warning] "A larger k is always better"
> Larger $k$ resolves longer repeats but lowers $c_k$ and multiplies the k-mers spoiled by errors: in the table, $k = 95$ gives 202 unitigs against 1 at $k = 68$.

> [!warning] "More coverage makes the graph bigger"
> Error-free coverage only raises counts. The graph grows with coverage through **errors**: each extra read brings new erroneous k-mers, which is why cleaning is needed.

> [!warning] "Cutting reads into k-mers loses nothing"
> It loses the linkage between k-mers further apart than $k$ inside the same read. A 100 bp read spanning a 66 bp repeat resolves it, but its 31-mers no longer do: the same repeat breaks the $k = 31$ graph.

## Exercises

> [!question] Exercise 1 (L2)
> Build the de Bruijn graph of the 3-mers of `ATGCATGA` (nodes, edges with multiplicities) and find its Eulerian path.

> [!success]- Solution
> 3-mers: ATG, TGC, GCA, CAT, ATG, TGA. Nodes: AT, TG, GC, CA, GA (5). Edges: AT→TG twice, TG→GC, GC→CA, CA→AT, TG→GA (6 edges). AT has one more out- than in-edge (start), GA one more in- than out-edge (end). Leaving TG towards GA first would strand the GC→CA→AT loop, so the only Eulerian path is AT→TG→GC→CA→AT→TG→GA, which spells `ATGCATGA`.

> [!question] Exercise 2 (L2)
> Reads of 150 bp are sequenced at $c = 40$ with 1% errors. Compute $c_k$ and the probability that a k-mer occurrence is error-free for $k = 21, 51, 101, 127$. Which $k$ looks unwise?

> [!success]- Solution
> ```python
> for k in (21, 51, 101, 127):
>     print(f"L = 150, c = 40, k = {k}: c_k = {40 * (150 - k + 1) / 150:.1f}, "
>           f"P(k-mer error-free | 1% errors) = {0.99 ** k:.2f}")
> ```
> Output: $c_k$ = 34.7, 26.7, 13.3, 6.4 and error-free probabilities 0.81, 0.60, 0.36, 0.28. At $k = 127$ the error-free k-mer coverage is about $6.4 \times 0.28 \approx 1.8$: true k-mers become as rare as errors and coverage gaps appear. Intermediate $k$ balances repeats against coverage.

> [!question] Exercise 3 (L2)
> A genome contains a 300 bp repeat with distinct flanks. Which $k$ resolves it? Is it possible with 150 bp reads?

> [!success]- Solution
> Need $k - 1 > 300$, so $k \ge 302$. Since $k \le L = 150$, no: no k-mer of these reads can span the repeat. Read pairs from long enough fragments, or longer reads, are required ([[Genome Assembly]], Exercise 2).

> [!question] Exercise 4 (L3, Python)
> Continuing the code above (same random generator), sample the same genome with 0.5% errors, build the 31-mer graph, and compare unitigs and dead-end nodes when keeping k-mers seen at least 1, 2 or 3 times.

> [!success]- Solution
> ```python
> reads_err = sample_reads(genome, cov * len(genome) // L, L, 0.005, rng)
> k = 31
> km = kmer_counts(reads_err, k)
> spectrum = Counter(km.values())
> print(f"k = {k}: {len(km)} distinct k-mers, {spectrum[1]} seen once, {spectrum[2]} twice "
>       f"(error-free reads would give {len(set(genome[i:i + k] for i in range(len(genome) - k + 1)))})")
> for cutoff in (1, 2, 3):
>     solid = {x: c for x, c in km.items() if c >= cutoff}
>     paths = unitigs(solid)
>     succ, pred = defaultdict(int), defaultdict(int)
>     for x in solid:
>         succ[x[:-1]] += 1
>         pred[x[1:]] += 1
>     dead_ends = sum(1 for v in set(succ) | set(pred) if succ[v] == 0 or pred[v] == 0)
>     print(f"keep count >= {cutoff}: {len(solid)} k-mers, {len(paths)} unitigs, longest {max(map(len, paths))}, "
>           f"dead-end nodes {dead_ends}")
> ```
> ```text
> k = 31: 19901 distinct k-mers, 14882 seen once, 186 twice (error-free reads would give 4854)
> keep count >= 1: 19901 k-mers, 1482 unitigs, longest 100, dead-end nodes 438
> keep count >= 2: 5019 k-mers, 35 unitigs, longest 722, dead-end nodes 19
> keep count >= 3: 4833 k-mers, 4 unitigs, longest 1654, dead-end nodes 2
> ```
> Raw, errors quadruple the graph and shatter it: no unitig is longer than a read. Discarding k-mers seen once removes most bubbles and tips; at a cutoff of 3 the graph has the 4 unitigs of the error-free case (the repeat still branches at $k = 31$) and only the 2 true ends are dead ends. The price is about 21 true k-mers lost ($4{,}854 - 4{,}833$), harmless here but costly at low coverage.

> [!question] Exercise 5 (L3)
> For reads of $L = 100$ and $k = 31$, at which positions does a single substitution create a bubble rather than a tip? What fraction is that? How does it change with $k$?

> [!success]- Solution
> A bubble needs $k - 1 = 30$ correct bases on both sides: $30 \le i \le L - k = 69$ (0-based), i.e. $L - 2k + 2 = 40$ positions, 40% of errors (if errors are uniform along the read). At $k = 21$: $100 - 42 + 2 = 60\%$; at $k = 51$: none, since $L - 2k + 2 = 0$. Larger $k$ turns more errors into tips, which are easy to clip but also look like the true ends of coverage gaps.

> [!question] Exercise 6 (L3)
> Prove that canonical k-mers (the smaller of a k-mer and its reverse complement) never coincide with their partner when $k$ is odd, and give a 4-mer for which they do.

> [!success]- Solution
> If $w = \mathrm{rc}(w)$, then $w_i = c(w_{k+1-i})$ for all $i$; for odd $k$ take $i = (k + 1)/2$: $w_i = c(w_i)$, but complementation has no fixed point. For even $k$, reverse palindromes exist, e.g. `ACGT` $= \mathrm{rc}(\texttt{ACGT})$: such a k-mer is its own partner, and in a strand-merged graph its node is ambiguous about orientation.

## Mastery checklist

- [ ] 1 Recognized: I can define the de Bruijn graph of a set of k-mers and say why the genome is an Eulerian path in it.
- [ ] 2 Understood: I can explain unitigs, the $r \ge k - 1$ repeat condition, and the trade-off of $k$ against coverage and errors.
- [ ] 3 Practiced: I can build the graph from reads, extract unitigs, and show bubbles, tips and the effect of a count cutoff in Python.
- [ ] 4 Applied: I assembled real short reads of a bacterial genome with a de Bruijn assembler at several $k$ and explained the differences in contig counts.
- [ ] 5 Explained: I can compare de Bruijn and overlap-based assembly, and teach how errors, heterozygosity, both strands and read pairs change the graph.

## References

[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Assemble Genomes?" (de Bruijn graphs, Eulerian paths, contig generation from maximal non-branching paths).
[^pevzner]: [[Pevzner 2001 - An Eulerian Path Approach to DNA Fragment Assembly]], *PNAS* 98(17):9748-9753.
[^zerbino]: [[Zerbino 2008 - Velvet - Algorithms for De Novo Short Read Assembly Using De Bruijn Graphs]], *Genome Research* 18(5):821-829 (error removal: tips, Tour Bus, coverage cutoff; paired short reads).
[^miller]: [[Miller 2010 - Assembly Algorithms for Next-Generation Sequencing Data]], *Genomics* 95(6):315-327.
