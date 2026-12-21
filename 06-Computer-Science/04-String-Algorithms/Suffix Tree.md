---
aliases:
  - Compact Suffix Trie
  - Suffix Trie
  - Generalized Suffix Tree
  - Arbre des suffixes
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Trie]]"
  - "[[Tree (Data Structure)]]"
  - "[[String]]"
  - "[[Exact Pattern Matching]]"
  - "[[Big O Notation]]"
related:
  - "[[Suffix Array]]"
  - "[[Burrows-Wheeler Transform]]"
  - "[[Ukkonen's Algorithm]]"
  - "[[Longest Common Prefix Array]]"
  - "[[Aho-Corasick Algorithm]]"
  - "[[Longest Common Subsequence]]"
  - "[[Space Complexity]]"
  - "[[Read Mapping]]"
  - "[[Repeat Masking]]"
projects:
  - "[[05-sequence-search]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Algorithms on Strings, Trees, and Sequences (Gusfield)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Weiner 1973 - Linear Pattern Matching Algorithms]]"
  - "[[Manber 1993 - Suffix Arrays - A New Method for On-Line String Searches]]"
---

# Suffix Tree

> [!abstract]
> A suffix tree is the trie of all suffixes of a text with every non-branching chain merged into one edge: it has at most $2n + 1$ nodes, and once built it tells whether any pattern occurs in $O(m)$ time, lists its occurrences, and exposes the repeats of the text as its internal nodes.

## Definition

Let $S$ be a string of length $n$ followed by a terminal symbol `$` that occurs nowhere else. The **suffix tree** of $S$ is a rooted tree with exactly $n + 1$ leaves, numbered by the start positions $0, \dots, n$ of the suffixes of $S\$$, such that every internal node other than the root has at least two children, every edge is labelled with a nonempty substring of $S\$$, no two edges leaving a node start with the same letter, and the concatenation of the labels on the path from the root to leaf $i$ spells the suffix $S[i..n]$.[^gusfield] Weiner introduced the structure in 1973, built it in linear time and used it to solve several pattern-matching problems in linear time and space.[^weiner]

## Why it matters

- **Index once, query many times.** A read mapper aligns millions of reads to the same reference, so it pays to preprocess the reference instead of each read: Compeau and Pevzner motivate suffix tries, suffix trees, suffix arrays and the Burrows-Wheeler transform in exactly this way ([[Read Mapping]]).[^compeau] With the tree of the genome, "does this read occur?" costs time proportional to the read, not to the genome.[^gusfield]
- **Repeats are visible.** Every substring that occurs at least twice ends at or inside the edge above an internal node, so the longest repeat, all repeated k-mers or the multiplicity of a sequence are tree traversals. Repeats are what makes [[Read Mapping]] ambiguous and [[Genome Assembly]] hard, and what [[Repeat Masking]] hides.
- **Comparing sequences.** The tree of two concatenated sequences gives their longest common substring in linear time; Gusfield's chapter on first applications of suffix trees is a catalogue of such problems.[^gusfield7]
- **The ancestor of the practical indexes.** Its memory cost pushed genome tools to the [[Suffix Array]], three to five times smaller in practice,[^manber] then to the [[Burrows-Wheeler Transform]] and the [[FM-Index]]. Understanding the tree is the easiest way to understand what those flat structures emulate.
- In [[05-sequence-search]], a suffix tree of a small database is the step after the k-mer [[Inverted Index]]: it answers queries of any length, not only of length $k$.

## Core (L2)

### The terminal symbol

Append `$`, a letter absent from $S$, before indexing. Without it, a suffix can be a prefix of another suffix (`A` and `TA` are prefixes of `ATA` and `TATA` in `TATA`), so it ends in the middle of a path and gets no leaf: the tree would have fewer than $n + 1$ leaves and listing occurrences by leaves would miss some. With `$`, no suffix is a prefix of another, so each one ends at its own leaf.[^gusfield] Throughout this note `$` is also taken to be smaller than every letter, the convention that makes the [[Suffix Array]] read off the tree.

### From the suffix trie to the suffix tree

