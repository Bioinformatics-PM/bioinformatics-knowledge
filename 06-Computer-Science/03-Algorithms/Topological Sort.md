---
aliases:
  - Topological Sorting
  - DFS Topological Sort
  - Cycle Detection
  - Tri topologique
tags:
  - type/algorithm
  - domain/computer-science
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Graph Traversal]]"
  - "[[Directed Graph]]"
  - "[[Directed Acyclic Graph]]"
  - "[[Graph Representation]]"
  - "[[Stack]]"
  - "[[Recursion]]"
related:
  - "[[Shortest Path]]"
  - "[[Dynamic Programming]]"
  - "[[Workflow Management System]]"
  - "[[Snakemake Workflow]]"
  - "[[Gene Ontology Annotation]]"
  - "[[Gene Regulatory Network]]"
  - "[[Heap]]"
  - "[[Loop Invariant]]"
projects:
  - "[[bio-algorithms]]"
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[MIT 6.006 - Introduction to Algorithms]]"
  - "[[Coursera Stanford - Algorithms Specialization]]"
  - "[[Köster 2012 - Snakemake - A Scalable Bioinformatics Workflow Engine]]"
  - "[[Gene Ontology]]"
---

# Topological Sort

> [!abstract]
> Topological sort lists the vertices of a directed graph so that every edge points forward, in linear time, by reversing the order in which depth-first search finishes the vertices; the same search finds a directed cycle when no such order exists.

## Problem

- **Input**: a directed graph $G = (V, E)$ as adjacency lists ([[Graph Representation]]).
- **Output**: a **topological order** $v_1, \dots, v_n$ of $V$ with $i < j$ for every edge $(v_i, v_j)$, or a directed cycle proving that none exists. The [[Directed Acyclic Graph]] note proves that an order exists exactly when $G$ is acyclic.
- **Biological use**: the execution order of a workflow's jobs ([[Workflow Management System]]), the order in which to propagate counts through an ontology, and the evaluation order of every dynamic program, such as the cells of an alignment table ([[Dynamic Programming]]).

## Intuition

Depth-first search ([[Graph Traversal]]) finishes a vertex only after everything reachable from it has finished. So if $u \to v$, then $v$ finishes before $u$, and listing vertices by **decreasing finishing time** puts every vertex before its successors.[^clrs20][^6006-l10] Mark a vertex **gray** while it is on the current DFS path and **black** once finished: reaching a gray vertex means walking back to an ancestor on the current path, which closes a directed cycle.

## Mathematical formulation

Run a full DFS (restarting from every still-white vertex) with a clock; $d[v]$ is the time $v$ turns gray (discovery) and $f[v]$ the time it turns black (finish). Facts from the analysis of DFS:[^clrs20]

- **Parenthesis structure**: for any $u, v$, the intervals $[d[u], f[u]]$ and $[d[v], f[v]]$ are either disjoint or nested, and nesting means descendant in the DFS forest.
- **Edge classification** when edge $(u, v)$ is explored from $u$: $v$ white gives a tree edge, $v$ gray a **back edge** ($v$ is an ancestor of $u$), $v$ black a forward or cross edge.
- **Lemma**: $G$ is acyclic if and only if DFS finds no back edge.

**Theorem.** If $G$ is acyclic, then $f[v] < f[u]$ for every edge $(u, v)$; listing $V$ by decreasing $f$ is a topological order.

*Proof.* When $(u, v)$ is explored, $u$ is gray. If $v$ is white, it becomes a descendant of $u$ and finishes first (parenthesis structure). If $v$ is black, it has already finished while $u$ has not: $f[v] < f[u]$. If $v$ were gray, $(u, v)$ would be a back edge, impossible in a DAG by the lemma. $\square$

## Algorithm

```text
TOPOLOGICAL-SORT(G):
    color[v] ← WHITE for all v;  L ← empty list
    for each vertex r:
        if color[r] = WHITE: VISIT(r)
    return reverse(L)

VISIT(u):
    color[u] ← GRAY
    for v in Adj[u]:
        if color[v] = WHITE: parent[v] ← u; VISIT(v)
        else if color[v] = GRAY: report cycle v → … → u → v   (follow parent from u)
    color[u] ← BLACK;  append u to L          # u finishes
```

