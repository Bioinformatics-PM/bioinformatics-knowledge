---
aliases:
  - BST
  - Ordered Map
  - Sorted Map
  - Arbre binaire de recherche
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Tree (Data Structure)]]"
  - "[[Binary Search]]"
  - "[[Abstract Data Type]]"
  - "[[Big O Notation]]"
  - "[[Mathematical Induction]]"
related:
  - "[[Balanced Binary Search Tree]]"
  - "[[Hash Table]]"
  - "[[Heap]]"
  - "[[Interval Tree]]"
  - "[[B-Tree]]"
  - "[[Sorting]]"
  - "[[Randomized Algorithm]]"
  - "[[Genomic Interval Arithmetic]]"
projects: []
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[MIT 6.006 - Introduction to Algorithms]]"
  - "[[Python Documentation]]"
---

# Binary Search Tree

> [!abstract]
> A binary search tree keeps keys in a binary tree so that everything left of a node is smaller and everything right of it is larger; search, insertion, deletion, predecessor, successor and range queries then follow one root-to-leaf path and cost $O(h)$, where $h$ is the height, which can be anything from $\log_2 n$ to $n - 1$.

## Definition

A **binary search tree** (BST) is a binary tree ([[Tree (Data Structure)]]) whose nodes hold keys from a totally ordered set, such that for every node $x$, the keys in the left subtree of $x$ are at most $x.\mathit{key}$ and the keys in its right subtree are at least $x.\mathit{key}$ (the **binary-search-tree property**). It supports the dynamic-set operations search, minimum, maximum, predecessor, successor, insert and delete in $O(h)$ time on a tree of height $h$.[^clrs-bst] MIT 6.006 presents the same idea as a binary tree whose traversal order (in-order) is the sorted order of the keys, implementing the Set interface with `find`, `find_prev`, `find_next`, `insert` and `delete` in $O(h)$.[^6006-l6] This note assumes distinct keys (a map from keys to values); duplicates are discussed under misconceptions.

## Why it matters

- **Order queries.** A [[Hash Table]] finds an exact key in expected $O(1)$ but does not support order operations such as "nearest key below $q$" efficiently.[^6006-l4] Genomic questions are often order questions on coordinates: the nearest variant upstream of a position (predecessor), all features in a window (range), the next breakpoint (successor).
- **Static or dynamic.** For a fixed set, a sorted array with [[Binary Search]] (`bisect`) answers the same queries in $O(\log n)$ with less memory,[^py-bisect] but inserting into a sorted array shifts $O(n)$ elements ([[Array]]). A BST pays pointers and objects to make updates cost $O(h)$, which matters when records arrive and leave, as in a sweep over intervals or a stream of variant calls.
- **The worst case is the common input.** Bioinformatics files are usually coordinate-sorted. Inserting positions in sorted order builds a path: 1,000 sorted keys give height 999 below, against 20 for a random order. This is why production code uses a [[Balanced Binary Search Tree]].
- **A base for augmented structures.** Order-statistic trees and the [[Interval Tree]] of a genome browser are BSTs with extra data per node.

## Core (L2)

### The invariant and the in-order

```mermaid
graph TD
  A5000[5000] --> A3000[3000]
  A5000 --> A8000[8000]
  A3000 --> A1000[1000]
  A3000 --> A4000[4000]
  A8000 --> A7000[7000]
  A8000 --> A9000[9000]
  A7000 --> A6000[6000]
  classDef path fill:#fde68a,stroke:#b45309,color:#1f2937
  class A5000,A8000,A7000,A6000 path
```

*Invented variant positions inserted in the order 5000, 3000, 8000, 1000, 4000, 7000, 9000, 6000. Highlighted: the path followed by `floor(6500)`, which returns 6000.*

The property constrains whole subtrees, not just children: 6000 may not sit anywhere in the left subtree of 5000. Its key consequence is that **the in-order traversal lists the keys in sorted order** (proof below), so every operation is a question about the sorted sequence answered by walking down one path.

