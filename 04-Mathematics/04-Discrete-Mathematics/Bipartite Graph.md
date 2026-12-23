---
aliases:
  - Bipartite Network
  - Two-Mode Network
  - Bigraph
  - Biadjacency Matrix
  - Bipartite Projection
  - Matching
  - Graphe biparti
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
  - "[[Adjacency Matrix]]"
  - "[[Connected Component]]"
  - "[[Graph Traversal]]"
related:
  - "[[Metabolic Network]]"
  - "[[Stoichiometric Matrix]]"
  - "[[Gene-Disease Association]]"
  - "[[Transcript Quantification]]"
  - "[[Expectation-Maximization Algorithm]]"
  - "[[Orthology Inference]]"
  - "[[Biological Network]]"
  - "[[Eigenvalues and Eigenvectors]]"
projects: []
sources:
  - "[[Mathematics for Computer Science (Lehman)]]"
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[Goh 2007 - The Human Disease Network]]"
  - "[[Orth 2010 - What Is Flux Balance Analysis]]"
  - "[[Li 2011 - RSEM - Accurate Transcript Quantification from RNA-Seq Data]]"
---

# Bipartite Graph

> [!abstract]
> A bipartite graph has two kinds of vertices and edges only between kinds: genes and disorders, metabolites and reactions, reads and transcripts; it is recognized by the absence of odd cycles, stored as a rectangular matrix, and its projections onto one side are useful but lose information and create spurious cliques.

## Definition

A graph $G = (V, E)$ is **bipartite** if its vertices split into two disjoint sets $V = L \sqcup R$ such that every edge joins a vertex of $L$ to a vertex of $R$; $(L, R)$ is a **bipartition**. Equivalently, the vertices can be coloured with two colours so that every edge joins different colours. A graph is bipartite if and only if it contains no cycle of odd length.[^lehman] The **complete bipartite graph** $K_{m,n}$ has all $mn$ edges between parts of sizes $m$ and $n$.

## Why it matters

- **Gene-disease networks.** The "diseasome" links 1,284 disorders to 1,777 disease genes (associations known in December 2005); projecting it gives a network of disorders that share genes and a network of genes that share disorders.[^goh]
- **Metabolism.** Reactions consume and produce metabolites: metabolites on one side, reactions on the other. The stoichiometric matrix $S$ (metabolites by reactions) used in flux balance analysis is a signed, weighted version of the matrix of this bipartite graph.[^orth] ([[Metabolic Network]], [[Stoichiometric Matrix]])
- **Reads and transcripts.** A read compatible with several genes or isoforms is an edge to each of them; handling such multi-mapping reads is a key challenge of RNA-seq quantification, solved statistically by expectation-maximization in RSEM.[^rsem] ([[Transcript Quantification]])
- **Two-type data in general**: genes and annotation terms, drugs and targets, cells and genes in a count matrix, samples and taxa. Recognizing the bipartite structure tells you which questions make sense (no gene is "adjacent" to another gene) and which matrix to use.

## Core (L2)

### Recognizing a bipartite graph

**Why odd cycles are the obstruction.** Along a cycle the colours alternate, so a cycle returns to its starting colour only after an even number of steps: an odd cycle cannot be 2-coloured. Conversely, if there is no odd cycle, pick a vertex $s$ in each component and colour every vertex by the parity of its distance from $s$. An edge between two vertices of the same parity, together with the two shortest paths back to $s$, would form a closed walk of odd length, and every odd closed walk contains an odd cycle. So the parity colouring is proper.[^lehman]

The proof is an algorithm: a breadth-first search colours by layers and either finishes (bipartite) or meets an edge inside one colour (an odd cycle), in $O(|V| + |E|)$ ([[Graph Traversal]]).[^clrs20] Consequences:

