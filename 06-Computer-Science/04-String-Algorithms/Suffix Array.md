---
aliases:
  - SA
  - Sorted Suffix Array
  - Tableau des suffixes
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Suffix Tree]]"
  - "[[Binary Search]]"
  - "[[Sorting]]"
  - "[[Array]]"
  - "[[Exact Pattern Matching]]"
related:
  - "[[Radix Sort]]"
  - "[[Space Complexity]]"
  - "[[Burrows-Wheeler Transform]]"
  - "[[Longest Common Prefix Array]]"
  - "[[Suffix Array Construction]]"
  - "[[FM-Index]]"
  - "[[Inverted Index]]"
  - "[[Read Mapping]]"
projects:
  - "[[05-sequence-search]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Manber 1993 - Suffix Arrays - A New Method for On-Line String Searches]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Algorithms on Strings, Trees, and Sequences (Gusfield)]]"
  - "[[Kärkkäinen 2003 - Simple Linear Work Suffix Array Construction]]"
  - "[[Langmead 2009 - Ultrafast and Memory-Efficient Alignment of Short DNA Sequences to the Human Genome]]"
---

# Suffix Array

> [!abstract]
> A suffix array lists the start positions of all suffixes of a text in alphabetical order; the occurrences of any pattern then form one contiguous block, found by two binary searches in $O(m \log n)$, with one integer per base instead of the many pointers of a suffix tree.

## Definition

The **suffix array** of a text $S$ of length $n$, terminated by a symbol `$` smaller than every letter and absent from $S$, is the array $\mathrm{SA}[0..n]$ of the start positions of the $n + 1$ suffixes of $S\$$, sorted in lexicographic order of the suffixes. Manber and Myers introduced it in 1993 as a structure for on-line string search that answers the same substring queries as a [[Suffix Tree]] by binary search, with three to five times less space in practice.[^manber]

## Why it matters