### Operations

| Operation | How | Cost |
|---|---|---|
| `search(k)` | compare with $x$, go left if smaller, right if larger | $O(h)$ |
| `min`, `max` | follow left (right) links to the end | $O(h)$ |
| `floor(q)`, `ceiling(q)` | search for $q$, remembering the last key $\le q$ (resp. $\ge q$) met | $O(h)$ |
| `successor(x)` | the minimum of the right subtree if it exists, else the lowest ancestor whose left subtree contains $x$[^clrs-bst] | $O(h)$ |
| `insert(k)` | search for $k$; attach a new leaf where the search fell off | $O(h)$ |
| `delete(k)` | three cases, below | $O(h)$ |
| `range(a, b)` | in-order walk pruned to $[a, b]$ | $O(h + k)$ for $k$ results |
| full in-order | iterative, $O(h)$ stack | $\Theta(n)$ |

Predecessor and successor need either parent pointers (as in CLRS) or a top-down search from the root (as in `floor` below); both are $O(h)$.

### Deletion in three cases

Let $x$ be the node holding $k$.[^clrs-bst]

1. **No child:** remove $x$.
2. **One child:** replace $x$ by its child. The child's subtree already satisfied every bound inherited from the ancestors of $x$, so the property survives.
3. **Two children:** the successor $s$ of $x$ is the minimum of its right subtree, so $s$ has no left child. Put $s$'s key (and value) in $x$, then delete $s$ by case 1 or 2. The new key of $x$ is larger than all of the left subtree and smaller than the rest of the right subtree, so the property holds.

The code below copies the successor's key into $x$; CLRS instead moves the successor node itself into $x$'s place (`TRANSPLANT`), which keeps outside references to nodes valid.[^clrs-bst]

### The height decides everything

Every operation costs $O(h)$, and $h$ depends on the insertion order. A binary tree of height $h$ has at most $2^{h+1} - 1$ nodes, so $h \ge \lceil \log_2(n+1) \rceil - 1$; at the other extreme, sorted insertions give a path with $h = n - 1$. A BST built from a uniformly random insertion order has expected height $O(\log n)$,[^clrs-bst] and its average node depth is about $2 \ln n \approx 1.39 \log_2 n$ (derived in L3). Random order is an assumption about the input, and real data often violate it.

## Advanced (L3)

### Random BSTs are quicksort

Number the keys by rank $1, \dots, n$ and insert them in a uniformly random order. For ranks $i < j$, one of them becomes an ancestor of the other exactly when the first key inserted among ranks $i, i+1, \dots, j$ is $i$ or $j$: any key strictly between them inserted earlier would send them into different subtrees. That happens with probability $2/(j - i + 1)$. Summing over pairs, the expected total depth (sum of node depths) is

$$\mathbb{E}[D_n] = \sum_{1 \le i < j \le n} \frac{2}{j - i + 1} = 2(n+1)H_n - 4n, \qquad H_n = \sum_{m=1}^{n} \frac{1}{m},$$

so the average depth is $2(1 + 1/n)H_n - 4 \sim 2 \ln n$. Exercise 4 checks it by simulation. The same pairs are the comparisons made by quicksort when the first key inserted is the first pivot ([[Sorting]], [[Randomized Algorithm]]): building a BST is quicksort with the recursion tree kept. Shuffling a batch before insertion makes this analysis hold for any input; treaps achieve the same effect online by giving each key a random priority and keeping the tree in heap order of priorities ([[Heap]]); balanced trees give a worst-case guarantee instead ([[Balanced Binary Search Tree]]).

> [!tip] In plain words
> For each pair of keys, take the chance that one ends up above the other (certain for neighbors in rank, small for distant keys), and add up. The total involves $H_n$, which grows very slowly, so the average node stays close to the root.

### Lower bound and the memory hierarchy

