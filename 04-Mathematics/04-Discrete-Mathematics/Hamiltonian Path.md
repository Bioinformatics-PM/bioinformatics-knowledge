---
aliases:
  - Hamiltonian Cycle
  - Hamiltonian Circuit
  - Hamilton Path
  - Hamiltonian Path Problem
  - Chemin hamiltonien
tags:
  - type/concept
  - domain/mathematics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Graph]]"
  - "[[Directed Graph]]"
  - "[[Eulerian Path]]"
  - "[[Permutation]]"
  - "[[Big O Notation]]"
related:
  - "[[Eulerian Path]]"
  - "[[Overlap-Layout-Consensus]]"
  - "[[De Bruijn Graph]]"
  - "[[Genome Assembly]]"
  - "[[NP-Completeness]]"
  - "[[Shortest Common Superstring]]"
  - "[[Long-Read Assembly]]"
  - "[[Bipartite Graph]]"
  - "[[Dynamic Programming]]"
projects: []
sources:
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[Pevzner 2001 - An Eulerian Path Approach to DNA Fragment Assembly]]"
  - "[[Myers 2005 - The Fragment Assembly String Graph]]"
---

# Hamiltonian Path

> [!abstract]
> A Hamiltonian path visits every vertex of a graph exactly once. Unlike its Eulerian cousin, no simple test decides whether one exists and no efficient algorithm is known to find one, which is why genome assembly moved from overlap graphs, where the genome is a Hamiltonian path, to de Bruijn graphs, where it is an Eulerian one.

## Definition

In a graph or [[Directed Graph]] $G = (V, E)$ with $n$ vertices, a **Hamiltonian path** is a path $v_1, v_2, \dots, v_n$ that contains every vertex exactly once, with $\{v_i, v_{i+1}\} \in E$ (or $(v_i, v_{i+1}) \in E$) for every $i$. A **Hamiltonian cycle** is a cycle through every vertex exactly once. Deciding whether a graph has a Hamiltonian cycle is NP-complete,[^clrs] and so is the path version.

## Why it matters

- **Overlap-based assembly.** Make each read a vertex and draw an edge $u \to v$ when a suffix of $u$ matches a prefix of $v$: reading the genome from left to right visits every read once, so the genome is a Hamiltonian path of this **overlap graph**.[^compeau-asm] This is the graph of the [[Overlap-Layout-Consensus]] paradigm.
- **Why assemblers changed graphs.** No efficient algorithm is known for Hamiltonian paths, whereas Eulerian paths are found in linear time; turning k-mers into edges of a de Bruijn graph converts assembly into an [[Eulerian Path]] problem.[^compeau-asm][^pevzner] Choosing the model decides tractability.
- **NP-completeness in practice.** The Hamiltonian cycle problem is one of the classical NP-complete problems used to prove other problems hard ([[NP-Completeness]]).[^clrs] Recognizing a disguised Hamiltonian problem in a biological question tells you to look for structure, heuristics or a different model, not for an exact fast algorithm.

## Core (L2)

### Examples and necessary conditions

- A path graph and a cycle graph are their own Hamiltonian path and cycle; a complete graph $K_n$ has $n!$ Hamiltonian paths (any order of the vertices).
- A **star** (one centre joined to 3 leaves) has none: a path can pass through the centre only once, so it visits at most two leaves.
- **Necessary conditions** are easy to state: $G$ must be connected; at most two vertices can have degree 1 (only the ends of the path); and in a [[Bipartite Graph]] with parts $L$ and $R$, the path alternates sides, so $\big||L| - |R|\big| \le 1$ for a path and $|L| = |R|$ for a cycle.
- **No sufficient local test exists** in the way Euler's degree condition works for Eulerian paths: whether a path through all vertices exists depends on the global arrangement of edges, and the decision problem is NP-complete.[^clrs] No polynomial-time algorithm is known, and finding one would prove P = NP ([[NP-Completeness]]).

### Exhaustive search and dynamic programming