1. **Suffix trie.** Insert the $n + 1$ suffixes of $S\$$ into a [[Trie]], one letter per edge. Each node is a distinct substring, so the trie has one node per distinct substring of $S\$$ plus the root: at most $n(n+1)/2$ substrings of $S$, a bound almost reached by random DNA (Exercise 3).
2. **Compaction.** A node with a single child (a unary node) carries no decision: merge each chain of unary nodes into one edge labelled by the concatenated letters. Only the root, the branching nodes and the leaves remain.
3. **Labels as pointers.** An edge label is a substring of $S\$$, so store it as a pair of indices $[\mathit{start}, \mathit{end})$ into $S\$$. Each edge then costs $O(1)$ space whatever the length of its label.

![[suffix-trie-vs-suffix-tree.svg]]

### Size: at most $2n + 1$ nodes

There are $n + 1$ leaves. Every internal node has at least two children (the root too, since the edges `$` and $S[0]$ both leave it), and a tree in which each internal node has at least two children has fewer internal nodes than leaves. Hence at most $n$ internal nodes, at most $2n + 1$ nodes and $2n$ edges, each stored in $O(1)$: the tree takes $\Theta(n)$ space, while the trie it compacts can take $\Theta(n^2)$ (proof in the Mathematical representation).

### Queries

| Question | Method | Cost after construction |
|---|---|---|
| Is $P$ a substring of $S$? | Walk $P$ down from the root, letter by letter | $O(m)$ for a fixed alphabet[^gusfield] |
| Where does $P$ occur? | Walk $P$, then collect the leaves below the point reached | $O(m + \mathit{occ})$[^gusfield] |
| How many times? | Store the number of leaves at each node | $O(m)$ |
| Longest repeated substring | Deepest internal node, by number of letters from the root | $O(n)$ traversal |
| Longest common substring of $a$ and $b$ | Tree of $a\#b\$$; deepest node with leaves from both strings | $O(\lvert a \rvert + \lvert b \rvert)$[^gusfield7] |

The tree of several strings separated by distinct terminal symbols is a **generalized suffix tree**; its leaves record which string each suffix comes from.

**Naive construction.** Inserting the suffixes one by one, splitting an edge where the new suffix diverges, takes time proportional to the letters walked: $\Theta(n^2)$ in the worst case ($S = A^n$). On random DNA most walks stop after about $\log_4 n$ letters, because longer substrings are mostly unique, so the naive method is fast enough for teaching and testing. Linear-time constructions are the Stage 3 topic of [[Ukkonen's Algorithm]].

## Advanced (L3)

- **Linear time.** Weiner's 1973 construction already runs in linear time.[^weiner] The idea used by the classical linear algorithms is the **suffix link**: an internal node labelled $c\alpha$ ($c$ a letter) points to the node labelled $\alpha$, which lets the construction jump between consecutive suffixes instead of restarting from the root.[^gusfield] See [[Ukkonen's Algorithm]].
- **The alphabet hides in the constants.** "$O(m)$" assumes the child starting with a given letter is found in $O(1)$: an array of $\sigma$ pointers per node (fast, memory-hungry), a hash table (expected $O(1)$) or a sorted list ($O(\log \sigma)$ per step). For DNA with `$` and `N`, $\sigma = 6$ is small, but the pointers are paid at every node.
- **Memory is the real limit.** With 4-byte integers for an edge's start and length and for first-child and next-sibling links, a node costs 16 bytes; random DNA has about $1.62n$ nodes (measured below), so about 26 bytes per base, against 4 bytes for a [[Suffix Array]] (Exercise 4). Manber and Myers report that suffix arrays use three to five times less space than suffix trees in practice,[^manber] and this gap, more than any time bound, is why genome-scale tools moved to suffix arrays and then to the Burrows-Wheeler-based [[FM-Index]] ([[Space Complexity]]).
- **Emulation.** A suffix array with its [[Longest Common Prefix Array]] reproduces the traversals of the tree (internal nodes become intervals of the array), which keeps the algorithms of this note at a fraction of the memory.

## Mathematical representation

