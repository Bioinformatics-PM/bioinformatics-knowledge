---
aliases:
  - Binary Heap
  - Priority Queue
  - Min-Heap
  - Max-Heap
  - heapq
  - Tas binaire
  - File de priorité
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Array]]"
  - "[[Tree (Data Structure)]]"
  - "[[Abstract Data Type]]"
  - "[[Big O Notation]]"
  - "[[Logarithm]]"
related:
  - "[[Sorting]]"
  - "[[Shortest Path]]"
  - "[[Minimum Spanning Tree]]"
  - "[[Greedy Algorithm]]"
  - "[[External Memory Algorithm]]"
  - "[[Balanced Binary Search Tree]]"
  - "[[Amortized Analysis]]"
  - "[[Graph Representation]]"
projects: []
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[MIT 6.006 - Introduction to Algorithms]]"
  - "[[Williams 1964 - Heapsort]]"
  - "[[Dijkstra 1959 - A Note on Two Problems in Connexion with Graphs]]"
  - "[[Python Documentation]]"
---

# Heap

> [!abstract]
> A binary heap stores a priority queue in a plain array, read as a complete binary tree in which every parent is smaller than its children: the minimum is always at index 0, insertion and extraction cost $O(\log n)$, and a whole array becomes a heap in $O(n)$. It is the engine of Dijkstra's algorithm, of k-way merges of sorted files and of top-k selection.

## Definition

A **priority queue** is an [[Abstract Data Type]] holding items with keys and supporting `insert`, `find_min` and `extract_min` (or the max versions), sometimes `decrease_key`.[^6006-l8] A **binary heap** implements it with an array viewed as a nearly complete binary tree, filled level by level from the left, that satisfies the **heap property**: in a max-heap every node is at most its parent, in a min-heap at least its parent. CLRS indexes from 1 (parent $\lfloor i/2 \rfloor$, children $2i$ and $2i + 1$), shows that the height is $\Theta(\lg n)$, that sifting a node down costs $O(\lg n)$, that a heap can be built in linear time, and that the priority-queue operations take $O(\lg n)$.[^clrs-heap] Python's `heapq` uses 0-based min-heaps, with `heap[k] <= heap[2*k+1]` and `heap[k] <= heap[2*k+2]`, and turns a list into a heap in place in linear time.[^py-heapq] The array heap was introduced by Williams in 1964, together with heapsort.[^williams] The word is unrelated to the "heap" of garbage-collected memory.[^clrs-heap]

## Why it matters

- **Shortest paths.** Dijkstra's algorithm repeatedly settles the closest vertex not yet settled ([[Shortest Path]]).[^dijkstra] A binary heap of tentative distances makes it $O((|V| + |E|) \log |V|)$ instead of $O(|V|^2)$ with a plain array, a large gain on sparse graphs, where $|E|$ is close to $|V|$ ([[Graph Representation]]).[^6006-l13]
- **Merging sorted files.** Sorting data larger than memory ends by merging $k$ sorted runs ([[External Memory Algorithm]]); merging coordinate-sorted chunks, or the per-sample outputs of a pipeline, is the same operation. A heap holding the current head of each run outputs $N$ records in $O(N \log k)$; `heapq.merge` does exactly this lazily.[^py-heapq]
- **Top-k hits.** Keeping the $k$ best-scoring alignments of a database search among $N$ candidates needs a min-heap of size $k$: $O(N \log k)$ time and $O(k)$ memory, whatever $N$ (`heapq.nlargest`).[^py-heapq]
- **Greedy algorithms and sorting.** Prim's [[Minimum Spanning Tree]], Huffman coding ([[Greedy Algorithm]]) and event-driven simulations all repeat "take the smallest"; heapsort is build-heap plus $n$ extractions ([[Sorting]]).

## Core (L2)

![[binary-heap-array-layout.svg]]

### Shape and index arithmetic

With 0-based indices, node $i$ has children $2i + 1$ and $2i + 2$ and parent $\lfloor (i - 1)/2 \rfloor$; the node at index $i$ has depth $\lfloor \log_2(i + 1) \rfloor$, so the tree has height $\lfloor \log_2 n \rfloor$. No pointer is stored: the shape is implied by $n$, the array is contiguous ([[Array]]), and appending or removing the last element keeps the tree complete. Compare the explicit nodes of a [[Binary Search Tree]].

