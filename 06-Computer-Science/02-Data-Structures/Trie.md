---
aliases:
  - Prefix Tree
  - Keyword Tree
  - Digital Tree
  - Arbre préfixe
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[String]]"
  - "[[Tree (Data Structure)]]"
  - "[[Hash Table]]"
  - "[[Exact Pattern Matching]]"
related:
  - "[[Aho-Corasick Algorithm]]"
  - "[[Suffix Tree]]"
  - "[[Suffix Array]]"
  - "[[Binary Search]]"
  - "[[Radix Sort]]"
  - "[[K-mer]]"
  - "[[Hamming Distance]]"
  - "[[Demultiplexing]]"
  - "[[Read Mapping]]"
projects: []
sources:
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Algorithms on Strings, Trees, and Sequences (Gusfield)]]"
  - "[[Rosalind]]"
---

# Trie

> [!abstract]
> A trie stores a set of strings as a rooted tree whose edges carry symbols, so that every stored string is spelled by a path from the root and strings sharing a prefix share that path: membership and prefix queries cost $O(|p|)$ steps whatever the size of the set, many patterns can be matched against a genome in one pass, and the same tree is the keyword tree of Aho-Corasick and, built from all suffixes of a text and compressed, the suffix tree.

## Definition

The **trie** of a set of strings $\mathcal{P}$ (the patterns) is a rooted tree in which every edge is labeled by one symbol, the edges leaving a node carry distinct labels, and every pattern is spelled by the labels of a path starting at the root.[^compeau-mut] It is built by adding the patterns one at a time, each walking down the existing path as far as it matches and growing new edges for the rest.[^rosalind] A node is **terminal** when a pattern ends there, which is needed as soon as one pattern is a prefix of another. Gusfield calls the same structure the **keyword tree** of a set of patterns, the starting point of Aho-Corasick matching.[^gusfield]

## Why it matters

- **Many patterns, one pass.** Matching each of $k$ patterns separately costs $k$ scans of the genome; organizing the patterns in a trie lets one pass down the text test all of them at each position (Worked example).[^compeau-mut] Primers, adapters, barcodes and short reads are such pattern sets ([[Exact Pattern Matching]], [[Read Mapping]]).
- **Barcodes and prefixes.** [[Demultiplexing]] assigns a read to the sample whose barcode starts it; a trie of barcodes answers in $O(\text{barcode length})$ and, searched with a mismatch budget, tolerates sequencing errors (Exercise 4).
- **The road to suffix trees.** The trie of all suffixes of a text, the suffix trie, answers "does $p$ occur?" in $O(|p|)$; compressing its unary paths gives the [[Suffix Tree]], and adding failure links to a keyword tree gives the [[Aho-Corasick Algorithm]].[^compeau-mut][^gusfield]
- **Ordered string sets.** A depth-first traversal in symbol order lists the strings sorted, the idea behind most-significant-digit [[Radix Sort]]; a hash table cannot answer prefix or order queries without a full scan ([[Hash Table]]).

## Core (L2)

```mermaid
flowchart TD
    r((root)) -- A --> a((A))
    a -- C --> ac((AC))
    ac -- G --> acg((ACG))
    acg -- A --> acga(((ACGA)))
    acg -- T --> acgt(((ACGT)))
    ac -- T --> act(((ACT)))
    r -- G --> g((G))
    g -- A --> ga(((GA)))
    ga -- T --> gat(((GAT)))
```

*Trie of the toy primers ACGT, ACGA, ACT, GAT, GA (invented). Double circles are terminal nodes; GA is terminal although it has a child, because GA is a prefix of GAT.*

### Invariants and operations

Each node is identified with the string spelled from the root to it, and keeps:

1. **Unique labels**: at most one child per symbol, so the path spelling a string is unique if it exists.
2. **Prefix-closure**: the nodes are exactly the prefixes of the stored strings, the root being the empty prefix.
3. **Membership**: $s \in \mathcal{P}$ if and only if the path spelling $s$ exists and ends at a terminal node.