Any comparison-based search among $n$ keys is a binary decision tree with at least $n + 1$ outcomes, so it needs $\lceil \log_2(n+1) \rceil$ comparisons in the worst case.[^6006-l4] A BST of height $O(\log n)$ is therefore optimal in the comparison model; a hash table escapes the bound by computing an address instead of comparing ([[Hash Table]]). Comparisons are not the only cost: each step of a BST search follows a pointer to a separately allocated node, whereas a [[B-Tree]] stores many keys per node so that one memory block serves several comparisons.

## Mathematical representation

- Keys come from a totally ordered set $(K, <)$. A BST is a binary tree $T$ with an injective labelling $\mathit{key}: V \to K$ such that for every node $x$: $y \in T_{L(x)} \Rightarrow \mathit{key}(y) < \mathit{key}(x)$ and $y \in T_{R(x)} \Rightarrow \mathit{key}(y) > \mathit{key}(x)$.
- **In-order is sorted.** By induction on $n$: $\mathrm{in}(T) = \mathrm{in}(L)\,x\,\mathrm{in}(R)$, both parts are sorted by induction, every key of $L$ is below $x$ and every key of $R$ above. Conversely, if the in-order of a binary tree is sorted, each subtree occupies a contiguous block on the correct side of its root, so the tree is a BST.
- **Search** compares $k$ with one downward path, at most $h + 1$ nodes; invariant: if $k$ is in $T$, it is in the current subtree. **Floor**, invariant: the answer is the larger of `best` and the floor of $q$ in the current subtree. Going right after $x.\mathit{key} \le q$ discards only keys smaller than $x.\mathit{key}$; going left after $x.\mathit{key} > q$ discards only keys larger than $q$.
- **Range** visits the search path of $a$ (at most $h + 1$ nodes), the $k$ reported nodes, and at most $h + 1$ nodes left on the stack or stopped at $b$: $O(h + k)$.
- **Height.** $n \le 2^{h+1} - 1$, hence $\lceil \log_2(n+1) \rceil - 1 \le h \le n - 1$.

## Computational representation

An ordered map with a top-down `floor` (`ceiling` is the mirror image: swap the roles of left and right), a pruned range query and three-case deletion, tested against a sorted list maintained with `bisect`.

