---
aliases:
  - Digraph
  - Directed Network
  - In-Degree
  - Out-Degree
  - Reachability
  - Strongly Connected Component
  - SCC
  - Condensation Graph
  - Graphe orienté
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
  - "[[Binary Relation]]"
  - "[[Graph Traversal]]"
related:
  - "[[Directed Acyclic Graph]]"
  - "[[Topological Sort]]"
  - "[[Adjacency Matrix]]"
  - "[[Connected Component]]"
  - "[[Graph Representation]]"
  - "[[Gene Regulatory Network]]"
  - "[[Metabolic Network]]"
  - "[[Feedback Loop]]"
  - "[[De Bruijn Graph]]"
  - "[[State Machine]]"
projects: []
sources:
  - "[[Mathematics for Computer Science (Lehman)]]"
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[Coursera Stanford - Algorithms Specialization]]"
  - "[[Barabási 2004 - Network Biology]]"
  - "[[Lambert 2018 - The Human Transcription Factors]]"
  - "[[Johnson 2007 - Genome-Wide Mapping of in Vivo Protein-DNA Interactions]]"
  - "[[Jacob 1961 - Genetic Regulatory Mechanisms in the Synthesis of Proteins]]"
  - "[[Ozbudak 2004 - Multistability in the Lactose Utilization Network of Escherichia coli]]"
  - "[[KEGG]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
---

# Directed Graph

> [!abstract]
> In a directed graph every edge has a direction, from a tail to a head; regulation, reactions and k-mer overlaps are directed, so "who regulates whom", "what lies downstream of this factor" and "which genes form a feedback loop" become questions about in- and out-degrees, reachability and strongly connected components.

## Definition

A **directed graph** (digraph) $G = (V, E)$ has a finite set of vertices $V$ and a set of **directed edges** $E \subseteq V \times V$. The edge $(u, v)$, written $u \to v$, goes from its **tail** $u$ to its **head** $v$; $(u, v)$ and $(v, u)$ are different edges, and a loop $(v, v)$ is allowed unless stated otherwise. The **out-degree** $\deg^+(v)$ counts the edges leaving $v$ and the **in-degree** $\deg^-(v)$ the edges entering it.[^lehman][^clrs20]

A **directed walk** follows edges in their direction; $v$ is **reachable** from $u$, written $u \rightsquigarrow v$, if a directed walk leads from $u$ to $v$. Two vertices are **strongly connected** if each is reachable from the other, and the maximal sets of mutually reachable vertices are the **strongly connected components** (SCCs).[^lehman][^clrs20]

## Why it matters

- **Regulation is directed.** In a gene regulatory network, an edge goes from a regulator (a transcription factor) to the gene whose expression it controls ([[Gene Regulatory Network]]).[^barabasi] Humans have more than 1,600 likely transcription factors,[^lambert] so almost all out-edges start from a small set of vertices, while any gene can receive edges.
- **Pathways are directed.** KEGG pathway maps encode interaction and reaction networks,[^kegg] where substrates lead to products and signals flow from receptors to effectors ([[Metabolic Network]], [[Metabolic Pathway]]).
- **Assembly is directed.** In a de Bruijn graph, an edge joins a $(k-1)$-mer prefix to the $(k-1)$-mer suffix of the same k-mer, and genome assembly looks for a path through these edges in their direction ([[De Bruijn Graph]], [[Eulerian Path]]).[^compeau-asm]
- **Dependencies are directed.** Workflow steps, ontology terms and dynamic programming subproblems point to what they depend on; when there is no cycle, the graph is a [[Directed Acyclic Graph]] and can be ordered ([[Topological Sort]]).

## Core (L2)

### Degrees, sources and sinks