- every tree, and every forest, is bipartite ([[Tree (Graph Theory)]]); every even cycle is bipartite, every odd cycle is not;
- any graph containing a triangle is not bipartite: the toy interaction network of [[Graph]] fails because of P1, P2, P3.

Two vertex types do not make a graph bipartite: a network mixing protein-protein and gene-disease edges has edges inside the "gene" side.

### Degrees and the biadjacency matrix

Each edge has one end in $L$ and one in $R$, so $\sum_{u \in L} \deg u = \sum_{v \in R} \deg v = |E| \le |L|\,|R|$. The natural storage is the $|L| \times |R|$ **biadjacency matrix** $B$, with $B_{uv} = 1$ when $u$ and $v$ are linked; the full [[Adjacency Matrix]] is the block matrix

$$A = \begin{pmatrix} 0 & B \\ B^{\mathsf T} & 0 \end{pmatrix}.$$

> [!tip] In plain words
> Number the vertices of $L$ first, then those of $R$. The two zero blocks say that no edge stays inside one side. Each edge appears twice, once in $B$ and once in its flipped copy, because it can be read from either end.

A count matrix of genes by samples, or the stoichiometric matrix, is a weighted $B$.

### Projections

The **projection** onto $L$ links two vertices of $L$ when they share at least one neighbour in $R$. Its weighted version is $BB^{\mathsf T}$: $(BB^{\mathsf T})_{uu'} = \sum_v B_{uv} B_{u'v}$ counts the shared neighbours, and the diagonal holds the degrees ([[Matrix Multiplication]]). The projection onto $R$ is $B^{\mathsf T} B$. Goh and colleagues' human disease network and disease gene network are exactly the two projections of the diseasome.[^goh]

```mermaid
flowchart LR
    subgraph DIS["disorders (L)"]
        D1
        D2
        D3
        D4
    end
    subgraph GEN["genes (R)"]
        G1
        G2
        G3
        G4
        G5
    end
    D1 --- G1
    D1 --- G2
    D2 --- G2
    D2 --- G3
    D3 --- G3
    D3 --- G4
    D4 --- G5
```

*Toy gene-disorder graph (invented). Projection onto disorders: D1-D2 (share G2), D2-D3 (share G3), D4 isolated. Projection onto genes: G1-G2, G2-G3, G3-G4, G5 isolated.*

Projections are lossy and inflate structure:

- **A vertex of degree $d$ on one side becomes a clique** of $\binom{d}{2}$ edges among its neighbours on the other side. A cofactor taking part in hundreds of reactions turns the reaction projection into a dense tangle, and its triangles say nothing about pathways.
- **Different bipartite graphs can have the same projection** (Exercise 4), so the projection cannot be inverted.
- Keep the bipartite graph as the primary data, project only for a stated question, and weight projected edges by the number of shared neighbours (or a normalized version) rather than keeping a bare 0/1.

## Advanced (L3)

### Matchings

A **matching** is a set of edges with no shared endpoint; it is **perfect** on $L$ if every vertex of $L$ is matched. **Hall's theorem**: a matching covering $L$ exists if and only if every subset $X \subseteq L$ has at least $|X|$ neighbours in $R$.[^lehman] Maximum matchings are found in polynomial time by repeatedly finding **augmenting paths**, which alternate between unmatched and matched edges and start and end at unmatched vertices; flipping such a path adds one edge to the matching.[^clrs] A biological use is one-to-one assignment: pairing genes of two genomes as candidate orthologs, with an edge for each sufficiently similar pair, is a matching problem when each gene may be used once (Exercise 5); real orthology inference must also handle one-to-many relations from duplications ([[Orthology Inference]]).

### Spectrum and walks

