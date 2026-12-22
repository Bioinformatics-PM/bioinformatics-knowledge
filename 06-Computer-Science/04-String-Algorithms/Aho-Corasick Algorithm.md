---
aliases:
  - Aho-Corasick
  - Aho-Corasick Automaton
  - Multiple Pattern Matching
  - Dictionary Matching
  - Keyword Tree Matching
  - Algorithme d'Aho-Corasick
tags:
  - type/algorithm
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Exact Pattern Matching]]"
  - "[[Trie]]"
  - "[[Knuth-Morris-Pratt Algorithm]]"
  - "[[Graph Traversal]]"
related:
  - "[[State Machine]]"
  - "[[Reverse Complement]]"
  - "[[Restriction Enzyme]]"
  - "[[Demultiplexing]]"
  - "[[Read Trimming]]"
  - "[[Hamming Distance]]"
  - "[[Rolling Hash]]"
  - "[[Inverted Index]]"
projects:
  - "[[01-dna-engine]]"
  - "[[05-sequence-search]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Aho 1975 - Efficient String Matching - An Aid to Bibliographic Search]]"
  - "[[Algorithms on Strings, Trees, and Sequences (Gusfield)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[REBASE]]"
---

# Aho-Corasick Algorithm

> [!abstract]
> The Aho-Corasick algorithm finds every occurrence of every pattern of a set (primers, adapters, barcodes, restriction sites) in one left-to-right pass over the text: it builds the keyword trie of the patterns, adds failure links that generalize the KMP failure function from one pattern to a trie, and then reads each text letter once, in $O(n + z)$ time for $z$ reported occurrences, whatever the number of patterns.

## Problem

- **Input**: a set $\mathcal{P} = \{P_1, \dots, P_r\}$ of patterns of total length $M = \sum_k |P_k|$, and a text $T$ of length $n$, over an alphabet $\Sigma$.
- **Output**: every pair (start, pattern) such that the pattern occurs at that start, overlapping occurrences and patterns contained in other patterns included.
- **Guarantee**: the machine is built in time proportional to $M$, and processing the text takes time independent of the number of patterns.[^aho] Aho and Corasick built it to speed up a library bibliographic search, by a factor of 5 to 10.[^aho]
- **Biological use**: scanning reads or genomes for a panel of short sequences at once: primers and probes on both strands, adapter sequences, sample barcodes ([[Demultiplexing]]), the recognition sites of a set of [[Restriction Enzyme|restriction enzymes]] for an in-silico digest ([[01-dna-engine]], [[05-sequence-search]]).

## Intuition

A [[Trie]] of the patterns already tests all patterns at one text position in a single walk; restarting that walk at every position costs up to the longest pattern per position.[^compeau] KMP shows how to avoid restarting for one pattern: after a mismatch, fall back to the longest border of what was matched ([[Knuth-Morris-Pratt Algorithm]]). Aho-Corasick applies the same idea to the trie: every node $u$ spells a string $L(u)$, and its **failure link** points to the node spelling the longest proper suffix of $L(u)$ that is also a path in the trie. On a mismatch, the matcher jumps there and keeps everything it can still use. A second link, the **dictionary (output) link**, chains a node to the nearest terminal node among its suffixes, so that a pattern ending inside a longer match (`GA` inside `ACGA`) is reported too.[^aho][^gus]

```mermaid
flowchart LR
  r((root)) -- A --> a((A)) -- C --> ac((AC)) -- G --> acg((ACG))
  acg -- T --> acgt(["ACGT"])
  acg -- A --> acga(["ACGA"])
  ac -- T --> act(["ACT"])
  r -- G --> g((G)) -- A --> ga(["GA"]) -- T --> gat(["GAT"])
  acg -.-> g
  acga -.-> ga
  ga -.-> a
```