| Operation | Cost (child lookup in $O(1)$) |
|---|---|
| insert $s$ | $O(\lvert s \rvert)$: walk the existing prefix, create the rest |
| search $s$ | $O(\lvert s \rvert)$, independent of $\lvert \mathcal{P} \rvert$ |
| all strings with prefix $p$ | $O(\lvert p \rvert + \text{size of the subtree})$, output in sorted order if children are visited in symbol order |
| delete $s$ | $O(\lvert s \rvert)$: unmark, then prune childless non-terminal nodes upwards |
| build $\mathcal{P}$ | $O(\sum_i \lvert p_i \rvert)$ |

The number of nodes is the number of distinct prefixes, at most $1 + \sum_i |p_i|$, with equality when no two patterns share a first symbol. The toy trie has 10 nodes for a total length of 16.

### Representing children

The cost of a child lookup depends on the alphabet $\Sigma$:

- **array of $|\Sigma|$ slots**: $O(1)$ lookup, $|\Sigma|$ pointers per node; natural for DNA ($|\Sigma| = 4$), wasteful for 20 amino acids or bytes;
- **hash map** (a Python `dict`): expected $O(1)$, only existing children stored, large constant per node;
- **sorted list**: $O(\log |\Sigma|)$ by [[Binary Search]], compact.

For DNA, a whole trie fits in one integer array of shape (nodes, 4), child $c$ of node $u$ at `child[u][c]`, 0 meaning "absent": 16 bytes per node with 32-bit integers.

### A sorted array is often enough

For a **static** set, a sorted list answers prefix queries with two binary searches: the strings beginning with $p$ form one contiguous run, from $p$ itself to the first string $\ge$ $p$ with its last symbol incremented (Exercise 3). That costs $O(|p| \log |\mathcal{P}|)$ for the searches, little memory, and no pointers. The trie earns its place when the set changes, when one walk must test many patterns at every text position, or when the walk itself is the algorithm (mismatch-tolerant search, Aho-Corasick).

## Advanced (L3)

- **Compressed tries.** Replacing each chain of single-child, non-terminal nodes by one edge labeled with a string leaves, for $k$ strings of which none is a prefix of another, $k$ leaves and at most $k - 1$ branching internal nodes: at most $2k - 1$ nodes, whatever the string lengths (each internal node has at least two children, and a tree with $k$ leaves has at most $k - 1$ such nodes).
- **Suffix tries and suffix trees.** The suffix trie of a text of length $n$ can have $\Theta(n^2)$ nodes, one per distinct substring, which is why it is not used as such.[^compeau-mut] Appending a terminator `$` makes every suffix end at a leaf; compressing unary paths and storing each edge label as a pair of positions in the text, instead of a copy of the substring, brings the size to $O(n)$: the suffix tree ([[Suffix Tree]]).[^gusfield][^compeau-mut]
- **Keyword tree to automaton.** Aho-Corasick adds to every node a failure link to the longest proper suffix of its string that is also a node, so that a mismatch never restarts from the root; matching then runs in time linear in the text plus the number of occurrences ([[Aho-Corasick Algorithm]]).[^gusfield]
- **Approximate search.** A depth-first walk that carries a mismatch budget explores only the branches still within $d$ substitutions: [[Hamming Distance]] search for barcodes (Exercise 4). Its cost grows with the number of nodes within distance $d$ of the query, roughly $|\Sigma|^d$ times the depth in the worst case, so it suits short keys and small $d$.
- **Memory is the price.** On 100,000 random 12-mers (toy), a `dict`-per-node trie needs about 205 bytes per node and 4.5 nodes per $k$-mer, 927 bytes per $k$-mer, against about 95 for a `set` of strings and 61 for a sorted list (measured in the Computational representation). Random $k$-mers share little beyond the first 8 or 9 levels, so the trie only pays off when prefixes are shared, or as a flat integer array (72 bytes per $k$-mer here). For dense sets of short $k$-mers, direct addressing by the base-4 value beats any tree ([[K-mer]], [[Hash Table]]).

