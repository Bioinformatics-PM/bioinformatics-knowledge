---
aliases:
  - Rooted Tree (Data Structure)
  - Tree Traversal
  - Pre-order Traversal
  - Post-order Traversal
  - In-order Traversal
  - Arbre (structure de données)
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Tree (Graph Theory)]]"
  - "[[Recursion]]"
  - "[[Stack]]"
  - "[[Queue]]"
  - "[[Array]]"
  - "[[Linked List]]"
  - "[[Big O Notation]]"
related:
  - "[[Newick Format]]"
  - "[[Phylogenetic Tree]]"
  - "[[Binary Search Tree]]"
  - "[[Heap]]"
  - "[[Trie]]"
  - "[[Suffix Tree]]"
  - "[[Graph Representation]]"
  - "[[Graph Traversal]]"
  - "[[Fitch Algorithm]]"
  - "[[Felsenstein Pruning Algorithm]]"
  - "[[Range Minimum Query]]"
  - "[[Succinct Data Structure]]"
projects:
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[MIT 6.006 - Introduction to Algorithms]]"
  - "[[Felsenstein 1981 - Evolutionary Trees from DNA Sequences]]"
  - "[[Sequence Ontology GFF3 Specification]]"
  - "[[PHYLIP]]"
---

# Tree (Data Structure)

> [!abstract]
> A tree data structure stores a rooted hierarchy as nodes and links (child lists, parent pointers or array positions), so that a program can visit it in a fixed order (pre-order, post-order, in-order, level by level) and write it to text and read it back. Phylogenies, annotation hierarchies and every search tree are stored this way.

## Definition