Every edge has exactly one tail and one head, so the directed handshake lemma reads $\sum_v \deg^+(v) = \sum_v \deg^-(v) = |E|$ ([[Graph#Deeper (L2)]]). A vertex with $\deg^-(v) = 0$ is a **source** and one with $\deg^+(v) = 0$ is a **sink**. In a regulatory network the two degrees mean different things:

| Quantity | Meaning in a regulatory network |
|---|---|
| out-degree of a factor | number of genes it regulates (its targets) |
| in-degree of a gene | number of regulators acting on it |
| source | a vertex nothing in the model regulates: an external signal, or a factor whose regulators are missing from the data |
| sink | a target that regulates nothing in the model, typically a gene that is not a transcription factor |

### Reachability is not symmetric

Reachability is reflexive ($u \rightsquigarrow u$ by the walk of length 0) and transitive (concatenate walks), but not symmetric: a factor can reach a gene that cannot reach it back. Two questions follow for any vertex $v$:

- **downstream set** $\{w : v \rightsquigarrow w\}$: everything a perturbation of $v$ could affect, found by a traversal from $v$ along edge directions ([[Graph Traversal]]);
- **upstream set** $\{u : u \rightsquigarrow v\}$: every candidate cause of a change in $v$, found by the same traversal on the **transpose** $G^{\mathsf T}$, which reverses every edge.

In the toy network below, the downstream set of D is {D, E, g2, g3} and the upstream set of g2 is everything except g1 and g3.

### Strongly connected components and feedback

Mutual reachability is an equivalence relation, so the SCCs partition $V$. A vertex on no directed cycle is an SCC by itself; a non-trivial SCC contains cycles, and in biology a directed cycle is a **feedback loop** ([[Feedback Loop]]). Ignoring the directions gives the underlying undirected graph, whose [[Connected Component|connected components]] are the **weakly connected components**: the toy network is weakly connected (one piece) but has six SCCs.

![[toy-grn-strongly-connected-components.svg]]

*Toy regulatory network (invented). A signal S activates A; A, B and C form a loop with one repression; D and E repress each other; g1 to g3 are targets. SCCs: {A, B, C}, {D, E} and four single vertices.*

Feedback loops are found in real regulatory systems. In the *lac* system of *E. coli*, the regulator gene codes for a repressor that acts on the operator of the lactose genes;[^jacob] the permease LacY imports the inducer, which induces more LacY, a positive feedback loop that makes the response bistable.[^ozbudak] Note that this loop passes through a small molecule: a directed graph can mix vertex types (genes, proteins, metabolites) as long as each edge means one stated thing.

### Where the edges come from

A directed edge is a claim about mechanism. Correlation of expression is symmetric and gives undirected edges ([[Gene Co-Expression Network]]). Direction comes from other evidence: a factor binding near a gene's promoter (ChIP-seq mapped the binding of one factor, NRSF, at 1,946 locations of the human genome[^johnson]), or a change in the target when the regulator is perturbed. Binding is not regulation, so an edge list should say which evidence each edge carries.

## Advanced (L3)

### Computing strongly connected components

Testing mutual reachability pair by pair costs one traversal per vertex, $O(V(V + E))$. Two depth-first searches suffice:[^clrs20][^stanford]

1. Run DFS on $G$ and record the vertices in order of **finishing time** ([[Graph Traversal]]).
2. Run DFS on $G^{\mathsf T}$, starting each new search from the unvisited vertex with the **latest** finishing time; each search tree is one SCC.

Why it works, in one line: the vertex that finishes last lies in an SCC with no incoming edge from another SCC; in $G^{\mathsf T}$ that SCC has no outgoing edge, so a search started there cannot leave it. Removing it and repeating peels off the SCCs one by one. Total time $\Theta(V + E)$.[^clrs20]

### The condensation is a DAG

Contract each SCC to one vertex and keep an edge between two SCCs whenever some edge joins them: the result, the **condensation** (component graph), has no directed cycle.[^clrs20] If it had one, all the SCCs on it would be mutually reachable and would form a single SCC. A topological order of the condensation ([[Topological Sort]]) is a regulatory hierarchy: in the toy network, S, then {A, B, C}, then {D, E}, then the targets. Feedback lives inside the components; between them, influence flows one way.

### Signed edges and loop signs

Regulatory edges carry a sign, $+1$ for activation and $-1$ for repression. The sign of a walk is the product of its edge signs, so a loop is **positive** when it contains an even number of repressions. Two mutual repressions (D and E) make a positive loop, the same sign as the *lac* loop with its bistable response;[^ozbudak] the loop A → B → C ⊣ A, with one repression, is negative. The sign of a path from a factor to a gene predicts the direction of the effect of a perturbation only when that path is the only one: with several paths of opposite signs from the same factor to the same gene, the net effect depends on quantities the graph does not hold ([[Network Motif]]).

### Reachability in matrix form

With the [[Adjacency Matrix]] $A$, $u \rightsquigarrow v$ exactly when some power $A^k$ with $0 \le k \le n - 1$ has a non-zero entry $(u, v)$: walks of length $k$ are counted by $A^k$, and a shortest walk never needs more than $n - 1$ edges. The matrix of all reachabilities is the **transitive closure**; it is convenient for small dense graphs, while traversals scale to sparse genome-wide networks.

## Mathematical representation

- $G = (V, E)$, $E \subseteq V \times V$. Out-neighbourhood $N^+(v) = \{w : (v, w) \in E\}$, in-neighbourhood $N^-(v) = \{u : (u, v) \in E\}$, $\deg^\pm(v) = |N^\pm(v)|$, and $\sum_v \deg^+(v) = \sum_v \deg^-(v) = |E|$.
- **Reachability** $\rightsquigarrow$ is the reflexive transitive closure of the edge relation $E$ ([[Binary Relation]]).
- **Strong connectivity** $u \leftrightarrow v \iff u \rightsquigarrow v \wedge v \rightsquigarrow u$ is reflexive, symmetric and transitive; its classes are the SCCs $C_1, \dots, C_r$.
- **Transpose** $G^{\mathsf T} = (V, \{(v, u) : (u, v) \in E\})$ has the same SCCs as $G$ (a walk reversed is a walk of $G^{\mathsf T}$).
- **Condensation** $G^{\mathrm{SCC}} = (\{C_1, \dots, C_r\}, \{(C_i, C_j) : i \ne j,\ \exists (u, v) \in E,\ u \in C_i,\ v \in C_j\})$ is acyclic.
- **Signed digraph**: $\sigma : E \to \{+1, -1\}$; the sign of a walk $W$ is $\prod_{e \in W} \sigma(e)$.

## Computational representation

Store both directions: out-neighbours for "downstream", in-neighbours for "upstream" and for the transpose. The code builds the toy network, computes degrees, sources and sinks, downstream and upstream sets, and the SCCs with the two-pass algorithm (iterative DFS, so long chains do not hit Python's recursion limit).

```python
from collections import deque

# invented toy regulatory network: (regulator, target, sign)
EDGES = [("S", "A", +1), ("A", "B", +1), ("B", "C", +1), ("C", "A", -1),
         ("B", "D", +1), ("D", "E", -1), ("E", "D", -1),
         ("C", "g1", +1), ("C", "g2", +1), ("D", "g2", +1), ("E", "g3", -1)]
V = ["S", "A", "B", "C", "D", "E", "g1", "g2", "g3"]

out_adj = {v: set() for v in V}
in_adj = {v: set() for v in V}
sign = {}
for u, v, s in EDGES:
    out_adj[u].add(v)
    in_adj[v].add(u)
    sign[(u, v)] = s

out_deg = {v: len(out_adj[v]) for v in V}
in_deg = {v: len(in_adj[v]) for v in V}
print(out_deg)
print(in_deg)
print(sum(out_deg.values()), sum(in_deg.values()), len(EDGES))
print("sources", [v for v in V if in_deg[v] == 0], "sinks", [v for v in V if out_deg[v] == 0])

def reachable(adj, s):
    """All vertices reachable from s along edge directions (BFS)."""
    seen, queue = {s}, deque([s])
    while queue:
        u = queue.popleft()
        for w in adj[u]:
            if w not in seen:
                seen.add(w)
                queue.append(w)
    return seen

print("downstream of D:", sorted(reachable(out_adj, "D")))
print("upstream of g2:", sorted(reachable(in_adj, "g2")))

def scc_kosaraju(V, out_adj, in_adj):
    """Strongly connected components: DFS finishing order on G, then DFS on the transpose."""
    order, seen = [], set()
    for root in V:                                   # pass 1: finishing order (iterative DFS)
        if root in seen:
            continue
        seen.add(root)
        stack = [(root, iter(sorted(out_adj[root])))]
        while stack:
            u, it = stack[-1]
            w = next((w for w in it if w not in seen), None)
            if w is None:
                stack.pop()
                order.append(u)                      # u finishes
            else:
                seen.add(w)
                stack.append((w, iter(sorted(out_adj[w]))))
    comp = {}
    for root in reversed(order):                     # pass 2: decreasing finishing time, on G^T
        if root in comp:
            continue
        comp[root] = root
        stack = [root]
        while stack:
            u = stack.pop()
            for w in in_adj[u]:
                if w not in comp:
                    comp[w] = root
                    stack.append(w)
    groups = {}
    for v in V:
        groups.setdefault(comp[v], []).append(v)
    return comp, list(groups.values())

comp, sccs = scc_kosaraju(V, out_adj, in_adj)
print(sccs)
cond = sorted({(comp[u], comp[v]) for u, v, _ in EDGES if comp[u] != comp[v]})
print(cond)

# check: u and v in the same SCC iff each reaches the other
R = {v: reachable(out_adj, v) for v in V}
print(all((comp[u] == comp[v]) == (v in R[u] and u in R[v]) for u in V for v in V))
```

```text
{'S': 1, 'A': 1, 'B': 2, 'C': 3, 'D': 2, 'E': 2, 'g1': 0, 'g2': 0, 'g3': 0}
{'S': 0, 'A': 2, 'B': 1, 'C': 1, 'D': 2, 'E': 1, 'g1': 1, 'g2': 2, 'g3': 1}
11 11 11
sources ['S'] sinks ['g1', 'g2', 'g3']
downstream of D: ['D', 'E', 'g2', 'g3']
upstream of g2: ['A', 'B', 'C', 'D', 'E', 'S', 'g2']
[['S'], ['A', 'B', 'C'], ['D', 'E'], ['g1'], ['g2'], ['g3']]
[('A', 'D'), ('A', 'g1'), ('A', 'g2'), ('D', 'g2'), ('D', 'g3'), ('S', 'A')]
True
```

Each SCC is named by a representative vertex in the condensation edges: A stands for {A, B, C} and D for {D, E}. The last line checks the definition by brute force: two vertices share a component exactly when each reaches the other. Real networks are read from tab-separated edge lists (regulator, target, sign, evidence) into the same two dictionaries.

## Worked example

> [!example] Reading the toy regulatory network
> 1. **Degrees**: C has the largest out-degree (3 targets: A, g1, g2). A, D and g2 have in-degree 2. Both degree sums are 11, the number of edges.
> 2. **Sources and sinks**: S has no regulator (an input signal); g1, g2, g3 regulate nothing.
> 3. **Downstream of D**: D → E, D → g2, E → g3, and E → D leads back: {D, E, g2, g3}. Knocking down D can affect g3 only through E.
> 4. **Upstream of g2**: its regulators C and D, then their regulators B, A, E (through D), then S: six vertices plus g2 itself. g1 and g3 cannot influence g2.
> 5. **SCCs**: A → B → C → A is a cycle, so {A, B, C} is one component; D and E reach each other. Nothing leaves {D, E} towards A, B or C, so the two loops are separate components.
> 6. **Condensation**: S → {A, B, C} → {D, E}, with the targets as sinks. It is acyclic: information enters at S and flows through two feedback modules to the targets.
> 7. **Loop signs**: one repression in A → B → C ⊣ A (negative loop), two in D ⊣ E ⊣ D (positive loop, the switch-like architecture).

## Common misconceptions

> [!warning] "Connected means strongly connected"
> The toy network is in one piece when directions are ignored, yet no vertex can reach S, and the targets reach nothing. For directed graphs, always say which connectivity you mean; a traversal from one vertex finds its downstream set, not its component ([[Graph Traversal]]).

> [!warning] "A hub is a master regulator"
> High **in-degree** means many regulators converge on a gene, which says nothing about its influence. Influence is about **out-degree** and, beyond direct targets, the size of the downstream set. Report both degrees separately rather than their sum.

> [!warning] "An edge in a regulatory network is a proven causal regulation"
> Edges often come from binding (ChIP-seq), motif scans or perturbation screens, each with its own false positives and its own cell type. A directed graph inherits the assumptions of the data that produced it; keep the evidence type as an edge attribute.

> [!warning] "Each feedback loop is its own component"
> An SCC can contain many overlapping cycles, and two loops joined by edges in both directions merge into one SCC (Exercise 4). Components describe mutual reachability, not individual loops.

## Exercises

> [!question] Exercise 1 (L2)
> A directed graph on 6 vertices has out-degrees 2, 2, 1, 1, 0, 0. How many edges does it have? Could its in-degrees be 1, 1, 1, 1, 1, 0? And 0, 1, 1, 2, 2, 0?

> [!success]- Solution
> $|E| = \sum \deg^+ = 6$. The in-degrees must also sum to 6: the first list sums to 5, impossible; the second sums to 6, allowed by the counting argument (it still has to be realized by an actual graph, which is easy here). The directed handshake lemma rules out the first list without drawing anything.

> [!question] Exercise 2 (L2)
> Edges: 1→2, 2→3, 3→1, 3→4, 4→5, 5→6, 6→4, 6→7. Find the SCCs, the condensation and the downstream set of 4.

> [!success]- Solution
> 1, 2, 3 form a cycle and 4, 5, 6 another; the only edge between them is 3→4, so they are two SCCs, and 7 is alone. Condensation: {1, 2, 3} → {4, 5, 6} → {7}, a chain. Downstream of 4: {4, 5, 6, 7}. Nothing in {4, 5, 6, 7} can reach 1.

> [!question] Exercise 3 (L3)
> Prove that mutual reachability is an equivalence relation and that the condensation has no directed cycle.

> [!success]- Solution
> Reflexive: the walk of length 0. Symmetric: the definition is symmetric in $u$ and $v$. Transitive: if $u \leftrightarrow v$ and $v \leftrightarrow w$, concatenating walks gives $u \rightsquigarrow w$ and $w \rightsquigarrow u$. For the condensation, suppose a cycle $C_1 \to C_2 \to \dots \to C_m \to C_1$ with $m \ge 2$ distinct components. Each edge $C_i \to C_{i+1}$ comes from an edge of $G$, and inside each component every vertex reaches every other, so any vertex of $C_1$ reaches any vertex of $C_2$, and so on around the cycle back to $C_1$. Then vertices of $C_1$ and $C_2$ are mutually reachable and belong to the same component, contradicting $C_1 \ne C_2$.

> [!question] Exercise 4 (L3, Python)
> Suppose the product of target g2 turns out to activate B. Add the edge g2 → B, recompute the SCCs with `scc_kosaraju`, and interpret.

> [!success]- Solution
> ```python
> EDGES2 = EDGES + [("g2", "B", +1)]
> out2 = {v: set() for v in V}; in2 = {v: set() for v in V}
> for u, v, s in EDGES2:
>     out2[u].add(v); in2[v].add(u)
> print(scc_kosaraju(V, out2, in2)[1])
> ```
> Output: `[['S'], ['A', 'B', 'C', 'D', 'E', 'g2'], ['g1'], ['g3']]`. B reaches g2 (through C or D) and g2 now reaches B, so both loops and g2 merge into one component of six vertices: one new edge turned a hierarchy of two modules into a single feedback system. The condensation shrinks to S → {big SCC} → g1, g3.

> [!question] Exercise 5 (L3, Python)
> Enumerate the simple directed cycles of the original toy network and classify each as a positive or negative feedback loop.

> [!success]- Solution
> ```python
> def simple_cycles(V, out_adj):
>     """Each simple cycle once, starting from its smallest vertex in the order of V (small graphs)."""
>     rank = {v: i for i, v in enumerate(V)}
>     cycles = []
>     def extend(start, path):
>         for w in sorted(out_adj[path[-1]], key=rank.get):
>             if w == start:
>                 cycles.append(path[:])
>             elif rank[w] > rank[start] and w not in path:
>                 path.append(w)
>                 extend(start, path)
>                 path.pop()
>     for s in V:
>         extend(s, [s])
>     return cycles
>
> for cyc in simple_cycles(V, out_adj):
>     s = 1
>     for u, v in zip(cyc, cyc[1:] + cyc[:1]):
>         s *= sign[(u, v)]
>     print(cyc, "positive" if s > 0 else "negative")
> ```
> Output: `['A', 'B', 'C'] negative` and `['D', 'E'] positive`. Each cycle is listed once because it is only extended from its lowest-ranked vertex. Every cycle lies inside one SCC, so the cycle search can be run component by component. The number of simple cycles can grow exponentially with the graph, which is why this brute-force search is for small graphs only.

## Mastery checklist

- [ ] 1 Recognized: I can define a directed graph, in- and out-degree, source, sink, reachability and strongly connected component.
- [ ] 2 Understood: I can explain why reachability is not symmetric, why the condensation is acyclic, and what each degree means in a regulatory network.
- [ ] 3 Practiced: I can compute degrees, downstream and upstream sets and SCCs by hand and in Python, including on the transpose graph.
- [ ] 4 Applied: I loaded a real regulatory or pathway network with its evidence types, found its SCCs and described its feedback modules and their hierarchy.
- [ ] 5 Explained: I can teach the two-pass SCC algorithm and why it works, signed loops and their limits, and how edge direction is (or is not) supported by data.

## References

[^lehman]: [[Mathematics for Computer Science (Lehman)]], 2017 revision, chapter on directed graphs (digraphs, in- and out-degree, walks and paths, the walk relation, strongly connected digraphs).
[^clrs20]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 20 "Elementary Graph Algorithms" (directed graphs and their representations, depth-first search and finishing times, transpose graph, strongly connected components and the acyclic component graph).
[^stanford]: [[Coursera Stanford - Algorithms Specialization]], course 2 "Graph Search, Shortest Paths, and Data Structures" (DFS applications, connectivity in directed graphs).
[^barabasi]: [[Barabási 2004 - Network Biology]], *Nature Reviews Genetics* 5:101-113 (regulatory networks among cellular networks).
[^lambert]: [[Lambert 2018 - The Human Transcription Factors]], *Cell* 172:650-665.
[^johnson]: [[Johnson 2007 - Genome-Wide Mapping of in Vivo Protein-DNA Interactions]], *Science* 316:1497-1502.
[^jacob]: [[Jacob 1961 - Genetic Regulatory Mechanisms in the Synthesis of Proteins]], *Journal of Molecular Biology* 3:318-356.
[^ozbudak]: [[Ozbudak 2004 - Multistability in the Lactose Utilization Network of Escherichia coli]], *Nature* 427:737-740.
[^kegg]: [[KEGG]], pathway maps (systems information: interaction and reaction networks).
[^compeau-asm]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Assemble Genomes?" (de Bruijn graphs, Eulerian paths).