```mermaid
flowchart LR
  reads["reads 1/12"] --> trim["trim 2/9"]
  reads --> qc["qc 10/11"]
  trim --> align["align 3/8"]
  index["index 13/14"] --> align
  align --> count["count 4/7"]
  qc --> report["report 5/6"]
  count --> report
```

*Invented RNA-seq workflow with discovery/finish times of the run in the worked example; decreasing finish gives index, reads, qc, trim, align, count, report.*

## Complexity

| | Time | Space |
|---|---|---|
| DFS topological sort with cycle detection | $\Theta(\lvert V \rvert + \lvert E \rvert)$ | $\Theta(\lvert V \rvert)$ (colors, parents, stack) |
| Source removal ([[Directed Acyclic Graph#Computational representation]]) | $\Theta(\lvert V \rvert + \lvert E \rvert)$ | $\Theta(\lvert V \rvert)$ (in-degrees, queue) |
| Lexicographically smallest order (source removal with a [[Heap]]) | $O(\lvert E \rvert + \lvert V \rvert \log \lvert V \rvert)$ | $\Theta(\lvert V \rvert)$ |

Each vertex is colored, pushed and finished once, and each adjacency list is scanned once.[^clrs20] No algorithm can do better: every edge must be read to check that it points forward.

## Implementation

An iterative DFS, so that long dependency chains do not hit Python's recursion limit ([[Recursion]]): each stack frame holds a vertex and the iterator over its remaining neighbors. It returns either an order or a cycle, and is tested against brute force (try every permutation) on random small digraphs.

```python
import itertools
import random

WHITE, GRAY, BLACK = 0, 1, 2


def topological_sort(graph):
    """Reverse DFS finishing order, iterative (no recursion limit).
    Returns (order, None) for a DAG, or (None, cycle) with a directed cycle."""
    color = {v: WHITE for v in graph}
    parent, finished = {}, []
    for root in graph:
        if color[root] != WHITE:
            continue
        color[root] = GRAY
        stack = [(root, iter(graph[root]))]
        while stack:
            u, neighbors = stack[-1]
            for v in neighbors:
                if color[v] == WHITE:            # tree edge: go deeper
                    color[v] = GRAY
                    parent[v] = u
                    stack.append((v, iter(graph[v])))
                    break
                if color[v] == GRAY:             # back edge u -> v: cycle
                    cycle = [u]
                    while cycle[-1] != v:
                        cycle.append(parent[cycle[-1]])
                    return None, cycle[::-1] + [v]
            else:                                # all neighbors done: u finishes
                color[u] = BLACK
                finished.append(u)
                stack.pop()
    return finished[::-1], None


def is_topological(graph, order):
    pos = {v: i for i, v in enumerate(order)}
    return len(pos) == len(graph) and all(pos[u] < pos[v] for u in graph for v in graph[u])


# Invented RNA-seq workflow: u -> v means v reads a file written by u.
WF = {"reads": ["trim", "qc"], "trim": ["align"], "qc": ["report"],
      "index": ["align"], "align": ["count"], "count": ["report"], "report": []}
order, cycle = topological_sort(WF)
print(order, is_topological(WF, order))

WF_BAD = {**WF, "report": ["trim"]}      # a report that re-triggers trimming
print(topological_sort(WF_BAD))

random.seed(0)
for _ in range(2000):                    # random digraphs against brute force
    n = random.randint(1, 6)
    g = {v: [w for w in range(n) if random.random() < 0.3] for v in range(n)}
    order, cycle = topological_sort(g)
    has_order = any(is_topological(g, p) for p in itertools.permutations(range(n)))
    assert (order is not None) == has_order
    if order is not None:
        assert is_topological(g, order)
    else:
        assert cycle[0] == cycle[-1] and all(b in g[a] for a, b in zip(cycle, cycle[1:]))

chain = {i: [i + 1] for i in range(200_000)} | {200_000: []}
print(topological_sort(chain)[0][:3])   # a recursive DFS would overflow here
```

```text
['index', 'reads', 'qc', 'trim', 'align', 'count', 'report'] True
(None, ['trim', 'align', 'count', 'report', 'trim'])
[0, 1, 2]
```

The random digraphs include self-loops (`w == v`), which the code reports as the cycle `[v, v]`. The `for ... else` clause runs only when the neighbor iterator is exhausted, which is exactly when $u$ finishes.

## Worked example

> [!example] Ordering the invented workflow, then breaking it
> Vertices are visited in the order of the dictionary, neighbors in list order.
> 1. `reads` gray (d = 1) → `trim` (2) → `align` (3) → `count` (4) → `report` (5). `report` has no successor: black, f = 6. Back up: `count` f = 7, `align` f = 8, `trim` f = 9.
> 2. Next neighbor of `reads`: `qc` (d = 10). Its edge to `report` meets a **black** vertex: a cross edge, no cycle. `qc` f = 11, `reads` f = 12.
> 3. `trim`, `qc`, `align`, `count`, `report` are not white. `index` (d = 13): its edge to black `align` is a cross edge; f = 14.
> 4. Decreasing finish: **index (14), reads (12), qc (11), trim (9), align (8), count (7), report (6)**. Every edge points forward.
>
> Add `report → trim`. Now, while `report` is gray on the path reads → trim → align → count → report, its edge reaches `trim`, which is **gray**: a back edge. Following `parent` from `report` back to `trim` gives the cycle trim → align → count → report → trim, which a workflow engine should report to the user instead of running anything.

## Limitations

> [!warning] What the algorithm does not give you
> - **A cyclic graph has no answer.** The algorithm returns one cycle, not all of them; to see the structure of all cycles, compute strongly connected components (below).
> - **The order is not unique.** Different visiting orders give different valid outputs (the workflow above has 14 topological orders, Exercise 4). Any downstream result that depends on the particular order (a tie-break, a log file) is not reproducible unless the visiting order is fixed.
> - **Recursion depth.** A recursive DFS needs one call frame per vertex on the current path; a chain of $10^5$ dependencies exceeds Python's default limit. Use the iterative form.
> - **Static graph.** Adding an edge can invalidate the order; recomputing costs $\Theta(|V| + |E|)$ each time.

## Variants and successors

- **Source removal**: repeatedly output a vertex of in-degree 0; it detects a cycle when vertices remain but none has in-degree 0, and its rounds give the sets of jobs that can run in parallel ([[Directed Acyclic Graph]]).
- **Lexicographically smallest order**: source removal with a min-[[Heap]] of available vertices (Exercise 5), useful when a canonical, reproducible order is required.
- **Paths in a DAG**: relaxing edges in topological order gives single-source shortest and longest paths in linear time, even with negative weights ([[Shortest Path]]).
- **Dynamic programming**: the subproblems and their dependencies form a DAG, and any topological order is a valid evaluation order ([[Dynamic Programming]]).
- **Strongly connected components**: the L3 generalization to graphs with cycles.

## Advanced (L3)

### Strongly connected components and the condensation

A **strongly connected component** (SCC) is a maximal set of vertices that are pairwise reachable. Two DFS passes find them all in linear time: a full DFS of $G$ to get finishing times, then a DFS of the transpose $G^T$ (all edges reversed) that starts roots in decreasing order of those times; each tree of the second pass is one SCC.[^clrs20][^stanford] Contracting each SCC to one vertex gives the **condensation**, which is always a DAG: a cycle through two components would make them mutually reachable, hence one component. Consequently, the condensation can be topologically sorted. A [[Gene Regulatory Network]] may contain feedback loops; its condensation orders the feedback modules from upstream regulators to downstream targets, and the SCCs are the places where a purely hierarchical reading of the network breaks down.

### Topological order as a computation schedule

- **Workflows.** A Snakemake rule declares the files it reads and writes, with wildcards in the file names;[^koster] the engine links each needed input to the rule that produces it, which yields a job graph that must be acyclic. Any topological order is a valid serial schedule ([[Snakemake Workflow]], [[Workflow Management System]]).
- **Ontologies.** In the [[Gene Ontology]], terms are vertices and relations such as `is_a` and `part_of` are edges toward more general terms, and the basic representation has no cycles.[^go] Counting the genes annotated to each term **or any of its descendants** (the input of enrichment tests, [[Gene Ontology Annotation]]) requires each term to be processed after all its descendants: a topological order. Careful: a gene reaching a term through two descendants must be counted once, so propagate gene **sets**, not counts.
- **Dynamic programs.** Row-major filling of an alignment table is a topological order of its grid DAG; so are column-major and anti-diagonal filling, which is why the latter can be parallelized without changing the result ([[Dynamic Programming]]).

## Exercises

> [!question] Exercise 1 (L2)
> Run the DFS topological sort on $a \to b$, $a \to c$, $b \to d$, $c \to d$, $d \to e$, $f \to c$, visiting vertices and neighbors in alphabetical order. Give $d$, $f$ and the order.

> [!success]- Solution
> $a$ (1) → $b$ (2) → $d$ (3) → $e$ (4, finish 5); $d$ finishes 6; $b$ 7; $c$ (8): $d$ is black, $c$ finishes 9; $a$ 10; $f$ (11): $c$ is black, $f$ finishes 12. Decreasing finish: $f, a, c, b, d, e$. All six edges point forward.

> [!question] Exercise 2 (L2)
> In the worked example, the edge `qc → report` reaches an already visited vertex but is not a cycle, while `report → trim` is. State the general rule and why it is correct.

> [!success]- Solution
> Only an edge to a **gray** vertex closes a cycle: gray vertices are exactly the vertices on the current DFS path, so $v$ gray means $v \rightsquigarrow u$ along that path, and $u \to v$ closes it. A **black** vertex $v$ has finished, and it cannot reach the gray $u$: if $u$ was white when $v$ was discovered, $u$ would have become a descendant of $v$ and finished first (it is still gray); if $u$ was already gray, the cycle $u \rightsquigarrow v \rightsquigarrow u$ would have produced a back edge while $v$ was explored, and the search would have stopped there. A single "visited" flag cannot distinguish the two cases; that is why cycle detection needs three colors.

> [!question] Exercise 3 (L2)
> Show that the DFS **discovery** order (preorder) is not always a topological order.

> [!success]- Solution
> Take $a \to b$ and $c \to b$, visiting $a$, $b$, $c$ in that order. Discovery order: $a, b, c$, but the edge $c \to b$ points backward. Finishing times: $b$ 3, $a$ 4, $c$ 6, so decreasing finish $c, a, b$ is correct. A vertex is safe to place only once all its successors are placed, which is what finishing (postorder) records.

> [!question] Exercise 4 (L3, Python)
> Count the topological orders of the workflow `WF` by dynamic programming over the set of already placed vertices, and check against brute force.

> [!success]- Solution
> A vertex can be placed next when all its predecessors are placed; the number of ways to complete a placed set depends only on that set, so memoize on a bitmask:
> ```python
> from functools import lru_cache
> import itertools
>
> def count_orders(graph):
>     vs = list(graph)
>     idx = {v: i for i, v in enumerate(vs)}
>     preds = [0] * len(vs)                   # bitmask of predecessors
>     for u in graph:
>         for v in graph[u]:
>             preds[idx[v]] |= 1 << idx[u]
>
>     @lru_cache(maxsize=None)
>     def ways(placed: int) -> int:
>         if placed == (1 << len(vs)) - 1:
>             return 1
>         return sum(ways(placed | 1 << i) for i in range(len(vs))
>                    if not placed >> i & 1 and preds[i] & ~placed == 0)
>     return ways(0)
>
> brute = sum(is_topological(WF, p) for p in itertools.permutations(WF))
> print(count_orders(WF), brute)   # 14 14
> ```
>
> Time $O(2^n n)$ instead of $O(n!\,n)$: exponential, but usable up to about 25 vertices. This is [[Dynamic Programming]] over subsets.

> [!question] Exercise 5 (L3, Python)
> Write the lexicographically smallest topological order with source removal and a min-heap. Compare it with the DFS order on `{"b": ["a"], "a": [], "c": []}`.

> [!success]- Solution
> ```python
> import heapq
>
> def smallest_order(graph):
>     indeg = {v: 0 for v in graph}
>     for u in graph:
>         for v in graph[u]:
>             indeg[v] += 1
>     heap = [v for v in graph if indeg[v] == 0]
>     heapq.heapify(heap)
>     order = []
>     while heap:
>         u = heapq.heappop(heap)          # smallest available vertex
>         order.append(u)
>         for v in graph[u]:
>             indeg[v] -= 1
>             if indeg[v] == 0:
>                 heapq.heappush(heap, v)
>     return order if len(order) == len(graph) else None
>
> g = {"b": ["a"], "a": [], "c": []}
> print(smallest_order(g), topological_sort(g)[0])   # ['b', 'a', 'c'] ['c', 'b', 'a']
> ```
>
> At each step the smallest vertex whose predecessors are all placed is the best possible next symbol, and placing it never blocks a later one (exchange argument, [[Greedy Algorithm]]). DFS has no such control: the last tree finished comes first. On `WF` both happen to give the same order.

> [!question] Exercise 6 (L3)
> Prove that the condensation of any directed graph is acyclic, and deduce an algorithm that, for a workflow with a cycle, lists every group of jobs involved in a circular dependency.

> [!success]- Solution
> Suppose components $C_1 \to C_2 \to \dots \to C_k \to C_1$ form a cycle in the condensation with $k \ge 2$. Edges between components lift to edges between their vertices, and vertices inside a component are mutually reachable, so every vertex of $C_1$ reaches every vertex of $C_2$ and back: $C_1 \cup C_2$ is strongly connected, contradicting maximality. Algorithm: compute SCCs with two DFS passes ($\Theta(|V| + |E|)$); every SCC with more than one vertex, or with a self-loop, is a group of jobs in a circular dependency; topologically sorting the condensation shows which groups block which.

## Mastery checklist

- [ ] 1 Recognized: I can define a topological order and say when one exists.
- [ ] 2 Understood: I can prove that decreasing DFS finishing time is a topological order, and explain why cycle detection needs three colors.
- [ ] 3 Practiced: I can implement an iterative DFS topological sort that returns a cycle certificate, and test it against brute force.
- [ ] 4 Applied: I can order a real workflow or ontology fragment, and explain an engine's "cyclic dependency" error from the cycle found.
- [ ] 5 Explained: I can teach source removal versus DFS, strongly connected components and the condensation, and why every dynamic program needs a topological order.

## References

[^clrs20]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 20 "Elementary Graph Algorithms": depth-first search with discovery and finishing times, the parenthesis structure and the classification of edges; a directed graph is acyclic if and only if depth-first search yields no back edges; topological sort by decreasing finishing time in $\Theta(V + E)$; strongly connected components with two depth-first searches, the second on the transpose graph.
[^6006-l10]: [[MIT 6.006 - Introduction to Algorithms]], Spring 2020, lecture 10 "Depth-First Search" (full depth-first search, topological sort and cycle detection).
[^stanford]: [[Coursera Stanford - Algorithms Specialization]], course 2 "Graph Search, Shortest Paths, and Data Structures": applications of breadth-first and depth-first search, connectivity.
[^koster]: [[Köster 2012 - Snakemake - A Scalable Bioinformatics Workflow Engine]], *Bioinformatics* 28(19):2520-2522.
[^go]: [[Gene Ontology]], documentation page "Relations in the Gene Ontology": terms as nodes and relations as edges (`is_a`, `part_of`, `has_part`, `regulates`); the parent is the term closer to the root; the basic representation has no cycles.