The direct method tries all $n!$ orders of the vertices and checks $n - 1$ edges for each: $O(n! \cdot n)$. A [[Dynamic Programming|dynamic program]] over subsets does better: let $H(S, v)$ be true when some path visits exactly the vertex set $S$ and ends at $v$. Then

$$H(\{v\}, v) = \text{true}, \qquad H(S, v) = \bigvee_{u \in S \setminus \{v\},\ (u, v) \in E} H(S \setminus \{v\}, u),$$

and a Hamiltonian path exists iff $H(V, v)$ is true for some $v$. There are $2^n n$ states, each examined in $O(n)$: $O(2^n n^2)$ time. For 20 vertices this is $4 \times 10^8$ steps against $2.4 \times 10^{18}$ orders, but it is still exponential: 60 vertices already need about $4 \times 10^{21}$ steps (Exercise 2), and an assembly has millions of reads.

> [!tip] In plain words
> To know whether a path visits all of $S$ and ends at $v$, take $v$ away and look one step back: some $u$ linked to $v$ must end a path through all the others. The big ∨ means "or": a single yes is enough.

### Bio: the overlap graph

```mermaid
flowchart LR
  R1[ATTAGACC] -->|GACC| R2[GACCTTGA]
  R2 -->|TTGA| R3[TTGACAGT]
  R3 -->|CAGT| R4[CAGTCCAT]
```

*Overlap graph of four invented reads, minimum overlap 3; each edge is labelled with the overlapping letters.*

With reads $r_1, \dots, r_N$ and a minimum overlap length $\ell$, the overlap graph has an edge $r_i \to r_j$ when a suffix of $r_i$ of length at least $\ell$ equals a prefix of $r_j$.[^compeau-asm] A Hamiltonian path gives the **layout**, the order of the reads along the genome, and merging consecutive reads on their overlaps spells the genome: here `ATTAGACC` + `TTGA` + `CAGT` + `CCAT` = `ATTAGACCTTGACAGTCCAT`. With four reads the 24 possible orders can be checked by hand; with millions of reads, neither enumeration nor the subset recursion is possible, and computing all pairwise overlaps is itself expensive.

The k-mer version makes the contrast exact. Take the k-mers of a genome as vertices with an edge when they overlap on $k - 1$ letters: the genome is a Hamiltonian path. Take instead the $(k-1)$-mers as vertices and the k-mers as **edges**: the genome is an Eulerian path of the de Bruijn graph, found in linear time.[^compeau-asm] Pevzner, Tang and Waterman built the EULER assembler on this reformulation, as an alternative to overlap-layout-consensus.[^pevzner]

## Advanced (L3)

### Hard problem, easy instances

NP-completeness is a worst-case statement. The k-mer overlap graph is the **line graph** of the de Bruijn graph: its vertices are de Bruijn edges, and $u \to v$ exactly when edge $u$ ends at the node where edge $v$ starts. A Hamiltonian path in a line graph uses every vertex of it once, that is every edge of the original graph once, in a connected sequence: an Eulerian path of the original. So Hamiltonian paths of k-mer overlap graphs are found in linear time, by going back to the de Bruijn graph (Exercise 3). Read overlap graphs with variable overlap lengths have no such shortcut in general; how layouts are obtained in practice is the subject of [[Overlap-Layout-Consensus]].

### Overlap graphs return: the string graph

Removing redundancy makes overlap graphs workable. If $r_1 \to r_2 \to r_3$ and also $r_1 \to r_3$, the edge $r_1 \to r_3$ is **transitive**: it is implied by the two others and carries no new layout information. Myers's **string graph** is the overlap graph with transitive edges removed, and he gave an expected linear-time algorithm for this transitive reduction.[^myers] Reads keep the long-range information that k-mers discard: a read longer than a repeat spans it, which is how a larger $k$ resolved the repeat in [[Eulerian Path#Worked example]]. Their use with long reads is the subject of [[Long-Read Assembly]].

## Mathematical representation

