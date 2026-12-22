---
aliases:
  - Eulerian Trail
  - Euler Path
  - Eulerian Cycle
  - Eulerian Circuit
  - Euler Tour
  - Euler's Theorem (graphs)
  - Königsberg Bridge Problem
  - Chemin eulérien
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
  - "[[Connected Component]]"
  - "[[K-mer]]"
related:
  - "[[Hamiltonian Path]]"
  - "[[De Bruijn Graph]]"
  - "[[Genome Assembly]]"
  - "[[Overlap-Layout-Consensus]]"
  - "[[De Bruijn Sequence]]"
  - "[[Graph Traversal]]"
  - "[[Directed Acyclic Graph]]"
projects: []
sources:
  - "[[Euler 1736 - Solution of a Problem Relating to the Geometry of Position]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Pevzner 2001 - An Eulerian Path Approach to DNA Fragment Assembly]]"
---

# Eulerian Path

> [!abstract]
> An Eulerian path uses every edge of a graph exactly once. Whether one exists is decided by counting the edges at each vertex (Euler, 1736), and one is found in linear time, which is why genome assemblers turn reads into a de Bruijn graph whose Eulerian paths spell the genome.

## Definition

Let $G$ be a graph in which repeated edges are allowed (a **multigraph**). An **Eulerian path** (or trail) is a walk that traverses **every edge exactly once**; vertices may be visited many times. An **Eulerian cycle** (circuit, tour) is an Eulerian path that ends where it started.[^euler][^compeau-asm] The same definitions apply to directed multigraphs, with edges followed in their direction.

## Why it matters

- **Genome assembly.** Cut a genome into its [[K-mer|k-mers]], make each k-mer an edge from its prefix $(k-1)$-mer to its suffix $(k-1)$-mer: the genome is spelled by an Eulerian path of this **de Bruijn graph**.[^compeau-asm][^pevzner] Pevzner, Tang and Waterman reduced fragment assembly to a variation of the Eulerian path problem as an alternative to the overlap-layout-consensus paradigm;[^pevzner] short-read assemblers build on this idea ([[De Bruijn Graph]], [[Genome Assembly]]).
- **Easy versus hard.** Visiting every **edge** once is decided by a local degree test and solved in linear time; visiting every **vertex** once ([[Hamiltonian Path]]) has no known efficient algorithm. Choosing the graph in which the answer is an Eulerian path is what made assembly of millions of reads tractable.[^compeau-asm]
- **Repeats are visible.** When a genome contains repeats longer than $k - 1$, its de Bruijn graph has several Eulerian paths, i.e. several genomes consistent with the same k-mers: the combinatorial reason why repeats fragment assemblies.[^pevzner]

## Core (L2)

### Königsberg

```mermaid
flowchart LR
  B((B: north bank)) ---|b1| A((A: island))
  B ---|b2| A
  A ---|b3| C((C: south bank))
  A ---|b4| C
  A ---|b5| D((D: east))
  B ---|b6| D
  C ---|b7| D
```

*The seven bridges as a multigraph: land masses are vertices, bridges are edges. Degrees: A 5, B 3, C 3, D 3.*

Euler asked whether a walk can cross each of the seven bridges of Königsberg exactly once. A walk that passes **through** a land mass enters and leaves it, using two of its bridges each time; only the start and the end can use an odd number. All four land masses have an odd number of bridges, so no such walk exists. Euler stated the general rule: impossible if more than two regions have an odd number of bridges, possible from one of the two odd regions if there are exactly two, and from anywhere if there are none.[^euler]

### Euler's theorem

> **Undirected.** A connected multigraph (isolated vertices ignored) has an Eulerian cycle iff every vertex has even degree, and an Eulerian path that is not a cycle iff exactly two vertices have odd degree; the path then starts at one and ends at the other.[^euler][^compeau-asm]

> **Directed.** A directed multigraph whose underlying graph is connected (isolated vertices ignored) has an Eulerian cycle iff it is **balanced**: $\deg^-(v) = \deg^+(v)$ for every vertex. It has an Eulerian path that is not a cycle iff exactly one vertex has $\deg^+ - \deg^- = 1$ (the start), exactly one has $\deg^- - \deg^+ = 1$ (the end) and all others are balanced.[^compeau-asm]

**Necessity** is the Königsberg argument: each intermediate visit uses one edge in and one edge out. **Sufficiency** (directed, balanced case) is a construction:

1. Start at any vertex $s$ and follow unused edges until stuck. Because every vertex is balanced, entering a vertex $v \ne s$ always leaves an unused outgoing edge, so the walk can only get stuck at $s$: it is a closed walk $C$.
2. If $C$ uses every edge, done. Otherwise, by connectivity, some vertex $v$ of $C$ still has unused edges; the unused edges still form a balanced graph, so a closed walk $C'$ from $v$ exists by step 1.
3. **Splice** $C'$ into $C$ at $v$ and repeat. Each round uses more edges, so the process ends with an Eulerian cycle.

For a path, add the edge end → start: the graph becomes balanced, find an Eulerian cycle, and remove that edge. With a stack, the splicing runs in $O(|E|)$ time (code below). The degree test alone is not enough: an undirected graph with all degrees even but two components has no Eulerian cycle, so connectivity must be checked too.

### Bio: assembly as an Eulerian path

For a string $S$ and an integer $k$, the **k-mer composition** of $S$ is the multiset of its $|S| - k + 1$ substrings of length $k$. Each k-mer $w$ becomes an edge $w_{1..k-1} \to w_{2..k}$; consecutive k-mers of $S$ share $k - 1$ letters, so they are consecutive edges, and $S$ itself is an Eulerian path that spells $S$ by taking the first node and then the last letter of each following node.[^compeau-asm] Reconstructing a genome from perfect k-mers is therefore finding an Eulerian path, in time linear in the number of k-mers.

```mermaid
flowchart LR
  CCA --> CAC --> ACG
  ACG --> CGT --> GTT --> TTA --> TAC --> ACG
  ACG --> CGA --> GAA --> AAA --> AAC --> ACG
  ACG --> CGG --> GGT
```

*De Bruijn graph of the 4-mers of the invented string `CCACGTTACGAAACGGT`. The 3-mer ACG occurs three times: in- and out-degree 3. The two loops can be traversed in either order.*

The figure shows the catch. Both loop orders give Eulerian paths, and they spell two different strings with the same 4-mer composition: `CCACGTTACGAAACGGT` and `CCACGAAACGTTACGGT` (code and Worked example). Nothing in the k-mers decides between them. With $k = 5$ the repeat ACG is no longer a full $(k-1)$-mer node shared by the loops, and the reconstruction is unique. Real assemblers face this with repeats of thousands of bases; EULER resolved repeats except long perfect ones,[^pevzner] and handling errors, coverage and both strands is the subject of [[De Bruijn Graph]] and [[Genome Assembly]].

## Advanced (L3)

### Edges or vertices: the same data, two problems

Put the k-mers on the **vertices** instead, with an edge $u \to v$ when the suffix of $u$ equals the prefix of $v$ over $k - 1$ letters: this is an overlap graph, and the genome becomes a path visiting every vertex once, a [[Hamiltonian Path]]. The overlap graph of k-mers is the **line graph** of the de Bruijn graph (its vertices are the de Bruijn edges, joined when one edge ends where the next begins), so a Hamiltonian path there is exactly an Eulerian path here. Same information, but the edge-centric view exposes the structure that makes the problem easy.[^compeau-asm][^pevzner]

### De Bruijn sequences