Every closed walk in a bipartite graph alternates sides and so has even length: $\operatorname{tr}(A^k) = 0$ for every odd $k$, and conversely this characterizes bipartite graphs ([[Adjacency Matrix]]). The spectrum is **symmetric about 0**: if $(\mathbf{x}, \mathbf{y})$, split along $L$ and $R$, is an eigenvector with eigenvalue $\lambda$, then $B\mathbf{y} = \lambda\mathbf{x}$ and $B^{\mathsf T}\mathbf{x} = \lambda\mathbf{y}$, so $(\mathbf{x}, -\mathbf{y})$ satisfies $B(-\mathbf{y}) = -\lambda\mathbf{x}$ and $B^{\mathsf T}\mathbf{x} = -\lambda(-\mathbf{y})$: it is an eigenvector with eigenvalue $-\lambda$. The non-zero eigenvalues are $\pm\sigma_i$, the singular values of $B$, which links bipartite graphs to the singular value decomposition of count matrices ([[Eigenvalues and Eigenvectors]]).

### Components of a compatibility graph

In the read-transcript graph, two transcripts can only influence each other's estimated abundance if a chain of shared reads joins them. The [[Connected Component|connected components]] of the bipartite graph therefore split quantification into independent subproblems, each solved on its own; transcripts that share no read with any other are estimated directly from their own reads. Statistical models such as RSEM's then allocate the multi-mapping reads within each component.[^rsem]

## Mathematical representation

- $G = (L \sqcup R, E)$, $E \subseteq \{\{u, v\} : u \in L, v \in R\}$; equivalently a proper 2-colouring $c : V \to \{0, 1\}$.
- $G$ bipartite $\iff$ no odd cycle $\iff$ $\operatorname{tr}(A^{2k+1}) = 0$ for all $k \ge 0$.
- $\sum_{u \in L} \deg u = \sum_{v \in R} \deg v = |E|$.
- Biadjacency $B \in \{0, 1\}^{|L| \times |R|}$; $A = \begin{pmatrix} 0 & B \\ B^{\mathsf T} & 0\end{pmatrix}$; projections $BB^{\mathsf T}$ and $B^{\mathsf T}B$.
- Edges of the unweighted projection onto $L$: at most $\sum_{v \in R} \binom{\deg v}{2}$, with equality when no two vertices of $L$ share more than one neighbour.
- Hall: a matching covering $L$ exists $\iff$ $|N(X)| \ge |X|$ for all $X \subseteq L$.

## Computational representation

The 2-colouring test returns either the colouring or an edge that closes an odd cycle; the projections are matrix products.

```python
from collections import deque
import numpy as np

def two_colour(adj):
    """BFS 2-colouring. Returns (True, colour) or (False, an edge joining two same-colour vertices)."""
    colour = {}
    for s in adj:
        if s in colour:
            continue
        colour[s] = 0
        queue = deque([s])
        while queue:
            u = queue.popleft()
            for w in adj[u]:
                if w not in colour:
                    colour[w] = 1 - colour[u]
                    queue.append(w)
                elif colour[w] == colour[u]:
                    return False, (u, w)       # with the BFS tree, closes an odd cycle
    return True, colour

def undirected(edges):
    adj = {}
    for u, v in edges:
        adj.setdefault(u, set()).add(v)
        adj.setdefault(v, set()).add(u)
    return adj

# invented gene-disorder associations
GD = [("D1", "G1"), ("D1", "G2"), ("D2", "G2"), ("D2", "G3"), ("D3", "G3"), ("D3", "G4"), ("D4", "G5")]
ok, colour = two_colour(undirected(GD))
print(ok, sorted(v for v in colour if colour[v] == 0), sorted(v for v in colour if colour[v] == 1))

PPI = [("P1", "P2"), ("P1", "P3"), ("P1", "P4"), ("P1", "P5"),
       ("P2", "P3"), ("P4", "P6"), ("P5", "P6"), ("P6", "P7")]       # toy network of Graph
print(two_colour(undirected(PPI)))

# biadjacency matrix and projections
D = ["D1", "D2", "D3", "D4"]
G = ["G1", "G2", "G3", "G4", "G5"]
B = np.zeros((len(D), len(G)), dtype=int)
for d, g in GD:
    B[D.index(d), G.index(g)] = 1
print(B.sum(axis=1).tolist(), B.sum(axis=0).tolist(), B.sum())
DD = B @ B.T          # disorders x disorders: number of shared genes
GG = B.T @ B          # genes x genes: number of shared disorders
print(DD.tolist())
print(GG.tolist())
print("disorder links:", [(D[i], D[j]) for i in range(len(D)) for j in range(i + 1, len(D)) if DD[i, j]])
print("gene links:", [(G[i], G[j]) for i in range(len(G)) for j in range(i + 1, len(G)) if GG[i, j]])

# full adjacency matrix and its spectrum
n = len(D) + len(G)
A = np.zeros((n, n), dtype=int)
A[:len(D), len(D):] = B
A[len(D):, :len(D)] = B.T
ev = np.linalg.eigvalsh(A.astype(float))
print(np.round(ev, 3).tolist())
print([int(np.trace(np.linalg.matrix_power(A, k))) for k in (1, 2, 3, 4, 5)])

```