```python
import bisect
import random


class Node:
    __slots__ = ("key", "value", "left", "right")

    def __init__(self, key, value):
        self.key, self.value, self.left, self.right = key, value, None, None


class BST:
    """Unbalanced binary search tree used as an ordered map; every operation is O(h)."""

    def __init__(self):
        self.root, self.n = None, 0

    def search(self, key):
        x = self.root
        while x is not None and key != x.key:
            x = x.left if key < x.key else x.right
        return x

    def insert(self, key, value=None):
        parent, x = None, self.root
        while x is not None:
            if key == x.key:
                x.value = value                   # a map: replace the value
                return
            parent, x = x, (x.left if key < x.key else x.right)
        node = Node(key, value)
        if parent is None:
            self.root = node
        elif key < parent.key:
            parent.left = node
        else:
            parent.right = node
        self.n += 1

    def floor(self, q):
        """Largest key <= q (nearest upstream), or None."""
        best, x = None, self.root
        while x is not None:
            if x.key <= q:
                best, x = x.key, x.right          # candidate; a larger one is to the right
            else:
                x = x.left
        return best

    def range(self, lo, hi):
        """Keys in [lo, hi], sorted: a pruned in-order walk, O(h + k)."""
        out, stack, x = [], [], self.root
        while stack or x is not None:
            if x is not None:
                if x.key >= lo:                   # the left subtree may still hold keys >= lo
                    stack.append(x)
                    x = x.left
                else:                             # x and its left subtree are < lo
                    x = x.right
            else:
                x = stack.pop()
                if x.key > hi:                    # every later key is larger
                    break
                out.append(x.key)
                x = x.right
        return out

    def delete(self, key):
        parent, x = None, self.root
        while x is not None and x.key != key:
            parent, x = x, (x.left if key < x.key else x.right)
        if x is None:
            raise KeyError(key)
        if x.left is not None and x.right is not None:    # two children:
            sp, s = x, x.right                            # successor = min of right subtree
            while s.left is not None:
                sp, s = s, s.left
            x.key, x.value = s.key, s.value               # copy it up, then remove s
            parent, x = sp, s                             # s has no left child
        child = x.left if x.left is not None else x.right
        if parent is None:
            self.root = child
        elif parent.left is x:
            parent.left = child
        else:
            parent.right = child
        self.n -= 1

    def height(self):
        level, h = [self.root] if self.root else [], -1
        while level:                                       # level by level, no recursion
            level = [c for x in level for c in (x.left, x.right) if c is not None]
            h += 1
        return h


# Invented variant positions on one chromosome
t = BST()
for i, pos in enumerate([5000, 3000, 8000, 1000, 4000, 7000, 9000, 6000], start=1):
    t.insert(pos, f"v{i}")
print(t.search(7000).value, t.floor(6500), t.range(3500, 7500))
t.delete(5000)
print(t.root.key, t.range(0, 10**9), t.height())

# Test against a sorted list + bisect on random operations
rng = random.Random(1)
t, ref = BST(), []
for _ in range(3000):
    k = rng.randrange(10**6)
    if ref and rng.random() < 0.3:
        k = ref[rng.randrange(len(ref))]
        t.delete(k)
        ref.remove(k)
    elif t.search(k) is None:
        t.insert(k)
        bisect.insort(ref, k)
    q, lo = rng.randrange(10**6), rng.randrange(10**6)
    i = bisect.bisect_right(ref, q)
    assert t.floor(q) == (ref[i - 1] if i else None)
    assert t.range(lo, lo + 5000) == ref[bisect.bisect_left(ref, lo):bisect.bisect_right(ref, lo + 5000)]
print("ok", t.n, t.range(0, 10**6) == ref)

for name, keys in [("random", rng.sample(range(10**6), 1000)), ("sorted", list(range(1000)))]:
    t = BST()
    for k in keys:
        t.insert(k)
    print(name, t.height())
```

```text
v6 6000 [4000, 5000, 6000, 7000]
6000 [1000, 3000, 4000, 6000, 7000, 8000, 9000] 2
ok 1146 True
random 20
sorted 999
```

The test checks `floor` and `range` against `bisect` after every one of 3,000 random insertions and deletions. Every method is a loop, so the height-999 tree causes no recursion error, only slowness: each operation on it walks up to 1,000 nodes.

## Worked example

> [!example] Queries and a deletion on the invented positions
> 1. **`floor(6500)`** (nearest variant at or upstream of 6500): 5000 ≤ 6500, best = 5000, go right; 8000 > 6500, go left; 7000 > 6500, go left; 6000 ≤ 6500, best = 6000, go right; empty. Answer **6000**, after 4 comparisons ($h + 1$).
> 2. **`ceiling(6500)`** (the mirror image): 5000 < 6500, go right; 8000 ≥ 6500, best = 8000, go left; 7000, best = 7000, go left; 6000 < 6500, go right; empty. Answer **7000**.
> 3. **`range(3500, 7500)`**: from 5000 the walk goes left to 3000, which is below 3500 and is skipped together with 1000; 4000 is reported, then 5000, then the right side yields 6000 and 7000; 8000 exceeds 7500 and stops the walk. Result `[4000, 5000, 6000, 7000]`.
> 4. **`delete(5000)`**: the root has two children. Its successor is the minimum of the right subtree, reached by 8000, 7000, 6000. Copy 6000 into the root and remove the old leaf 6000. The in-order is unchanged except that 5000 is gone, and the height drops from 3 to 2.

## Common misconceptions