### What the heap property gives, and what it does not

By transitivity along the path from the root, the root holds the minimum and **every root-to-leaf path is sorted**. Siblings and cousins are unordered, so a heap is not a sorted array: finding an arbitrary key or the maximum of a min-heap costs $\Theta(n)$. A heap keeps just enough order to answer "what is the smallest?" cheaply, which is why it is cheaper to maintain than a [[Balanced Binary Search Tree]].

### Operations

| Operation | How | Cost |
|---|---|---|
| `find_min` | read `a[0]` | $O(1)$ |
| `push(x)` | append at the end, **sift up**: swap with the parent while smaller | $O(\log n)$ |
| `pop()` | take `a[0]`, move the last element to the root, **sift down**: swap with the smaller child while larger | $O(\log n)$ |
| `heapify(a)` | sift down every internal node, from the last ($\lfloor n/2 \rfloor - 1$) to the root | $O(n)$ |
| `decrease_key` | lower the key, then sift up; needs the item's index, kept in a side dictionary | $O(\log n)$ |
| `pushpop`, `replace` | push and pop in one sift down | $O(\log n)$ |

Building by $n$ pushes costs $\Theta(n \log n)$ in the worst case; `heapify` does it in $O(n)$ because most nodes are near the bottom and sift down only a short distance (proof below).[^clrs-heap]

### Python's `heapq`

`heapq` provides functions on plain lists: `heappush`, `heappop`, `heapify`, `heappushpop`, `heapreplace`, `merge`, `nlargest` and `nsmallest`; in Python 3.13 it implements min-heaps only.[^py-heapq] In practice:

- **Max-heap:** push negated keys, or `(-score, item)` tuples.
- **Ties:** entries `(priority, counter, item)` with an increasing counter keep insertion order among equal priorities and never compare the items themselves.[^py-heapq]
- **No `decrease_key`:** push a new entry and mark or skip the stale one when it surfaces (**lazy deletion**), as the documentation's priority-queue notes recommend.[^py-heapq] The heap then holds up to one entry per update, $O(|E|)$ in Dijkstra, which only changes $\log |V|$ into $\log |E| \le 2 \log |V|$.

## Advanced (L3)

**d-ary heaps.** With $d$ children per node the height is $\log_d n$: sift up costs $\log_d n$ comparisons, sift down $d \log_d n$ (the smallest of $d$ children at each level). Dijkstra performs $|V|$ extractions and up to $|E|$ decrease-keys, so its cost is $O(|E| \log_d |V| + |V| d \log_d |V|)$; choosing $d \approx \max(2, |E|/|V|)$ balances the terms and gives $O(|E| \log_{|E|/|V|} |V|)$, linear for dense graphs (Exercise 5). Wider nodes also mean fewer levels, hence fewer cache misses per operation.

**Faster decrease-key.** Fibonacci heaps make `decrease_key` $O(1)$ amortized while `extract_min` stays $O(\log n)$ amortized, which brings Dijkstra to $O(|E| + |V| \log |V|)$ ([[Amortized Analysis]]).[^6006-l13] Their constant factors are large; binary heaps with lazy deletion remain the default in practice.

**A lower bound.** Any comparison-based priority queue sorts: $n$ insertions then $n$ extractions output the keys in order. Since comparison sorting needs $\Omega(n \log n)$ comparisons ([[Sorting]]), insertion and extraction cannot both run in $o(\log n)$ amortized time. The binary heap is optimal in this sense; only non-comparison structures (bucket queues over small integer keys, as in [[Radix Sort]]) escape.

**Top-k statistics.** For a stream in random order, element $i > k$ enters the current top $k$ with probability $k/i$, so the expected number of heap replacements is $\sum_{i=k+1}^{N} k/i = k(H_N - H_k) \approx k \ln(N/k)$: almost every element costs a single comparison with `heap[0]`. An increasing stream is the worst case, with $N - k$ replacements (Exercise 3).

## Mathematical representation