```text
True ['D1', 'D2', 'D3', 'D4'] ['G1', 'G2', 'G3', 'G4', 'G5']
(False, ('P3', 'P2'))
[2, 2, 2, 1] [1, 2, 2, 1, 1] 7
[[2, 1, 0, 0], [1, 2, 1, 0], [0, 1, 2, 0], [0, 0, 0, 1]]
[[1, 1, 0, 0, 0], [1, 2, 1, 0, 0], [0, 1, 2, 1, 0], [0, 0, 1, 1, 0], [0, 0, 0, 0, 1]]
disorder links: [('D1', 'D2'), ('D2', 'D3')]
gene links: [('G1', 'G2'), ('G2', 'G3'), ('G3', 'G4')]
[-1.848, -1.414, -1.0, -0.765, -0.0, 0.765, 1.0, 1.414, 1.848]
[0, 14, 0, 34, 0]
```

Reading the output: the colouring recovers the two vertex types; on the toy interaction network the search stops at the edge P3-P2, which with P1 closes the triangle. Degree sums on both sides equal the 7 edges. The diagonals of $BB^{\mathsf T}$ and $B^{\mathsf T}B$ are the degrees, and the off-diagonal entries give the projections listed. The eigenvalues come in pairs $\pm\lambda$ (plus one 0, as the sides have 4 and 5 vertices) and the traces of odd powers vanish. For a read-transcript table, the `components` function of [[Connected Component]] applied to the bipartite graph gives the independent quantification subproblems.

## Worked example

> [!example] Projecting the toy gene-disorder graph
> 1. **Bipartition**: disorders D1 to D4 on one side, genes G1 to G5 on the other; all 7 edges cross. Degrees: disorders 2, 2, 2, 1 and genes 1, 2, 2, 1, 1, both summing to 7.
> 2. **Disorder projection** $BB^{\mathsf T}$: D1 and D2 share G2, D2 and D3 share G3; D4 shares nothing. Result: the path D1-D2-D3 and the isolated D4.
> 3. **Gene projection** $B^{\mathsf T}B$: G1-G2 (through D1), G2-G3 (D2), G3-G4 (D3); G5 isolated.
> 4. **Information lost**: the disorder projection says D1 and D3 are not linked, but not why D2 links to both; the bipartite graph shows it is through two different genes, G2 and G3. Two diseases joined in a projection share a gene, which is a hypothesis about a shared mechanism, not a demonstration.
> 5. **A hub would change everything**: add a gene linked to all four disorders, and the disorder projection becomes the complete graph $K_4$, with 4 triangles created by one vertex.

## Common misconceptions

> [!warning] "Two kinds of vertices means bipartite"
> Bipartite is about the **edges**: none may join two vertices of the same side. A regulatory network of transcription factors and targets is not bipartite as soon as a factor regulates another factor.

