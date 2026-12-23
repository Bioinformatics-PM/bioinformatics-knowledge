---
aliases:
  - Self-Balancing Binary Search Tree
  - AVL Tree
  - Red-Black Tree
  - Order-Statistic Tree
  - Augmented Search Tree
  - Arbre binaire de recherche équilibré
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Binary Search Tree]]"
  - "[[Tree (Data Structure)]]"
  - "[[Recursion]]"
  - "[[Big O Notation]]"
  - "[[Mathematical Induction]]"
related:
  - "[[Interval Tree]]"
  - "[[B-Tree]]"
  - "[[Heap]]"
  - "[[Amortized Analysis]]"
  - "[[Randomized Algorithm]]"
  - "[[Genomic Interval Arithmetic]]"
projects: []
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[MIT 6.006 - Introduction to Algorithms]]"
  - "[[Adelson-Velsky 1962 - An Algorithm for the Organization of Information]]"
  - "[[Python Documentation]]"
---

# Balanced Binary Search Tree

> [!abstract]
> A balanced binary search tree adds an invariant (AVL heights or red-black colors) that every update restores with a few constant-time rotations, so the height stays $O(\log n)$ whatever the insertion order; storing subtree data in each node (sizes, maxima) then answers rank, median and overlap queries in $O(\log n)$ too.

## Definition

A **balanced** (self-balancing) binary search tree is a [[Binary Search Tree]] together with a structural invariant that forces height $O(\log n)$ and that insertion and deletion restore in $O(\log n)$ time by **rotations**, local restructurings that preserve the in-order. Two classic invariants:

- **AVL trees** (Adel'son-Vel'skii and Landis, 1962): at every node, the heights of the two subtrees differ by at most one.[^avl][^6006-l7]
- **Red-black trees**: every node is red or black, the root and the empty leaves (NIL) are black, a red node has black children, and every path from a node down to a NIL contains the same number of black nodes. A red-black tree with $n$ internal nodes has height at most $2 \lg(n + 1)$.[^clrs-rb]

**Augmentation** stores in each node a field computed from its children, such as the subtree size: CLRS's theorem states that any field computable from a node and its two children can be maintained by insertion and deletion in a red-black tree without changing their $O(\lg n)$ cost.[^clrs17] MIT 6.006 augments AVL trees the same way, with heights and subtree sizes.[^6006-l7]

## Why it matters

- **Sorted input is the normal input.** Coordinate-sorted BED, VCF and BAM files turn an unbalanced BST into a path ([[Binary Search Tree]]); a balanced tree keeps 100,000 sorted insertions at height 16 (code below).
- **Order statistics on a changing set.** With subtree sizes, "how many variants lie before position $p$" (rank), "how many in $[a, b]$" (two ranks) and "the median coverage value seen so far" (select) cost $O(\log n)$ each, while values are inserted and deleted.[^clrs17]
- **Overlap queries.** Augmenting each node of a tree keyed on interval starts with the maximum end point in its subtree gives an [[Interval Tree]], the structure a genome browser uses for its annotation tracks ([[09-genome-browser]]).[^clrs17]
- **No balanced tree in Python's standard library.** The library offers sorted lists maintained with `bisect`,[^py-bisect] with $O(n)$ insertion; a dynamic ordered set with millions of updates needs a balanced tree (or a [[B-Tree]]-like structure from a third-party package).

## Core (L2)

### Rotations

![[bst-rotation-in-order.svg]]

A right rotation at $y$ (with left child $x$) makes $x$ the root of the subtree and $y$ its right child; the middle subtree $B$ changes parent. The in-order $A\,x\,B\,y\,C$ is unchanged, so the BST property survives, and only $x$ and $y$ need their stored fields recomputed, lower node first: $O(1)$. A left rotation is the inverse.

### AVL trees

Store $h(x)$ in every node (empty tree: $-1$). The **balance factor** $h(\mathrm{left}) - h(\mathrm{right})$ must lie in $\{-1, 0, 1\}$. After an insertion or deletion, walk back up the modified path, recompute heights, and repair the first node whose balance factor reaches $\pm 2$:

| Case at node $z$ | Taller child of $z$ is... | Repair |
|---|---|---|
| left-left | left, and its left subtree is at least as tall | `rotate_right(z)` |
| left-right | left, and its right subtree is taller | `rotate_left(z.left)`, then `rotate_right(z)` |
| right-right | right, and its right subtree is at least as tall | `rotate_left(z)` |
| right-left | right, and its left subtree is taller | `rotate_right(z.right)`, then `rotate_left(z)` |

After an **insertion**, the repaired subtree regains the height it had before the insertion, so no ancestor changes: one single or double rotation suffices. After a **deletion**, the repaired subtree may be one level shorter, and imbalance can propagate up to the root: up to one rotation per level, still $O(\log n)$. The height of an AVL tree is below $1.44 \log_2(n + 1)$ (proof below), so search, insertion and deletion are $O(\log n)$ in the worst case.[^6006-l7][^avl]

### Red-black trees

The black-height $\mathrm{bh}(x)$ is the number of black nodes on any path from $x$ (excluded) down to a NIL, well defined by the last rule. Red nodes cannot be consecutive, so at least half the nodes on any root-to-leaf path are black, $\mathrm{bh}(\mathrm{root}) \ge h/2$, which yields $h \le 2 \lg(n+1)$ (Exercise 6).[^clrs-rb] Insertion colors the new node red and repairs violations by recoloring up the tree and at most two rotations; deletion uses at most three rotations.[^clrs-rb]

| | AVL | Red-black |
|---|---|---|
| Invariant | subtree heights differ by $\le 1$ | color rules, equal black-heights |
| Height bound | $< 1.44 \log_2(n+1)$ | $\le 2 \log_2(n+1)$ |
| Rotations per insertion | $\le 2$ (one single or double) | $\le 2$[^clrs-rb] |
| Rotations per deletion | $O(\log n)$ | $\le 3$[^clrs-rb] |
| Stored per node | height (or balance factor) | one color bit |

AVL trees are shallower, which favors lookups; red-black trees restructure less on deletion. Both give $O(\log n)$ worst-case operations.

### Augmentation

A field $f$ can be maintained when $f(x)$ depends only on $x$ and on $f$ at its two children: an update changes $f$ along one root-to-leaf path ($O(\log n)$ nodes, $O(1)$ each), and a rotation changes it at the two rotated nodes only.[^clrs17]

| Field | Recurrence | Queries it enables |
|---|---|---|
| size $s(x)$ | $1 + s(\ell) + s(r)$ | `select(i)` (i-th smallest), `rank(k)` (number of keys $< k$), counts in a window[^clrs17] |
| height $h(x)$ | $1 + \max(h(\ell), h(r))$ | the AVL balance test itself[^6006-l7] |
| sum of values | $v(x) + \Sigma(\ell) + \Sigma(r)$ | total coverage or score over a key range |
| maximum end point | $\max(\mathit{end}(x), m(\ell), m(r))$ | interval overlap queries ([[Interval Tree]])[^clrs17] |

`select` descends comparing $i$ with $s(\mathrm{left})$; `rank` adds $s(\mathrm{left}) + 1$ each time it goes right. Both follow one path: $O(\log n)$.

## Advanced (L3)

**Sequence trees.** Ordering nodes by **position** instead of key, and storing sizes, gives a sequence with `get_at(i)`, `insert_at(i, x)` and `delete_at(i)` in $O(\log n)$, the sequence AVL tree of MIT 6.006.[^6006-l7] A Python `list` inserts in the middle in $O(n)$ ([[Array]]); a simulator applying $m$ random indels to a sequence of length $n$ pays $O(mn)$ with a list and $O(m \log n)$ with a sequence tree.

**Red-black trees are 2-3-4 trees.** Merge every red node into its black parent: each black node with its 0, 1 or 2 red children becomes one node with 1 to 3 keys, every leaf of the resulting tree lies at depth $\mathrm{bh}(\mathrm{root})$, and color flips and rotations become node splits. Red-black trees were introduced as "symmetric binary B-trees" by Bayer, and the red/black convention comes from Guibas and Sedgewick.[^clrs-rb] Widening nodes further gives the [[B-Tree]], which fits a node to a disk or cache block.

**Other routes to $O(\log n)$.** Randomization makes the expected shape that of a random BST whatever the input (treaps, skip lists: [[Randomized Algorithm]]); self-adjusting trees trade the worst case per operation for an amortized bound ([[Amortized Analysis]]); for a static set, a sorted array with binary search remains the simplest and most compact choice.