A **rooted tree** ([[Tree (Graph Theory)#Rooted trees]]) is stored as nodes holding their data and links to their relatives. CLRS gives the two classic layouts: binary-tree nodes with attributes `p`, `left` and `right` (parent, left child, right child), and, for any number of children, the **left-child, right-sibling** representation, where each node points to its leftmost child and to its next sibling, in $O(n)$ space for $n$ nodes.[^clrs10] A **traversal** visits every node once in an order fixed by the structure; MIT 6.006 calls the in-order of a binary tree its **traversal order** and bounds its tree operations by the height $h$.[^6006-l6] A **serialization** writes the keys plus enough structure to rebuild the same tree.

## Why it matters

- **Phylogenies.** A [[Phylogenetic Tree]] travels as a [[Newick Format]] string and is loaded into child lists ([[08-phylogenetic-engine]]). One tree has many Newick strings, since the descendants of a node can be listed in any order:[^phylip] compare structures, not strings.
- **Bottom-up algorithms are post-order passes.** Felsenstein's likelihood runs from the tips to the root, combining at each node the values already computed for its children ([[Felsenstein Pruning Algorithm]]);[^fels81] [[Fitch Algorithm|Fitch's small parsimony]] has the same shape. Choosing a traversal is choosing the evaluation order of a [[Dynamic Programming|dynamic program]] on the tree.
- **Annotation hierarchies.** GFF3 links a feature to its parent with the `Parent` attribute (exon, mRNA, gene) and lets one feature have several parents:[^gff3] a gene model looks like a tree but is a [[Directed Acyclic Graph]] once two transcripts share an exon ([[GFF Format]]).
- **Index structures.** [[Binary Search Tree|Search trees]], [[Heap|heaps]], [[Trie|tries]] and [[Suffix Tree|suffix trees]] are trees with an extra invariant, and their operations cost $O(h)$.
- **Depth is a practical limit.** A ladder-shaped ("caterpillar") tree on $n$ nodes has height $n - 1$, beyond Python's recursion limit for large $n$ ([[Recursion]]); robust code traverses with an explicit [[Stack]].

## Core (L2)

**Vocabulary.** For a node $v$: **parent**, **children**, **depth** $d(v)$ (edges from the root), **height** $h(v)$ (edges on the longest downward path, $0$ for a leaf), **subtree** $T_v$ ($v$ and its descendants, of size $s(v)$). An **ordered tree** fixes the order of children; a **binary tree** distinguishes a left and a right child, either possibly absent.[^clrs10]

```mermaid
graph TD
  R --> x
  R --> z
  x --> A
  x --> B
  z --> C
  z --> y
  y --> D
  y --> E
```

*Running example (invented): `((A,B)x,(C,(D,E)y)z)R;`, 9 nodes, height 3. Parent array, index: label (parent): 0: R (−1), 1: x (0), 2: z (0), 3: A (1), 4: B (1), 5: C (2), 6: y (2), 7: D (6), 8: E (6).*

### Representations

| Representation | Stored per node | Children of $v$ | Parent of $v$ | Typical use |
|---|---|---|---|---|
| Child lists | label, list of children | $O(1)$ each | needs an extra pointer | parsed Newick trees |
| Parent array | one integer; node = index | invert once in $O(n)$ | $O(1)$ | `id, parent_id` tables, [[Disjoint-Set Data Structure\|union-find]] |
| Left-child, right-sibling | two pointers | walk the sibling chain | third pointer | any branching, fixed-size nodes[^clrs10] |
| Binary node | `left`, `right`, `p` | $O(1)$ | $O(1)$ | [[Binary Search Tree]][^clrs10] |
| Implicit array | nothing: positions are computed | $2i+1$, $2i+2$ | $\lfloor (i-1)/2 \rfloor$ | complete binary trees, [[Heap]] |

The parent array is the most compact (one integer per node, no per-object overhead, see [[Python Object Model]]) and is what a table with columns `id, parent_id` already is; traversals from the root need child lists. Converting one into the other is one $O(n)$ pass. With millions of nodes, integer arrays (`parent`, `first_child`, `next_sibling`, or the compressed rows of [[Graph Representation]]) avoid one Python object per node, and a bottom-up computation becomes a loop in reverse breadth-first order (`sizes_and_heights` below).

### Four traversals

| Order | Rule at node $v$ | Running example | Natural jobs |
|---|---|---|---|
| Pre-order | $v$, then each child subtree | R x A B z C y D E | top-down: depths, copies, outlines, prefix serializations |
| Post-order | each child subtree, then $v$ | A B x C D E y z R | bottom-up: sizes, heights, Fitch, Felsenstein, writing Newick |
| In-order (binary) | left subtree, $v$, right subtree | A x B R C z D y E | sorted order of a [[Binary Search Tree]][^6006-l6] |
| Level-order | by depth, with a [[Queue]] | R x z A B C y D E | nodes by distance from the root ([[Graph Traversal]]) |

Rule of thumb: a value that depends on the **children** is computed in post-order, one that depends on the **parent** in pre-order or level-order. Depth-first orders keep $O(h)$ pending entries on their stack (for bounded branching); level-order keeps a whole level in its queue, up to about $n/2$ leaves. All four run in $\Theta(n)$ (proof below).

### Serializing and rebuilding

- **Parenthesized (Newick):** each subtree is written as its children in parentheses, then its label, a post-order write; [[Newick Format]] has the grammar and [[Stack]] the one-pass parser.
- **Pre-order with null markers:** writing `#` for each empty subtree makes the pre-order of a binary tree unambiguous: `R x A # # B # # z C # # y D # # E # #`, $n$ keys and $n + 1$ markers.
- **Two traversals:** a single traversal without markers does not determine a tree (Exercise 2); pre-order plus in-order does when keys are distinct (proof below).
- **Parent table:** rows `id, parent`, independent of child order and row order.

## Advanced (L3)

**Subtrees are intervals.** A pre-order walk finishes $T_v$ before leaving it, so the descendants of $v$ get consecutive ranks just after $v$. With $\mathrm{tin}(v)$ the pre-order rank and $\mathrm{tout}(v) = \mathrm{tin}(v) + s(v) - 1$,

$$u \text{ is an ancestor of } v \iff \mathrm{tin}(u) \le \mathrm{tin}(v) \le \mathrm{tout}(u).$$

> [!tip] In plain words
> The walk gives $u$ and everything below it one unbroken run of numbers, so being below $u$ means having a number inside its run. If $u$ has number 4 and its subtree holds 5 nodes, itself included, the run is 4 to 8.

One $O(n)$ pass then answers ancestor queries in $O(1)$, turns subtree queries into range queries over the pre-order array, and makes every clade a contiguous run of leaves (Exercise 3). Recording a node each time the walk enters or returns to it gives the **Euler tour** ($2n - 1$ entries); with depths, the lowest common ancestor of two nodes is the shallowest entry between their first occurrences, a [[Range Minimum Query]].

**Succinct shapes.** An ordered tree with $n$ nodes is a word of $2n$ balanced parentheses (`(` on entering a node, `)` on leaving). Removing the root's outer pair gives a balanced word of length $2(n-1)$, bijectively, so there are $C_{n-1}$ ordered trees with $n$ nodes ([[Catalan Number]]). As $\log_2 C_m = 2m - O(\log m)$, about $2n$ bits are necessary and sufficient, against 64 bits per pointer in a linked layout: the starting point of [[Succinct Data Structure|succinct trees]], which navigate the bit string with rank and select. A binary tree needs $2n + 1$ bits, one per node and one per empty subtree (Exercise 4), and a full binary tree only $2n - 1$ (one bit per node: internal or leaf).

## Mathematical representation

- A rooted tree: a set $V$, $|V| = n$, a root $r$, and $\mathrm{parent}: V \setminus \{r\} \to V$ whose iteration from any node reaches $r$. Children $\mathrm{ch}(v) = \mathrm{parent}^{-1}(v)$, with $\sum_v |\mathrm{ch}(v)| = n - 1$.
- Traversals are words over $V$. For $v$ with ordered children $c_1, \dots, c_k$, and for binary trees with subtrees $L(v)$, $R(v)$ and $\mathrm{in}(\varnothing) = \varepsilon$ (empty word):
$$\mathrm{pre}(v) = v\,\mathrm{pre}(c_1) \cdots \mathrm{pre}(c_k), \quad \mathrm{post}(v) = \mathrm{post}(c_1) \cdots \mathrm{post}(c_k)\,v, \quad \mathrm{in}(v) = \mathrm{in}(L(v))\,v\,\mathrm{in}(R(v)).$$
  > [!tip] In plain words
  > Three ways to write down the same tree: each node before its children (pre), after them (post), or between its left and right parts (in). For a root A with left child B and right child C, they give ABC, BCA and BAC.
- **Cost $\Theta(n)$.** By induction, each word lists every node of $T_v$ once (the children's subtrees partition $T_v \setminus \{v\}$). An iterative traversal pushes and pops each node $O(1)$ times and spends $O(1 + |\mathrm{ch}(v)|)$ at $v$: $O(n + (n-1)) = O(n)$ in total, and $\Omega(n)$ since every node is output.
- **Recurrences.** Post-order: $s(v) = 1 + \sum_{c} s(c)$; $h(v) = 0$ for a leaf, else $1 + \max_c h(c)$. Pre-order: $d(r) = 0$, $d(v) = d(\mathrm{parent}(v)) + 1$.
- **Rebuilding from pre-order and in-order** (distinct keys), by strong induction on $n$. The first pre-order key is the root $v$. Since $\mathrm{in} = \mathrm{in}(L)\,v\,\mathrm{in}(R)$, the position $m$ of $v$ in the in-order gives $|L| = m - 1$ and the keys of each side; since $\mathrm{pre} = v\,\mathrm{pre}(L)\,\mathrm{pre}(R)$, the next $m - 1$ keys are $\mathrm{pre}(L)$. By induction $L$ and $R$ are determined.
- **Ancestor criterion.** $\mathrm{pre}(u)$ is a contiguous block of $\mathrm{pre}(r)$ starting at rank $\mathrm{tin}(u)$, of length $s(u)$, holding exactly the nodes of $T_u$; hence $v \in T_u \iff \mathrm{tin}(v) \in [\mathrm{tin}(u), \mathrm{tin}(u) + s(u) - 1]$.
- **Counts.** Binary-tree shapes with $n$ nodes: $C_n = \frac{1}{n+1}\binom{2n}{n}$, from $B_n = \sum_{k} B_k B_{n-1-k}$; ordered trees with $n$ nodes: $C_{n-1}$.

## Computational representation

Child lists from a parent array, pre- and post-order without recursion (level-order is the [[Queue]] loop of [[Graph Traversal]]), a recursion-free bottom-up pass, and the interval test. Standard library only.

```python
from dataclasses import dataclass, field


@dataclass(eq=False)
class Node:
    label: str
    children: list["Node"] = field(default_factory=list)


def from_parent_array(labels: list[str], parent: list[int]) -> Node:
    """Child lists from a parent array (parent[i] = -1 for the root), O(n)."""
    nodes = [Node(lab) for lab in labels]
    for i, p in enumerate(parent):
        if p == -1:
            root = nodes[i]
        else:
            nodes[p].children.append(nodes[i])
    return root


def preorder(root: Node):
    stack = [root]
    while stack:
        v = stack.pop()
        yield v
        stack.extend(reversed(v.children))        # leftmost child on top


def postorder(root: Node):
    stack = [(root, False)]
    while stack:
        v, children_done = stack.pop()
        if children_done:
            yield v
        else:
            stack.append((v, True))
            stack.extend((c, False) for c in reversed(v.children))


def sizes_and_heights(parent: list[int]) -> tuple[list[int], list[int]]:
    """Bottom-up pass on a parent array without recursion: reverse BFS order."""
    children = [[] for _ in parent]
    for v, p in enumerate(parent):
        if p != -1:
            children[p].append(v)
    order = [parent.index(-1)]
    for v in order:                               # BFS: the list grows while we read it
        order.extend(children[v])
    size, height = [1] * len(parent), [0] * len(parent)
    for v in reversed(order):                     # every child before its parent
        if (p := parent[v]) != -1:
            size[p] += size[v]
            height[p] = max(height[p], height[v] + 1)
    return size, height


# Invented phylogeny-like tree ((A,B)x,(C,(D,E)y)z)R as a parent array
labels = ["R", "x", "z", "A", "B", "C", "y", "D", "E"]
parent = [-1, 0, 0, 1, 1, 2, 2, 6, 6]
root = from_parent_array(labels, parent)
for name, walk in [("pre", preorder), ("post", postorder)]:
    print(name, " ".join(v.label for v in walk(root)))
size, height = sizes_and_heights(parent)
print(dict(zip(labels, size)), dict(zip(labels, height)))
tin = {v.label: i for i, v in enumerate(preorder(root))}          # pre-order ranks
tout = {lab: tin[lab] + s - 1 for lab, s in zip(labels, size)}    # last rank in subtree
is_ancestor = lambda u, v: tin[u] <= tin[v] <= tout[u]
print(tin["z"], tout["z"], is_ancestor("z", "D"), is_ancestor("x", "D"))

chain = [-1] + list(range(99_999))                # a caterpillar of 100,000 nodes
print(max(sizes_and_heights(chain)[1]))
deep = from_parent_array([str(i) for i in range(len(chain))], chain)
height_rec = lambda v: 1 + max((height_rec(c) for c in v.children), default=-1)
try:
    height_rec(deep)
except RecursionError as e:
    print("RecursionError:", e)
```

```text
pre R x A B z C y D E
post A B x C D E y z R
{'R': 9, 'x': 3, 'z': 5, 'A': 1, 'B': 1, 'C': 1, 'y': 3, 'D': 1, 'E': 1} {'R': 3, 'x': 1, 'z': 2, 'A': 0, 'B': 0, 'C': 0, 'y': 1, 'D': 0, 'E': 0}
4 8 True False
99999
RecursionError: maximum recursion depth exceeded
```

Binary trees as nested tuples `(left, key, right)`, serialized with null markers (continuing the block above):

```python
leaf = lambda k: (None, k, None)
T = ((leaf("A"), "x", leaf("B")), "R", (leaf("C"), "z", (leaf("D"), "y", leaf("E"))))


def serialize(t) -> str:
    """Pre-order with '#' for empty subtrees: n keys and n + 1 markers."""
    out, stack = [], [t]
    while stack:
        node = stack.pop()
        if node is None:
            out.append("#")
        else:
            out.append(node[1])
            stack.extend((node[2], node[0]))      # left subtree on top
    return " ".join(out)


def deserialize(text: str):
    tokens = iter(text.split())
    def build():                                  # recursion depth = tree height
        tok = next(tokens)
        return None if tok == "#" else (build(), tok, build())
    return build()


inorder = lambda t: [] if t is None else inorder(t[0]) + [t[1]] + inorder(t[2])
shape_code = lambda t: "0" if t is None else "1" + shape_code(t[0]) + shape_code(t[2])

s = serialize(T)
print(s)
print(deserialize(s) == T, " ".join(inorder(T)), shape_code(T))
```

```text
R x A # # B # # z C # # y D # # E # #
True A x B R C z D y E 1110010011001100100
```

## Worked example

> [!example] Sizes, heights and an ancestor test on the running example
> Breadth-first order: R x z A B C y D E. The bottom-up pass reads it backwards (E D y C B A z x R), adding each node's size to its parent's and updating the parent's height:
> 1. E, D: $s(y) = 3$, $h(y) = 1$. Then y: $s(z) = 4$, $h(z) = 2$; then C: $s(z) = 5$.
> 2. B, A: $s(x) = 3$, $h(x) = 1$.
> 3. z: $s(R) = 6$, $h(R) = 3$; then x: $s(R) = 9$, as printed.
> 4. Pre-order ranks: R 0, x 1, A 2, B 3, z 4, C 5, y 6, D 7, E 8, so $\mathrm{tin}(z) = 4$ and $\mathrm{tout}(z) = 4 + 5 - 1 = 8$. D has rank $7 \in [4, 8]$: z is an ancestor of D. The interval of x, $[1, 3]$, excludes 7.
> 5. Serialization: 9 keys and 10 markers; the shape code has $2 \cdot 9 + 1 = 19$ bits.

## Common misconceptions

> [!warning] "Recursive traversal is the natural way, so it is safe"
> Recursion depth equals the height, up to $n - 1$. The 100,000-node caterpillar above raises `RecursionError` recursively and is processed without trouble iteratively; `sys.setrecursionlimit` only moves the wall ([[Recursion]]).

> [!warning] "One traversal is enough to store a tree"
> Root A with left child B and root A with right child B share their pre-order (A B) and their post-order (B A). Without null markers, one traversal, and even the pair (pre-order, post-order), loses the shape (Exercise 2).

> [!warning] "Two different Newick strings are two different trees"
> Child order is arbitrary: `(A,(B,C));` and `((C,B),A);` are the same rooted tree.[^phylip] Compare canonical forms (children sorted by a key) or sets of clades and splits ([[Tree (Graph Theory)#Splits]]).

> [!warning] "An annotation hierarchy is a tree"
> GFF3 allows several `Parent` values,[^gff3] so a shared exon has two parents. A single parent pointer drops a transcript; walking children from each gene visits the exon twice. Model it as a [[Directed Acyclic Graph]].

## Exercises

> [!question] Exercise 1 (L2)
> For the invented tree `((A,(B,C)u)v,D)w;` give the pre-, post-, level- and in-order (every internal node has a left and a right child) and the height of each internal node. Then say which order computes each of: (a) the depth of every node, (b) the number of leaves under every node, (c) an indented text outline.

> [!success]- Solution
> w has children v and D; v has A and u; u has B and C. Pre-order: w v A u B C D. Post-order: A B C u v D w (the order in which a Newick writer closes parentheses). Level-order: w v D A u B C. In-order: $\mathrm{in}(v)\,w\,D$ with $\mathrm{in}(v) = A\,v\,B\,u\,C$, so A v B u C w D. Heights: $h(u) = 1$, $h(v) = 2$, $h(w) = 3$. (a) Depth depends on the parent: pre-order or level-order. (b) Leaf counts depend on the children: post-order. (c) An outline prints a node before its descendants: pre-order, indenting by depth.

> [!question] Exercise 2 (L2)
> Show that the pre-order and post-order together do not determine a binary tree. Then prove that they do determine a **full** binary tree (every internal node has two children), such as a rooted bifurcating phylogeny.

> [!success]- Solution
> Root A with left child B and root A with right child B both give pre-order A B and post-order B A. For a full binary tree, induct on $n$: a single node is a leaf. Otherwise the first pre-order key is the root and the second, $\ell$, is the root of the left subtree, which exists. The post-order writes the left subtree first and ends it with $\ell$, so the post-order prefix up to $\ell$ is $\mathrm{post}(L)$ and gives $|L|$; the $|L|$ pre-order keys after the root are $\mathrm{pre}(L)$, the rest belongs to $R$. Recurse on both sides. With one-child nodes the argument breaks exactly because the second pre-order key may be the root of a *right* subtree.

> [!question] Exercise 3 (L3, Python)
> Using `preorder`, `tin` and `tout` from the code above, list the leaves below each internal node of the running example (its clades) by slicing the pre-order. Compare the cost with merging the children's leaf sets bottom-up.

> [!success]- Solution
> ```python
> def clades(root):
>     """Leaves below every internal node, as slices of the pre-order: O(n) plus output."""
>     order = list(preorder(root))
>     return {v.label: [u.label for u in order[tin[v.label]:tout[v.label] + 1] if not u.children]
>             for v in order if v.children}
>
> print(clades(root))
> ```
> Output: `{'R': ['A', 'B', 'C', 'D', 'E'], 'x': ['A', 'B'], 'z': ['C', 'D', 'E'], 'y': ['D', 'E']}`. Each clade is a slice of one array, so it can be stored as the pair $(\mathrm{tin}, \mathrm{tout})$ in $O(1)$ space. Copying child sets upwards costs $\sum_v s(v) = \sum_v (d(v) + 1)$, which is $\Theta(n^2)$ on a caterpillar. Clades are what [[Consensus Tree|consensus trees]] and [[Robinson-Foulds Distance|tree distances]] compare.

> [!question] Exercise 4 (L3, Python)
> (a) Implement `from_pre_in(pre, ino)` and check that it rebuilds `T`. (b) Enumerate all binary-tree shapes with up to 7 nodes, check the counts against Catalan numbers, and check that `shape_code` is injective on the 7-node shapes while writing only "(" children ")" (forgetting left and right) is not.

> [!success]- Solution
> ```python
> from math import comb
>
> def from_pre_in(pre: list, ino: list):
>     """Rebuild a binary tree with distinct keys from its pre-order and in-order."""
>     pos, it = {k: i for i, k in enumerate(ino)}, iter(pre)
>     def build(lo, hi):                            # the subtree holding ino[lo:hi]
>         if lo == hi:
>             return None
>         key = next(it)
>         left = build(lo, pos[key])
>         return (left, key, build(pos[key] + 1, hi))
>     return build(0, len(ino))
>
> pre = serialize(T).replace("#", "").split()
> print(from_pre_in(pre, inorder(T)) == T)
> shapes = lambda n: [None] if n == 0 else [(l, "o", r) for k in range(n)
>                                           for l in shapes(k) for r in shapes(n - 1 - k)]
> print([len(shapes(n)) for n in range(1, 8)], [comb(2 * n, n) // (n + 1) for n in range(1, 8)])
> naive = lambda t: "" if t is None else "(" + naive(t[0]) + naive(t[2]) + ")"
> print(len({shape_code(t) for t in shapes(7)}), len({naive(t) for t in shapes(7)}))
> ```
> Output: `True`, then `[1, 2, 5, 14, 42, 132, 429] [1, 2, 5, 14, 42, 132, 429]`, then `429 51`. The rebuild follows the proof above and runs in $O(n)$ thanks to the position dictionary. The 0/1 code is decodable left to right (a 1 opens a node whose two subtrees follow), hence injective. The naive parentheses describe an *ordered* tree and cannot tell a lone left child from a lone right child, so 429 binary shapes collapse onto 51 strings.

## Mastery checklist

- [ ] 1 Recognized: I can name the representations (child lists, parent array, left-child right-sibling, binary nodes, implicit array) and the four traversal orders.
- [ ] 2 Understood: I can say which traversal a computation needs (post-order for values from the children, pre-order for values from the parent) and why one traversal does not determine a tree.
- [ ] 3 Practiced: I can implement every traversal without recursion, convert a parent array to child lists, and serialize and rebuild a binary tree.
- [ ] 4 Applied: in [[08-phylogenetic-engine]], I load a real Newick tree with thousands of leaves, compute clade sizes and depths without recursion, and compare two trees by their clades.
- [ ] 5 Explained: I can prove the $\Theta(n)$ bound, the pre-order plus in-order reconstruction and the interval test for ancestors, and explain the $2n$-bit lower bound behind succinct trees.

## References

[^clrs10]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 10 "Elementary Data Structures": representing rooted trees (binary trees with `p`, `left` and `right` attributes; the left-child, right-sibling representation in $O(n)$ space).
[^6006-l6]: [[MIT 6.006 - Introduction to Algorithms]], Spring 2020, lecture 6 "Binary Trees, Part 1": terminology, traversal order, navigation and dynamic operations in $O(h)$, for sets and sequences.
[^fels81]: [[Felsenstein 1981 - Evolutionary Trees from DNA Sequences]], *J Mol Evol* 17:368-376: the likelihood of a tree computed recursively from the tips to the root.
[^gff3]: [[Sequence Ontology GFF3 Specification]]: the `Parent` attribute, multi-level feature hierarchies, and features that belong to several parents.
[^phylip]: [[PHYLIP]], "The Newick tree format" (J. Felsenstein): non-uniqueness of a tree's Newick representation (order of descendants).