- An array $a_0, \dots, a_{n-1}$ is a min-heap iff $a_{\lfloor (i-1)/2 \rfloor} \le a_i$ for $1 \le i < n$. Then $a_0 = \min_i a_i$: every index reaches 0 by repeated parent steps, along which keys do not increase.
- **Sift down at $i$.** Precondition: the subtrees of both children of $i$ are heaps. Swapping $a_i$ with its smaller child $c$ makes $a_i \le$ both children; only the pair $(c, \text{children of } c)$ may now be wrong, with $c$'s child subtrees still heaps: the same precondition one level lower. It ends at a leaf or when $a_i \le$ both children: at most $\lfloor \log_2 n \rfloor$ swaps. Sift up is symmetric: the only possible violation is between $i$ and its parent.
- **Build-heap is $O(n)$.** Processing $i = \lfloor n/2 \rfloor - 1, \dots, 0$ keeps the invariant "every index $> i$ roots a heap", so each sift down meets its precondition. A node of height $h$ costs at most $h$ swaps, and there are at most $\lceil n / 2^{h+1} \rceil$ nodes of height $h$:
$$\sum_{h=0}^{\lfloor \log_2 n \rfloor} \left\lceil \frac{n}{2^{h+1}} \right\rceil h = O\!\left(n \sum_{h \ge 0} \frac{h}{2^h}\right) = O(2n).$$
  > [!tip] In plain words
  > Most nodes sit near the bottom and have almost no room to fall: about half are leaves and cost nothing, a quarter fall by at most one level, an eighth by two. These shrinking shares add up to a total proportional to $n$.
- **Pushing $n$ keys** in decreasing order into a min-heap moves key number $i$ (0-based) to the root, $\lfloor \log_2(i + 1) \rfloor$ swaps, $\Theta(n \log n)$ in total.
- **k-way merge.** The heap holds at most one head per run, so each of the $N$ outputs costs one `heapreplace` or `heappop` on at most $k$ entries: $O(N \log k)$ time, $O(k)$ memory besides the runs.

## Computational representation

A min-heap written by hand, checked against `heapq` and `sorted`; the swap counter measures the cost of `heapify`.

```python
import heapq
import random


class MinHeap:
    """Binary min-heap in a Python list: the children of index i are 2i+1 and 2i+2."""

    def __init__(self, items=()):
        self.a, self.swaps = list(items), 0
        for i in range(len(self.a) // 2 - 1, -1, -1):    # build-heap: last internal node first
            self._sift_down(i)

    def __len__(self):
        return len(self.a)

    def push(self, x):                                   # O(log n)
        a = self.a
        a.append(x)
        i = len(a) - 1
        while i > 0 and a[i] < a[(i - 1) // 2]:          # sift up while smaller than the parent
            p = (i - 1) // 2
            a[i], a[p] = a[p], a[i]
            i = p

    def pop(self):                                       # O(log n)
        a = self.a
        top, last = a[0], a.pop()
        if a:
            a[0] = last                                  # move the last leaf to the root...
            self._sift_down(0)                           # ...and let it sink
        return top

    def _sift_down(self, i):
        a, n = self.a, len(self.a)
        while (c := 2 * i + 1) < n:
            if c + 1 < n and a[c + 1] < a[c]:
                c += 1                                   # the smaller child
            if a[i] <= a[c]:
                return
            a[i], a[c] = a[c], a[i]
            self.swaps += 1
            i = c


h = MinHeap([9, 4, 7, 1, 8, 2, 3])
print(h.a, h.swaps)
h.push(0)
print(list(h.a), [h.pop() for _ in range(len(h))])

rng = random.Random(0)
for n in (10, 1000, 100_000):
    data = [rng.random() for _ in range(n)]
    h = MinHeap(data)
    ref = data[:]
    heapq.heapify(ref)
    assert all(h.a[i] <= h.a[c] for i in range(n) for c in (2 * i + 1, 2 * i + 2) if c < n)
    print(n, h.swaps, h.a == ref, [h.pop() for _ in range(n)] == sorted(data))
```

```text
[1, 4, 2, 9, 8, 7, 3] 4
[0, 1, 2, 4, 8, 7, 3, 9] [0, 1, 2, 3, 4, 7, 8, 9]
10 6 True True
1000 760 True True
100000 74396 True True
```

`heapify` made about $0.74n$ swaps on random data, within the $O(n)$ bound; extracting everything returns the sorted data, which is heapsort.

The three uses named in the learning path, with `heapq` (top-k with `heapreplace`, a k-way merge of run heads, Dijkstra with lazy deletion):

