---
aliases:
  - Molecular Network
  - Interaction Network
  - Cellular Network
  - Réseau biologique
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Graph]]"
  - "[[Directed Graph]]"
  - "[[Bipartite Graph]]"
  - "[[Graph Representation]]"
  - "[[Gene Regulation]]"
  - "[[Cell Signaling]]"
  - "[[Metabolic Pathway]]"
related:
  - "[[Degree Distribution]]"
  - "[[Network Centrality]]"
  - "[[Biological Pathway]]"
  - "[[Protein-Protein Interaction Network]]"
  - "[[Gene Regulatory Network]]"
  - "[[Metabolic Network]]"
  - "[[Gene Co-Expression Network]]"
  - "[[Adjacency Matrix]]"
  - "[[Graph Traversal]]"
  - "[[Shortest Path]]"
  - "[[Identifier Mapping]]"
  - "[[Feedback Loop]]"
projects: []
sources:
  - "[[Barabási 2004 - Network Biology]]"
  - "[[Networks (Newman)]]"
  - "[[Goh 2007 - The Human Disease Network]]"
  - "[[Stuart 2003 - A Gene-Coexpression Network]]"
---

# Biological Network

> [!abstract]
> A biological network is a graph whose nodes are molecules (genes, proteins, metabolites) or events (reactions) and whose edges are interactions; choosing what a node is and whether an edge is undirected, directed, signed or weighted is a modeling decision that every later analysis inherits.

## Definition

A **biological network** is a [[Graph]] $G = (V, E)$ in which each node stands for a biological entity (a gene, a protein, a metabolite, a complex, sometimes a reaction) and each edge for a relation between two entities: physical binding, regulation, chemical conversion, or statistical association. Edges may be **undirected** (a symmetric relation), **directed** (one entity acts on the other), **signed** (activation or inhibition) and **weighted** (a strength, a confidence, a correlation).[^barabasi][^newman] Metabolic, protein-protein interaction and regulatory networks are the classic cellular examples.[^barabasi]

## Why it matters

- Interaction resources and omics pipelines deliver networks as **edge lists**: one line per pair, with columns for the type of interaction, its direction, its evidence and a score. Reading that table correctly is the first step of any network analysis ([[Graph Representation]]).
- Every network statistic assumes an edge meaning. Degree, paths, centrality and modules computed on a symmetrized regulatory network or on a thresholded correlation network answer different questions ([[Degree Distribution]], [[Network Centrality]], [[Network Module]]).
- Network views turn a gene list into hypotheses: which hits interact, which pathway connects them, which regulator sits upstream of a co-expressed group ([[Biological Pathway]], [[Gene Co-Expression Network]]).
- Node identity is an [[Identifier Mapping]] problem: merging two sources whose nodes are genes in one and proteins in the other silently merges or splits nodes.

## Core (L2)

### What is a node?

A node is an abstraction. "TP53" in an interaction table may mean the gene, its transcripts, the protein, or every modified form of the protein at once. Most interaction networks collapse all of these into one node per gene; pathway databases keep forms apart (a phosphorylated protein is a different entity, see [[Biological Pathway]]). Complexes can be one node or several. State the choice, because it changes degrees and paths.

### What is an edge? Four questions