## Mathematical representation

- **AVL height.** Let $N(h)$ be the fewest nodes of an AVL tree of height $h$. A minimal tree has a root, one subtree of height $h - 1$ and, by the balance condition, one of height $h - 2$, each minimal:
$$N(0) = 1, \quad N(1) = 2, \quad N(h) = N(h-1) + N(h-2) + 1.$$
With $F_k$ the Fibonacci numbers ($F_1 = F_2 = 1$), $N(h) + 1$ satisfies the Fibonacci recurrence, so $N(h) = F_{h+3} - 1$. Using $F_k \ge \varphi^{k-2}$ with $\varphi = (1 + \sqrt 5)/2$: $n \ge N(h) \ge \varphi^{h+1} - 1$, hence
$$h \le \log_\varphi(n + 1) - 1 \approx 1.4404 \log_2(n + 1) - 1.$$
  > [!tip] In plain words
  > The sparsest tree of height $h$ is a root on top of two sparsest trees, one shorter by 1 and the other by 2. After 1 and 2 nodes come 4, 7, 12, 20: a tall tree cannot have few nodes.
  >
  > The height follows the number of times the node count can be halved, with at most about 44 % extra. For a million nodes, the most compact binary tree has height 19, and an AVL tree at most 27.
- **Rotation correctness.** Before a right rotation at $y$: $\mathrm{in} = \mathrm{in}(A)\,x\,\mathrm{in}(B)\,y\,\mathrm{in}(C)$; after: $\mathrm{in}(A)\,x\,(\mathrm{in}(B)\,y\,\mathrm{in}(C))$, the same word. A binary tree with a sorted in-order is a BST ([[Binary Search Tree#Mathematical representation]]).
- **Augmentation theorem (sketch).** If $f(x) = g(\mathit{key}(x), f(\ell), f(r))$, inserting or deleting a node changes the subtrees, hence $f$, only of its ancestors, recomputed bottom-up in $O(1)$ each along a path of length $O(\log n)$; a rotation changes the subtrees of exactly two nodes. Counterexample: the depth of a node depends on its ancestors, and one rotation changes the depth of every node in $A$ and $C$ ($\Theta(n)$ nodes).
- **Rank.** $\mathrm{rank}(k) = |\{y : \mathit{key}(y) < k\}| = \sum (s(\ell(x)) + 1)$ over the nodes $x$ of the search path of $k$ at which the search goes right.

## Computational representation

A recursive AVL tree (recursion depth $= h = O(\log n)$, safe) with height and size augmentation, rank and select, and an invariant checker run after random updates.

```python
import math
import random


class Node:
    __slots__ = ("key", "left", "right", "height", "size")

    def __init__(self, key):
        self.key, self.left, self.right, self.height, self.size = key, None, None, 0, 1


def h(t): return t.height if t else -1
def sz(t): return t.size if t else 0


def update(t):                                    # augmentation: O(1) from the children
    t.height = 1 + max(h(t.left), h(t.right))
    t.size = 1 + sz(t.left) + sz(t.right)


def rotate_right(y):                              # y.left = x becomes the subtree root
    x = y.left
    y.left, x.right = x.right, y
    update(y)
    update(x)
    return x


def rotate_left(x):
    y = x.right
    x.right, y.left = y.left, x
    update(x)
    update(y)
    return y


def rebalance(t):
    update(t)
    if h(t.left) - h(t.right) == 2:               # left-heavy
        if h(t.left.left) < h(t.left.right):      # left-right case: double rotation
            t.left = rotate_left(t.left)
        return rotate_right(t)
    if h(t.right) - h(t.left) == 2:               # right-heavy (mirror image)
        if h(t.right.right) < h(t.right.left):
            t.right = rotate_right(t.right)
        return rotate_left(t)
    return t


def insert(t, key):
    if t is None:
        return Node(key)
    if key < t.key:
        t.left = insert(t.left, key)
    elif key > t.key:
        t.right = insert(t.right, key)
    return rebalance(t)                           # recursion depth = height = O(log n)


def delete(t, key):
    if t is None:
        raise KeyError(key)
    if key < t.key:
        t.left = delete(t.left, key)
    elif key > t.key:
        t.right = delete(t.right, key)
    else:
        if t.left is None or t.right is None:
            return t.left or t.right
        s = t.right
        while s.left is not None:                 # successor
            s = s.left
        t.key = s.key
        t.right = delete(t.right, s.key)
    return rebalance(t)


def select(t, i):
    """The i-th smallest key (0-based), O(log n) thanks to subtree sizes."""
    while t is not None:
        if i < sz(t.left):
            t = t.left
        elif i == sz(t.left):
            return t.key
        else:
            i -= sz(t.left) + 1
            t = t.right
    raise IndexError(i)


def rank(t, key):
    """Number of keys < key, O(log n)."""
    r = 0
    while t is not None:
        if key <= t.key:
            t = t.left
        else:
            r += sz(t.left) + 1
            t = t.right
    return r


def check(t, lo=-math.inf, hi=math.inf):
    """Verify BST order, AVL balance and stored heights and sizes; return the height."""
    if t is None:
        return -1
    assert lo < t.key < hi
    hl, hr = check(t.left, lo, t.key), check(t.right, t.key, hi)
    assert abs(hl - hr) <= 1 and t.height == 1 + max(hl, hr)
    assert t.size == 1 + sz(t.left) + sz(t.right)
    return t.height


def shape(t):
    return "." if t is None else (str(t.key) if t.height == 0 else
                                  f"{t.key}({shape(t.left)},{shape(t.right)})")


# Invented positions: the right-right case, then the right-left (double) case
t = None
for k in [100, 200, 300]:
    t = insert(t, k)
print(shape(t))
for k in [250, 270]:
    t = insert(t, k)
print(shape(t))

# Sorted insertion of 100,000 keys: the unbalanced BST would have height 99,999
n = 100_000
t = None
for k in range(n):
    t = insert(t, k)
print(check(t), select(t, n // 2), rank(t, 12_345))

# Random inserts and deletes, invariants checked against a sorted list
rng, ref, t = random.Random(3), [], None
for _ in range(20_000):
    if ref and rng.random() < 0.4:
        k = ref.pop(rng.randrange(len(ref)))
        t = delete(t, k)
    else:
        k = rng.randrange(10**7)
        if k not in ref:
            t = insert(t, k)
            ref.append(k)
ref.sort()
check(t)
print(sz(t), all(select(t, i) == ref[i] for i in range(0, len(ref), 97)), rank(t, ref[1000]))
```

```text
200(100,300)
200(100,270(250,300))
16 50000 12345
3883 True 1000
```

The sorted insertion of 100,000 keys ends at height 16, the minimum possible being $\lceil \log_2 100{,}001 \rceil - 1 = 16$; `check` re-verifies order, balance, heights and sizes of every node.

## Worked example

> [!example] Two rebalancing cases on invented positions
> 1. Insert 100, 200, 300. After 300, node 100 has a right subtree of height 1 and an empty left subtree (height $-1$): balance $-2$, and its right child leans right: **right-right** case, `rotate_left(100)` gives `200(100,300)`.
> 2. Insert 250 (left child of 300), then 270 (right child of 250). Walking up: 250 has balance $-1$; 300 has left height 1 and right height $-1$: balance $+2$, and its left child 250 leans **right**: **left-right** case at 300.
> 3. `rotate_left(250)` makes 270 the left child of 300 with 250 as its left child; `rotate_right(300)` makes 270 the root of the subtree: `270(250,300)`. Heights are recomputed bottom-up: 250 and 300 become leaves (height 0), 270 has height 1, the root 200 has height 2, as before the insertion of 270 below 250: no ancestor needed repair.
> 4. **Rank and select** on the final tree `200(100,270(250,300))` (sizes: 200 → 5, 270 → 3): `rank(260)` goes right at 200 (count $1 + 1 = 2$), left at 270, right at 250 (count $2 + 0 + 1 = 3$): 3 keys are below 260. `select(3)`: at 200, $3 > s(\mathrm{left}) = 1$, go right with $i = 1$; at 270, $i = 1 = s(\mathrm{left})$: answer 270.

## Common misconceptions

> [!warning] "Balanced means complete, with all leaves at the same depth"
> The AVL condition is local. A minimal AVL tree of height $h$ (a Fibonacci tree) has leaves at depths ranging from about $h/2$ to $h$, yet its height is within a factor 1.44 of the optimum. Balance is a bound on the height, not a shape.

> [!warning] "Rotations reorder keys"
> A rotation changes parent-child links but not the in-order (figure above), so the tree still lists the same keys in the same order; that is why it can be applied freely to fix heights.

> [!warning] "Any per-node quantity can be augmented"
> Only quantities computed from the node and its children. The depth of a node, or its rank stored as a number, changes for $\Theta(n)$ nodes after one rotation or one insertion. Store sizes and compute ranks on the way down instead.

> [!warning] "A red-black tree has height at most $\log_2 n$"
> The guarantee is $2 \log_2(n + 1)$:[^clrs-rb] a path may alternate black and red nodes while a neighbouring one is all black. Red-black trees are allowed to be up to twice as deep as perfect trees; AVL trees up to about 1.44 times.

## Exercises

> [!question] Exercise 1 (L2)
> Insert 1, 2, 3, 4, 5, 6, 7 in this order into an empty AVL tree. Name each rebalancing case and give the final tree.

> [!success]- Solution
> After 3: right-right at 1, `rotate_left(1)`: 2 (1, 3). After 4: no repair (4 hangs right of 3). After 5: node 3 has balance $-2$, right-right, `rotate_left(3)`: 2 (1, 4 (3, 5)). After 6: the root 2 has left height 0 and right height 2, right-right, `rotate_left(2)`: 4 (2 (1, 3), 5 (·, 6)). After 7: right-right at 5, `rotate_left(5)`: 4 (2 (1, 3), 6 (5, 7)), a perfect tree of height 2. Four single rotations, while a plain BST would have built a path of height 6.

> [!question] Exercise 2 (L2)
> Show that after an AVL insertion, the rebalanced subtree has the same height as before the insertion, so at most one (single or double) rotation is needed.

> [!success]- Solution
> Let $z$ be the lowest node with balance $\pm 2$, say $+2$, of height $H + 2$ after the insertion, so $H + 1$ before. Its left child $y$ has height $H + 1$ and the right subtree of $z$ height $H - 1$. Left-left case: $y$'s left subtree has height $H$ and its right subtree $H - 1$ (it cannot be $H$: then $y$ would have had height $H + 1$ before, and $z$ would already have been unbalanced). After `rotate_right(z)`, $z$ has subtrees of heights $H - 1$ and $H - 1$ (height $H$), and $y$ has $H$ and $H$: height $H + 1$, the height before insertion. The left-right case is checked the same way with the three subtrees of $y$'s right child. Since the subtree height is restored, no ancestor's height or balance changes.

> [!question] Exercise 3 (L2, Python)
> Compute $N(h)$ for $h = 0, \dots, 7$ and the largest possible height of an AVL tree with $10^3$ and $10^6$ nodes; compare with the bound $\log_\varphi(n + 1) - 1$ and with $\lfloor \log_2 n \rfloor$.

> [!success]- Solution
> ```python
> import math
>
> N = [1, 2]
> while len(N) < 40:
>     N.append(N[-1] + N[-2] + 1)                   # fewest nodes of an AVL tree of height h
> print(N[:8])
> max_height = lambda n: max(hh for hh, m in enumerate(N) if m <= n)
> phi = (1 + 5 ** 0.5) / 2
> for n in (1000, 10**6):
>     print(n, max_height(n), round(math.log(n + 1, phi) - 1, 1), math.floor(math.log2(n)))
> ```
> Output: `[1, 2, 4, 7, 12, 20, 33, 54]`, then `1000 13 13.4 9` and `1000000 27 27.7 19`. $N(h) + 1 = 2, 3, 5, 8, 13, \dots$ are Fibonacci numbers. Even the worst AVL tree on a million keys answers a search in at most 28 comparisons, against up to $10^6$ for an unbalanced BST.

> [!question] Exercise 4 (L3, Python)
> With the AVL code above, store the invented variant positions 1200, 1550, 2010, 2400, 2405, 3100, 3990, 4500, 5200, 6100. Count the variants in $[2000, 4000]$ with two `rank` calls and find the lower median with `select`; then delete 2405, insert 7000 and repeat.

> [!success]- Solution
> ```python
> positions = [1200, 1550, 2010, 2400, 2405, 3100, 3990, 4500, 5200, 6100]   # invented
> t = None
> for p in positions:
>     t = insert(t, p)
> count_in = lambda t, a, b: rank(t, b + 1) - rank(t, a)                       # integer keys
> print(count_in(t, 2000, 4000), select(t, (sz(t) - 1) // 2))
> t = delete(t, 2405)
> t = insert(t, 7000)
> print(count_in(t, 2000, 4000), select(t, (sz(t) - 1) // 2), check(t))
> ```
> Output: `5 2405`, then `4 3100 3`. The window holds 2010, 2400, 2405, 3100 and 3990; after the update, 4 remain and the lower median of the 10 positions moves to 3100. Each query is two root-to-leaf walks, $O(\log n)$, whatever the number of variants in the window; listing them would add $O(k)$.

> [!question] Exercise 5 (L3)
> Decide whether each field can be maintained under rotations in $O(1)$: (a) the minimum key of the subtree, (b) the sum of variant quality scores in the subtree, (c) the depth of the node, (d) the largest end point of the intervals stored in the subtree, keyed by start.

> [!success]- Solution
> (a) Yes: $\min(x) = \min(\ell)$ if a left child exists, else $\mathit{key}(x)$. (b) Yes: a sum of the node's value and the children's sums. (c) No: a rotation at the root changes the depth of every node of the subtrees $A$ and $C$ of the figure, $\Theta(n)$ nodes. (d) Yes: $\max(\mathit{end}(x), m(\ell), m(r))$; this is the augmentation of the [[Interval Tree]], which lets an overlap query skip any subtree whose maximum end lies before the query start.[^clrs17]

> [!question] Exercise 6 (L3)
> Prove that a red-black tree with $n$ internal nodes has height $h \le 2 \log_2(n + 1)$.

> [!success]- Solution
> Claim: the subtree of any node $x$ contains at least $2^{\mathrm{bh}(x)} - 1$ internal nodes. By induction on the height of $x$: a NIL has $\mathrm{bh} = 0$ and $2^0 - 1 = 0$ internal nodes. Otherwise each child has black-height $\mathrm{bh}(x)$ (if red) or $\mathrm{bh}(x) - 1$ (if black), so $x$'s subtree has at least $2(2^{\mathrm{bh}(x) - 1} - 1) + 1 = 2^{\mathrm{bh}(x)} - 1$ internal nodes. Since a red node has black children, at least half the nodes of a longest root-to-NIL path, root excluded, are black: $\mathrm{bh}(\mathrm{root}) \ge h/2$. Hence $n \ge 2^{h/2} - 1$, i.e. $h \le 2 \log_2(n + 1)$.[^clrs-rb]

## Mastery checklist

- [ ] 1 Recognized: I can name AVL and red-black trees, state their invariants and their $O(\log n)$ guarantee.
- [ ] 2 Understood: I can explain rotations, the four AVL cases, why one rotation suffices after an insertion, and what augmentation requires.
- [ ] 3 Practiced: I can implement an AVL tree with size augmentation, rank and select, and verify its invariants on random updates.
- [ ] 4 Applied: I used an augmented balanced tree (or an interval tree) on real coordinate-sorted data, for window counts or overlap queries, and compared it with a sorted array and `bisect`.
- [ ] 5 Explained: I can prove the AVL and red-black height bounds, relate red-black trees to 2-3-4 trees and B-trees, and choose between AVL, red-black, B-tree and sorted array for a workload.

## References

[^avl]: [[Adelson-Velsky 1962 - An Algorithm for the Organization of Information]], *Doklady Akademii Nauk SSSR* 146(2):263-266 (English translation in *Soviet Mathematics Doklady* 3:1259-1263): the height-balanced search tree.
[^6006-l7]: [[MIT 6.006 - Introduction to Algorithms]], Spring 2020, lecture 7 "Binary Trees, Part 2: AVL": subtree augmentation (heights, sizes), sequence trees, rotations and rebalancing of height-balanced trees.
[^clrs-rb]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), chapter "Red-Black Trees": the red-black properties, the bound $2 \lg(n+1)$ on the height, insertion (at most two rotations) and deletion (at most three rotations), and chapter notes on the origins (Bayer's symmetric binary B-trees, Guibas and Sedgewick's red/black convention); chapter number not verified.
[^clrs17]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 17 "Augmenting Data Structures": order-statistic trees (select and rank with subtree sizes), the theorem on augmenting red-black trees, interval trees.
[^py-bisect]: [[Python Documentation]], Library Reference, `bisect` module: maintaining a list in sorted order by bisection.