> [!warning] "The projection is the network"
> A projection is derived data: it loses which neighbour created each link, cannot be inverted (Exercise 4), and turns every high-degree vertex into a clique. Clustering coefficients and modules measured on projections largely reflect this construction.

> [!warning] "Triangles in a projected network are biological modules"
> Any three vertices sharing one common neighbour form a triangle in the projection. Triangles are guaranteed, not discovered; compare with projections of randomized bipartite graphs with the same degrees before interpreting them.

> [!warning] "Bipartite means the network has two communities"
> The two sides are vertex **types**, defined by the data model. Communities are densely linked groups, which in a bipartite graph mix vertices of both sides (a module of diseases together with their genes).

## Exercises

> [!question] Exercise 1 (L2)
> Which of these graphs are bipartite: a cycle on 6 vertices, a cycle on 5 vertices, any tree, the complete graph $K_3$, the path a-b-c-d-e?

> [!success]- Solution
> $C_6$: yes, alternate colours around the even cycle. $C_5$: no, it is an odd cycle. Any tree: yes, it has no cycle at all (colour by depth parity). $K_3$: no, a triangle. The path: yes, a tree. The rule: bipartite exactly when no odd cycle exists.

> [!question] Exercise 2 (L2)
> In a hypothetical reaction-metabolite graph, one cofactor takes part in 300 reactions and every other metabolite in at most 4. How many edges can the cofactor alone create in the projection onto reactions? What does this mean for the analysis?

> [!success]- Solution
> A metabolite in $d$ reactions links every pair of them: $\binom{300}{2} = 44{,}850$ edges from the cofactor, against at most $\binom{4}{2} = 6$ per other metabolite. The projection is dominated by one vertex whose links carry no pathway information. Remove or down-weight such hub vertices before projecting, or analyse the bipartite graph directly.

> [!question] Exercise 3 (L3)
> Prove that the spectrum of a bipartite graph is symmetric about 0, and that $\operatorname{tr}(A^k) = 0$ for odd $k$.

> [!success]- Solution
> Write an eigenvector of $A = \begin{pmatrix} 0 & B \\ B^{\mathsf T} & 0\end{pmatrix}$ as $(\mathbf{x}, \mathbf{y})$: $A(\mathbf{x}, \mathbf{y}) = (B\mathbf{y}, B^{\mathsf T}\mathbf{x}) = \lambda(\mathbf{x}, \mathbf{y})$. Then $A(\mathbf{x}, -\mathbf{y}) = (-B\mathbf{y}, B^{\mathsf T}\mathbf{x}) = (-\lambda\mathbf{x}, \lambda\mathbf{y}) = -\lambda(\mathbf{x}, -\mathbf{y})$, so $-\lambda$ is an eigenvalue with the same multiplicity (the map is a bijection on eigenspaces). Then $\operatorname{tr}(A^k) = \sum \lambda_i^k$, and for odd $k$ the terms $\lambda^k$ and $(-\lambda)^k$ cancel in pairs. Combinatorially: closed walks alternate sides, so their length is even.

> [!question] Exercise 4 (L3, Python)
> Show that the bipartite graphs $H_1$ (one right vertex $x$ linked to $a, b, c$) and $H_2$ ($x$ linked to $a, b$; $y$ to $b, c$; $z$ to $a, c$) have the same projection onto $\{a, b, c\}$. What does this mean for a disease network built by projection?