> [!warning] "BST operations take O(log n)"
> They take $O(h)$. Inserting keys from a coordinate-sorted file produces a path of height $n - 1$ (999 for 1,000 keys above), and every operation becomes a linear scan. Only a balancing invariant or a random insertion order makes $h = O(\log n)$.

> [!warning] "Checking each node against its two children is enough"
> 5000 with left child 3000, whose right child is 6000, passes every parent-child check but is not a BST: 6000 lies in the left subtree of 5000, and `search(6000)` goes right at the root and misses it. Each key must respect the bounds inherited from **all** its ancestors (Exercise 2).

> [!warning] "A hash table is always the better map"
> Only for exact lookups. Nearest key, range and sorted iteration cost $\Theta(n)$ on a hash table, $O(h)$ or $O(h + k)$ on a BST.[^6006-l4] When the set is static, a sorted array with `bisect` beats both for order queries.[^py-bisect]

> [!warning] "Duplicates are handled by using ≤ on one side"
> Then equal keys can end up on both sides of a node after deletions, and `search` may stop at any copy. Several records at one position (two variant calls at a site) are better stored as one key with a list of values.

## Exercises

> [!question] Exercise 1 (L2)
> Insert the invented keys 50, 30, 70, 20, 40, 60, 80, 35 into an empty BST. Give the height and the in-order. Then delete 30, then 70, and give the tree after each deletion.

> [!success]- Solution
> The tree is 50 (30 (20, 40 (35, ·)), 70 (60, 80)), height 3 along 50, 30, 40, 35; in-order 20 30 35 40 50 60 70 80. Deleting 30 (two children): its successor is the minimum of the subtree rooted at 40, which is **35**, not 40. Copy 35 into the node and remove the leaf 35: 50 (35 (20, 40), 70 (60, 80)). Deleting 70: successor 80; copy and remove the leaf: 50 (35 (20, 40), 80 (60, ·)). In-order 20 35 40 50 60 80, height 2.

> [!question] Exercise 2 (L2, Python)
> Write an iterative `is_bst(root)` for the `Node` class above, and test it on the tree of the second misconception, on an empty tree and on a correct BST.

> [!success]- Solution
> Pass down the open interval allowed by all ancestors:
> ```python
> def is_bst(root) -> bool:
>     """Every key must lie strictly inside the bounds inherited from all its ancestors."""
>     stack = [(root, float("-inf"), float("inf"))]
>     while stack:
>         x, lo, hi = stack.pop()
>         if x is None:
>             continue
>         if not lo < x.key < hi:
>             return False
>         stack.append((x.left, lo, x.key))
>         stack.append((x.right, x.key, hi))
>     return True
>
> bad = Node(5000, None)
> bad.left = Node(3000, None)
> bad.left.right = Node(6000, None)                 # 6000 sits in the left subtree of 5000
> print(is_bst(bad), is_bst(BST().root), end=" ")
> t = BST()
> for k in [5000, 3000, 8000, 4000]:
>     t.insert(k)
> print(is_bst(t.root))
> ```
> Output: `False True True`. The node 6000 receives the interval $(3000, 5000)$ and fails. Each node is checked once: $\Theta(n)$. An equivalent test checks that the in-order is strictly increasing.

> [!question] Exercise 3 (L2)
> Iterating over all keys by calling `successor` $n - 1$ times from the minimum costs $O(h)$ per call. Prove that the total is nevertheless $\Theta(n)$, not $\Theta(nh)$.

> [!success]- Solution
> Follow the walk that the successive successor calls perform (with parent pointers): going down to the minimum of a right subtree, or up to the first ancestor reached from a left child. Over the whole iteration, each edge of the tree is traversed at most twice, once downward and once upward, because the walk is the depth-first tour of the tree (stopped at the maximum). There are $n - 1$ edges, so the total work is $O(n)$ plus the initial descent to the minimum, $O(h) \subseteq O(n)$; and $\Omega(n)$ since $n$ keys are output. This is an aggregate argument in the sense of [[Amortized Analysis]]: $O(1)$ amortized per step, although a single step can cost $h$.