- $\Sigma$ is the alphabet, $\$ \notin \Sigma$, and $S\$ = s_0 s_1 \dots s_n$ with $s_n = \$$. The suffix starting at $i$ is $S_i = s_i \dots s_n$, $0 \le i \le n$.
- For a node $v$, the **path label** $L(v)$ is the concatenation of the edge labels from the root to $v$, and the **string depth** is $d(v) = \lvert L(v) \rvert$.
- **Substrings are paths.** $P$ is a substring of $S$ iff $P$ is a prefix of some suffix $S_i$ iff a path from the root spells $P$ (ending at a node or inside an edge). The occurrences of $P$ are the labels of the leaves below the end of that path: $\mathrm{Occ}(P) = \{ i : \text{leaf } i \text{ lies below the locus of } P \}$.
- **Size bound.** Let $N$ be the number of nodes, $I$ the number of internal nodes, so $N = I + (n + 1)$. A tree has $N - 1$ edges, and each internal node has at least 2 children, so $N - 1 \ge 2I$. Substituting $I = N - n - 1$ gives $N - 1 \ge 2N - 2n - 2$, that is $N \le 2n + 1$ and $I \le n$. For $S = A^n$ the tree is a caterpillar with $I = n$: the bound is tight.
- **Repeats are internal nodes.** If $v$ is internal and not the root, $L(v)$ occurs at least twice (at least two leaves below) and is followed by two different letters. Conversely a substring occurring at least twice with two different right extensions is the label of an internal node. The longest repeated substring is right-maximal (if all its occurrences were followed by the same letter, a longer repeat would exist), so it is $L(v)$ for the internal $v$ maximizing $d(v)$.
- **Longest common substring.** For $T = a\#b\$$ with distinct terminal symbols absent from $a$ and $b$, a leaf $i$ belongs to $a$ if $i \le \lvert a \rvert$ and to $b$ otherwise. The answer is $L(v)$ for the deepest internal $v$ with leaves of both kinds; no internal label contains `#` or `$`, since a substring containing a unique symbol occurs only once.

## Computational representation

A node keeps a dictionary from first letter to edge, an edge is `[start, end, child]` with label `s[start:end]`, and a leaf stores the start of its suffix. The first block builds the trie and the tree naively and counts their nodes on random DNA (invented, seeded):

```python
import random


def suffix_trie(s: str) -> dict:
    """Naive suffix trie: insert every suffix letter by letter (s ends with a unique '$')."""
    root = {}
    for i in range(len(s)):
        node = root
        for c in s[i:]:
            node = node.setdefault(c, {})
    return root


class Node:
    __slots__ = ("children", "leaf")

    def __init__(self, leaf=None):
        self.children = {}   # first letter -> [start, end, child]; the edge spells s[start:end]
        self.leaf = leaf     # start of the suffix for a leaf, None for an internal node


def suffix_tree(s: str) -> Node:
    """Naive O(n^2) construction: insert the suffixes one by one, splitting edges."""
    n, root = len(s), Node()
    for i in range(n):
        node, j = root, i                          # s[j:] is the part of suffix i left to place
        while True:
            edge = node.children.get(s[j])
            if edge is None:                       # no edge starts with s[j]: hang a new leaf
                node.children[s[j]] = [j, n, Node(leaf=i)]
                break
            start, end, child = edge
            k = 0
            while k < end - start and s[start + k] == s[j + k]:
                k += 1
            if k == end - start:                   # whole edge matched: go down
                node, j = child, j + k
                continue
            mid = Node()                           # mismatch inside the edge: split it at k
            mid.children[s[start + k]] = [start + k, end, child]
            mid.children[s[j + k]] = [j + k, n, Node(leaf=i)]
            edge[1], edge[2] = start + k, mid
            break
    return root


def count_trie_nodes(trie: dict) -> int:
    stack, count = [trie], 0
    while stack:
        node = stack.pop()
        count += 1
        stack.extend(node.values())
    return count


def tree_nodes(root: Node):
    """Yield (node, string depth, end of its path label in s) in depth-first order."""
    stack = [(root, 0, 0)]
    while stack:
        v, depth, end = stack.pop()
        yield v, depth, end
        for start, stop, child in v.children.values():
            stack.append((child, depth + stop - start, stop))


random.seed(1)
for n in (100, 200, 400, 800):
    s = "".join(random.choice("ACGT") for _ in range(n)) + "$"
    trie = count_trie_nodes(suffix_trie(s))
    nodes = list(tree_nodes(suffix_tree(s)))
    internal = sum(v.leaf is None for v, _, _ in nodes)
    print(f"n={n:4d}  trie nodes={trie:7d}  tree nodes={len(nodes):5d}  internal={internal}")
s = "A" * 800 + "$"
print("A^800:", count_trie_nodes(suffix_trie(s)), "trie nodes,",
      len(list(tree_nodes(suffix_tree(s)))), "tree nodes")
```