*Keyword trie of the toy primers `ACGT`, `ACGA`, `ACT`, `GAT`, `GA` (the set of the [[Trie]] note); rounded boxes are terminal nodes. Dashed arrows are the failure links that do not lead to the root. `ACGA` fails to the terminal node `GA`, which is also its dictionary link: reaching `ACGA` reports `GA` as well.*

## Mathematical formulation

Let $\mathrm{Pref}(\mathcal{P})$ be the set of prefixes of the patterns; the trie has one node per element, $L(u)$ denoting the string of node $u$ (the root spells the empty string).

- **Goto**: $g(u, c) = v$ if $L(v) = L(u)c$ is a node.
- **Failure**: $f(u)$ is the node spelling the longest proper suffix of $L(u)$ in $\mathrm{Pref}(\mathcal{P})$ (the root if none).[^aho][^gus] For a single pattern, the trie is a path and $f$ is exactly the KMP failure function: $|L(f(u))| = \pi[|L(u)|]$.
- **Dictionary link**: $d(u)$ is the first terminal node on the chain $f(u), f(f(u)), \dots$ (none if the chain reaches the root).

**Computing failure links breadth-first.** If $v = g(u, c)$, the longest proper suffix of $L(u)c$ in the trie is $L(w)c$ for the first $w$ on the chain $f(u), f(f(u)), \dots, \text{root}$ that has a child labelled $c$. All nodes on that chain are shallower than $v$, so processing nodes in order of depth (a queue, [[Graph Traversal]]) finds their links already computed.[^gus]

**Invariant of the scan.** After reading $T[0..i]$, the current node spells the longest suffix of $T[0..i]$ that belongs to $\mathrm{Pref}(\mathcal{P})$. It is maintained exactly as in KMP: on letter $c$, follow failure links until a node has a child $c$ (or the root is reached), then take that child. A pattern $P_k$ ends at $i$ if and only if $P_k$ is a suffix of the current node's string, i.e. it is the current node or a terminal node on its failure chain, and the dictionary links visit exactly those in $O(1)$ each.

**Complexity.** The depth of the current node grows by at most 1 per letter and drops by at least 1 per failure transition, so there are at most $n$ failure transitions: $O(n)$ moves in all, plus $O(z)$ to report the $z$ occurrences.[^aho][^gus] The same argument along each pattern's path bounds the construction by $O(M)$ (children stored in hash maps). Storing a full transition table instead (Exercise 4) costs $O(M |\Sigma|)$ and gives exactly one lookup per letter, the string-matching automaton of [[State Machine]] for a set of patterns.

$z$ itself can be large: the patterns `A`, `AA`, ..., `A`$^r$ occur about $rn$ times in `A`$^n$. No algorithm that lists the occurrences can do better than $O(n + z)$.

## Algorithm

```text
BUILD(P1..Pr)
1  insert every pattern into a trie; mark its last node terminal with that pattern
2  for each child v of the root: f(v) = root
3  for each node u in breadth-first order, for each child v = g(u, c)
4      w = f(u)
5      while w != root and g(w, c) undefined: w = f(w)
6      f(v) = g(w, c) if defined else root
7      d(v) = f(v) if f(v) is terminal else d(f(v))

SEARCH(T)
1  u = root
2  for i = 0 to n - 1
3      while u != root and g(u, T[i]) undefined: u = f(u)    // failure transitions
4      u = g(u, T[i]) if defined else root
5      for x in (u, d(u), d(d(u)), ...) while x is a node
6          for each pattern p ending at x: report (i - |p| + 1, p)
```

## Complexity

| | Time | Space |
|---|---|---|
| Build (children in hash maps) | $O(M)$[^aho] | $O(M)$ nodes |
| Build full transition table | $O(M\lvert\Sigma\rvert)$ | $O(M\lvert\Sigma\rvert)$ |
| Search | $O(n + z)$, at most $2n$ transitions, independent of $r$[^aho] | $O(1)$ beyond the machine |
| $r$ separate KMP scans | $O(rn + M)$ | $O(\max_k \lvert P_k\rvert)$ |
| Trie walk restarted at each position | $O(n \max_k \lvert P_k\rvert + z)$[^compeau] | $O(M)$ |