- A Hamiltonian path is a bijection $\pi : \{1, \dots, n\} \to V$ with $(\pi(i), \pi(i+1)) \in E$ for $1 \le i < n$; a Hamiltonian cycle adds $(\pi(n), \pi(1)) \in E$.
- **Overlap graph** of reads $R$ with minimum overlap $\ell$: $E = \{(u, v) : u \ne v,\ \exists L \ge \ell,\ L < \min(|u|, |v|),\ u_{|u|-L+1..|u|} = v_{1..L}\}$.
- **Bipartite bound**: if $V = L \sqcup R$ and every edge joins $L$ to $R$, a Hamiltonian path has $\big||L| - |R|\big| \le 1$.
- **Subset recurrence**: $H(S, v)$ as above; time $O(2^n n^2)$, memory $O(2^n n)$; replacing $\vee$ by a sum counts the paths.
- **Line graph** $L(G)$ of a directed graph $G$: vertices $E(G)$, an edge $(a, b) \to (b, c)$ for every pair of consecutive edges. Hamiltonian paths of $L(G)$ correspond one-to-one to Eulerian paths of $G$.

## Computational representation

The overlap graph is a dictionary from each read to its successors. Both search methods follow; the exhaustive one is only for toy graphs.

```python
from itertools import permutations

def overlap_graph(reads, min_overlap):
    """Edge u -> v when a suffix of u of length >= min_overlap equals a prefix of v."""
    graph = {r: [] for r in reads}
    for u in reads:
        for v in reads:
            if u != v and any(u[-L:] == v[:L] for L in range(min_overlap, min(len(u), len(v)))):
                graph[u].append(v)
    return graph

def hamiltonian_paths_bruteforce(graph):
    """Try all n! orders of the vertices."""
    return [p for p in permutations(graph)
            if all(b in graph[a] for a, b in zip(p, p[1:]))]

def hamiltonian_path_dp(graph):
    """Dynamic programming over subsets: O(2^n n^2) instead of O(n! n)."""
    nodes = list(graph)
    n = len(nodes)
    index = {v: i for i, v in enumerate(nodes)}
    # reach[mask][j]: predecessor of j on some path covering exactly `mask` and ending at j
    reach = [dict() for _ in range(1 << n)]
    for j in range(n):
        reach[1 << j][j] = None
    for mask in range(1 << n):
        for j in reach[mask]:
            for v in graph[nodes[j]]:
                k = index[v]
                if not mask & (1 << k) and k not in reach[mask | (1 << k)]:
                    reach[mask | (1 << k)][k] = j
    full = (1 << n) - 1
    if not reach[full]:
        return None
    j, mask, path = next(iter(reach[full])), full, []
    while j is not None:
        path.append(nodes[j])
        j, mask = reach[mask][j], mask & ~(1 << j)
    return path[::-1]

def merge(path):
    """Spell a layout: append each read minus its longest overlap with the previous one."""
    text = path[0]
    for u, v in zip(path, path[1:]):
        L = max(L for L in range(1, min(len(u), len(v))) if u[-L:] == v[:L])
        text += v[L:]
    return text

reads = ["TTGACAGT", "ATTAGACC", "CAGTCCAT", "GACCTTGA"]           # invented reads
g = overlap_graph(reads, 3)
print(g)
layout = hamiltonian_paths_bruteforce(g)
print(layout, hamiltonian_path_dp(g) == list(layout[0]))
print(merge(layout[0]))
```

```text
{'TTGACAGT': ['CAGTCCAT'], 'ATTAGACC': ['GACCTTGA'], 'CAGTCCAT': [], 'GACCTTGA': ['TTGACAGT']}
[('ATTAGACC', 'GACCTTGA', 'TTGACAGT', 'CAGTCCAT')] True
ATTAGACCTTGACAGTCCAT
```

The reads arrive shuffled; the unique Hamiltonian path restores their order, and both search methods agree. Exercise 3 applies them to the k-mers of the repeat example of [[Eulerian Path]].

## Worked example