```python
import heapq


def top_k(hits, k):
    """k best (score, id) pairs of a stream in O(N log k) time and O(k) memory."""
    heap = []                                            # min-heap: the worst kept hit on top
    for hit in hits:
        if len(heap) < k:
            heapq.heappush(heap, hit)
        elif hit > heap[0]:
            heapq.heapreplace(heap, hit)                 # pop the worst, push the new one
    return sorted(heap, reverse=True)


hits = [(52.1, "s7"), (88.4, "s2"), (31.0, "s9"), (97.3, "s4"), (64.8, "s1"),
        (88.9, "s5"), (12.5, "s3"), (75.0, "s8")]       # invented alignment scores
print(top_k(hits, 3), top_k(hits, 3) == heapq.nlargest(3, hits))


def kway_merge(*runs):
    """Merge sorted iterables with a heap of their current heads: O(N log k)."""
    heap = []
    for j, run in enumerate(map(iter, runs)):
        first = next(run, None)
        if first is not None:
            heap.append((first, j, run))                 # j breaks ties, never compares iterators
    heapq.heapify(heap)
    while heap:
        item, j, run = heap[0]
        yield item
        nxt = next(run, None)
        if nxt is None:
            heapq.heappop(heap)
        else:
            heapq.heapreplace(heap, (nxt, j, run))


# Three coordinate-sorted chunks (chromosome index, position), invented
a = [(1, 100), (1, 950), (2, 40)]
b = [(1, 300), (2, 10), (2, 500)]
c = [(1, 120), (1, 121), (3, 7)]
merged = list(kway_merge(a, b, c))
print(merged[:5], merged == list(heapq.merge(a, b, c)) == sorted(a + b + c))


def dijkstra(graph, source):
    """Shortest distances with non-negative weights; lazy deletion instead of decrease-key."""
    dist, heap = {source: 0}, [(0, source)]
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:
            continue                                     # stale entry: u was already settled
        for v, w in graph[u]:
            if d + w < dist.get(v, float("inf")):
                dist[v] = d + w
                heapq.heappush(heap, (d + w, v))         # the old entry for v stays, stale
    return dist


graph = {"A": [("B", 4), ("C", 1)], "B": [("D", 1)], "C": [("B", 2), ("D", 5)],
         "D": [("E", 3)], "E": []}                      # invented weighted graph
print(dijkstra(graph, "A"))
```

```text
[(97.3, 's4'), (88.9, 's5'), (88.4, 's2')] True
[(1, 100), (1, 120), (1, 121), (1, 300), (1, 950)] True
{'A': 0, 'B': 3, 'C': 1, 'D': 4, 'E': 7}
```

In `dijkstra`, B is first pushed with distance 4, then improved to 3 through C; the entry `(4, "B")` surfaces later and is skipped as stale. Correctness of Dijkstra itself (non-negative weights, settled vertices are final) belongs to [[Shortest Path]].

## Worked example

> [!example] Building a heap from `[9, 4, 7, 1, 8, 2, 3]`, then pushing 0
> $n = 7$, internal nodes 2, 1, 0 (sifted in that order):
> 1. $i = 2$ (key 7, children 2 and 3): swap with 2. `[9, 4, 2, 1, 8, 7, 3]`.
> 2. $i = 1$ (key 4, children 1 and 8): swap with 1; index 3 is a leaf. `[9, 1, 2, 4, 8, 7, 3]`.
> 3. $i = 0$ (key 9, children 1 and 2): swap with 1, then at index 1 (children 4 and 8) swap with 4. `[1, 4, 2, 9, 8, 7, 3]`, the heap of the figure: 4 swaps, as printed.
> 4. `push(0)`: append at index 7, whose parent is index 3 (key 9): swap; parent of 3 is 1 (key 4): swap; parent of 1 is 0 (key 1): swap. `[0, 1, 2, 4, 8, 7, 3, 9]`: 3 swaps, the depth of index 7.
> 5. Popping repeatedly returns 0, 1, 2, 3, 4, 7, 8, 9: each pop moves the last leaf to the root and sinks it.

## Common misconceptions

> [!warning] "A heap is sorted"
> Only each root-to-leaf path is. `[1, 4, 2, 9, 8, 7, 3]` is a heap but not sorted: 4 precedes 2, and 9 precedes 3. Searching an arbitrary key, or finding the maximum of a min-heap, scans $\Theta(n)$ entries.

