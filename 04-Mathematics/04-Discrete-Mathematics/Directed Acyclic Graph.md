---
aliases:
  - DAG
  - Acyclic Digraph
  - Topological Order
  - Topological Ordering
  - Critical Path
  - Graphe orienté acyclique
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
  - "[[Binary Relation]]"
  - "[[Mathematical Induction]]"
related:
  - "[[Topological Sort]]"
  - "[[Dynamic Programming]]"
  - "[[Needleman-Wunsch Algorithm]]"
  - "[[Sequence Alignment]]"
  - "[[Tree (Graph Theory)]]"
  - "[[Biological Ontology]]"
  - "[[Gene Ontology Annotation]]"
  - "[[Workflow Management System]]"
  - "[[Hamiltonian Path]]"
  - "[[Shortest Path]]"
projects:
  - "[[04-alignment-engine]]"
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Mathematics for Computer Science (Lehman)]]"
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Gene Ontology]]"
  - "[[Köster 2012 - Snakemake - A Scalable Bioinformatics Workflow Engine]]"
  - "[[Research Software Engineering with Python (Irving)]]"
---

# Directed Acyclic Graph

> [!abstract]
> A directed acyclic graph (DAG) is a directed graph in which no path ever returns to its start; its vertices can be lined up so that every edge points forward, which is what lets ontologies, pipelines and alignment tables be computed step by step.

## Definition

A **directed acyclic graph** is a [[Directed Graph]] with no directed cycle: no directed walk of length at least 1 starts and ends at the same vertex.[^lehman][^clrs20] A **topological order** of a directed graph $G = (V, E)$ is a listing $v_1, \dots, v_n$ of its vertices such that every edge $(v_i, v_j)$ has $i < j$.[^clrs20]

## Why it matters

- **Ontologies.** The Gene Ontology is a graph whose vertices are terms and whose edges are relations such as `is_a` and `part_of`; a term can have several parents, so it is not a tree.[^go-rel] Finding all the ancestors of a term, which annotation and enrichment tools do constantly ([[Gene Ontology Annotation]], [[Biological Ontology]]), is a reachability question in a DAG.
- **Pipelines.** A workflow manager such as Snakemake describes each step by the files it reads and writes;[^koster] steps linked by files form a dependency DAG, which decides what may run, in which order and in parallel ([[Workflow Management System]], [[10-genomic-pipeline]]).
- **Dynamic programming.** The alignment table is a DAG whose longest path is the best alignment;[^compeau-align] every dynamic program evaluates its subproblems in a topological order of such a graph ([[Needleman-Wunsch Algorithm]], [[Dynamic Programming]], [[04-alignment-engine]]).
- **Structure inside any network.** Rooted trees are DAGs ([[Tree (Graph Theory)]]), and contracting the strongly connected components of any directed graph leaves a DAG ([[Directed Graph]]).

## Core (L2)

### Recognizing a DAG: the topological-order theorem

> **Theorem.** A finite directed graph is acyclic if and only if it has a topological order.[^lehman][^clrs20]

- **Order ⇒ acyclic.** Along a directed cycle $u_0 \to u_1 \to \dots \to u_k = u_0$ the positions in the order would strictly increase and return to their start, which is impossible.
- **Acyclic ⇒ order.** First, a finite DAG has a **source** (a vertex with in-degree 0): walk backwards along incoming edges from any vertex; with no cycle, no vertex repeats, so the walk stops after at most $n - 1$ steps at a vertex with no incoming edge. Put that source first. Deleting it leaves a smaller DAG, which by induction has a topological order; append it.

The proof is an algorithm: repeatedly remove a source. If at some point every remaining vertex has an incoming edge, the remaining graph contains a cycle, so the same procedure **recognizes** DAGs. Its linear-time implementations, by source removal or by depth-first search, are the subject of [[Topological Sort]]. By the symmetric argument, every finite DAG also has a **sink** (out-degree 0).

A topological order is usually **not unique**. Vertices that are not connected by any path can come in either order: $n$ vertices with no edge at all have $n!$ topological orders. The order is unique exactly when consecutive vertices are joined by an edge, that is, when the DAG has a path through all its vertices (Exercise 5, [[Hamiltonian Path]]).