```text
n= 100  trie nodes=   4906  tree nodes=  164  internal=63
n= 200  trie nodes=  19703  tree nodes=  329  internal=128
n= 400  trie nodes=  79206  tree nodes=  653  internal=252
n= 800  trie nodes= 318030  tree nodes= 1289  internal=488
A^800: 1602 trie nodes, 1601 tree nodes
```

Doubling $n$ multiplies the trie by 4 (close to $n^2/2$) and the tree by 2 (about $1.6n$ nodes). The repetitive string $A^{800}$ has a small trie, since it has few distinct substrings, and a tree that reaches the bound $2n + 1 = 1601$ exactly. The queries, continuing the same session:

```python
def occurrences(root: Node, s: str, p: str) -> list[int]:
    """Walk p down from the root, then collect the leaves below: O(m + occ) for a fixed alphabet."""
    node, j = root, 0
    while j < len(p):
        edge = node.children.get(p[j])
        if edge is None:
            return []                              # fell off the tree: p is not a substring
        start, end, child = edge
        k = min(end - start, len(p) - j)
        if s[start:start + k] != p[j:j + k]:
            return []
        node, j = child, j + k
    return sorted(v.leaf for v, _, _ in tree_nodes(node) if v.leaf is not None)


def longest_repeat(root: Node, s: str) -> str:
    """Path label of the deepest internal node: the longest substring occurring twice or more."""
    depth, end = max((d, e) for v, d, e in tree_nodes(root) if v.leaf is None)
    return s[end - depth:end]


def longest_common_substring(a: str, b: str) -> str:
    """Deepest node of the generalized suffix tree of a#b$ having leaves of both strings."""
    s = a + "#" + b + "$"
    best = (0, 0)                                  # (string depth, end of path label)

    def origin_mask(v, depth, end):                # 1: a leaf of a below, 2: a leaf of b below
        nonlocal best
        if v.leaf is not None:
            return 1 if v.leaf <= len(a) else 2
        mask = 0
        for start, stop, child in v.children.values():
            mask |= origin_mask(child, depth + stop - start, stop)
        if mask == 3 and depth > best[0]:
            best = (depth, end)
        return mask

    origin_mask(suffix_tree(s), 0, 0)
    depth, end = best
    return s[end - depth:end]


s = "TTAGTTAC$"
root = suffix_tree(s)
print(occurrences(root, s, "TA"), occurrences(root, s, "TTA"), occurrences(root, s, "GA"))
print(longest_repeat(root, s))
print(longest_common_substring("GATTACAGG", "CCTTACAT"))


def naive_matches(text, p):
    return [i for i in range(len(text) - len(p) + 1) if text[i:i + len(p)] == p]


random.seed(7)
g = "".join(random.choice("ACGT") for _ in range(5000))
tree = suffix_tree(g + "$")
queries = ["".join(random.choice("ACGT") for _ in range(k)) for k in (3, 5, 8) for _ in range(100)]
print(all(occurrences(tree, g + "$", q) == naive_matches(g, q) for q in queries))
```

```text
[1, 5] [0, 4] []
TTA
TTACA
True
```

The last line checks 300 random queries against the naive algorithm of [[Exact Pattern Matching]], the test oracle of every index. The path label of a node is recovered as `s[end - depth:end]`: each edge's indices point into a suffix whose earlier letters spell the parent's label.

## Worked example