> [!warning] "Pushing the items one by one is as good as `heapify`"
> In the worst case (decreasing keys into a min-heap) each push sifts to the root: 1,468,946 swaps for $10^5$ keys, against 99,990 for `heapify` on the same input (Exercise 2).

> [!warning] "`heapq` gives a max-heap with `decrease_key`"
> In Python 3.13 it gives a min-heap without `decrease_key`.[^py-heapq] Negate keys for a max-heap; push a new entry and skip stale ones for a decrease. Also, `(priority, item)` tuples compare the items on ties and fail if they are not comparable (dicts, sequence records): add a counter.

> [!warning] "The heap of a priority queue is the memory heap"
> The memory heap is the pool from which programs allocate objects; the data structure only shares its name.[^clrs-heap]

## Exercises

> [!question] Exercise 1 (L2)
> Is `[1, 3, 2, 7, 4, 2, 5]` a min-heap? Give the parent of index 5 and the children of index 2. Is the array sorted?

> [!success]- Solution
> Check every parent against its children: index 0 (1) against 3 and 2; index 1 (3) against 7 and 4; index 2 (2) against 2 and 5. All hold (equal keys are allowed), so it is a min-heap. Parent of 5: $\lfloor 4/2 \rfloor = 2$; children of 2: 5 and 6. It is not sorted (3 precedes 2), and does not need to be.

> [!question] Exercise 2 (L2, Python)
> Count the swaps made by pushing the keys $10^5, 10^5 - 1, \dots, 1$ one at a time into a min-heap, compare with `MinHeap(keys).swaps`, and with $\sum_i \lfloor \log_2(i + 1) \rfloor$.

> [!success]- Solution
> ```python
> import math
>
> def push_swaps(keys):
>     a, swaps = [], 0
>     for x in keys:
>         a.append(x)
>         i = len(a) - 1
>         while i > 0 and a[i] < a[(i - 1) // 2]:
>             a[i], a[(i - 1) // 2] = a[(i - 1) // 2], a[i]
>             i, swaps = (i - 1) // 2, swaps + 1
>     return swaps
>
> n = 100_000
> keys = list(range(n, 0, -1))                     # decreasing: every new key is the new minimum
> print(push_swaps(keys), MinHeap(keys).swaps, sum(math.floor(math.log2(i + 1)) for i in range(n)))
> ```
> Output: `1468946 99990 1468946`. Each pushed key is the new minimum and climbs its full depth, exactly $\sum_i \lfloor \log_2(i+1) \rfloor = \Theta(n \log n)$; `heapify` on the same input stays below $n$ swaps.

> [!question] Exercise 3 (L3, Python)
> For a random stream of $N = 10^5$ scores and $k = 100$, measure the average number of `heapreplace` calls in `top_k` over 20 trials, and compare with $k(H_N - H_k)$ and with an increasing stream.

> [!success]- Solution
> ```python
> import heapq, random
>
> def replacements(stream, k):
>     heap, count = [], 0
>     for x in stream:
>         if len(heap) < k:
>             heapq.heappush(heap, x)
>         elif x > heap[0]:
>             heapq.heapreplace(heap, x)
>             count += 1
>     return count
>
> rng = random.Random(42)
> N, k, trials = 100_000, 100, 20
> sim = sum(replacements((rng.random() for _ in range(N)), k) for _ in range(trials)) / trials
> H = lambda m: sum(1 / i for i in range(1, m + 1))
> print(round(sim), round(k * (H(N) - H(k))), replacements(range(N), k))
> ```
> Output: `692 690 99900`. In random order fewer than 1% of the elements touch the heap, so top-k costs close to $N$ comparisons; an increasing stream (scores sorted the wrong way) makes all $N - k$ elements enter, $O(N \log k)$.

> [!question] Exercise 4 (L3, Python)
> Maintain the lower median of a stream of invented per-base depths `[30, 12, 45, 28, 33, 0, 51, 29]` after each value with two heaps, and check against `statistics.median_low`.