### Reachability is a partial order

In a DAG, write $u < v$ when $v$ is reachable from $u$ by a path of length at least 1. This relation is irreflexive (no cycle) and transitive (paths concatenate): a **strict partial order**.[^lehman] Conversely, any finite strict partial order is the reachability relation of a DAG, for instance of its **Hasse diagram**, which keeps only the edges $u \to v$ with nothing in between. A topological order is a way of extending the partial order to a total one ([[Binary Relation]]).

### Bio 1: the Gene Ontology

```mermaid
flowchart BT
  M[mitochondrion] -->|is_a| O[organelle]
  M -->|part_of| C[cytoplasm]
  O -.-> R[cellular_component]
  C -.-> R
```

*Simplified fragment: the two parents of mitochondrion are as in the GO documentation;[^go-rel] dotted edges stand for chains of intermediate terms that are omitted.*

GO terms are vertices and relations are edges from the more specific term (child) to the more general one (parent), closer to the root.[^go-rel] Mitochondrion is an organelle and is part of the cytoplasm: two parents, so the graph is not a tree, but there is no cycle, since following parents always moves towards the root.[^go-rel] The **ancestors** of a term are all vertices reachable from it; an annotation of a gene to "mitochondrion" says something about every ancestor, which is how annotations are propagated ([[Gene Ontology Annotation]]).

### Bio 2: workflow dependency graphs

```mermaid
flowchart LR
  fetch_reads --> qc --> report
  fetch_reads --> trim --> align
  fetch_ref --> index --> align --> sort --> variants[call] --> report
  fetch_ref --> variants
```

*Invented variant-calling pipeline: an edge $u \to v$ means that step $v$ reads a file written by step $u$.*

A Snakemake rule declares the files it reads and writes, with wildcards in file names, and the same workflow runs on a laptop or a cluster;[^koster] Make, the older tool, also chains rules through the files they produce.[^irving] Either way, the jobs and their file dependencies form a directed graph, and it must be acyclic: on a cycle, each step would wait for the next one's output and none could start. Then:

- any topological order is a valid serial execution order;
- vertices not connected by a path can run **in parallel**;
- with unlimited workers, the pipeline cannot finish faster than the total duration of its heaviest path, the **critical path**.[^lehman] In the invented durations of the code below, the critical path takes 105 min while the steps sum to 125 min: parallelism saves at most 20 min, and speeding up a step off the critical path (here `trim`) saves nothing.

### Bio 3: the alignment grid

![[alignment-grid-dag.svg]]

To align $x = x_1 \dots x_n$ with $y = y_1 \dots y_m$, take the vertices $(i, j)$ for $0 \le i \le n$, $0 \le j \le m$, meaning "$x_1..x_i$ aligned with $y_1..y_j$", and three kinds of weighted edges: down $(i-1, j) \to (i, j)$ (gap in $y$), right $(i, j-1) \to (i, j)$ (gap in $x$), diagonal $(i-1, j-1) \to (i, j)$ (match or mismatch). Each path from $(0, 0)$ to $(n, m)$ is one global alignment, its weight is the alignment score, and the best alignment is a **longest path**.[^compeau-align]

The grid has $(n + 1)(m + 1)$ vertices and $nm + n(m + 1) + m(n + 1) = 3nm + n + m$ edges, and it is acyclic because every edge increases $i + j$. Visiting cells row by row is a topological order, which is why the [[Needleman-Wunsch Algorithm]] can fill its table in that order.

## Advanced (L3)

### Path problems become easy on DAGs

In a topological order, every edge $(u, v)$ is seen after the value of $u$ is final, so one pass computes, for every $v$,

$$L(v) = \max_{(u, v) \in E} \big(L(u) + w(u, v)\big), \qquad N(v) = \sum_{(u, v) \in E} N(u),$$