## Mathematical representation

- Alphabet $\Sigma$, patterns $\mathcal{P} = \{p_1, \dots, p_k\} \subset \Sigma^*$. Nodes: $V = \{u \in \Sigma^* : u \text{ is a prefix of some } p_i\}$, root $\varepsilon$; edges $u \xrightarrow{c} uc$ for $uc \in V$; terminal set $F = \mathcal{P}$.
- Size: $|V| = |\{\text{distinct prefixes}\}| \le 1 + \sum_i |p_i|$. For the set of all $4^\ell$ DNA strings of length $\ell$, the trie is the complete 4-ary tree with $\sum_{d=0}^{\ell} 4^d = (4^{\ell+1} - 1)/3$ nodes.
- Prefix query: $\{s \in \mathcal{P} : p \preceq s\}$ is the set of terminal descendants of node $p$; in a sorted list it is the interval $[\,p,\ p^{+})$, where $p^{+}$ is $p$ with its last symbol replaced by its successor.
- Compressed trie of a prefix-free set: $k$ leaves, at most $k - 1$ internal nodes, at most $2k - 1$ nodes.

## Computational representation

A trie with `dict` children, checked against Python's `set` and a brute-force prefix filter on random strings, including deletions:

```python
import random

class Trie:
    """Prefix tree over any alphabet: one dict of children per node, a flag where a string ends."""
    __slots__ = ("children", "terminal")
    def __init__(self):
        self.children, self.terminal = {}, False
    def insert(self, s):
        node = self
        for c in s:
            node = node.children.setdefault(c, Trie())
        node.terminal = True
    def _walk(self, s):
        node = self
        for c in s:
            node = node.children.get(c)
            if node is None:
                return None
        return node
    def __contains__(self, s):                  # O(|s|) child lookups, independent of the set size
        node = self._walk(s)
        return node is not None and node.terminal
    def with_prefix(self, p):
        """All stored strings starting with p, in lexicographic order: O(|p| + size of the subtree)."""
        node, out = self._walk(p), []
        def dfs(n, acc):
            if n.terminal:
                out.append("".join(acc))
            for c in sorted(n.children):
                acc.append(c)
                dfs(n.children[c], acc)
                acc.pop()
        if node is not None:
            dfs(node, list(p))
        return out
    def delete(self, s):
        """Unmark s and prune the nodes that no longer lead to any string."""
        path, node = [], self
        for c in s:
            if c not in node.children:
                return False
            path.append((node, c))
            node = node.children[c]
        if not node.terminal:
            return False
        node.terminal = False
        for parent, c in reversed(path):
            child = parent.children[c]
            if child.terminal or child.children:
                break
            del parent.children[c]
        return True
    def size(self):
        return 1 + sum(child.size() for child in self.children.values())

patterns = ["ACGT", "ACGA", "ACT", "GAT", "GA"]        # toy primers (invented)
t = Trie()
for s in patterns:
    t.insert(s)
print(t.size(), sum(map(len, patterns)) + 1, "GA" in t, "AC" in t, t.with_prefix("AC"))

rng = random.Random(5)                               # randomized test against Python's set (invented data)
words = {"".join(rng.choice("ACGT") for _ in range(rng.randint(1, 8))) for _ in range(3000)}
t2 = Trie()
for w in words:
    t2.insert(w)
probes = ["".join(rng.choice("ACGT") for _ in range(rng.randint(1, 8))) for _ in range(2000)]
assert all((q in t2) == (q in words) for q in probes)
assert all(t2.with_prefix(q) == sorted(w for w in words if w.startswith(q)) for q in probes[:300])
removed = sorted(words)[::2]
for w in removed:
    assert t2.delete(w)
assert all((w in t2) == (w not in removed) for w in words)
fresh = Trie()
for w in words.difference(removed):
    fresh.insert(w)
print(len(words), t2.size() == fresh.size(), fresh.size())
```