Take all $4^{k}$ possible k-mers as edges. Every $(k-1)$-mer then has 4 incoming edges (one per first letter) and 4 outgoing edges (one per last letter): the graph is balanced, and it is strongly connected (any $(k-1)$-mer reaches any other by appending the other's letters one by one). By Euler's theorem it has an Eulerian cycle, which spells a **cyclic** string of length $4^k$ containing every k-mer exactly once (Exercise 5). These are [[De Bruijn Sequence|de Bruijn sequences]], the origin of the graphs' name.

### Counting Eulerian paths

The number of Eulerian paths measures ambiguity: one path means a unique reconstruction, many paths mean the k-mers cannot decide. In a balanced graph a vertex of in- and out-degree $d$ allows the outgoing edges to be used in different orders, so counts grow multiplicatively with the number and multiplicity of repeated $(k-1)$-mers. Assemblers therefore do not output one arbitrary Eulerian path: they output the unambiguous stretches (contigs) and stop at branching vertices ([[Genome Assembly]]).

## Mathematical representation

- Multigraph $G = (V, E)$ with an edge multiset; $\deg(v)$ counts edge ends at $v$. Directed: $\deg^+(v)$ out-edges, $\deg^-(v)$ in-edges, imbalance $\delta(v) = \deg^+(v) - \deg^-(v)$, with $\sum_v \delta(v) = 0$.
- **Undirected criterion**: connected on non-isolated vertices, and $|\{v : \deg(v) \text{ odd}\}| \in \{0, 2\}$ (0: cycle; 2: path between the odd vertices). By the handshake lemma, the number of odd vertices is always even ([[Graph#The handshake lemma]]).
- **Directed criterion**: underlying graph connected on non-isolated vertices and either $\delta \equiv 0$ (cycle), or $\delta(s) = 1$, $\delta(t) = -1$, $\delta(v) = 0$ otherwise (path from $s$ to $t$).
- **De Bruijn graph** of a k-mer multiset $K$: $V = \{w_{1..k-1}, w_{2..k} : w \in K\}$, one edge $w_{1..k-1} \to w_{2..k}$ per element of $K$ (with multiplicity). A path $v_0 \to \dots \to v_\ell$ spells $v_0 \cdot v_1[k-1] \cdots v_\ell[k-1]$, of length $\ell + k - 1$.
- **Complete de Bruijn graph** on alphabet $\Sigma$: $V = \Sigma^{k-1}$, $E = \Sigma^k$, $\deg^+ = \deg^- = |\Sigma|$ everywhere.

## Computational representation

The graph is a dictionary from each $(k-1)$-mer to the list of its successors, one entry per k-mer, so repeated k-mers become parallel edges.

```python
from collections import Counter, defaultdict

def degrees_undirected(edges):
    deg = Counter()
    for u, v in edges:
        deg[u] += 1
        deg[v] += 1
    return deg

# Koenigsberg: island A, banks B and C, eastern land D; seven bridges (multigraph).
BRIDGES = [("A", "B"), ("A", "B"), ("A", "C"), ("A", "C"), ("A", "D"), ("B", "D"), ("C", "D")]
deg = degrees_undirected(BRIDGES)
print(dict(deg), [v for v in deg if deg[v] % 2])

def de_bruijn(kmers):
    """Edge-centric de Bruijn multigraph: each k-mer is an edge prefix -> suffix."""
    graph = defaultdict(list)
    for kmer in kmers:
        graph[kmer[:-1]].append(kmer[1:])
    return graph

def eulerian_path(graph):
    """A path using every edge once in a directed multigraph, or None."""
    out_deg = Counter({u: len(vs) for u, vs in graph.items()})
    in_deg = Counter(v for vs in graph.values() for v in vs)
    nodes = set(out_deg) | set(in_deg)
    diff = {v: out_deg[v] - in_deg[v] for v in nodes}
    starts = [v for v in nodes if diff[v] == 1]
    ends = [v for v in nodes if diff[v] == -1]
    if any(abs(d) > 1 for d in diff.values()) or len(starts) > 1 or len(ends) > 1:
        return None                                   # Euler's degree condition fails
    start = starts[0] if starts else min(graph)
    unused = {u: sorted(vs, reverse=True) for u, vs in graph.items()}
    stack, path = [start], []
    while stack:                                      # walk, and splice in detours
        u = stack[-1]
        if unused.get(u):
            stack.append(unused[u].pop())
        else:
            path.append(stack.pop())
    path.reverse()
    return path if len(path) == sum(out_deg.values()) + 1 else None   # connectivity

def spell(path):
    return path[0] + "".join(node[-1] for node in path[1:])

def composition(text, k):
    return sorted(text[i:i + k] for i in range(len(text) - k + 1))

genome = "ATGGCGTGCA"                                 # invented
kmers = composition(genome, 4)
g = de_bruijn(kmers)
print(kmers)
print(dict(g))
path = eulerian_path(g)
print(path, spell(path), spell(path) == genome)
```

```text
{'A': 5, 'B': 3, 'C': 3, 'D': 3} ['A', 'B', 'C', 'D']
['ATGG', 'CGTG', 'GCGT', 'GGCG', 'GTGC', 'TGCA', 'TGGC']
{'ATG': ['TGG'], 'CGT': ['GTG'], 'GCG': ['CGT'], 'GGC': ['GCG'], 'GTG': ['TGC'], 'TGC': ['GCA'], 'TGG': ['GGC']}
['ATG', 'TGG', 'GGC', 'GCG', 'CGT', 'GTG', 'TGC', 'GCA'] ATGGCGTGCA True
```

The k-mers are given in sorted order, not in genome order, as an assembler receives them; the Eulerian path restores the order. The stack loop is the splicing proof: when a vertex has no unused edge left, it is final and moves to the output, and detours found later are inserted before it. The final length test catches disconnected graphs that pass the degree test. The second block (continuing the first) lists every string that an Eulerian path can spell, by backtracking, to show the effect of a repeat:

```python
def all_eulerian_spellings(graph):
    """Every string spelled by an Eulerian path (backtracking; toy graphs only)."""
    edges = Counter((u, v) for u, vs in graph.items() for v in vs)
    total = sum(edges.values())
    out_deg = Counter({u: len(vs) for u, vs in graph.items()})
    in_deg = Counter(v for vs in graph.values() for v in vs)
    starts = [v for v in out_deg if out_deg[v] - in_deg[v] == 1] or sorted(out_deg)
    found = set()
    def extend(path, used):
        if used == total:
            found.add(spell(path))
            return
        for (u, v), c in edges.items():
            if u == path[-1] and c > 0:
                edges[(u, v)] -= 1
                extend(path + [v], used + 1)
                edges[(u, v)] += 1
    for s in starts:
        extend([s], 0)
    return sorted(found)

repeat_genome = "CCACGTTACGAAACGGT"                   # invented, ACG occurs three times
print(all_eulerian_spellings(de_bruijn(composition(repeat_genome, 4))))
print(all_eulerian_spellings(de_bruijn(composition(repeat_genome, 5))))
```

```text
['CCACGAAACGTTACGGT', 'CCACGTTACGAAACGGT']
['CCACGTTACGAAACGGT']
```

## Worked example

> [!example] Reading the repeat graph (invented string `CCACGTTACGAAACGGT`, $k = 4$)
> 1. **k-mers**: 17 letters give $17 - 4 + 1 = 14$ k-mers, hence 14 edges; nodes are 3-mers.
> 2. **Degrees**: CCA has out 1, in 0: start. GGT has in 1, out 0: end. ACG is entered from CAC, TAC and AAC and left towards CGT, CGA and CGG: in 3, out 3, balanced. Every other node has in 1, out 1. The directed criterion holds, so an Eulerian path from CCA to GGT exists.
> 3. **Walk**: from CCA, reach ACG. Three exits: CGT starts the loop through TTA and returns to ACG; CGA starts the loop through AAA and returns; CGG leads to the end. Taking CGG first would leave both loops unused: not Eulerian. So the path does the two loops, in either order, and then CGG, GGT.
> 4. **Spellings**: loop TTA first gives `CC ACG TTACG AAACG GT` = `CCACGTTACGAAACGGT`; loop AAA first gives `CCACGAAACGTTACGGT`. Same 4-mers, different genomes.
> 5. **Larger k**: with $k = 5$, nodes are 4-mers; ACG is now inside the different nodes CACG, TACG, AACG, the branching disappears, and the code finds a single spelling. A repeat is resolved when $k - 1$ exceeds its length, which is why assemblers want long k-mers and long reads.

## Common misconceptions

> [!warning] "An Eulerian path visits every vertex once"
> It uses every **edge** once and may pass through a vertex many times (ACG three times above). Visiting every vertex once is the [[Hamiltonian Path]], a different and much harder problem.

> [!warning] "Even degrees are enough"
> The degree condition must be combined with connectivity (ignoring isolated vertices). Two disjoint triangles have all degrees even and no Eulerian cycle. In assembly, a coverage gap splits the de Bruijn graph and no single path spells the genome.

> [!warning] "In a de Bruijn graph the k-mers are the nodes"
> In the formulation of this note, k-mers are **edges** between $(k-1)$-mers.[^compeau-asm] Putting k-mers on nodes gives the overlap graph, where the genome is a Hamiltonian path. Check which convention a text or a tool uses before reasoning about paths.

> [!warning] "The Eulerian path is the genome"
> Only if the k-mers are complete and error-free, their multiplicities known, and no repeat is longer than $k - 1$. Otherwise there are several Eulerian paths or none, and assemblers report contigs, not a single path.[^pevzner]

## Exercises

> [!question] Exercise 1 (L2)
> Which connected graphs have an Eulerian cycle, an Eulerian path only, or neither? (a) the complete graph $K_4$; (b) $K_5$; (c) a square with one diagonal; (d) a path with 5 vertices.

> [!success]- Solution
> (a) $K_4$: all degrees 3, four odd vertices: neither. (b) $K_5$: all degrees 4: Eulerian cycle. (c) The two ends of the diagonal have degree 3, the others 2: an Eulerian path from one end of the diagonal to the other, no cycle. (d) Two leaves of degree 1, others 2: an Eulerian path (the graph itself), no cycle.

> [!question] Exercise 2 (L2)
> How many bridges would Königsberg have needed to add to allow a walk crossing every bridge once? A closed walk?

> [!success]- Solution
> All four land masses are odd. One new bridge between two of them (say B and C) makes those two even and leaves two odd vertices (A and D): an Eulerian path from A to D exists. A closed walk needs zero odd vertices: two new bridges, e.g. B-C and A-D. Each new edge changes the parity of exactly two vertices, so one bridge cannot suffice for a closed walk.

> [!question] Exercise 3 (L2, Python)
> For the k-mers `ACG CGT GTA TAC ACC`, compute the in- and out-degree of each 2-mer by hand, predict the start and end, then check with `eulerian_path`. What happens with `ACG CGT TTA TAA`?

> [!success]- Solution
> AC: out 2 (ACG, ACC), in 1 (TAC): start. CC: in 1, out 0: end. CG, GT, TA: balanced.
> ```python
> print(eulerian_path(de_bruijn(["ACG", "CGT", "GTA", "TAC", "ACC"])))
> print(eulerian_path(de_bruijn(["ACG", "CGT", "TTA", "TAA"])))
> ```
> Output: `['AC', 'CG', 'GT', 'TA', 'AC', 'CC']`, which spells `ACGTACC`, then `None`. The second set has two starts (AC and TT) and two ends (GT and AA): the degree condition fails, and the graph is in two pieces anyway, like reads from two regions with a gap between them.

> [!question] Exercise 4 (L3)
> Prove that the stack-based `eulerian_path` runs in $O(|E| + |V|)$ time and returns a valid Eulerian path whenever the directed criterion holds and the graph is connected.

> [!success]- Solution
> Time: each edge is popped from `unused` once and each vertex pushed on the stack once per edge entering it, so stack operations total $O(|E|)$; building degrees and lists is $O(|V| + |E|)$ (sorting adjacency lists adds a logarithmic factor that is only there to make the output deterministic). Validity: a vertex is moved to the output only when it has no unused out-edge. Reading the output backwards, consecutive vertices are joined by the edge that pushed the later one, so the reversed output is a walk; every edge is pushed exactly once, so it is used once. The walk starts at the start vertex (bottom of the stack). When the stack top gets stuck at a vertex other than the end, that vertex closes a detour, which is exactly the splicing of the sufficiency proof. If the graph were disconnected, some edges would never be reached: the final length test detects it.

> [!question] Exercise 5 (L3, Python)
> Build the complete de Bruijn graph of all 16 DNA 2-mers, find an Eulerian cycle, and turn it into a cyclic string of length 16 that contains every 2-mer exactly once.

> [!success]- Solution
> ```python
> from itertools import product
>
> all_2mers = ["".join(p) for p in product("ACGT", repeat=2)]
> cycle = eulerian_path(de_bruijn(all_2mers))
> cyclic_seq = "".join(node[0] for node in cycle[:-1])
> windows = {(cyclic_seq + cyclic_seq[0])[i:i + 2] for i in range(len(cyclic_seq))}
> print(cycle[0] == cycle[-1], cyclic_seq, len(cyclic_seq), len(windows))
> ```
> Output: `True AACAGATCCGCTGGTT 16 16`. Each node (a 1-mer) has 4 in- and 4 out-edges, so the graph is balanced and the path closes. Reading the 16 windows of length 2 around the circle gives the 16 distinct 2-mers: a de Bruijn sequence. A linear version needs one extra letter (17 letters), the minimum possible for 16 windows.

## Mastery checklist

- [ ] 1 Recognized: I can define Eulerian path and cycle and tell the Königsberg story with its degrees.
- [ ] 2 Understood: I can state and prove Euler's theorem in its undirected and directed forms, including why connectivity is needed.
- [ ] 3 Practiced: I can build a de Bruijn graph from k-mers and implement the linear-time Eulerian path algorithm in Python.
- [ ] 4 Applied: I reconstructed a sequence from the k-mers of a real short genome region and measured how the number of reconstructions changes with $k$.
- [ ] 5 Explained: I can explain why assembly is Eulerian in de Bruijn graphs but Hamiltonian in overlap graphs, how repeats create several Eulerian paths, and how de Bruijn sequences follow from Euler's theorem.

## References

[^euler]: [[Euler 1736 - Solution of a Problem Relating to the Geometry of Position]], *Commentarii academiae scientiarum Petropolitanae* 8:128-140.
[^compeau-asm]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Assemble Genomes?" (string reconstruction from k-mer composition, de Bruijn graphs, Euler's theorem, Eulerian cycles and paths, the Königsberg problem).
[^pevzner]: [[Pevzner 2001 - An Eulerian Path Approach to DNA Fragment Assembly]], *PNAS* 98(17):9748-9753.