## Implementation

```python
import random
from collections import deque

def build_automaton(patterns: list[str]):
    """Keyword trie (goto), failure links and dictionary links, built breadth-first."""
    goto, out = [{}], [[]]                         # node 0 is the root
    for idx, p in enumerate(patterns):
        node = 0
        for c in p:
            if c not in goto[node]:
                goto.append({})
                out.append([])
                goto[node][c] = len(goto) - 1
            node = goto[node][c]
        out[node].append(idx)                      # node spells pattern idx
    fail, dict_link = [0] * len(goto), [0] * len(goto)
    queue = deque(goto[0].values())                # depth-1 nodes fail to the root
    while queue:
        u = queue.popleft()
        for c, v in goto[u].items():
            f = fail[u]
            while f and c not in goto[f]:
                f = fail[f]                        # longest proper suffix that can be extended by c
            fail[v] = goto[f].get(c, 0)
            dict_link[v] = fail[v] if out[fail[v]] else dict_link[fail[v]]  # nearest terminal on the chain
            queue.append(v)
    return goto, fail, out, dict_link

def aho_corasick(text: str, patterns: list[str]):
    """All (start, pattern) occurrences in one left-to-right pass; also returns the transitions made."""
    goto, fail, out, dict_link = build_automaton(patterns)
    node, hits, steps = 0, [], 0
    for i, c in enumerate(text):
        while node and c not in goto[node]:
            node, steps = fail[node], steps + 1    # failure transition
        node, steps = goto[node].get(c, 0), steps + 1
        u = node
        while u:                                   # this node and every terminal suffix of it
            for idx in out[u]:
                hits.append((i - len(patterns[idx]) + 1, patterns[idx]))
            u = dict_link[u]
    return sorted(hits), steps

def naive_set(text, patterns):
    return sorted((i, p) for p in patterns for i in range(len(text) - len(p) + 1) if text[i:i + len(p)] == p)

patterns = ["ACGT", "ACGA", "ACT", "GAT", "GA"]    # toy primers of the Trie note (invented)
text = "TTGACGATACTGATTACGT"
goto, fail, out, dict_link = build_automaton(patterns)
names = {0: "root"}
for u in range(len(goto)):
    for c, v in goto[u].items():
        names[v] = (names[u] if u else "") + c
print({names[v]: names[fail[v]] for v in range(1, len(goto))})
print({names[v]: names[dict_link[v]] for v in range(1, len(goto)) if dict_link[v]})
print(aho_corasick(text, patterns))
random.seed(22)
for _ in range(2000):
    pats = list({"".join(random.choices("AC", k=random.randint(1, 4))) for _ in range(random.randint(1, 6))})
    t = "".join(random.choices("AC", k=random.randint(0, 40)))
    assert aho_corasick(t, pats)[0] == naive_set(t, pats)
print("agrees with one naive scan per pattern on 2000 random pattern sets")

SITES = {"EcoRI": "GAATTC", "BamHI": "GGATCC", "HindIII": "AAGCTT", "SmaI": "CCCGGG", "PstI": "CTGCAG"}
random.seed(23)
genome = "".join(random.choices("ACGT", k=1_000_000))   # simulated, uniform i.i.d.
hits, steps = aho_corasick(genome, list(SITES.values()))
counts = {name: sum(p == site for _, p in hits) for name, site in SITES.items()}
print(counts, round(len(genome) / 4**6, 1), steps, len(genome))
```

```text
{'A': 'root', 'AC': 'root', 'ACG': 'G', 'ACGT': 'root', 'ACGA': 'GA', 'ACT': 'root', 'G': 'root', 'GA': 'A', 'GAT': 'root'}
{'ACGA': 'GA'}
([(2, 'GA'), (3, 'ACGA'), (5, 'GA'), (5, 'GAT'), (8, 'ACT'), (11, 'GA'), (11, 'GAT'), (15, 'ACGT')], 24)
agrees with one naive scan per pattern on 2000 random pattern sets
{'EcoRI': 251, 'BamHI': 244, 'HindIII': 241, 'SmaI': 252, 'PstI': 230} 244.1 1701728 1000000
```