```text
10 17 True False ['ACGA', 'ACGT', 'ACT']
1732 True 2056
```

The toy trie has 10 nodes, below the bound $1 + 16 = 17$; `GA` is stored, `AC` is only a prefix. The 1,732 distinct random strings pass every membership and prefix test, and after deleting half of them, pruning leaves exactly the 2,056 nodes of a trie built from the survivors: no dead branch remains.

Memory of the same 100,000 random 12-mers (toy) in a `set`, a sorted list and the `dict` trie, with `tracemalloc`:

```python
import random, sys, tracemalloc

rng = random.Random(5)
kmers = list({"".join(rng.choice("ACGT") for _ in range(12)) for _ in range(100_000)})   # toy k-mers (invented)
for label, build in [("set of str", lambda: set(kmers)), ("sorted list", lambda: sorted(kmers))]:
    tracemalloc.start(); obj = build(); size = tracemalloc.get_traced_memory()[0]; tracemalloc.stop()
    print(f"{label:12} {size / 1e6:6.1f} MB (container only; the 100,000 str objects are shared)")
print("one 12-mer str:", sys.getsizeof(kmers[0]), "bytes")
tracemalloc.start(); tk = Trie()
for w in kmers:
    tk.insert(w)
size = tracemalloc.get_traced_memory()[0]; tracemalloc.stop()
nodes = tk.size()
print(f"dict trie    {size / 1e6:6.1f} MB, {nodes} nodes, {size / nodes:.0f} bytes/node, {size / len(kmers):.0f} bytes/k-mer")
print("flat 4-ary int32 trie:", nodes * 16 / 1e6, "MB")
print("complete trie of all 12-mers:", (4**13 - 1) // 3, "nodes")
```

```text
set of str      4.2 MB (container only; the 100,000 str objects are shared)
sorted list     0.8 MB (container only; the 100,000 str objects are shared)
one 12-mer str: 53 bytes
dict trie      92.5 MB, 450149 nodes, 205 bytes/node, 927 bytes/k-mer
flat 4-ary int32 trie: 7.202384 MB
complete trie of all 12-mers: 22369621 nodes
```

## Worked example

> [!example] Matching five primers against a text in one pass (toy data, invented)
> Text `TTGACGATACTGATTACGT`, patterns ACGT, ACGA, ACT, GAT, GA (the trie of the figure).
> 1. **At each start position $i$**, walk down the trie while the next text symbol labels a child; every terminal node reached is an occurrence starting at $i$.[^compeau-mut]
> 2. **Position 5** (`GATAC...`): G, then A reaches the terminal GA (report GA at 5), then T reaches the terminal GAT (report GAT at 5), then A has no child: stop.
> 3. **Position 3** (`ACGATA...`): A, C, G, A reaches ACGA; the walk continues but no child labels T after ACGA: stop.
> 4. **Compare** with five separate naive scans, counting symbol comparisons:
> ```python
> def trie_matching(text, trie):
>     """Slide each start position of text down the trie; report every pattern ending on the way."""
>     hits, steps = [], 0
>     for i in range(len(text)):
>         node, j = trie, i
>         while j < len(text) and text[j] in node.children:
>             node, j, steps = node.children[text[j]], j + 1, steps + 1
>             if node.terminal:
>                 hits.append((i, text[i:j]))
>     return hits, steps
>
> def naive_matching(text, pats):
>     hits, steps = [], 0
>     for p in pats:
>         for i in range(len(text) - len(p) + 1):
>             k = 0
>             while k < len(p) and text[i + k] == p[k]:
>                 k += 1
>             steps += min(k + 1, len(p))
>             if k == len(p):
>                 hits.append((i, p))
>     return sorted(hits), steps
>
> text = "TTGACGATACTGATTACGT"                            # toy text (invented)
> print(trie_matching(text, t))
> print(naive_matching(text, patterns))
> # ([(2, 'GA'), (3, 'ACGA'), (5, 'GA'), (5, 'GAT'), (8, 'ACT'), (11, 'GA'), (11, 'GAT'), (15, 'ACGT')], 22)
> # ([(2, 'GA'), (3, 'ACGA'), (5, 'GA'), (5, 'GAT'), (8, 'ACT'), (11, 'GA'), (11, 'GAT'), (15, 'ACGT')], 122)
> ```
> 5. **Read the result**: the same 8 occurrences, overlapping ones included, for 22 trie steps against 122 comparisons. The trie walk at each position is bounded by the longest pattern, so the total is $O(|\text{text}| \cdot \max_i |p_i|)$, independent of the number of patterns; Aho-Corasick removes the restart at each position.