> [!example] Layout of four invented reads, minimum overlap 3
> 1. **Overlaps**: `ATTAGACC` ends with `GACC`, the start of `GACCTTGA` (overlap 4); `GACCTTGA` ends with `TTGA`, the start of `TTGACAGT` (4); `TTGACAGT` ends with `CAGT`, the start of `CAGTCCAT` (4). No other ordered pair shares 3 or more letters.
> 2. **Graph**: three edges forming the chain R1 → R2 → R3 → R4. R1 has no incoming edge and R4 no outgoing one, so any Hamiltonian path must start at R1 and end at R4.
> 3. **Search**: of the $4! = 24$ orders, only R1, R2, R3, R4 follows edges at every step.
> 4. **Consensus**: merging on the overlaps gives `ATTAGACCTTGACAGTCCAT`, 20 letters from 32 read letters: each overlap is counted once.
> 5. **Scaling**: with $10^6$ reads there are $10^6!$ orders and $2^{10^6}$ subsets. Even the comparison of all ordered read pairs to build the graph costs about $10^{12}$ overlap tests. The de Bruijn route avoids both.

## Common misconceptions

> [!warning] "Hamiltonian and Eulerian paths are the same problem on vertices and edges, so they are equally hard"
> Euler's condition is local (degrees and connectivity) and an Eulerian path is found in linear time; no local criterion and no efficient algorithm are known for Hamiltonian paths, whose decision problem is NP-complete.[^clrs] The asymmetry is the whole reason for de Bruijn assemblers.[^compeau-asm]

> [!warning] "NP-complete means every instance is slow"
> It means that no known algorithm is fast on **all** instances. Small graphs, graphs with special structure (line graphs, chains of unique overlaps) and graphs simplified by removing transitive edges are often easy.[^myers] The question is whether your instances are of the hard kind.

> [!warning] "De Bruijn graphs made overlap graphs obsolete"
> They made short-read assembly tractable.[^pevzner] Overlap-based string graphs keep whole reads as units,[^myers] so a read longer than a repeat can span it; their use with long reads is the subject of [[Long-Read Assembly]].

## Exercises

> [!question] Exercise 1 (L2)
> Which of these graphs have a Hamiltonian path, a Hamiltonian cycle, or neither? (a) the star with centre $c$ and leaves $a, b, d$; (b) the cycle $C_5$; (c) the $3 \times 3$ grid graph (9 vertices, edges between horizontal and vertical neighbours). Check (a) with `hamiltonian_path_dp`.

> [!success]- Solution
> (a) Neither: three leaves would all have to be path ends. `hamiltonian_path_dp({"c": ["a", "b", "d"], "a": ["c"], "b": ["c"], "d": ["c"]})` returns `None`, and the exhaustive search finds 0 paths. (b) A Hamiltonian cycle, hence also a path. (c) Colour the grid like a chessboard: 5 cells of one colour (corners and centre), 4 of the other, and every edge joins two colours. A path exists (snake through the rows) and must start and end on the majority colour; a cycle would need equal numbers, so there is none.

> [!question] Exercise 2 (L2, Python)
> Compare $n!$ with $2^n n^2$ for $n = 10, 20, 30, 60$. At $10^9$ operations per second, what is the largest $n$ for which each method finishes in a day?

> [!success]- Solution
> ```python
> from math import factorial
>
> for n in (10, 20, 30, 60):
>     print(n, f"{factorial(n):.2e}", f"{2 ** n * n * n:.2e}")
> ```
> Output: `10 3.63e+06 1.02e+05`, `20 2.43e+18 4.19e+08`, `30 2.65e+32 9.66e+11`, `60 8.32e+81 4.15e+21`. A day is $8.64 \times 10^{13}$ operations: $n!$ passes it between $n = 16$ ($2.1 \times 10^{13}$) and $n = 17$ ($3.6 \times 10^{14}$); $2^n n^2$ between $n = 35$ ($4.2 \times 10^{13}$) and $n = 36$ ($8.9 \times 10^{13}$). Dynamic programming roughly doubles the reachable size, which still means a few dozen reads, not millions.

> [!question] Exercise 3 (L3, Python)
> Count the Hamiltonian paths of the 4-mer overlap graph of the invented string `CCACGTTACGAAACGGT` (the repeat example of [[Eulerian Path]]) with a counting version of the subset recursion. Explain why the answer equals the number of distinct Eulerian spellings found there.