- **A suffix tree in one integer per base.** The array holds $n + 1$ positions and nothing else: 4 bytes per base while positions fit in 32 bits. The tree it replaces needs several pointers per node ([[Suffix Tree#Advanced (L3)]]).[^manber]
- **Queries of any length.** A k-mer [[Inverted Index]] answers only queries of its fixed length $k$; the suffix array answers patterns of any length with the same structure, which is why it is the natural next index in [[05-sequence-search]]. Compeau and Pevzner present it as the memory-saving step from suffix trees towards the indexes used for [[Read Mapping]].[^compeau]
- **Counting without listing.** All occurrences of a pattern sit in one interval of the array, so the count is the interval's width. The [[FM-Index]] computes the same interval with a different procedure, and the [[Burrows-Wheeler Transform]] is read directly off the suffix array.
- **Still too big for a laptop at genome scale.** For a human genome a 4-byte suffix array takes 12.2 GB, against about 1.3 GB for Bowtie's Burrows-Wheeler index ([[Space Complexity]]).[^langmead] Knowing the suffix array is knowing what that index compresses.

## Core (L2)

### Sorted suffixes of a small text

For the invented text `TTAGTTAC$` (the running example of [[Suffix Tree#Worked example]]):

```text
 k   SA[k]   suffix S[SA[k]..]
 0     8     $
 1     6     AC$
 2     2     AGTTAC$
 3     7     C$
 4     3     GTTAC$
 5     5     TAC$
 6     1     TAGTTAC$
 7     4     TTAC$
 8     0     TTAGTTAC$
```

Only the column `SA[k]` is stored; the suffixes are read from the text when needed. Reading the leaves of the suffix tree from left to right, with the children of each node ordered by their first letter, gives the same sequence 8, 6, 2, 7, 3, 5, 1, 4, 0: the suffix array is the list of leaves of the tree, without the tree.

### Construction by sorting

The definition is an algorithm: sort the positions $0..n$ with the suffixes as keys. A comparison of two suffixes stops at their first difference, so a comparison sort costs $O(n \log n)$ comparisons of up to $O(n)$ letters each: $O(n^2 \log n)$ in the worst case, reached on repetitive text such as $A^n$ ([[Sorting]]). On random DNA most comparisons stop after a few letters. Faster constructions (prefix doubling with [[Radix Sort]], then linear time) are the topic of [[Suffix Array Construction]].

### Search: the occurrences form one block

A pattern $P$ of length $m$ occurs at position $i$ iff $P$ is a prefix of the suffix starting at $i$. Since the suffixes are sorted, the suffixes beginning with $P$ are consecutive in the array (proof in the Mathematical representation). Two [[Binary Search|binary searches]] locate the block $[\mathit{lo}, \mathit{hi})$:

- $\mathit{lo}$ = first rank whose suffix, cut to $m$ letters, is $\ge P$;
- $\mathit{hi}$ = first rank whose suffix, cut to $m$ letters, is $> P$.

Then the count is $\mathit{hi} - \mathit{lo}$ and the occurrences are $\mathrm{SA}[\mathit{lo}..\mathit{hi})$. Each step of a binary search compares $P$ with one suffix, at most $m$ letter comparisons, so a search costs $O(m \log n)$.[^manber][^compeau]

### Memory against a suffix tree

| Index of a text of $n$ bases | Bytes per base | Human genome, one strand ($3.055 \times 10^9$ bp) |
|---|---:|---:|
| Text, one byte per base | 1 | 3.1 GB |
| Suffix array, 4-byte entries ($n + 1 \le 2^{32}$) | 4 | 12.2 GB |
| Suffix tree, compact 16-byte nodes (estimate) | about 26 | about 79 GB |

The tree estimate is derived in [[Suffix Tree]] (Exercise 4); Manber and Myers measured a factor of three to five in favour of the array.[^manber] Gusfield presents the array as a space-saving alternative to the tree.[^gusfield] What the array loses is the tree's internal nodes: search costs $O(m \log n)$ instead of $O(m)$ until the [[Longest Common Prefix Array]] puts that information back.

```mermaid
flowchart LR
    A[Suffix trie<br/>quadratic size] -->|merge unary chains| B[Suffix tree<br/>at most 2n+1 nodes]
    B -->|leaves in alphabetical order| C[Suffix array<br/>n+1 integers]
    C -->|plus LCP array| B2[Emulated suffix tree]
    C -->|letter before each suffix| D[Burrows-Wheeler transform]
    D -->|rank tables and sampled SA| E[FM-index]
```

## Advanced (L3)

- **Faster search.** Keeping the longest common prefixes between the pattern and the current bounds avoids re-reading matched letters, and with precomputed longest-common-prefix values the search takes $O(m + \log n)$.[^manber] See [[Longest Common Prefix Array]].
- **Construction bounds.** Manber and Myers built the array in $O(n \log n)$ worst-case time, and in $O(n)$ expected time with an augmented algorithm.[^manber] Prefix doubling sorts by the first $2^h$ letters in round $h$, each round being a radix sort of rank pairs ([[Radix Sort]]). Kärkkäinen and Sanders' skew algorithm sorts the suffixes at positions $i \bmod 3 \ne 0$ recursively, then the rest, then merges, in linear time;[^karkkainen] its recurrence $T(n) = T(2n/3) + O(n)$ is a case of [[Divide and Conquer]].
- **Tree emulation.** An internal node of the suffix tree with label $\alpha$ is exactly the interval of suffixes starting with $\alpha$, and its string depth is the minimum of the adjacent LCP values inside that interval. With the LCP array, bottom-up traversals of the tree (repeats, common substrings) therefore run on the array ([[Longest Common Prefix Array]]).
- **Both strands.** A read can come from either strand ([[Reverse Complement]]). Either index $S$ and search $P$ and $\mathrm{rc}(P)$, or index $S \# \mathrm{rc}(S) \$$ and search once: the second doubles the array and, for a human genome, pushes positions past $2^{32}$ (Exercise 5).
- **Toward compressed indexes.** The [[Burrows-Wheeler Transform]] is $L[k] = S[\mathrm{SA}[k] - 1]$, and the [[FM-Index]] keeps only a sample of the suffix array to turn intervals back into positions.

## Mathematical representation

- $\Sigma$ is ordered and $\$ < c$ for every $c \in \Sigma$. $S\$ = s_0 \dots s_n$, and $S_i = s_i \dots s_n$ is the suffix starting at $i$. Two different suffixes are never equal (different lengths, one `$` each), so lexicographic order $<$ ranks them strictly.
- $\mathrm{SA}$ is the permutation of $\{0, \dots, n\}$ with $S_{\mathrm{SA}[0]} < S_{\mathrm{SA}[1]} < \dots < S_{\mathrm{SA}[n]}$. Its inverse, the **rank array**, satisfies $\mathrm{ISA}[\mathrm{SA}[k]] = k$.
- **Interval lemma.** Let $\mathrm{pre}_m(x)$ be the first $m$ letters of $x$. Truncation preserves order: $x < y \Rightarrow \mathrm{pre}_m(x) \le \mathrm{pre}_m(y)$. So $k \mapsto \mathrm{pre}_m(S_{\mathrm{SA}[k]})$ is non-decreasing, and the ranks where it equals $P$ form an interval
$$ I(P) = [\mathit{lo}, \mathit{hi}), \quad \mathit{lo} = \#\{k : \mathrm{pre}_m(S_{\mathrm{SA}[k]}) < P\}, \quad \mathit{hi} = \#\{k : \mathrm{pre}_m(S_{\mathrm{SA}[k]}) \le P\}, $$
with $\mathrm{Occ}(P) = \{\mathrm{SA}[k] : k \in I(P)\}$ and $\lvert \mathrm{Occ}(P) \rvert = \mathit{hi} - \mathit{lo}$.
  > [!tip] In plain words
  > In sorted order, all the suffixes that start with $P$ stand side by side, like the words starting with "car" in a dictionary. $\mathit{lo}$ counts the suffixes before that block (# means "number of"), and $\mathit{hi}$ counts those up to its end.
- **Search cost.** Each bound takes $\lceil \log_2(n + 2) \rceil$ probes of at most $m$ letter comparisons: $O(m \log n)$ in all, plus $O(\mathit{occ})$ to report.
- **Space.** With $w$-byte entries, $(n + 1)w$ bytes, where $w$ must satisfy $n < 2^{8w}$: $w = 4$ up to $n + 1 = 2^{32}$ suffixes, then $w = 5$ or, in practice, 8.

## Computational representation

Python's `bisect` functions accept a `key` argument, applied to the array elements: here, the first $m$ letters of each suffix. Toy data are invented and seeded.

```python
import random
from bisect import bisect_left, bisect_right


def suffix_array(s: str) -> list[int]:
    """Naive construction: sort the start positions by the suffixes they begin (s ends with '$')."""
    return sorted(range(len(s)), key=lambda i: s[i:])


def find(s: str, sa: list[int], p: str) -> list[int]:
    """Occurrences of p: the block of suffixes that start with p, located by two binary searches."""
    m = len(p)
    lo = bisect_left(sa, p, key=lambda i: s[i:i + m])    # first suffix whose m-prefix >= p
    hi = bisect_right(sa, p, key=lambda i: s[i:i + m])   # first suffix whose m-prefix > p
    return sorted(sa[lo:hi])


s = "TTAGTTAC$"
sa = suffix_array(s)
print(sa)
print(find(s, sa, "TA"), find(s, sa, "T"), find(s, sa, "GA"))

random.seed(7)
g = "".join(random.choice("ACGT") for _ in range(5000)) + "$"
sa_g = suffix_array(g)
naive = lambda t, p: [i for i in range(len(t) - len(p) + 1) if t[i:i + len(p)] == p]
queries = ["".join(random.choice("ACGT") for _ in range(k)) for k in (3, 5, 8) for _ in range(100)]
print(all(find(g, sa_g, q) == naive(g, q) for q in queries))
```

```text
[8, 6, 2, 7, 3, 5, 1, 4, 0]
[1, 5] [0, 1, 4, 5] []
True
```

The ASCII code of `$` (36) is below those of `A`, `C`, `G`, `T`, so Python's string order already puts it first. A Python list stores a pointer per entry plus an integer object; a packed array stores 4 bytes. The naive construction has a hidden cost: `sorted` computes all keys first, so all suffixes are copied at once, $\Theta(n^2)$ characters:

```python
import tracemalloc
from array import array

packed = array("I", sa_g)                    # 4-byte unsigned integers
print(packed.itemsize * len(packed), "bytes as array('I') for", len(sa_g), "suffixes")
for n in (2000, 4000, 8000):
    t = "".join(random.choice("ACGT") for _ in range(n)) + "$"
    tracemalloc.start()
    suffix_array(t)
    peak = tracemalloc.get_traced_memory()[1]
    tracemalloc.stop()
    print(n, f"{peak / 1e6:.1f} MB peak")
```

```text
20004 bytes as array('I') for 5001 suffixes
2000 2.2 MB peak
4000 8.4 MB peak
8000 32.8 MB peak
```

Doubling $n$ multiplies the peak by 4: fine for teaching, impossible for a bacterial genome. Real tools build the array without materializing suffixes ([[Suffix Array Construction]]).

## Worked example

> [!example] Finding `TA` in `TTAGTTAC$` (invented)
> Ranks 0 to 8 as in the table above; each probe compares `TA` with the first two letters of one suffix.
>
> **Lower bound** (first prefix $\ge$ `TA`), starting with $\mathit{lo} = 0$, $\mathit{hi} = 9$:
> ```text
> mid=4  suffix GTTAC$    prefix GT <  TA  -> lo=5
> mid=7  suffix TTAC$     prefix TT >= TA  -> hi=7
> mid=6  suffix TAGTTAC$  prefix TA >= TA  -> hi=6
> mid=5  suffix TAC$      prefix TA >= TA  -> hi=5     lo = 5
> ```
> **Upper bound** (first prefix $>$ `TA`):
> ```text
> mid=4  prefix GT <= TA  -> lo=5
> mid=7  prefix TT >  TA  -> hi=7
> mid=6  prefix TA <= TA  -> lo=7                      hi = 7
> ```
> The block is $[5, 7)$: count $7 - 5 = 2$, positions $\mathrm{SA}[5..7) = \{5, 1\}$, that is $\{1, 5\}$ in text order. Seven probes of at most two letters each, the same answer as the walk down the [[Suffix Tree#Worked example|suffix tree]].

## Common misconceptions

> [!warning] "The block lists the occurrences in text order"
> $\mathrm{SA}[\mathit{lo}..\mathit{hi})$ is ordered by what **follows** each occurrence (here 5 before 1, because `TAC$` < `TAGTTAC$`). Sort it if the positions must be reported in genome order.

> [!warning] "Building a suffix array is an $O(n \log n)$ sort"
> It is $O(n \log n)$ **comparisons**, but a comparison of two suffixes can read $\Theta(n)$ letters on repetitive DNA, and Python's key-based sort also copies every suffix (quadratic memory, measured above). Dedicated algorithms exist because generic sorting fails at genome scale ([[Sorting]], [[Suffix Array Construction]]).

> [!warning] "A suffix array is a suffix tree that lost nothing"
> It keeps the leaves in order but not the internal nodes. Without the [[Longest Common Prefix Array]], search costs $O(m \log n)$ rather than $O(m)$, and repeat or common-substring queries need extra work.

> [!warning] "Four bytes per entry is always enough"
> 32-bit entries address at most $2^{32} = 4{,}294{,}967{,}296$ suffixes. One strand of the human genome fits; both strands ($6.1 \times 10^9$ bases) do not.

## Exercises

> [!question] Exercise 1 (L2)
> Write the suffix array of `GATTACA$` by hand, then find the block of `TA` and of `A`.

> [!success]- Solution
> Sorted suffixes: `$` (7), `A$` (6), `ACA$` (4), `ATTACA$` (1), `CA$` (5), `GATTACA$` (0), `TACA$` (3), `TTACA$` (2). So $\mathrm{SA} = [7, 6, 4, 1, 5, 0, 3, 2]$, which `suffix_array("GATTACA$")` prints. `TA` occupies rank 6 only: one occurrence, at 3. `A` occupies ranks 1 to 3: occurrences 6, 4, 1, that is $\{1, 4, 6\}$.

> [!question] Exercise 2 (L2)
> Prove that the suffixes starting with $P$ are consecutive in the suffix array. Why does the proof need truncation to be order-preserving rather than strictly increasing?

> [!success]- Solution
> If ranks $a < b < c$ and the suffixes at $a$ and $c$ both start with $P$, then $\mathrm{pre}_m$ of the suffix at $b$ lies between two copies of $P$, so it equals $P$. Truncation is only non-decreasing: two different suffixes can share their first $m$ letters (that is what an occurrence block is), so $\mathrm{pre}_m$ is constant on the block, which is what makes the binary searches for $\ge P$ and $> P$ meaningful.

> [!question] Exercise 3 (L2, Python)
> On 10,000 random bases (seed 11), count the occurrences of all 64 3-mers using only interval widths $\mathit{hi} - \mathit{lo}$, and check the result against a `Counter` of the 3-mers. What is the sum of the counts, and why?

> [!success]- Solution
> ```python
> from collections import Counter
> from itertools import product
>
> random.seed(11)
> t = "".join(random.choice("ACGT") for _ in range(10000)) + "$"
> sa_t = suffix_array(t)
>
> def count(s, sa, p):
>     m = len(p)
>     return bisect_right(sa, p, key=lambda i: s[i:i + m]) - bisect_left(sa, p, key=lambda i: s[i:i + m])
>
> counts = {"".join(k): count(t, sa_t, "".join(k)) for k in product("ACGT", repeat=3)}
> truth = Counter(t[i:i + 3] for i in range(len(t) - 3))
> print(counts == {k: truth[k] for k in counts}, max(counts.items(), key=lambda kv: kv[1]), sum(counts.values()))
> ```
> Output: `True ('TTA', 178) 9998`. The sum is $n - k + 1 = 10{,}000 - 3 + 1$, the number of 3-mer windows. The same array would count 7-mers or 25-mers without rebuilding anything, unlike a k-mer [[Inverted Index]].

> [!question] Exercise 4 (L3, Python)
> Show that the longest repeated substring of $S$ is the longest common prefix of two suffixes **adjacent** in the suffix array. Implement it with a naive LCP and run it on `TTAGTTAC$` and on the 5000 random bases `g` above.

> [!success]- Solution
> If a repeat $\alpha$ starts at $i \ne j$, the ranks of $S_i$ and $S_j$ bound an interval of suffixes that all start with $\alpha$ (interval lemma), so some adjacent pair inside it shares $\alpha$. Conversely an adjacent LCP is a repeat. Hence the maximum adjacent LCP.
> ```python
> def lcp(a: str, b: str) -> int:
>     k = 0
>     while k < min(len(a), len(b)) and a[k] == b[k]:
>         k += 1
>     return k
>
> def longest_repeat(s: str, sa: list[int]) -> str:
>     """Longest prefix shared by two suffixes adjacent in sorted order."""
>     best, where = 0, 0
>     for k in range(1, len(sa)):
>         h = lcp(s[sa[k - 1]:], s[sa[k]:])
>         if h > best:
>             best, where = h, sa[k]
>     return s[where:where + best]
>
> print(longest_repeat(s, sa))
> print(longest_repeat(g, sa_g), len(longest_repeat(g, sa_g)))
> ```
> Output: `TTA`, as found with the suffix tree, then `AAATCTGAGC 10`. The $n$ adjacent LCP values are the [[Longest Common Prefix Array]], computable in linear time.

> [!question] Exercise 5 (L3)
> For a human genome of $3.055 \times 10^9$ bp, compute the suffix array size for one strand and for $S \# \mathrm{rc}(S) \$$, with the smallest standard integer width each allows (4 or 8 bytes). Which strategy for both strands would you choose, and at what search cost?

> [!success]- Solution
> One strand: $3.055 \times 10^9 + 1 < 2^{32} - 1 = 4{,}294{,}967{,}295$, so 4 bytes: 12.2 GB. Both strands: $6.11 \times 10^9$ suffixes exceed $2^{32}$, so 8 bytes: 48.9 GB, four times more ([[Space Complexity]]). Searching $P$ and $\mathrm{rc}(P)$ in the one-strand array costs two searches, $2 \cdot O(m \log n)$, for a quarter of the memory: the usual choice, and the reason read mappers report a strand for each hit.

## Mastery checklist

- [ ] 1 Recognized: I can define the suffix array and write it for a short text.
- [ ] 2 Understood: I can prove that occurrences form an interval and explain the two binary searches and their $O(m \log n)$ cost.
- [ ] 3 Practiced: I can build the array, search, count and find the longest repeat in Python, tested against naive matching.
- [ ] 4 Applied: I indexed a real genome or read set in [[05-sequence-search]] and compared memory and query time with a k-mer [[Inverted Index]].
- [ ] 5 Explained: I can compare suffix arrays with suffix trees (memory, search, missing internal nodes), cite the construction bounds, and explain how the array leads to the BWT and the FM-index.

## References

[^manber]: [[Manber 1993 - Suffix Arrays - A New Method for On-Line String Searches]], *SIAM Journal on Computing* 22(5):935-948, abstract (definition, three to five times less space than suffix trees, $O(P + \log N)$ search, construction bounds).
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Locate Disease-Causing Mutations?" (suffix arrays for pattern matching, read mapping).
[^gusfield]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], suffix-tree part (suffix arrays as a space reduction of suffix trees).
[^karkkainen]: [[Kärkkäinen 2003 - Simple Linear Work Suffix Array Construction]], ICALP 2003, LNCS 2719:943-955.
[^langmead]: [[Langmead 2009 - Ultrafast and Memory-Efficient Alignment of Short DNA Sequences to the Human Genome]], *Genome Biology* 10(3):R25, abstract (index footprint of about 1.3 GB for the human genome).