## Common misconceptions

> [!warning] "A trie always saves memory because prefixes are shared"
> Only if the strings share prefixes. Each node costs a pointer structure: on random 12-mers the `dict` trie is 10 to 15 times larger than a `set` or a sorted list (Advanced).

> [!warning] "Lookup in a trie is $O(1)$, or $O(\log n)$"
> It is $O(|s|)$ child lookups, independent of the number of strings $n$, and each lookup costs $O(1)$, $O(\log |\Sigma|)$ or a hash depending on the child representation.

> [!warning] "A pattern is found when the walk reaches a leaf"
> GA is stored but its node is internal. Without terminal marks, or a terminator symbol such as `$` appended to every string,[^gusfield] a pattern that is a prefix of another is silently lost.

## Exercises

> [!question] Exercise 1 (L2)
> Draw the trie of GAT, GATTA, GC, CAT, CA. How many nodes does it have, which are terminal, and how does that compare with the bound $1 + \sum |p_i|$? Which strings does the prefix query "GA" return, and in which order?

> [!success]- Solution
> Nodes are the distinct prefixes: $\varepsilon$, G, GA, GAT, GATT, GATTA, GC, C, CA, CAT, so 10 nodes against the bound $1 + 15 = 16$ (the G and C branches are shared). Terminal: GAT, GATTA, GC, CA, CAT; GAT and CA are internal terminals. The query "GA" walks to node GA and lists its terminal descendants in symbol order: GAT, GATTA.

> [!question] Exercise 2 (L2)
> Store all $4^{12}$ DNA 12-mers in a flat trie (4 int32 children per node). Count the nodes and the bytes, and compare with a presence bit vector indexed by the base-4 value of the $k$-mer.

> [!success]- Solution
> The trie is the complete 4-ary tree of depth 12: $(4^{13} - 1)/3 = 22{,}369{,}621$ nodes (code above), $\times 16$ bytes $\approx 358$ MB. A bit vector of $4^{12} = 16{,}777{,}216$ bits takes 2 MB and tests membership with one index computation. When the set is dense in a small key space, direct addressing wins; tries win on sparse sets of long or variable-length strings with shared prefixes.

> [!question] Exercise 3 (L3, Python)
> Write `prefix_query_sorted(sorted_strings, p)` with two binary searches and check it against `with_prefix` on the random set of the Computational representation (after the deletions).

> [!success]- Solution
> ```python
> from bisect import bisect_left
> def prefix_query_sorted(sorted_strings, p):
>     """Strings starting with p lie in [p, p with its last symbol incremented): two binary searches."""
>     lo = bisect_left(sorted_strings, p)
>     hi = bisect_left(sorted_strings, p[:-1] + chr(ord(p[-1]) + 1))
>     return sorted_strings[lo:hi]
>
> L = sorted(words.difference(removed))           # t2 holds the words left after the deletions
> print(all(prefix_query_sorted(L, q) == t2.with_prefix(q) for q in probes), prefix_query_sorted(sorted(patterns), "AC"))
> # True ['ACGA', 'ACGT', 'ACT']
> ```
> Every string $s$ with prefix $p$ satisfies $p \le s < p^{+}$ in lexicographic order, and every string in that interval starts with $p$: the run is contiguous. The function requires a non-empty $p$ (for the empty prefix, return the whole list).