> [!success]- Solution
> ```python
> def count_hamiltonian_paths(graph):
>     """Number of Hamiltonian paths, by the same subset recurrence with counts."""
>     nodes = list(graph)
>     index = {v: i for i, v in enumerate(nodes)}
>     n = len(nodes)
>     ways = [[0] * n for _ in range(1 << n)]
>     for j in range(n):
>         ways[1 << j][j] = 1
>     for mask in range(1 << n):
>         for j in range(n):
>             if ways[mask][j]:
>                 for v in graph[nodes[j]]:
>                     k = index[v]
>                     if not mask & (1 << k):
>                         ways[mask | (1 << k)][k] += ways[mask][j]
>     return sum(ways[(1 << n) - 1])
>
> repeat_genome = "CCACGTTACGAAACGGT"
> kmers = [repeat_genome[i:i + 4] for i in range(len(repeat_genome) - 3)]
> print(len(kmers), len(set(kmers)))
> g3 = overlap_graph(sorted(set(kmers)), 3)
> print(sum(len(v) for v in g3.values()), count_hamiltonian_paths(g3))
> ```
> Output: `14 14`, then `19 2`. The 14 k-mers are distinct, the overlap graph has 19 edges and exactly 2 Hamiltonian paths, matching the 2 strings of the Eulerian computation. The k-mer overlap graph is the line graph of the de Bruijn graph, so its Hamiltonian paths are the de Bruijn Eulerian paths; since all k-mers are distinct, each path spells a different string. The subset recursion needed $2^{14} \times 14 \approx 2.3 \times 10^5$ states for what the Eulerian algorithm does in 14 steps.

> [!question] Exercise 4 (L3)
> The invented reads `ACGTTGCA`, `TTGCAGGA`, `GCAGGATC` have overlaps of 5, 6 and 3 letters (minimum overlap 3). Draw the overlap graph, find the transitive edge, and give the string graph and the assembled sequence.

> [!success]- Solution
> Edges: R1 → R2 (`TTGCA`, 5), R2 → R3 (`GCAGGA`, 6) and R1 → R3 (`GCA`, 3). R1 → R3 is transitive: R1 → R2 → R3 already places R3 after R1, and its short overlap is the shadow of the two longer ones. The string graph keeps R1 → R2 → R3, a chain whose only Hamiltonian path is the layout. Merging: `ACGTTGCA` + `GGA` + `TC` = `ACGTTGCAGGATC`. Removing transitive edges shrinks the graph without losing layouts, which is what makes overlap graphs of many reads manageable.[^myers]

## Mastery checklist

- [ ] 1 Recognized: I can define Hamiltonian path and cycle and tell them apart from Eulerian ones.
- [ ] 2 Understood: I can explain why no degree test decides the problem, state that it is NP-complete, and prove simple obstructions (leaves, bipartite imbalance).
- [ ] 3 Practiced: I can build an overlap graph from reads and find Hamiltonian paths by exhaustive search and by the $O(2^n n^2)$ subset recursion in Python.
- [ ] 4 Applied: I compared the overlap-graph and de Bruijn formulations on the same toy reads and measured how each scales with the number of reads.
- [ ] 5 Explained: I can explain why assemblers moved to de Bruijn graphs, why k-mer overlap graphs are nevertheless easy (line graphs), and why string graphs bring overlaps back for long reads.

## References

[^compeau-asm]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Assemble Genomes?" (overlap graphs and Hamiltonian paths, de Bruijn graphs and Eulerian paths, why the second formulation is tractable).
[^clrs]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), NP-completeness chapter (the Hamiltonian-cycle problem is NP-complete); chapter number not verified.
[^pevzner]: [[Pevzner 2001 - An Eulerian Path Approach to DNA Fragment Assembly]], *PNAS* 98(17):9748-9753.
[^myers]: [[Myers 2005 - The Fragment Assembly String Graph]], *Bioinformatics* 21(Suppl 2):ii79-ii85.