> [!success]- Solution
> Keep the lower half in a max-heap (negated keys) and the upper half in a min-heap, with sizes equal or the lower one larger by one; the lower median is the top of the lower half.
> ```python
> import heapq, statistics
>
> def running_medians(values):
>     """Lower median after each value: a max-heap (negated) below, a min-heap above."""
>     low, high, out = [], [], []
>     for x in values:
>         if low and x > -low[0]:
>             heapq.heappush(high, x)
>         else:
>             heapq.heappush(low, -x)
>         if len(low) > len(high) + 1:                     # rebalance: |low| = |high| or |high| + 1
>             heapq.heappush(high, -heapq.heappop(low))
>         elif len(high) > len(low):
>             heapq.heappush(low, -heapq.heappop(high))
>         out.append(-low[0])
>     return out
>
> coverage = [30, 12, 45, 28, 33, 0, 51, 29]               # invented per-base depths
> print(running_medians(coverage))
> print(running_medians(coverage) == [statistics.median_low(coverage[:i + 1]) for i in range(len(coverage))])
> ```
> Output: `[30, 12, 30, 28, 30, 28, 30, 29]`, then `True`. Each value costs $O(\log n)$. Deleting values from a sliding window is not supported directly (lazy deletion or an order-statistic tree, [[Balanced Binary Search Tree]], is needed).

> [!question] Exercise 5 (L3)
> A graph has $|V| = 10^6$ vertices and $|E| = 10^7$ edges. Estimate the dominant cost of Dijkstra with a binary heap and with a $d$-ary heap, $d = |E|/|V|$, counting comparisons up to constant factors.

> [!success]- Solution
> Binary heap: $(|E| + |V|) \log_2 |V| \approx 1.1 \times 10^7 \times 20 \approx 2.2 \times 10^8$. With $d = 10$: decrease-keys cost $|E| \log_{10} |V| = 10^7 \times 6 = 6 \times 10^7$ and extractions $|V| \cdot d \log_{10} |V| = 10^6 \times 10 \times 6 = 6 \times 10^7$, about $1.2 \times 10^8$ in total, roughly half. The gain grows with density: for $|E| = |V|^{1 + \varepsilon}$ the $d$-ary heap gives $O(|E|/\varepsilon)$, linear in the graph size.

## Mastery checklist

- [ ] 1 Recognized: I can state the heap property, the index formulas and the costs of push, pop and heapify.
- [ ] 2 Understood: I can explain why a heap is not sorted, why heapify is linear while repeated pushes are not, and how lazy deletion replaces `decrease_key`.
- [ ] 3 Practiced: I can implement a binary heap, test it against `heapq`, and write top-k, k-way merge and Dijkstra with `heapq`.
- [ ] 4 Applied: I merged real coordinate-sorted files and kept the top hits of a real search with a heap, in bounded memory.
- [ ] 5 Explained: I can prove the heapify bound, derive the $k(H_N - H_k)$ replacement count, analyze $d$-ary heaps for Dijkstra, and explain the sorting lower bound for priority queues.

## References

[^clrs-heap]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), chapter "Heapsort": heaps as nearly complete binary trees in arrays (1-based `PARENT`, `LEFT`, `RIGHT`), max-heap and min-heap properties, `MAX-HEAPIFY` in $O(\lg n)$, linear-time `BUILD-MAX-HEAP`, heap-based priority queues, and the remark that "heap" also names garbage-collected storage; chapter number not verified.
[^6006-l8]: [[MIT 6.006 - Introduction to Algorithms]], Spring 2020, lecture 8 "Binary Heaps": the priority queue interface, binary heaps and heap sort.
[^6006-l13]: [[MIT 6.006 - Introduction to Algorithms]], Spring 2020, lecture 13 "Dijkstra's Algorithm": running time with different priority queues (array, binary heap, Fibonacci heap).
[^williams]: [[Williams 1964 - Heapsort]], *Communications of the ACM* 7(6):347-348: heapsort and the array-embedded heap.
[^dijkstra]: [[Dijkstra 1959 - A Note on Two Problems in Connexion with Graphs]], *Numerische Mathematik* 1:269-271: the path of minimum total length between two vertices.
[^py-heapq]: [[Python Documentation]], Library Reference, `heapq` module: 0-based min-heap invariant, `heapify` in linear time, `heappushpop`, `heapreplace`, `merge`, `nlargest`, `nsmallest`, and the priority-queue implementation notes (tie-breaking counter, marking removed entries).