> [!example] The suffix tree of `TTAGTTAC$` (invented)
> 1. **Suffixes**: 0 `TTAGTTAC$`, 1 `TAGTTAC$`, 2 `AGTTAC$`, 3 `GTTAC$`, 4 `TTAC$`, 5 `TAC$`, 6 `AC$`, 7 `C$`, 8 `$`.
> 2. **Group by first letter at the root.** `$`, `C` and `G` start one suffix each: three leaves (8, 7, 3). `A` starts suffixes 2 and 6, which diverge after one letter (`G` vs `C`): an internal node of depth 1. `T` starts 0, 1, 4, 5: an internal node, below which `TA` (suffixes 0 and 4) and `A` (suffixes 1 and 5) each diverge on `G` vs `C`.
> 3. **The tree** (edge labels, leaf numbers in brackets, string depth of internal nodes in parentheses):
> ```text
> root
> ├── $ [8]
> ├── A (1)
> │   ├── C$ [6]
> │   └── GTTAC$ [2]
> ├── C$ [7]
> ├── GTTAC$ [3]
> └── T (1)
>     ├── A (2)
>     │   ├── C$ [5]
>     │   └── GTTAC$ [1]
>     └── TA (3)
>         ├── C$ [4]
>         └── GTTAC$ [0]
> ```
> 4. **Size**: 5 internal nodes and 9 leaves, 14 nodes $\le 2n + 1 = 17$.
> 5. **Query `TA`**: root → edge `T` → edge `A`; the locus is the node of depth 2, whose leaves are 1 and 5. **Query `GA`**: the edge `GTTAC$` continues with `T`, not `A`: no occurrence, after 2 letter comparisons.
> 6. **Longest repeat**: the deepest internal node has depth 3, label `TTA`, leaves 0 and 4. The code above prints the same answers.

## Common misconceptions

> [!warning] "A tree of all suffixes needs quadratic space"
> The suffixes have total length $\Theta(n^2)$, and so does the suffix trie. The suffix tree has at most $2n + 1$ nodes and stores each label as two indices into the text, so it takes $\Theta(n)$ space. The constant is large, though (Advanced).

> [!warning] "Repetitive sequences make the suffix tree blow up"
> Its node count never exceeds $2n + 1$, whatever the text; $A^n$ reaches that bound and stays linear. Repeats hurt the **naive construction time**, $\Theta(n^2)$ on $A^n$, not the size. The suffix trie is the opposite: it is largest for random-looking text with many distinct substrings.

> [!warning] "Longest common substring is the same as longest common subsequence"
> A substring is contiguous and is found in linear time with a generalized suffix tree; a subsequence may skip letters and needs [[Dynamic Programming]] in $O(\lvert a \rvert \lvert b \rvert)$ ([[Longest Common Subsequence]]).

## Exercises

> [!question] Exercise 1 (L2)
> Build by hand the suffix tree of `CAGCA$`. How many nodes does it have, compared with its suffix trie? What is the longest repeat? Which suffixes would lose their leaf without the `$`?

> [!success]- Solution
> Suffixes: 0 `CAGCA$`, 1 `AGCA$`, 2 `GCA$`, 3 `CA$`, 4 `A$`, 5 `$`. Root edges: `$` [5]; `A` to a node with `$` [4] and `GCA$` [1]; `CA` to a node with `$` [3] and `GCA$` [0]; `GCA$` [2]. That is 3 internal nodes and 6 leaves, 9 nodes, against 19 for the suffix trie (the code prints the same counts). The longest repeat is `CA`, the deepest internal node (depth 2, leaves 0 and 3). Without `$`, the suffixes `CA` and `A` are prefixes of `CAGCA` and `AGCA`: they would end at internal nodes, with no leaf.

> [!question] Exercise 2 (L2)
> Explain why the generalized tree of $a$ and $b$ is built on `a#b$` with two different separators. Compare the answer of `longest_common_substring("CCA", "A")` with the longest repeat of `CCA$A$`, where the same separator is used twice.