> [!question] Exercise 4 (L3, Python)
> Toy barcodes (invented): S1 ACGTAC, S2 TGCAGT, S3 GATCCA, S4 CTAGTG. Assign reads by their first 6 bases with at most one mismatch, using a depth-first walk of the barcode trie with a mismatch budget. Then add S5 ACGTTG and look up ACGTAG. Explain the role of the minimum pairwise distance.

> [!success]- Solution
> ```python
> from itertools import combinations
> def hamming_search(trie, s, d):
>     """Stored strings of length len(s) within Hamming distance d of s: DFS with a mismatch budget."""
>     out, visited = [], 0
>     def dfs(node, i, budget, acc):
>         nonlocal visited
>         visited += 1
>         if i == len(s):
>             if node.terminal:
>                 out.append(("".join(acc), d - budget))
>             return
>         for c, child in node.children.items():
>             cost = c != s[i]
>             if cost <= budget:
>                 acc.append(c)
>                 dfs(child, i + 1, budget - cost, acc)
>                 acc.pop()
>     dfs(trie, 0, d, [])
>     return out, visited
>
> barcodes = {"ACGTAC": "S1", "TGCAGT": "S2", "GATCCA": "S3", "CTAGTG": "S4"}   # toy barcodes (invented)
> def min_distance(codes):
>     return min(sum(a != b for a, b in zip(x, y)) for x, y in combinations(codes, 2))
> bt = Trie()
> for b in barcodes:
>     bt.insert(b)
> print("min pairwise distance:", min_distance(barcodes))
> for read in ["ACGTACTTGA", "ACTTACGGCA", "GATCGGATTC"]:                       # toy reads (invented)
>     hits, visited = hamming_search(bt, read[:6], 1)
>     print(read, [(barcodes[b], mm) for b, mm in hits], visited)
> bt.insert("ACGTTG"); barcodes["ACGTTG"] = "S5"
> print("with S5:", min_distance(barcodes), hamming_search(bt, "ACGTAG", 1)[0])
> # min pairwise distance: 6
> # ACGTACTTGA [('S1', 0)] 10
> # ACTTACGGCA [('S1', 1)] 10
> # GATCGGATTC [] 9
> # with S5: 2 [('ACGTAC', 1), ('ACGTTG', 1)]
> ```
> The third read is 2 mismatches from S3 and stays unassigned. If every pair of barcodes is at distance at least $2d + 1$, two barcodes within $d$ of the same read would be within $2d$ of each other (triangle inequality), so assignment with $d$ mismatches is unambiguous; with $d = 1$ that needs a minimum distance of 3. S5 is at distance 2 from S1, and ACGTAG is 1 mismatch from both: ambiguous, so the read must be discarded.

## Mastery checklist

- [ ] 1 Recognized: I can define a trie, a terminal node and the keyword tree, and say what queries it answers.
- [ ] 2 Understood: I can state the three invariants, the node bound, the costs, and when a sorted array or a hash table is the better choice.
- [ ] 3 Practiced: I can implement insert, search, prefix listing and pruning deletion with randomized tests, and the one-pass matching of many patterns (Rosalind's trie construction problem is a good check).[^rosalind]
- [ ] 4 Applied: I demultiplexed or screened real reads against a set of barcodes or adapters with a trie and a mismatch budget, and measured its memory.
- [ ] 5 Explained: I can explain how compressing the suffix trie gives the suffix tree, how failure links give Aho-Corasick, and the memory price of pointer-based tries.

## References

[^compeau-mut]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Locate Disease-Causing Mutations?": herding patterns into a trie, trie construction and matching of many patterns in one pass, suffix tries and their compression into suffix trees.
[^gusfield]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], parts on exact matching with a set of patterns (keyword trees, Aho-Corasick) and on suffix trees (terminal symbol, compressed edges labeled by index pairs, linear size).
[^rosalind]: [[Rosalind]], problem BA9A "Construct a Trie from a Collection of Patterns": the trie as a directed tree, built by adding the patterns one at a time.