> [!success]- Solution
> ```python
> H1 = [("a", "x"), ("b", "x"), ("c", "x")]
> H2 = [("a", "x"), ("b", "x"), ("b", "y"), ("c", "y"), ("a", "z"), ("c", "z")]
> def projection(edges, left):
>     by_right = {}
>     for l, r in edges:
>         by_right.setdefault(r, set()).add(l)
>     return sorted({tuple(sorted((u, v))) for ls in by_right.values() for u in ls for v in ls if u < v})
> print(projection(H1, "abc"), projection(H2, "abc"))
> ```
> Output: `[('a', 'b'), ('a', 'c'), ('b', 'c')] [('a', 'b'), ('a', 'c'), ('b', 'c')]`. Both give a triangle. For diseases $a, b, c$: one gene shared by all three (a single common mechanism) and three genes each shared by a pair (three distinct mechanisms) look identical after projection. Even the weighted projection $BB^{\mathsf T}$ has the same off-diagonal entries (all 1); only its diagonal, the degrees of $a, b, c$ (1 in $H_1$, 2 in $H_2$), hints at the difference, and the bipartite graph shows it.

> [!question] Exercise 5 (L3, Python)
> Invented candidate ortholog pairs between genes a1 to a4 of genome A and b1 to b3 of genome B: a1-{b1, b2}, a2-{b1}, a3-{b2, b3}, a4-{b3}. Find a maximum one-to-one assignment with augmenting paths, and use Hall's condition to explain why some gene of genome A must stay unmatched.

> [!success]- Solution
> ```python
> CAND = {"a1": ["b1", "b2"], "a2": ["b1"], "a3": ["b2", "b3"], "a4": ["b3"]}   # invented ortholog candidates
> def max_matching(cand):
>     """Kuhn's augmenting-path algorithm: match[b] = a."""
>     match = {}
>     def try_assign(a, visited):
>         for b in cand[a]:
>             if b in visited:
>                 continue
>             visited.add(b)
>             if b not in match or try_assign(match[b], visited):
>                 match[b] = a
>                 return True
>         return False
>     for a in cand:
>         try_assign(a, set())
>     return match
> m = max_matching(CAND)
> print(len(m), sorted((a, b) for b, a in m.items()))
> ```
> Output: `3 [('a1', 'b2'), ('a2', 'b1'), ('a3', 'b3')]`. When a2 arrives, b1 is taken by a1, so the search follows the augmenting path a2-b1-a1-b2 and reassigns a1 to b2. Genome B has only 3 genes, so no matching exceeds 3; Hall's condition fails for $X = \{a1, a2, a3, a4\}$, whose 3 neighbours are fewer than 4. Biologically, an unmatched gene may be a duplicate (one-to-many orthology) or have lost its partner, which a strict one-to-one model cannot express.

## Mastery checklist

- [ ] 1 Recognized: I can define a bipartite graph, its biadjacency matrix and its projections, and name four bipartite datasets in biology.
- [ ] 2 Understood: I can prove that bipartite means no odd cycle, and explain what a projection loses and why it creates cliques.
- [ ] 3 Practiced: I can test bipartiteness by BFS 2-colouring, build $B$, compute $BB^{\mathsf T}$ and $B^{\mathsf T}B$, and find a maximum matching in Python.
- [ ] 4 Applied: I analysed a real two-type dataset (gene-disease, reaction-metabolite or read-transcript) as a bipartite graph, and justified any projection I used.
- [ ] 5 Explained: I can teach Hall's theorem, the symmetric spectrum and its link to singular values, and why compatibility components split quantification problems.

## References

[^lehman]: [[Mathematics for Computer Science (Lehman)]], 2017 revision, graphs part: bipartite graphs and odd cycles, matchings and Hall's theorem.
[^clrs20]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 20 "Elementary Graph Algorithms" (breadth-first search in $O(V + E)$).
[^clrs]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), treatment of maximum bipartite matching by augmenting paths.
[^goh]: [[Goh 2007 - The Human Disease Network]], *PNAS* 104:8685-8690.
[^orth]: [[Orth 2010 - What Is Flux Balance Analysis]], *Nature Biotechnology* (2010).
[^rsem]: [[Li 2011 - RSEM - Accurate Transcript Quantification from RNA-Seq Data]], *BMC Bioinformatics* 12:323.