> [!question] Exercise 4 (L3, Python)
> Estimate by simulation the average node depth of a BST built from a random permutation of 1,000 keys (200 trials) and compare it with $2(1 + 1/n)H_n - 4$ and with $\log_2 n$.

> [!success]- Solution
> ```python
> import math, random
>
> def average_depth(keys) -> float:
>     t, total = BST(), 0
>     for k in keys:
>         t.insert(k)
>     level, d = [t.root], 0
>     while level:
>         total += d * len(level)
>         level = [c for x in level for c in (x.left, x.right) if c is not None]
>         d += 1
>     return total / len(keys)
>
> rng = random.Random(7)
> n, trials = 1000, 200
> sim = sum(average_depth(rng.sample(range(n), n)) for _ in range(trials)) / trials
> H = sum(1 / i for i in range(1, n + 1))
> print(round(sim, 2), round((2 * (n + 1) * H - 4 * n) / n, 2), round(math.log2(n), 2))
> ```
> Output: `10.99 10.99 9.97`. The formula matches the simulation, and the average depth exceeds $\log_2 n$ by only about 10%; but nothing guarantees a random order in real data.

> [!question] Exercise 5 (L3, Python)
> How many of the $n!$ insertion orders of $n$ distinct keys produce a tree of height $n - 1$ (a path)? Prove it, check it for $n \le 7$ with `itertools.permutations`, and give the probability for $n = 20$.

> [!success]- Solution
> Each key must be inserted when it is the current minimum or maximum of the keys not yet inserted, otherwise the remaining keys split into two non-empty sides and the tree branches. That is two choices for each of the first $n - 1$ keys, and the last is forced: $2^{n-1}$ orders.
> ```python
> from itertools import permutations
>
> def height(keys):
>     t = BST()
>     for k in keys:
>         t.insert(k)
>     return t.height()
>
> print([sum(height(p) == n - 1 for p in permutations(range(n))) for n in range(1, 8)])
> ```
> Output: `[1, 2, 4, 8, 16, 32, 64]`. For $n = 20$ the probability is $2^{19}/20! \approx 2.2 \times 10^{-13}$: degenerate trees are vanishingly rare under random order, yet a sorted file (one of those $2^{n-1}$ orders) produces one every time.

## Mastery checklist

- [ ] 1 Recognized: I can state the BST property and the operations it supports in $O(h)$.
- [ ] 2 Understood: I can explain why the in-order is sorted, the three cases of deletion, and why sorted input is the worst case.
- [ ] 3 Practiced: I can implement search, insert, delete, floor, ceiling and range iteratively and test them against `bisect`.
- [ ] 4 Applied: I answered nearest-variant and window queries on a real coordinate-sorted VCF or BED file, and measured what sorted insertion does to an unbalanced tree.
- [ ] 5 Explained: I can derive the $2 \ln n$ average depth of random BSTs, relate it to quicksort, and argue when to prefer a sorted array, a hash table, a balanced BST or a B-tree.

## References

[^clrs-bst]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), chapter "Binary Search Trees": the binary-search-tree property, sorted in-order walk, querying (search, minimum, maximum, successor, predecessor) and insertion and deletion (with `TRANSPLANT`) in $O(h)$, expected height $O(\lg n)$ of randomly built trees; chapter number not verified.
[^6006-l6]: [[MIT 6.006 - Introduction to Algorithms]], Spring 2020, lecture 6 "Binary Trees, Part 1": binary trees whose traversal order is the key order implement the Set interface with operations in $O(h)$.
[^6006-l4]: [[MIT 6.006 - Introduction to Algorithms]], Spring 2020, lecture 4 "Hashing": comparison-model lower bound (decision trees), and the set operations a hash table does not support efficiently.
[^py-bisect]: [[Python Documentation]], Library Reference, `bisect` module: maintaining a list in sorted order and searching it by bisection.