What the output shows:

- **The links of the figure.** Only `ACG`, `ACGA` and `GA` have non-root failure links, and `ACGA` is the only node with a dictionary link.
- **Same occurrences as the trie walk.** The 8 hits are those found by restarting a trie walk at every position in the [[Trie#Worked example]], here with 24 transitions: one goto per letter (19) plus 5 failure transitions, never more than $2n$.
- **An in-silico digest in one pass.** The recognition sites of five enzymes (sequences from REBASE, all reverse palindromes, so one pass also covers the minus strand)[^rebase] occur about $10^6/4^6 \approx 244$ times each in a simulated uniform megabase, as expected. 1,701,728 transitions for $10^6$ letters: below the $2n$ bound.

## Worked example

> [!example] Scanning `TTGACGATACTGATTACGT` with the automaton of the figure
> Each line: position, letter, failure transitions taken, node reached, patterns reported (via the node and its dictionary link).
>
> | $i$ | letter | failure transitions | node | reported |
> |---:|---|---|---|---|
> | 0, 1 | T, T | | root | |
> | 2 | G | | `G` | |
> | 3 | A | | `GA` | `GA` at 2 |
> | 4 | C | `GA` → `A` | `AC` | |
> | 5 | G | | `ACG` | |
> | 6 | A | | `ACGA` | `ACGA` at 3, and `GA` at 5 by the dictionary link |
> | 7 | T | `ACGA` → `GA` | `GAT` | `GAT` at 5 |
> | 8 | A | `GAT` → root | `A` | |
> | 9, 10 | C, T | | `AC`, `ACT` | `ACT` at 8 |
> | 11 | G | `ACT` → root | `G` | |
> | 12, 13 | A, T | | `GA`, `GAT` | `GA` at 11, `GAT` at 11 |
> | 14 | T | `GAT` → root | root | |
> | 15-18 | A, C, G, T | | `A` ... `ACGT` | `ACGT` at 15 |
>
> Step 4 is the KMP move generalized: `GAC` is not a path, but its suffix `A` is, so `AC` continues without re-reading. Step 7 keeps the `GA` that ended the occurrence of `ACGA` and extends it to `GAT`. Five failure transitions in total, none of which re-reads a text letter.

## Limitations

> [!warning] "Exact multi-pattern search trims adapters"
> When the DNA insert is shorter than the read, the read runs into the adapter and can end anywhere inside it, so only a prefix of the adapter is present, possibly with sequencing errors. Exact search finds full, error-free copies only; trimming tools align the read end against the adapter instead ([[Read Trimming]], [[Approximate Pattern Matching]]).

> [!warning] "Following failure links is enough to report every pattern"
> Reporting only the terminal node reached misses patterns that are proper suffixes of the current match: at position 6 of the worked example, the node is `ACGA` but `GA` also ends there. The dictionary links (or merging each node's outputs with those of its failure node during construction) are part of the algorithm.

- **Memory.** One node per distinct prefix: millions of patterns (a k-mer panel, a whole set of probes) mean millions of nodes with child maps, often several times the size of the patterns themselves. For many patterns of the **same** length $k$, a hash set of k-mers queried with a [[Rolling Hash]] does one pass in expected $O(n)$ with less memory ([[Inverted Index]]).
- **Mismatches.** Tolerating $d$ substitutions by inserting every variant multiplies the dictionary by $\sum_{i \le d} \binom{L}{i} 3^i$ per pattern of length $L$ (25 for $L = 8$, $d = 1$; Exercise 5); beyond $d = 1$ or 2, use seeds and verification ([[Approximate Pattern Matching]]).
- **Both strands.** Add the [[Reverse Complement]] of each pattern, once only for reverse palindromes (Exercise 3).

## Advanced (L3)

- **One automaton, two implementations.** Failure links with child maps keep memory at $O(M)$ and amortize failure transitions; the full transition table removes them (one lookup per letter, real time) at $O(M|\Sigma|)$ memory, which for DNA is only 4 entries per node (Exercise 4).
- **Generalizing KMP.** With one pattern, the automaton is the KMP automaton and the failure links are $\pi$; the invariant and the amortized $2n$ bound are the same ([[Knuth-Morris-Pratt Algorithm#Mathematical formulation]]). Gusfield presents Aho-Corasick in this way, as keyword trees plus failure links.[^gus]
- **Barcodes at unknown positions.** When a barcode sits at a fixed offset (standard [[Demultiplexing]]), a hash-table lookup of that slice suffices; Aho-Corasick helps when it may sit anywhere in the read. With barcodes at pairwise [[Hamming Distance]] at least 3, the one-mismatch neighbourhoods are disjoint, so every hit identifies a unique barcode (Exercise 5).
- **Streaming.** Like KMP, the scan keeps only the current node, so reads or chromosomes can be fed chunk by chunk, with the node carried across chunk boundaries.

## Variants and successors

- [[Knuth-Morris-Pratt Algorithm]]: the one-pattern case.
- [[Trie]]: the keyword tree without failure links, $O(n \max |P_k|)$.
- [[Rabin-Karp Algorithm]] with a set of fingerprints, or a hash set over a [[Rolling Hash]]: equal-length patterns in expected linear time.
- [[Suffix Tree]], [[Suffix Array]], [[FM-Index]]: index the **text** instead of the patterns when the text is fixed and the queries change.
- [[Bit-Parallel String Matching]]: Shift-And handles small sets of short patterns in machine words.

## Exercises

> [!question] Exercise 1 (L2)
> Build by hand the trie, failure links and dictionary links for $\{$`AT`, `TA`, `ATA`, `TT`$\}$, then scan `ATTATA` and list every occurrence and the number of transitions.

> [!success]- Solution
> Nodes `A`, `AT`, `ATA`, `T`, `TA`, `TT`. Failure links: `A` → root, `T` → root, `AT` → `T`, `TA` → `A`, `TT` → `T`, `ATA` → `TA`. Dictionary link: only `ATA` → `TA` (`T` and `A` are not patterns). Scan: `A` (node `A`), `T` (`AT`: report `AT` at 0), `T` (fail `AT` → `T`, then `TT`: report `TT` at 1), `A` (fail `TT` → `T`, then `TA`: report `TA` at 2), `T` (fail `TA` → `A`, then `AT`: report `AT` at 3), `A` (`ATA`: report `ATA` at 3 and, by the dictionary link, `TA` at 4). Output of `aho_corasick("ATTATA", ...)`: `[(0, 'AT'), (1, 'TT'), (2, 'TA'), (3, 'AT'), (3, 'ATA'), (4, 'TA')]` with 9 transitions (6 goto, 3 failure).

> [!question] Exercise 2 (L2)
> Prove that the scan makes at most $2n$ transitions whatever the number of patterns, and explain why $r$ separate KMP scans would cost $r$ times more.

> [!success]- Solution
> Let $D$ be the depth of the current node. Each goto transition raises $D$ by 1, or leaves it at 0 at the root; each failure transition lowers it by at least 1, since a proper suffix is shorter. $D$ starts at 0 and never goes negative, so failure transitions are at most the number of goto transitions, $n$: total $\le 2n$. The bound involves neither $r$ nor $M$. Separate KMP scans each read the whole text, $\Theta(n)$ apiece, $\Theta(rn)$ in total: for 96 barcodes, 96 passes over every read.

> [!question] Exercise 3 (L2, Python)
> Write `search_both_strands(text, probes)` that reports `(start, name, strand)` in plus-strand coordinates, adding the reverse complement of each probe and reporting a reverse palindrome once. Test it on the invented text `TTACCGTTAGGAATTCAAGAATGCCTT` with the invented primers `fwd = ACCGTTA`, `rev = GGCATTC` and the EcoRI site `GAATTC`.

> [!success]- Solution
> ```python
> COMP = str.maketrans("ACGT", "TGCA")
> def rc(s): return s.translate(COMP)[::-1]
> def search_both_strands(text: str, probes: dict) -> list:
>     """(start, name, strand) for every probe on either strand, in one pass over text."""
>     words, label = [], []
>     for name, p in probes.items():
>         words.append(p); label.append((name, "+"))
>         if rc(p) != p:                             # a reverse palindrome is one site, not two
>             words.append(rc(p)); label.append((name, "-"))
>     index = {w: k for k, w in enumerate(words)}
>     hits, _ = aho_corasick(text, words)
>     return [(i, *label[index[w]]) for i, w in hits]
> probes = {"fwd": "ACCGTTA", "rev": "GGCATTC", "EcoRI": "GAATTC"}   # invented primers, one real site
> text = "TTACCGTTAGGAATTCAAGAATGCCTT"                               # invented
> print(search_both_strands(text, probes))
> ```
> ```text
> [(2, 'fwd', '+'), (10, 'EcoRI', '+'), (18, 'rev', '-')]
> ```
> `rev` is found on the minus strand as `GAATGCC` at 18; EcoRI appears once, unlabelled duplicates avoided. The sketch assumes that no probe equals another probe or its reverse complement; a real tool would map each word to a list of labels.

> [!question] Exercise 4 (L3, Python)
> Precompute the full transition table $\delta(u, c)$ for DNA in breadth-first order, using $\delta(u, c) = \delta(f(u), c)$ when $u$ has no child $c$. Count its entries for the toy primers and check that a scan with one lookup per letter gives the same hits.

> [!success]- Solution
> ```python
> def full_automaton(patterns, alphabet="ACGT"):
>     """delta[u][c] for every node and letter: one lookup per text letter."""
>     goto, fail, out, dict_link = build_automaton(patterns)
>     delta = [dict() for _ in goto]
>     order = deque([0])
>     while order:                                   # breadth-first: fail[u] is done before u
>         u = order.popleft()
>         for c in alphabet:
>             if c in goto[u]:
>                 delta[u][c] = goto[u][c]
>                 order.append(goto[u][c])
>             else:
>                 delta[u][c] = delta[fail[u]][c] if u else 0
>     return delta, out, dict_link
> delta, out2, dl2 = full_automaton(patterns)
> print(len(delta), sum(len(d) for d in goto), sum(len(row) for row in delta))
> def dfa_scan(text, patterns):
>     delta, out, dict_link = full_automaton(patterns)
>     node, hits = 0, []
>     for i, c in enumerate(text):
>         node = delta[node][c]
>         u = node
>         while u:
>             hits += [(i - len(patterns[k]) + 1, patterns[k]) for k in out[u]]
>             u = dict_link[u]
>     return sorted(hits)
> print(dfa_scan(text, patterns) == aho_corasick(text, patterns)[0])
> ```
> ```text
> 10 9 40
> True
> ```
> 10 nodes, 9 trie edges, 40 table entries: the table stores the 31 transitions that the failure links compute on the fly. Breadth-first order guarantees that $f(u)$, being shallower, has its row before $u$ needs it. For 20 amino acids the table would need 200 entries for the same trie size.

> [!question] Exercise 5 (L3, Python)
> Six invented 8-nt barcodes at pairwise Hamming distance $\ge 3$ are inserted, with one substitution, at random offsets in 200 simulated reads. Insert every one-substitution variant of every barcode into an automaton and identify the barcode of each read. How large is the automaton, and why do some reads get more than one hit?

> [!success]- Solution
> ```python
> def hamming(a, b):
>     return sum(x != y for x, y in zip(a, b))
> random.seed(24)
> barcodes = []
> while len(barcodes) < 6:                           # invented 8-nt barcodes, pairwise distance >= 3
>     b = "".join(random.choices("ACGT", k=8))
>     if all(hamming(b, o) >= 3 for o in barcodes):
>         barcodes.append(b)
> def neighborhood(b):
>     """b and its 3 * len(b) one-substitution variants."""
>     return [b] + [b[:i] + c + b[i + 1:] for i in range(len(b)) for c in "ACGT" if c != b[i]]
> variant_of = {v: k for k, b in enumerate(barcodes) for v in neighborhood(b)}
> print(barcodes, len(variant_of), 6 * 25)
> reads, truth = [], []
> for _ in range(200):                               # simulated reads: barcode at a random offset, one error
>     k = random.randrange(6)
>     bc = list(barcodes[k])
>     j = random.randrange(8)
>     bc[j] = random.choice([c for c in "ACGT" if c != bc[j]])
>     off = random.randint(0, 20)
>     reads.append("".join(random.choices("ACGT", k=off)) + "".join(bc) + "".join(random.choices("ACGT", k=30 - off)))
>     truth.append((k, off))
> variants = list(variant_of)
> goto3, *_ = build_automaton(variants)
> correct = ambiguous = 0
> for read, (k, off) in zip(reads, truth):
>     found = {(i, variant_of[p]) for i, p in aho_corasick(read, variants)[0]}
>     correct += (off, k) in found
>     ambiguous += len(found) > 1
> print(len(goto3), correct, ambiguous)
> ```
> ```text
> ['GTATAGAT', 'AGGTCTTA', 'GTGCCTAT', 'TACCGCTT', 'CTAAGTTT', 'TCGTACAA'] 150 150
> 628 200 14
> ```
> The 150 variants are all distinct (no variant is shared between two barcodes, which distance $\ge 3$ guarantees), and the automaton has 628 nodes. All 200 true barcodes are found at their offset. 14 reads also contain a chance hit in the random flanks: each 8-letter window lies within one substitution of a given barcode with probability $25/4^8$, and a 38-letter read has 31 windows, so about $31 \times 6 \times 25/65536 \approx 0.07$ extra hits per read, 14 expected in 200. Fixing the expected offset, or requiring a unique hit, removes them; this is why barcode designs and demultiplexers constrain both distance and position ([[Demultiplexing]]).

## Mastery checklist

- [ ] 1 Recognized: I can state the multiple-pattern matching problem and what failure and dictionary links are.
- [ ] 2 Understood: I can build the automaton of a small set by hand, trace a scan with nested and overlapping patterns, and prove the $2n$ transition bound.
- [ ] 3 Practiced: I can implement construction and search, test them against per-pattern naive scans, and add both strands.
- [ ] 4 Applied: I can run an in-silico digest or a primer and barcode scan on real sequences in [[01-dna-engine]] or [[05-sequence-search]] and check the hits against the oracle.
- [ ] 5 Explained: I can explain when Aho-Corasick beats repeated KMP, a k-mer hash set or a text index, and why adapters and error-tolerant barcodes need more than exact matching.

## References

[^aho]: [[Aho 1975 - Efficient String Matching - An Aid to Bibliographic Search]]: a finite-state pattern-matching machine built from a set of keywords; construction time proportional to the total keyword length, processing time independent of the number of keywords; a bibliographic search sped up by a factor of 5 to 10.
[^gus]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], part on exact string matching: keyword trees, failure links and the Aho-Corasick method for exact matching with a set of patterns.
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Locate Disease-Causing Mutations?": matching many patterns at once by sliding the text along a trie of the patterns.
[^rebase]: [[REBASE]]: recognition sequences of restriction enzymes (EcoRI `GAATTC`, BamHI `GGATCC`, HindIII `AAGCTT`, SmaI `CCCGGG`, PstI `CTGCAG`), as tabulated in [[Restriction Enzyme]].