> [!success]- Solution
> With distinct separators each appears once, so no internal node (a substring occurring twice) can contain one, and the common substrings found are genuine: the function returns `A`. In `CCA$A$`, the string `A$` occurs twice (at 2 and 4), so it would be reported as a common substring of length 2 although $b$ = `A` has no `$`. The separators must also be absent from $a$ and $b$, which is why a DNA tool cannot use `N` as a separator.

> [!question] Exercise 3 (L3, Python)
> Show that the number of distinct nonempty substrings of $S$ equals the total length of the edge labels of the suffix tree of $S\$$ minus $n + 1$. Check it against a brute-force count, then apply it to 2000 random bases (seed 3) and compare with $n(n+1)/2$.

> [!success]- Solution
> Each point on a path of the tree (each letter of each edge label) ends one distinct substring of $S\$$: the trie nodes are exactly these points. Substrings containing `$` end with it, and each leaf edge contains exactly one of them (its last letter), so subtract the $n + 1$ leaves.
> ```python
> def distinct_substrings(s: str) -> int:
>     root = suffix_tree(s + "$")
>     total = sum(stop - start for v, _, _ in tree_nodes(root) for start, stop, _ in v.children.values())
>     return total - (len(s) + 1)
>
> for t in ("TTAGTTAC", "AAAA", "ACGT"):
>     brute = len({t[i:j] for i in range(len(t)) for j in range(i + 1, len(t) + 1)})
>     print(t, distinct_substrings(t), brute)
> random.seed(3)
> r = "".join(random.choice("ACGT") for _ in range(2000))
> print(distinct_substrings(r), 2000 * 2001 // 2)
> ```
> Output: `TTAGTTAC 29 29`, `AAAA 4 4`, `ACGT 10 10`, then `1991761 2001000`. Random DNA has 99.5 % of the maximum: almost every substring longer than a few letters is unique, which is why its suffix trie is quadratic.

> [!question] Exercise 4 (L3)
> On random DNA the code finds 4968 internal nodes for $n = 8000$ (12,969 nodes in all). Assuming 16 bytes per node (four 4-byte fields), estimate the suffix tree of a $3.055 \times 10^9$ bp genome and compare it with a suffix array of 4-byte entries. Is the estimate consistent with the published ratio?

> [!success]- Solution
> Nodes per base: $12{,}969 / 8000 \approx 1.62$, so $1.62 \times 16 \approx 26$ bytes per base, about $26 \times 3.055 \times 10^9 \approx 79$ GB, before suffix links, leaf numbers or the text. A suffix array takes 4 bytes per base, 12.2 GB ([[Space Complexity]]): a ratio of about 6.5. Manber and Myers report three to five times less space for suffix arrays in practice;[^manber] engineered tree layouts are more compact than this naive one, but neither fits a 16 GB workstation, which is the case for the [[FM-Index]].

## Mastery checklist

- [ ] 1 Recognized: I can define a suffix tree and say why the text gets a terminal symbol.
- [ ] 2 Understood: I can derive the tree from the suffix trie by compaction, prove the $2n + 1$ bound and explain how substring, repeat and common-substring queries work.
- [ ] 3 Practiced: I can build the tree naively in Python with index-pair labels, answer the queries and test them against naive matching.
- [ ] 4 Applied: I indexed a real sequence database in [[05-sequence-search]] and measured the tree's memory per base against a [[Suffix Array]].
- [ ] 5 Explained: I can explain suffix links and linear construction, the alphabet and memory constants, and why genome tools emulate the tree with suffix arrays and the [[FM-Index]].

## References

[^gusfield]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], suffix-tree part: definition, construction (including suffix links) and exact matching with suffix trees.
[^gusfield7]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], ch. 7 "First Applications of Suffix Trees" (generalized suffix trees, longest common substring).
[^weiner]: [[Weiner 1973 - Linear Pattern Matching Algorithms]], 14th Annual Symposium on Switching and Automata Theory, pp. 1-11.
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Locate Disease-Causing Mutations?" (suffix tries and trees, suffix arrays, Burrows-Wheeler transform, read mapping).
[^manber]: [[Manber 1993 - Suffix Arrays - A New Method for On-Line String Searches]], abstract (suffix arrays use three to five times less space than suffix trees in practice).