the longest-path weight from a source $s$ (with $L(s) = 0$) and the number of paths from $s$ ($N(s) = 1$), in $O(|V| + |E|)$ time. Replacing max by min gives shortest paths, even with negative weights.[^clrs] In a graph **with** cycles, longest simple paths are a different story: a path of length $n - 1$ is a [[Hamiltonian Path]], so a fast general longest-path algorithm would solve a problem for which no efficient algorithm is known. Acyclicity is what makes the alignment recurrence polynomial. Counting with $N$ gives the number of possible alignments: 63 for two sequences of length 3 and 8,989 for length 6 (Exercise 4), the count found by enumeration in [[Sequence Alignment#Worked example]].

> [!tip] In plain words
> Take the vertices in order, so that everything before $v$ is already known. For the longest path, add each incoming edge to the best score of its start and keep the largest total. For the count, add up the paths that arrive by each edge.

### Dynamic programming is computation on a DAG

The pattern is general: subproblems are vertices, "is needed to compute" is an edge, the absence of cycles is the guarantee that the recursion terminates, and any topological order is a valid filling order ([[Dynamic Programming]]). Changing the order of evaluation (row by row, column by column, anti-diagonals for parallel hardware) changes nothing in the result, because each is a topological order of the same DAG.

### Depth in an ontology is ill-defined

In a tree, each vertex has one depth. In a DAG, a term can be reached from the root by paths of different lengths (Exercise 6), so "the level of a GO term" depends on the path chosen and is a poor measure of specificity. The **transitive reduction** of a DAG (its Hasse diagram) is unique, while its number of topological orders can be enormous: properties of the partial order, not of a drawing, are what analyses should rely on.

## Mathematical representation

- $G = (V, E)$, $E \subseteq V \times V$, is acyclic iff there exists a bijection $\pi : V \to \{1, \dots, n\}$ with $\pi(u) < \pi(v)$ for all $(u, v) \in E$ (a topological order).
- **Potential function.** Acyclicity is often proved by exhibiting $\phi : V \to \mathbb{R}$ that strictly increases along every edge; in the alignment grid, $\phi(i, j) = i + j$.
- **Reachability** $u <_G v$ iff there is a directed path of length $\ge 1$ from $u$ to $v$; on a DAG it is a strict partial order (irreflexive, transitive).
- **Ancestors** of $t$ in an ontology with child-to-parent edges: $\mathrm{anc}(t) = \{u : t <_G u\}$.
- **Path recurrences** in a topological order: $L(v) = \max_{(u,v) \in E}(L(u) + w(u, v))$, $N(v) = \sum_{(u,v) \in E} N(u)$; for vertex durations $d$, earliest finish $F(v) = d(v) + \max_{(u,v) \in E} F(u)$ (0 if $v$ has no predecessor), and the makespan with unlimited workers is $\max_v F(v)$.

## Computational representation

A DAG is stored as adjacency lists. The first block orders an invented workflow, rejects a cyclic variant, computes its critical path, and lists ancestors in the GO fragment.

```python
def topological_order(graph):
    """Repeatedly remove a source (a vertex with no incoming edge).
    Returns an order, or None if the graph has a directed cycle."""
    indeg = {v: 0 for v in graph}
    for u in graph:
        for v in graph[u]:
            indeg[v] += 1
    sources = sorted((v for v in graph if indeg[v] == 0), reverse=True)
    order = []
    while sources:
        u = sources.pop()
        order.append(u)
        for v in graph[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                sources.append(v)
    return order if len(order) == len(graph) else None

def is_topological(graph, order):
    pos = {v: i for i, v in enumerate(order)}
    return all(pos[u] < pos[v] for u in graph for v in graph[u])

# Invented workflow: an edge u -> v means "v needs the output of u".
WF = {"fetch_reads": ["qc", "trim"], "fetch_ref": ["index", "call"], "qc": ["report"],
      "trim": ["align"], "index": ["align"], "align": ["sort"], "sort": ["call"],
      "call": ["report"], "report": []}
order = topological_order(WF)
print(order, is_topological(WF, order))
cyclic = dict(WF, report=["trim"])            # a report that feeds trimming: a cycle
print(topological_order(cyclic))

MINUTES = {"fetch_reads": 10, "fetch_ref": 5, "qc": 4, "trim": 6, "index": 30,
           "align": 40, "sort": 8, "call": 20, "report": 2}   # invented durations

def critical_path(graph, duration):
    """Earliest finish time of every step with unlimited workers: a longest path."""
    finish, best_pred = {}, {}
    preds = {v: [u for u in graph if v in graph[u]] for v in graph}
    for v in topological_order(graph):
        start = max((finish[u] for u in preds[v]), default=0)
        best_pred[v] = max(preds[v], key=finish.get, default=None)
        finish[v] = start + duration[v]
    end = max(finish, key=finish.get)
    path = [end]
    while best_pred[path[-1]] is not None:
        path.append(best_pred[path[-1]])
    return finish[end], path[::-1]

print(critical_path(WF, MINUTES), sum(MINUTES.values()))

# Simplified Gene Ontology fragment: child -> parent edges, intermediate terms omitted.
GO = {"mitochondrion": ["organelle", "cytoplasm"],     # is_a organelle, part_of cytoplasm
      "organelle": ["cellular_component"], "cytoplasm": ["cellular_component"],
      "cellular_component": []}

def ancestors(graph, term):
    seen, stack = set(), [term]
    while stack:
        for parent in graph[stack.pop()]:
            if parent not in seen:
                seen.add(parent)
                stack.append(parent)
    return seen

print(sorted(ancestors(GO, "mitochondrion")), topological_order(GO))
```

```text
['fetch_reads', 'trim', 'qc', 'fetch_ref', 'index', 'align', 'sort', 'call', 'report'] True
None
(105, ['fetch_ref', 'index', 'align', 'sort', 'call', 'report']) 125
['cellular_component', 'cytoplasm', 'organelle'] ['mitochondrion', 'cytoplasm', 'organelle', 'cellular_component']
```

The second block (continuing the first) builds the alignment DAG of the invented pair used in the [[Needleman-Wunsch Algorithm]] note, with the same scores (match +1, mismatch −1, gap −2), and finds the longest path with the generic recurrence:

```python
def alignment_dag(x, y, match=1, mismatch=-1, gap=-2):
    """Vertices (i, j); right, down and diagonal edges with their scores."""
    g = {(i, j): {} for i in range(len(x) + 1) for j in range(len(y) + 1)}
    for i in range(len(x) + 1):
        for j in range(len(y) + 1):
            if i < len(x):
                g[(i, j)][(i + 1, j)] = gap
            if j < len(y):
                g[(i, j)][(i, j + 1)] = gap
            if i < len(x) and j < len(y):
                g[(i, j)][(i + 1, j + 1)] = match if x[i] == y[j] else mismatch
    return g

def longest_path_score(g, source, target):
    best = {source: 0}
    for u in topological_order(g):
        if u in best:
            for v, w in g[u].items():
                best[v] = max(best.get(v, float("-inf")), best[u] + w)
    return best[target]

x, y = "TACGGT", "ACGGTA"
g = alignment_dag(x, y)
n_edges = sum(len(out) for out in g.values())
print(len(g), n_edges, 3 * len(x) * len(y) + len(x) + len(y))
print(longest_path_score(g, (0, 0), (len(x), len(y))))
```

```text
49 120 120
1
```

49 vertices, $3 \cdot 36 + 6 + 6 = 120$ edges, and a longest path of weight 1: the optimal score computed by the dedicated algorithm, obtained here from a topological order the code found by itself.

## Worked example

> [!example] Scheduling the invented pipeline by hand
> 1. **Sources**: `fetch_reads` and `fetch_ref` have no incoming edge; either can start.
> 2. **A topological order**: remove `fetch_reads` (now `qc` and `trim` are sources), then `trim`, `qc`, `fetch_ref`, `index`; `align` becomes a source once both `trim` and `index` are gone; then `sort`, `call`, `report`. This is the order printed above; starting with `fetch_ref` would give another valid one.
> 3. **Earliest finish times** (minutes): `fetch_reads` 10, `fetch_ref` 5, `qc` 14, `trim` 16, `index` 35, `align` $\max(16, 35) + 40 = 75$, `sort` 83, `call` $\max(83, 5) + 20 = 103$, `report` $\max(14, 103) + 2 = 105$.
> 4. **Critical path**: tracing back the maximizing predecessors gives `fetch_ref`, `index`, `align`, `sort`, `call`, `report` = $5 + 30 + 40 + 8 + 20 + 2 = 105$ min.
> 5. **Reading**: running all steps one after the other takes 125 min, so parallel execution saves 20 min at most. `align` waits 19 min for `index` after `trim` is done. A prebuilt reference index would remove the 30-min step but shorten the run by only 19 min (86 min): the `fetch_reads`, `trim` branch then becomes the critical path. A faster `trim`, today, would change nothing.

## Common misconceptions

> [!warning] "A DAG is a kind of tree"
> Trees forbid two paths between the same vertices; DAGs allow them, as long as they all point forward. A GO term with two parents is the standard example.[^go-rel] Algorithms written for trees (one parent pointer per node, one depth per term) silently lose information on a DAG.

> [!warning] "Acyclic means no cycle at all, ignoring directions"
> Only **directed** cycles are forbidden. The alignment grid is full of squares $(i, j) \to (i+1, j) \to (i+1, j+1)$ and $(i, j) \to (i, j+1) \to (i+1, j+1)$ that form cycles if directions are ignored, yet it is a DAG.

> [!warning] "The topological order is the order of the pipeline"
> A DAG usually has many topological orders. Tools pick one, often to maximize parallelism; nothing in the graph prefers `qc` before `trim`. Code that depends on a particular order beyond the edges hides an undeclared dependency.

## Exercises

> [!question] Exercise 1 (L2)
> For each graph, say whether it is a DAG and, if so, give two topological orders: (a) $a \to b$, $a \to c$, $b \to d$, $c \to d$; (b) $a \to b$, $b \to c$, $c \to a$, $c \to d$; (c) a regulatory network where gene $g_1$ activates $g_2$, $g_2$ activates $g_3$ and $g_3$ represses $g_1$.

> [!success]- Solution
> (a) DAG: $a, b, c, d$ and $a, c, b, d$. (b) Not a DAG: $a \to b \to c \to a$ is a cycle (the removal procedure stops with $a, b, c$ all having incoming edges). (c) Not a DAG: the three genes form a feedback loop, the kind of structure studied as strongly connected components ([[Directed Graph]]). Regulatory networks are usually not DAGs; ontologies and pipelines are by design.

> [!question] Exercise 2 (L2)
> Prove that every finite DAG with at least one vertex has a sink, and give a DAG with exactly one source and three sinks.

> [!success]- Solution
> Start anywhere and follow outgoing edges. No vertex can repeat (that would close a directed cycle), and there are finitely many vertices, so the walk stops, at a vertex with no outgoing edge: a sink. Example: $r \to a$, $r \to b$, $r \to c$ (a rooted tree with three leaves); in an ontology drawn from parent to child, the root is the unique source and the most specific terms are sinks.

> [!question] Exercise 3 (L2)
> For sequences of lengths $n = 4$ and $m = 7$, how many vertices and edges does the alignment DAG have? Prove it is acyclic without drawing it.

> [!success]- Solution
> Vertices $(4 + 1)(7 + 1) = 40$; edges $3 \cdot 4 \cdot 7 + 4 + 7 = 95$ ($nm$ diagonal, $n(m + 1)$ down, $m(n + 1)$ right edges). Each edge increases $\phi(i, j) = i + j$ by 1 or 2, so along any directed walk $\phi$ strictly increases and cannot return to its starting value: no directed cycle.

> [!question] Exercise 4 (L3, Python)
> Using the functions above, count all paths from $(0, 0)$ to $(n, n)$ in the alignment DAG, i.e. all global alignments, for $n = 3$ and $n = 6$. Compare with the $\binom{2n}{n}$ paths that use only right and down moves.

> [!success]- Solution
> ```python
> from math import comb
>
> def count_paths(g, source, target):
>     ways = {v: 0 for v in g}
>     ways[source] = 1
>     for u in topological_order(g):
>         for v in g[u]:
>             ways[v] += ways[u]
>     return ways[target]
>
> print(count_paths(alignment_dag("ACG", "ACG"), (0, 0), (3, 3)),
>       count_paths(alignment_dag("ACGTAC", "ACGTAC"), (0, 0), (6, 6)), comb(6, 3), comb(12, 6))
> ```
> Output: `63 8989 20 924`. Diagonal moves add many alignments (63 against 20 for $n = 3$). The count does not depend on the letters, only on the grid; it explodes with $n$, while the longest-path recurrence stays $O(nm)$.

> [!question] Exercise 5 (L3)
> Prove that a DAG has a unique topological order if and only if it contains a directed path through all its vertices.

> [!success]- Solution
> If such a path $v_1 \to \dots \to v_n$ exists, any topological order must put $v_i$ before $v_{i+1}$ for every $i$, so it is $v_1, \dots, v_n$. Conversely, take a topological order $v_1, \dots, v_n$ and suppose some $(v_i, v_{i+1})$ is not an edge. Swapping $v_i$ and $v_{i+1}$ keeps every edge pointing forward: the only pair whose relative order changes is $v_i, v_{i+1}$, and no edge joins $v_i$ to $v_{i+1}$ (and none joins $v_{i+1}$ to $v_i$, which would point backwards). So the order was not unique. Hence uniqueness forces every consecutive pair to be an edge, i.e. a path through all vertices.

> [!question] Exercise 6 (L3, Python)
> In the invented ontology $t_1 \to t_2 \to t_3 \to \text{root}$, $t_1 \to t_4 \to \text{root}$ (child-to-parent edges), list the lengths of all paths from $t_1$ to the root. What is "the depth" of $t_1$?

> [!success]- Solution
> ```python
> T = {"t1": ["t2", "t4"], "t2": ["t3"], "t3": ["root"], "t4": ["root"], "root": []}
>
> def path_lengths_to_root(graph, term):
>     if not graph[term]:
>         return {0}
>     return {1 + d for p in graph[term] for d in path_lengths_to_root(graph, p)}
>
> print(path_lengths_to_root(T, "t1"))
> ```
> Output: `{2, 3}`. Depth is not defined in a DAG: one may report the shortest or the longest distance to the root, and the two disagree here. Analyses that filter GO terms "by level" should say which they use, or prefer measures based on annotation counts.

## Mastery checklist

- [ ] 1 Recognized: I can define a DAG and a topological order and give three biological DAGs.
- [ ] 2 Understood: I can prove that a graph is acyclic iff it has a topological order, and explain why GO is a DAG but not a tree.
- [ ] 3 Practiced: I can test acyclicity, produce a topological order, and compute longest paths, path counts and critical paths in Python.
- [ ] 4 Applied: I computed ancestors of real GO terms from an ontology file, and read the alignment table of [[04-alignment-engine]] or the job graph of [[10-genomic-pipeline]] as a DAG.
- [ ] 5 Explained: I can explain why dynamic programming needs acyclicity, why longest paths are easy on DAGs but hard in general, and what "depth" means in an ontology.

## References

[^lehman]: [[Mathematics for Computer Science (Lehman)]], 2017 revision, directed graphs and partial orders: directed acyclic graphs, topological sorting, scheduling with parallel processors, partial orders.
[^clrs20]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 20 "Elementary Graph Algorithms" (directed acyclic graphs, topological sort).
[^clrs]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), single-source shortest paths in directed acyclic graphs; chapter number not verified.
[^compeau-align]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Compare Biological Sequences?" (alignment graph, longest paths in a DAG, topological ordering of a dynamic program).
[^go-rel]: [[Gene Ontology]], documentation page "Relations in the Gene Ontology": terms as nodes and relations as edges (`is_a`, `part_of`, `has_part`, `regulates`); the parent is the term closer to the root; a term may have several parents, e.g. mitochondrion `is_a` organelle and `part_of` cytoplasm; the basic representation has no cycles.
[^koster]: [[Köster 2012 - Snakemake - A Scalable Bioinformatics Workflow Engine]], *Bioinformatics* 28(19):2520-2522.
[^irving]: [[Research Software Engineering with Python (Irving)]], automation with Make.