1. **Is the relation symmetric?** Binding is: if A binds B, B binds A. Regulation and conversion are not.
2. **Is it causal, and with which sign?** A [[Transcription Factor]] activates (+) or represses (−) a target; a kinase activates, a phosphatase may inactivate ([[Cell Signaling]], [[Gene Regulation]]).
3. **Is it quantitative?** A weight can be a confidence, a correlation, a rate; decide whether it measures **strength** (bigger is closer) or **cost** (bigger is farther) before running path algorithms ([[Graph#Weighted graphs]]).
4. **What evidence supports it?** A direct physical test, a literature curation, a prediction, or a correlation across samples.

![[biological-network-edge-types.svg]]

*Four invented toy networks: the edge semantics, not the drawing, define what an analysis may conclude.*

| Network | Nodes | An edge means | Graph type |
|---|---|---|---|
| Protein-protein interaction | proteins | physical interaction[^barabasi] | undirected, often weighted by confidence |
| Gene regulatory | transcription factors, target genes | the regulator controls the target's expression[^barabasi] | directed, signed |
| Signaling | receptors, kinases, second messengers | one activates or inhibits the next | directed, signed |
| Metabolic | metabolites (and reactions) | a reaction converts substrate into product[^barabasi] | directed; bipartite when reactions are nodes |
| Co-expression | genes | expression profiles correlated across many experiments[^stuart] | undirected, weighted |
| Disease-gene | disorders and genes | the gene is associated with the disorder[^goh] | bipartite |

### Mixed and multi-relational networks

Real data mix edge types between the same nodes: two proteins can bind, and one can also phosphorylate the other. Keep the type as an **edge attribute** and filter by it, instead of merging everything into one unlabelled edge.[^newman] An undirected edge in a mixed network is equivalent to two arcs without a causal sign, which is how the code below stores it.

### Size and sparsity

For $n$ nodes and $m$ undirected edges, the **density** is $m / \binom{n}{2}$ and the mean degree $2m/n$ ([[Graph]]). Biological networks are sparse: each molecule interacts with a tiny fraction of all others, so adjacency lists, not matrices, are the working representation ([[Graph Representation]]).

## Advanced (L3)

### Signed paths and feedback

In a signed directed network the effect of $u$ on $v$ along a path is the product of the edge signs: an even number of inhibitions gives activation. A cycle whose sign is $-1$ is a **negative feedback loop** and one with sign $+1$ a **positive feedback loop**; their dynamics (homeostasis, switches, memory) are studied in [[Feedback Loop]] and [[Bistability]], and small recurring wiring patterns in [[Network Motif]]. Signs only describe topology: whether a loop actually oscillates or switches depends on rates, which a graph does not contain ([[Biochemical Kinetic Model]]).

### Beyond pairs

A reaction with two substrates and two products, or a complex of five proteins, relates more than two entities at once: it is a hyperedge. The standard workaround is a **bipartite** graph with entities on one side and reactions or complexes on the other.[^newman] Projecting it back onto entities (two metabolites adjacent when they share a reaction) loses information and creates cliques: in the disease network of Goh and colleagues, the bipartite graph of 1,284 disorders and 1,777 genes was projected into a disorder network and a gene network, each edge meaning "shares at least one partner".[^goh] One ubiquitous cofactor such as ATP makes every metabolite of its reactions mutually adjacent (Exercise 4; [[Bipartite Graph]], [[Metabolic Pathway#Advanced (L3)]]).

### A static map of a dynamic system

Database networks are unions: of experiments, cell types, conditions, sometimes species. Two proteins that never coexist in the same cell can still be linked. Context-specific networks are obtained by restricting the union with expression or other data from the condition of interest ([[Gene Co-Expression Network]], [[Multi-Omics Integration]]). In addition, absent edges are not tested negatives: the graph is a measurement ([[Graph#A network is a measurement]]), and whether a network property is surprising must be judged against [[Random Graph]] null models ([[Degree Distribution]]).

## Mathematical representation

- A **typed, signed, weighted directed network** is $G = (V, E, \tau, \sigma, w)$ with $E \subseteq V \times V$ (ordered pairs), a node-type map $\tau: V \to T$ (e.g. $T = \{\text{gene}, \text{protein}, \text{metabolite}, \text{reaction}\}$), a sign $\sigma: E \to \{-1, 0, +1\}$ ($0$ for unsigned edges) and a weight $w: E \to \mathbb{R}_{\ge 0}$.
- An **undirected** relation is a symmetric $E$: $(u, v) \in E \Leftrightarrow (v, u) \in E$.
- **Signed adjacency matrix**: $A_{uv} = \sigma(u, v)$ if $(u, v) \in E$, else $0$.
- **Path sign**: for a path $P = (v_0, \dots, v_k)$, $\sigma(P) = \prod_{i=1}^{k} \sigma(v_{i-1}, v_i)$. If no edge sign is $0$, $\sigma(P) = (-1)^{q}$ where $q$ is the number of negative edges, so a cycle is negative if and only if it has an odd number of inhibitions.
- **Bipartite incidence**: with metabolites $M$ and reactions $R$, $B \in \{0,1\}^{|M| \times |R|}$, $B_{xr} = 1$ if $x$ takes part in $r$. The projection $W = B B^{\mathsf T}$ has $W_{xy} = \sum_r B_{xr} B_{yr}$, the number of reactions shared by $x$ and $y$, and $W_{xx}$ the number of reactions of $x$.
- **Density**: $m / \binom{n}{2}$ for undirected and $m / (n(n-1))$ for directed simple networks.

## Computational representation

An edge table (TSV) with one row per interaction, read into two views: directed arcs keyed by source (undirected edges stored both ways with sign 0) and an undirected neighbour view for degrees. Standard library only.

```python
import csv
import io
from collections import deque

# Invented toy network (not real data): one row per edge
EDGE_TABLE = """a\tb\tdirected\tsign\tconfidence\tevidence
L\tR\t1\t1\t0.95\tligand activates receptor
R\tK1\t1\t1\t0.90\tphosphorylation
K1\tK2\t1\t1\t0.85\tphosphorylation
K2\tT\t1\t1\t0.80\tphosphorylation
T\tPH\t1\t1\t0.70\ttranscription factor induces gene
PH\tK1\t1\t-1\t0.60\tdephosphorylation
K2\tS\t0\t0\t0.40\tbinding to scaffold
"""

def read_edges(text):
    """Parse the tab-separated edge table into a list of dicts with typed fields."""
    rows = []
    for r in csv.DictReader(io.StringIO(text), delimiter="\t"):
        rows.append({"a": r["a"], "b": r["b"], "directed": r["directed"] == "1",
                     "sign": int(r["sign"]), "confidence": float(r["confidence"])})
    return rows

def build_views(rows):
    """Directed view (arcs, undirected edges as two unsigned arcs) and undirected view (nbrs)."""
    arcs, nbrs = {}, {}
    for r in rows:
        for v in (r["a"], r["b"]):
            arcs.setdefault(v, {})
            nbrs.setdefault(v, set())
        arcs[r["a"]][r["b"]] = r["sign"]
        if not r["directed"]:
            arcs[r["b"]][r["a"]] = r["sign"]
        nbrs[r["a"]].add(r["b"])
        nbrs[r["b"]].add(r["a"])
    return arcs, nbrs

def reachable(adj, source):
    """Vertices reachable from source (breadth-first search), source excluded."""
    seen, queue = {source}, deque([source])
    while queue:
        u = queue.popleft()
        for v in adj[u]:
            if v not in seen:
                seen.add(v)
                queue.append(v)
    return sorted(seen - {source})

def path_sign(arcs, path):
    """Product of edge signs along a directed path; 0 if an unsigned edge is used."""
    sign = 1
    for u, v in zip(path, path[1:]):
        sign *= arcs[u][v]
    return sign

rows = read_edges(EDGE_TABLE)
arcs, nbrs = build_views(rows)
n, m = len(nbrs), len(rows)
print("nodes", n, "edges", m, "density", round(m / (n * (n - 1) / 2), 3))
print({v: len(nbrs[v]) for v in sorted(nbrs)})
print("loop K1>K2>T>PH>K1 sign:", path_sign(arcs, ["K1", "K2", "T", "PH", "K1"]))
print("downstream of L:", reachable(arcs, "L"))
print("downstream of T:", reachable(arcs, "T"))
```

```text
nodes 7 edges 7 density 0.333
{'K1': 3, 'K2': 3, 'L': 1, 'PH': 2, 'R': 2, 'S': 1, 'T': 2}
loop K1>K2>T>PH>K1 sign: -1
downstream of L: ['K1', 'K2', 'PH', 'R', 'S', 'T']
downstream of T: ['K1', 'K2', 'PH', 'S']
```

Breadth-first search gives reachability in $O(n + m)$ ([[Graph Traversal]]). Graph libraries add algorithms on top of the same structure; [[Network Centrality]] checks a by-hand computation against NetworkX.

## Worked example

> [!example] From a description to a network (invented signaling system)
> "Ligand L activates receptor R; R phosphorylates kinase K1, K1 phosphorylates K2, K2 phosphorylates transcription factor T; T induces the gene of phosphatase PH, which dephosphorylates and inactivates K1; K2 binds scaffold S."
> 1. **Nodes.** L, R, K1, K2, T, PH, S. PH stands for the gene *and* its protein: a deliberate collapse, to be stated.
> 2. **Edges.** Six causal arcs (five +, one −: PH ⊣ K1) and one undirected binding edge K2-S with no sign: the edge table above.
> 3. **Statistics.** $n = 7$, $m = 7$, density $7/21 = 0.333$; K1 and K2 have the highest degree (3).
> 4. **Loops.** K1 → K2 → T → PH ⊣ K1 has signs $(+)(+)(+)(-)$, product $-1$: a negative feedback loop. Prediction from topology alone: sustained ligand input raises PH, which damps K1; knocking out PH removes the damping.
> 5. **Direction matters.** Downstream of T are K1, K2, PH and S, but not R or L: the feedback reaches back to K1, not to the receptor. An undirected view would wrongly put R and L downstream of T (Exercise 3).

## Common misconceptions

> [!warning] "An edge in a database means the two molecules interact in my cells"
> Database networks are unions over experiments, conditions and sometimes species. An edge says the interaction was observed or predicted somewhere; whether it happens in a given tissue needs context data.

> [!warning] "Undirected is a safe default"
> Symmetrizing a regulatory or signaling network creates paths that do not exist: in the worked example, T would appear to act on its own receptor. Keep the direction whenever the relation is causal.

> [!warning] "A bigger weight means closer"
> Only if the weight is a strength. Shortest-path algorithms minimize a cost, so a confidence $p$ must be transformed (for instance $-\ln p$) before it is used as a distance (Exercise 5, [[Shortest Path]]).

> [!warning] "A projected network keeps the information of the bipartite one"
> Projection forgets which reaction or disorder created each edge and turns every high-degree partner into a clique.[^goh] Analyse the bipartite graph when the question involves the reactions themselves.

## Exercises

> [!question] Exercise 1 (L2)
> For each statement, give the node types and say whether the edge is directed, signed, weighted: (a) a yeast two-hybrid test detects that proteins A and B bind; (b) transcription factor X represses gene Y; (c) enzyme E converts metabolite M1 into M2; (d) genes g1 and g2 have expression correlation 0.91 over 500 samples.

> [!success]- Solution
> (a) proteins; undirected, unsigned, optionally weighted by confidence. (b) a regulator and a gene; directed X → Y with sign −. (c) metabolites M1 → M2, directed (or bipartite M1 → reaction → M2), with E as an attribute of the reaction, not as a node on the path. (d) genes; undirected, weighted by $r = 0.91$, unsigned as a causal statement (correlation is not regulation).

> [!question] Exercise 2 (L2)
> In a signed directed graph, the cycle A → B ⊣ C → D ⊣ A has which sign? Same question for A ⊣ B ⊣ A. Classify each as positive or negative feedback and justify with the parity rule.

> [!success]- Solution
> First cycle: two inhibitions, $(-1)^2 = +1$, positive feedback. Second: two inhibitions, also $+1$: mutual repression is a positive loop, the classic toggle-switch topology ([[Bistability]]). Only an odd number of inhibitions gives a negative loop.

> [!question] Exercise 3 (L2, Python)
> Using `reachable`, `arcs` and `nbrs` from the code above, check whether R can be reached from T in the directed view and in the undirected view. Explain the difference.

> [!success]- Solution
> ```python
> print("directed, upstream of R reachable from T?", "R" in reachable(arcs, "T"))
> print("undirected, R reachable from T?", "R" in reachable(nbrs, "T"))
> print("undirected, downstream of T:", reachable(nbrs, "T"))
> ```
> ```text
> directed, upstream of R reachable from T? False
> undirected, R reachable from T? True
> undirected, downstream of T: ['K1', 'K2', 'L', 'PH', 'R', 'S']
> ```
> In the undirected view every node of a connected network reaches every other, so "downstream" loses its meaning. Causal questions need the directed graph.

> [!question] Exercise 4 (L3, Python)
> Five invented reactions involve these metabolites: r1 {glc, ATP, g6p, ADP}, r2 {g6p, f6p}, r3 {f6p, ATP, fbp, ADP}, r4 {aa, ATP, aa_p, ADP}, r5 {lip, ATP, lip_p, ADP}. Build the metabolite projection (two metabolites adjacent when they share a reaction) with and without the currency metabolites ATP and ADP. What is the degree of ATP, and which metabolites can glucose (`glc`) reach without them?

> [!success]- Solution
> ```python
> # Invented incidence: reaction -> metabolites it involves (substrates and products)
> REACTIONS = {
>     "r1": {"glc", "ATP", "g6p", "ADP"},
>     "r2": {"g6p", "f6p"},
>     "r3": {"f6p", "ATP", "fbp", "ADP"},
>     "r4": {"aa", "ATP", "aa_p", "ADP"},
>     "r5": {"lip", "ATP", "lip_p", "ADP"},
> }
>
> def projection(reactions, skip=()):
>     """Metabolite graph: two metabolites adjacent if they share a reaction."""
>     adj = {}
>     for mets in reactions.values():
>         kept = sorted(mets - set(skip))
>         for x in kept:
>             adj.setdefault(x, set())
>             for y in kept:
>                 if x != y:
>                     adj[x].add(y)
>     return adj
>
> full = projection(REACTIONS)
> print("degree of ATP:", len(full["ATP"]), "| common neighbours of glc and lip_p:",
>       sorted(full["glc"] & full["lip_p"]))
> trimmed = projection(REACTIONS, skip={"ATP", "ADP"})
> print("without currency, reachable from glc:", reachable(trimmed, "glc"))
> ```
> ```text
> degree of ATP: 9 | common neighbours of glc and lip_p: ['ADP', 'ATP']
> without currency, reachable from glc: ['f6p', 'fbp', 'g6p']
> ```
> With ATP, glucose is two steps from a phosphorylated lipid with which it shares no chemistry. Removing currency metabolites restores the pathway structure; keeping the bipartite graph avoids the problem altogether.

> [!question] Exercise 5 (L3, Python)
> Treat each confidence as the independent probability that the edge is real. Show that the most probable path minimizes $\sum -\ln p_e$, then find it between K1 and T in the undirected view with Dijkstra's algorithm.

> [!success]- Solution
> The probability that all edges of a path are real is $\prod_e p_e$; since $\ln$ is increasing, maximizing it is minimizing $-\ln \prod_e p_e = \sum_e (-\ln p_e)$, a sum of non-negative costs, which is what Dijkstra's algorithm minimizes ([[Shortest Path]]).
> ```python
> import heapq
> import math
>
> def most_probable_path(rows, source, target):
>     """Dijkstra on costs -ln(confidence), undirected view: returns (path, product of confidences)."""
>     graph = {}
>     for r in rows:
>         c = -math.log(r["confidence"])
>         graph.setdefault(r["a"], []).append((r["b"], c))
>         graph.setdefault(r["b"], []).append((r["a"], c))
>     dist, prev, heap = {source: 0.0}, {}, [(0.0, source)]
>     while heap:
>         d, u = heapq.heappop(heap)
>         if u == target:
>             break
>         if d > dist[u]:
>             continue
>         for v, c in graph[u]:
>             if d + c < dist.get(v, math.inf):
>                 dist[v], prev[v] = d + c, u
>                 heapq.heappush(heap, (d + c, v))
>     path = [target]
>     while path[-1] != source:
>         path.append(prev[path[-1]])
>     return path[::-1], math.exp(-dist[target])
>
> path, p = most_probable_path(rows, "K1", "T")
> print(path, round(p, 3), "| via PH:", round(0.60 * 0.70, 3))
> ```
> ```text
> ['K1', 'K2', 'T'] 0.68 | via PH: 0.42
> ```
> Both routes have two edges, so hop count cannot choose; the confidence-based cost picks K1-K2-T ($0.85 \times 0.80 = 0.68$). Independence of edges is an assumption to state.

## Mastery checklist

- [ ] 1 Recognized: I can name the main kinds of biological networks and what their nodes and edges are.
- [ ] 2 Understood: I can explain when an edge must be directed, signed or weighted, and why a node is an abstraction.
- [ ] 3 Practiced: I can load an edge table into directed and undirected views, compute density and degrees, path signs and reachability in Python.
- [ ] 4 Applied: I built a network from a real interaction or regulation file, documented node identity, edge semantics, evidence and version, and checked it for currency nodes and symmetrization errors.
- [ ] 5 Explained: I can teach why projections, symmetrization and database unions change conclusions, and how signed loops relate to feedback.

## References

[^barabasi]: [[Barabási 2004 - Network Biology]], *Nature Reviews Genetics* 5:101-113 (cellular networks as graphs: metabolic, protein interaction and regulatory networks).
[^newman]: [[Networks (Newman)]], 2nd ed. (2018): kinds of networks (directed, weighted, bipartite), their representation, and edge attributes.
[^goh]: [[Goh 2007 - The Human Disease Network]], *PNAS* 104(21):8685-8690 (bipartite diseasome of 1,284 disorders and 1,777 genes and its two projections).
[^stuart]: [[Stuart 2003 - A Gene-Coexpression Network]], *Science* 302:249 (genes linked by expression correlated across many microarray experiments).
