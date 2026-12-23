---
aliases:
  - K-mer Index
  - Hash Index
  - q-gram Index
  - Positional Index
  - Index inversé
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[K-mer]]"
  - "[[Hash Table]]"
  - "[[Space Complexity]]"
  - "[[Exact Pattern Matching]]"
related:
  - "[[Rolling Hash]]"
  - "[[Rabin-Karp Algorithm]]"
  - "[[Pigeonhole Principle]]"
  - "[[Approximate Pattern Matching]]"
  - "[[Seed and Extend]]"
  - "[[BLAST]]"
  - "[[Read Mapping]]"
  - "[[Suffix Array]]"
  - "[[FM-Index]]"
  - "[[Minimizer]]"
projects:
  - "[[05-sequence-search]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[MIT 6.006 - Introduction to Algorithms]]"
  - "[[Ning 2001 - SSAHA - A Fast Search Method for Large DNA Databases]]"
  - "[[Altschul 1990 - Basic Local Alignment Search Tool]]"
  - "[[Xin 2016 - Optimal Seed Solver]]"
  - "[[Bioconductor]]"
  - "[[Goffeau 1996 - Life with 6000 Genes]]"
  - "[[Blattner 1997 - The Complete Genome Sequence of Escherichia coli K-12]]"
  - "[[Nurk 2022 - The Complete Sequence of a Human Genome]]"
  - "[[Langmead 2009 - Ultrafast and Memory-Efficient Alignment of Short DNA Sequences to the Human Genome]]"
---

# Inverted Index

> [!abstract]
> An inverted index of a genome maps each k-mer to the list of positions where it starts: built in one pass, it answers "where does this k-mer occur?" with one hash lookup in expected constant time plus the length of the answer, and its memory is dominated by one stored position per base, which decides whether it fits on the machine.

## Definition

For a text $T$ of length $n$ and a word length $k$, the **inverted index** (or k-mer index) maps every k-mer $w$ that occurs in $T$ to its **posting list** $I(w)$, the increasing list of 0-based positions $i$ with $T[i..i+k) = w$ ([[K-mer]]). SSAHA is an early genome-scale example: it organizes a DNA database into a hash table that stores the positions of its k-tuples, and answers a query by looking up the query's own k-tuples.[^ning]

## Why it matters

- **Seeds.** Fast homology search starts from short exact word matches ([[BLAST]], [[Seed and Extend]]),[^altschul] and an inverted index of the reference turns each seed into its list of positions in one lookup.
- **Read mapping with a guarantee.** Cut a read with up to $e$ errors into $e + 1$ pieces: one piece is exact ([[Pigeonhole Principle]]). Looking up the pieces in a hash index of the reference gives candidate locations that contain the true one, which hash-table-based short-read mappers then verify.[^xin]
- **Memory is the constraint.** The index stores about one position per base of the reference; at genome scale its layout decides whether it fits in RAM ([[Space Complexity#Why a genome index must fit in RAM]]).
- **[[05-sequence-search]]** builds exactly this progression: naive scan, then an inverted index of k-mers, then seeds and verification.

## Core (L2)

### Build and query

**Build** in one left-to-right pass: for $i = 0, \dots, n - k$, append $i$ to the list of $T[i..i+k)$. Lists come out sorted for free. With a [[Hash Table]], each append costs expected $O(1)$, so the build takes expected $O(n)$ time, plus $O(k)$ per position to hash the k-mer, or $O(1)$ with a [[Rolling Hash]].[^clrs11]

**Query a k-mer** $w$: one hash lookup in expected $O(1)$ time,[^clrs11][^6006] then read the list: expected $O(1 + |I(w)|)$. The expected lookup cost does not depend on the genome length, only on the load factor of the table; in practice a larger table is somewhat slower per lookup because fewer of its slots stay in cache ([[Memory Hierarchy]]).

**Query a longer pattern** $P$, $m \ge k$: look up one k-mer of $P$ at offset $o$, turn each hit $p$ into a candidate start $p - o$, and verify the candidate by comparing $P$ with $T$ there ([[Exact Pattern Matching]]). Several seeds give several votes per candidate; with errors in $P$, choose $e + 1$ non-overlapping seeds so that at least one is exact ([[Approximate Pattern Matching]]).

**Both strands.** Index the plus strand only and query both $P$ and its [[Reverse Complement]], or index canonical k-mers ([[Rolling Hash]]); indexing both strands doubles the memory for nothing.

```mermaid
flowchart LR
    T["Reference T"] -->|"one pass, all k-mers"| I["Index: k-mer -> sorted positions"]
    R["Query (read, pattern)"] --> S["Seeds: k-mers at offsets o"]
    S -->|"lookup, expected O(1)"| I
    I --> C["Candidates p - o<br/>(votes)"]
    C --> V["Verify against T<br/>(compare or align)"]
    V --> H["Hits"]
```

### Three layouts for the buckets

| Layout | Find the list of $w$ | Memory | Usable for |
|---|---|---|---|
| Hash table (Python `dict` of lists) | expected $O(1)$[^clrs11] | per distinct k-mer plus per position | any $k$ |
| Direct addressing: `offsets` array of $4^k + 1$ entries, `positions` grouped by k-mer | $O(1)$ worst case | $4(4^k + 1) + 4N$ bytes | $k \le 12$ or 13 |
| Sorted array of (k-mer code, position) | $O(\log N)$ by [[Binary Search]] | $12N$ bytes | any $k \le 32$ |

$N = n - k + 1$ is the number of positions. Direct addressing is a counting sort of the positions by k-mer code; beyond $k \approx 13$ its offsets array alone outgrows the positions. A [[Suffix Array]] is the sorted layout taken to its limit: sorting whole suffixes instead of k-mers answers patterns of any length.

### Memory, measured on real sequences

Data: the GenBank version of the bacteriophage phiX174 genome (5,386 bp) and *Saccharomyces cerevisiae* chromosome I (230,208 bp), both distributed as datasets of the Bioconductor package Biostrings (2.70.2);[^bioc] code in Computational representation.

| Sequence | $k$ | positions $N$ | distinct k-mers $D$ | longest list | Python index | bytes per position |
|---|---:|---:|---:|---|---:|---:|
| phiX174 | 11 | 5,376 | 5,366 | 2 | 1.02 MB | 189.4 |
| yeast chr I | 6 | 230,203 | 4,096 | `TTTTTT` × 705 | 9.91 MB | 43.0 |
| yeast chr I | 11 | 230,198 | 211,528 | `TTTTTTTTTTT` × 105 | 44.68 MB | 194.1 |
| yeast chr I | 16 | 230,193 | 225,568 | `T`$^{16}$ × 34 | 47.76 MB | 207.5 |

A least-squares fit over these runs gives about **173 bytes per distinct k-mer** (key string, dictionary slot, list header) plus **38 bytes per position** (pointer, integer object, list growth), within 11 %. The direct-address layout of yeast chromosome I for $k = 11$ takes 0.92 MB of positions plus 16.8 MB of offsets: on a small sequence the $4^k$ offsets dominate, on a large genome the positions do.

**Extrapolation** (arithmetic from the measured constants; genome sizes from the genome papers):[^goffeau][^blattner][^nurk]

| Genome | Length | Python dict, mostly distinct k-mers ($\approx 211$ B/position) | Python dict, positions part only (38 B) | Direct addressing, $k = 11$ (4 B/position + 16.8 MB) |
|---|---:|---:|---:|---:|
| *E. coli* K-12 | 4,639,221 | 0.98 GB | 0.18 GB | 35 MB |
| *S. cerevisiae* | 12,068 kb | 2.5 GB | 0.46 GB | 65 MB |
| Human (T2T-CHM13) | $3.055 \times 10^9$ | 645 GB | 116 GB | 12.2 GB |

The same index, the same $O(n)$, a factor of 50 between layouts: for the human genome, only the packed layout fits a workstation, and a compressed Burrows-Wheeler index of about 1.3 GB[^langmead] is ten times smaller still ([[FM-Index]]). A 4-byte position suffices because $3.055 \times 10^9 < 2^{32}$.

### Repeats make some lists long

The longest lists are low-complexity words: on yeast chromosome I, `TTTTTTTTTTT` occurs 105 times, `AAAAAAAAAAA` 85 times and `ATATATATATA` 21 times. A query k-mer drawn from the genome itself (a read k-mer) lands in a list with probability proportional to its length, so its expected list length is $\sum_w c_w^2 / N$ (Mathematical representation): 1.34 for $k = 11$ on chromosome I, against $1 + (N - 1)/4^{11} \approx 1.05$ for a uniform random sequence of the same length. Repeats, not the hash table, set the cost of the queries ([[Low-Complexity Region]], [[Repeat Masking]]).

## Advanced (L3)

- **Sampling the reference.** Indexing only the k-mers that start at multiples of $s$ divides the positions by $s$. An exact match of length $L$ still contains a sampled k-mer whenever $L \ge k + s - 1$, since some multiple of $s$ lies among any $s$ consecutive start positions; the query must then look up **all** its overlapping k-mers. With $s = k = 11$ on chromosome I, the index shrinks from 44.7 MB to 4.0 MB, and every 21-mer is found while 20-mers can be missed (Exercise 4). Content-based sampling with [[Minimizer|minimizers]] keeps the same guarantee with a window instead of fixed offsets, so that the reference and the query sample the same k-mers.
- **Frequency cut-offs.** Skipping k-mers whose lists exceed a threshold bounds the work per query, at the price of losing seeds in repeats, where a read could not be placed unambiguously anyway; expressing that ambiguity is the role of [[Mapping Quality]].
- **Compressed posting lists.** Sorted lists can store the gaps between consecutive positions instead of the positions, with variable-length integers; long lists have small gaps and shrink most.
- **Where it stops.** A k-mer index fixes $k$ at build time, answers only exact k-mer queries and stores $\Theta(n)$ machine words. Full-text indexes answer any pattern length ([[Suffix Array]]) in compressed space ([[FM-Index]], [[Burrows-Wheeler Transform]]), as Bowtie does for the human genome;[^langmead] [[Minimizer]] sampling is the other way to shrink a k-mer index ([[Long-Read Alignment]]).

## Mathematical representation

- **Index.** $I_k(T) : \Sigma^k \to \mathcal{P}(\{0, \dots, N - 1\})$, $I(w) = \{ i : T[i..i+k) = w \}$, with $N = n - k + 1$. The nonempty lists **partition** the positions: $\sum_w |I(w)| = N$, and the number of distinct k-mers is $D = |\{w : I(w) \neq \emptyset\}| \le \min(4^k, N)$.
- **Query cost.** For a k-mer $w$ given in advance, expected time $O(1 + |I(w)|)$. For a k-mer drawn from the text, $W = T[J..J+k)$ with $J$ uniform, $\Pr[W = w] = c_w / N$ with $c_w = |I(w)|$, so
$$\mathbb{E}[\,|I(W)|\,] = \sum_w \frac{c_w}{N}\, c_w = \frac{\sum_w c_w^2}{N} \ \ge\ \frac{N}{D}$$
by the Cauchy-Schwarz inequality, with equality when all lists have the same length. For a uniform random text, $\mathbb{E} \approx 1 + (N - 1)/4^k$.
  > [!tip] In plain words
  > A k-mer drawn from the text more often comes from a long list, so long lists count twice: they are chosen more, and they are longer. With lists of 8, 1 and 1 positions, the average met is 6.6, while the plain average is 3.3.
- **Memory.** Python: $M \approx a D + b N$ with $a \approx 173$ and $b \approx 38$ bytes (fitted above). Direct addressing: $M = w_o (4^k + 1) + w_p N$ bytes for offsets and positions of $w_o$ and $w_p$ bytes, with $w_p \ge \lceil \log_2 n / 8 \rceil$.
- **Sampling guarantee.** If positions $\equiv 0 \pmod s$ are indexed, every exact match $T[i..i+L)$ with $L \ge k + s - 1$ contains an indexed start $i' \in [i, i + s - 1]$ with $i' + k \le i + L$.

## Computational representation

The sequences are exported once from R (Bioconductor):

```bash
Rscript -e 'library(Biostrings); data(phiX174Phage); data(yeastSEQCHR1);
  writeXStringSet(phiX174Phage, "phix_versions.fa");
  writeLines(c(">yeastSEQCHR1", yeastSEQCHR1), "yeast_chr1.fa")'
```

```python
import random, tracemalloc
from collections import Counter

def read_fasta(path):
    """Sequence of the first record of a FASTA file, upper case."""
    seq, seen = [], False
    with open(path) as f:
        for line in f:
            if line.startswith(">"):
                if seen:
                    break
                seen = True
            else:
                seq.append(line.strip().upper())
    return "".join(seq)

def build_index(seq, k):
    """Inverted index: k-mer -> increasing list of 0-based start positions."""
    index = {}
    for i in range(len(seq) - k + 1):
        index.setdefault(seq[i:i + k], []).append(i)
    return index

def find(index, seq, pattern, k):
    """Exact occurrences of a pattern of length >= k: seed with its first k-mer, verify."""
    return [p for p in index.get(pattern[:k], []) if seq[p:p + len(pattern)] == pattern]

def traced_size(build, *args):
    """Bytes allocated by build(*args) and still alive (tracemalloc)."""
    tracemalloc.start()
    obj = build(*args)
    size, _ = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    return obj, size

toy = "ACGTACGGACGT"                      # invented
print(sorted(build_index(toy, 3).items()))
print(find(build_index(toy, 3), toy, "ACGGAC", 3))

yeast = read_fasta("yeast_chr1.fa")       # S. cerevisiae chromosome I (Biostrings yeastSEQCHR1)
phix = read_fasta("phix_versions.fa")     # phiX174, GenBank version (first record)
print(len(phix), len(yeast))
rows = []
for name, seq, k in (("phiX174", phix, 11), ("yeast chrI", yeast, 6), ("yeast chrI", yeast, 8),
                     ("yeast chrI", yeast, 11), ("yeast chrI", yeast, 16), ("yeast chrI", yeast, 20)):
    index, size = traced_size(build_index, seq, k)
    N, D = len(seq) - k + 1, len(index)
    rows.append((D, N, size))
    longest = max(index, key=lambda w: len(index[w]))
    print(f"{name:10s} k={k:2d} N={N:7d} D={D:7d} longest={longest} x{len(index[longest]):3d} "
          f"{size / 1e6:6.2f} MB {size / N:6.1f} B/position")

import numpy as np
A = np.array([[D, N] for D, N, _ in rows], float)
y = np.array([s for *_, s in rows], float)
(a, b), *_ = np.linalg.lstsq(A, y, rcond=None)     # memory ~ a * distinct k-mers + b * positions
print(f"a = {a:.0f} B per distinct k-mer, b = {b:.0f} B per position, "
      f"max relative error {max(abs(A @ [a, b] - y) / y):.3f}")

def compact_index(seq, k):
    """Direct-address layout: positions[offsets[c]:offsets[c+1]] are the starts of k-mer code c."""
    lut = np.zeros(256, dtype=np.uint64)
    lut[ord("C")], lut[ord("G")], lut[ord("T")] = 1, 2, 3
    x = lut[np.frombuffer(seq.encode(), dtype=np.uint8)]
    N = len(seq) - k + 1
    codes = np.zeros(N, dtype=np.uint64)
    for j in range(k):                               # vectorized Horner's rule: 2-bit code of every k-mer
        codes = codes * 4 + x[j:j + N]
    positions = np.argsort(codes, kind="stable").astype(np.uint32)   # grouped by code, increasing inside
    offsets = np.zeros(4 ** k + 1, dtype=np.uint32)
    np.cumsum(np.bincount(codes.astype(np.int64), minlength=4 ** k), out=offsets[1:])
    return offsets, positions

def lookup(offsets, positions, kmer):
    c = 0
    for ch in kmer:
        c = 4 * c + "ACGT".index(ch)
    return positions[offsets[c]:offsets[c + 1]].tolist()

idx11 = build_index(yeast, 11)
offsets, positions = compact_index(yeast, 11)
assert all(lookup(offsets, positions, w) == p for w, p in idx11.items())
print(offsets.nbytes, positions.nbytes)

counts = Counter({w: len(p) for w, p in idx11.items()})
N = len(yeast) - 10
print(counts.most_common(3), round(sum(c * c for c in counts.values()) / N, 2))
```

```text
[('ACG', [0, 4, 8]), ('CGG', [5]), ('CGT', [1, 9]), ('GAC', [7]), ('GGA', [6]), ('GTA', [2]), ('TAC', [3])]
[4]
5386 230208
phiX174    k=11 N=   5376 D=   5366 longest=TGACGCAGAAG x  2   1.02 MB  189.4 B/position
yeast chrI k= 6 N= 230203 D=   4096 longest=TTTTTT x705   9.91 MB   43.0 B/position
yeast chrI k= 8 N= 230201 D=  56635 longest=TTTTTTTT x264  18.00 MB   78.2 B/position
yeast chrI k=11 N= 230198 D= 211528 longest=TTTTTTTTTTT x105  44.68 MB  194.1 B/position
yeast chrI k=16 N= 230193 D= 225568 longest=TTTTTTTTTTTTTTTT x 34  47.76 MB  207.5 B/position
yeast chrI k=20 N= 230189 D= 226183 longest=TTTTTTTTTTTTTTTTTTTT x 19  48.75 MB  211.8 B/position
a = 173 B per distinct k-mer, b = 38 B per position, max relative error 0.114
16777220 920792
[('TTTTTTTTTTT', 105), ('AAAAAAAAAAA', 85), ('ATATATATATA', 21)] 1.34
```

The direct-address arrays return exactly the same lists as the dictionary for all 211,528 distinct 11-mers. Memory per position falls from 194 bytes (Python objects) to 4 bytes (one `uint32`): the asymptotics are identical, the constant is not ([[Python Object Model]]).

## Worked example

> [!example] Index and query by hand (invented sequence)
> $T = $ `ACGTACGGACGT` ($n = 12$), $k = 3$, so $N = 10$ positions.
>
> 1. **Build.** `ACG` → [0, 4, 8], `CGT` → [1, 9], `GTA` → [2], `TAC` → [3], `CGG` → [5], `GGA` → [6], `GAC` → [7]. Seven distinct 3-mers; list lengths sum to $3 + 2 + 1 + 1 + 1 + 1 + 1 = 10 = N$.
> 2. **Query** $P = $ `ACGGAC` ($m = 6$) with its first 3-mer `ACG`: candidates 0, 4, 8. Verify: $T[0..6) = $ `ACGTAC` (no), $T[4..10) = $ `ACGGAC` (yes), $T[8..14)$ runs past the end (no). Output $\{4\}$.
> 3. **Two seeds.** The 3-mers of $P$ at offsets 0 and 3 are `ACG` and `GAC`. `GAC` → [7] gives candidate $7 - 3 = 4$. Candidate 4 receives two votes, 0 and 8 one each: requiring two votes would have skipped two of the three verifications.
> 4. **Cost.** Two lookups and four list entries read, against 7 shifts for a naive scan of this tiny text; on a genome the naive scan reads $n$ letters per query while the index reads only the lists.

## Common misconceptions

> [!warning] "A k-mer query is O(1)"
> Finding the list is expected $O(1)$; reading it is $O(|I(w)|)$. Queries drawn from a genome hit long lists more often than short ones (size bias), so repeats dominate the cost: on yeast chromosome I, 3 k-mers out of 211,528 cause 6.1 % of the expected query work (Exercise 5).

> [!warning] "Index memory is proportional to the number of distinct k-mers"
> The lists hold one entry per position whatever $k$: memory is $\Theta(n)$ even when $D$ is small ($k = 6$: 4,096 keys, still 9.9 MB for 230 kb). Only the per-key overhead depends on $D$.

> [!warning] "A larger k is always better"
> Larger $k$ shortens random lists ([[K-mer#The $4^k$ space and expected counts]]) but breaks direct addressing beyond $k \approx 13$, and a read with $e$ errors only guarantees exact pieces of length about $L/(e+1)$: if $k$ exceeds it, seeds miss true locations ([[Pigeonhole Principle]]).

> [!warning] "An index of the plus strand cannot find minus-strand matches"
> It can: query the reverse complement of the pattern. Indexing both strands doubles memory without adding information.

## Exercises

> [!question] Exercise 1 (L2)
> Build by hand the inverted index of the invented sequence `GATTAGATTC` for $k = 3$, check that the list lengths sum to $N$, and find `GATTC` with its first 3-mer.

> [!success]- Solution
> $N = 10 - 3 + 1 = 8$. `GAT` → [0, 5], `ATT` → [1, 6], `TTA` → [2], `TAG` → [3], `AGA` → [4], `TTC` → [7]: $2 + 2 + 1 + 1 + 1 + 1 = 8$. Seed `GAT` gives candidates 0 and 5; $T[0..5) = $ `GATTA` fails, $T[5..10) = $ `GATTC` matches. Output $\{5\}$.

> [!question] Exercise 2 (L2)
> Plan a direct-address index of the human genome ($3.055 \times 10^9$ bases, plus strand) for $k = 12$ with 4-byte offsets and positions. How much memory does it need, does it fit in 16 GB, and what changes if you index both strands?

> [!success]- Solution
> Offsets: $(4^{12} + 1) \times 4 = 67.1$ MB. Positions: $3.055 \times 10^9 \times 4 = 12.2$ GB. Total about 12.3 GB: it fits in 16 GB with little room for the sequence itself (0.76 GB packed). Both strands double the positions to 24.4 GB, which does not fit; query the reverse complement instead. 4-byte positions are enough since $3.055 \times 10^9 < 2^{32} \approx 4.29 \times 10^9$, but a genome larger than 4.29 Gb would need 5- or 8-byte positions.

> [!question] Exercise 3 (L2, Python)
> Take the 33 bases of yeast chromosome I starting at 150,000, introduce two substitutions (positions 4 and 20 of the read), cut the read into three non-overlapping 11-mers, collect candidate starts from `idx11` with votes, and keep the candidates within Hamming distance 2.

> [!success]- Solution
> ```python
> def seed_candidates(index, read, k):
>     """Candidate starts voted by the non-overlapping k-mers of a read (pigeonhole seeds)."""
>     votes = Counter()
>     for off in range(0, len(read) - k + 1, k):
>         for p in index.get(read[off:off + k], []):
>             votes[p - off] += 1
>     return votes
>
> start = 150_000
> read = list(yeast[start:start + 33])
> for j in (4, 20):                                  # two substitutions, in pieces 0 and 1
>     read[j] = {"A": "C", "C": "G", "G": "T", "T": "A"}[read[j]]
> read = "".join(read)
> votes = seed_candidates(idx11, read, 11)
> print(dict(votes), [(c, sum(x != y for x, y in zip(read, yeast[c:c + 33]))) for c in votes])
> ```
> Output: `{80560: 1, 150000: 1} [(80560, 13), (150000, 2)]`. Two errors destroy two pieces; the third, intact piece votes for the true start 150,000, which verification accepts with 2 mismatches ([[Hamming Distance]]). It also occurs at another place in the chromosome, a chance hit rejected with 13 mismatches. Three pieces for two errors is the pigeonhole minimum; one vote per candidate is all it guarantees.

> [!question] Exercise 4 (L3, Python)
> Index only the 11-mers of yeast chromosome I that start at multiples of 11. Compare its memory with the full index and test, on 1,000 random substrings of length 21, 20 and 15, how many are found when every k-mer of the query is looked up.

> [!success]- Solution
> ```python
> def build_sampled(seq, k, step):
>     """Index only the k-mers starting at multiples of step."""
>     index = {}
>     for i in range(0, len(seq) - k + 1, step):
>         index.setdefault(seq[i:i + k], []).append(i)
>     return index
>
> def find_sampled(index, seq, pattern, k):
>     """Look up every k-mer of the query, shift each hit back by its offset, verify."""
>     hits = set()
>     for off in range(len(pattern) - k + 1):
>         for p in index.get(pattern[off:off + k], []):
>             s = p - off
>             if s >= 0 and seq[s:s + len(pattern)] == pattern:
>                 hits.add(s)
>     return sorted(hits)
>
> k = 11
> sampled, size = traced_size(build_sampled, yeast, k, k)
> print(round(size / 1e6, 2), len(sampled))
> random.seed(2)
> for L in (2 * k - 1, 2 * k - 2, 15):
>     starts = random.sample(range(len(yeast) - L), 1000)
>     print(L, sum(s in find_sampled(sampled, yeast, yeast[s:s + L], k) for s in starts))
> ```
> ```text
> 3.99 20740
> 21 1000
> 20 901
> 15 455
> ```
> The sampled index is 11 times smaller (3.99 MB, 20,740 k-mers). Length $21 = k + s - 1$ is always found, as the guarantee predicts; at 20, the 1 in 11 substrings whose start is $\equiv 1 \pmod{11}$ contain no sampled k-mer and are missed (99 of 1,000); at 15, only starts within 4 positions before a multiple of 11 are found. Sampling trades memory for a minimum match length.

> [!question] Exercise 5 (L3, Python)
> On the $k = 11$ index of yeast chromosome I, how many k-mers occur more than 20 times, how many positions do they cover, and what share of the size-biased query work $\sum_w c_w^2$ do they cause? What would a cut-off at 20 cost?

> [!success]- Solution
> ```python
> heavy = [w for w, c in counts.items() if c > 20]
> work = sum(c * c for c in counts.values())
> print(len(heavy), sum(counts[w] for w in heavy), round(sum(counts[w] ** 2 for w in heavy) / work, 3))
> # 3 211 0.061
> ```
> Three k-mers (poly-T, poly-A, `ATATATATATA`) cover 211 of 230,198 positions (0.09 %) but 6.1 % of the work of genome-drawn queries, because a list of length $c$ is hit $c$ times and read $c$ times. A cut-off at 20 removes that work and loses only seeds inside these low-complexity runs, where a placement would be ambiguous anyway. Running the same computation on a repeat-rich genome, before choosing the cut-off, shows how much work and how many seeds it trades ([[Repeat Masking]]).

## Mastery checklist

- [ ] 1 Recognized: I can define an inverted index, a posting list, and state that the lists partition the $N = n - k + 1$ positions.
- [ ] 2 Understood: I can explain expected $O(1)$ lookup versus $O(|I(w)|)$ reading, the size-biased query cost $\sum_w c_w^2 / N$, and the guarantee of sampled indexes.
- [ ] 3 Practiced: I can build the index as a dictionary and as direct-address arrays, query patterns with seeds and votes, and measure its memory with `tracemalloc`.
- [ ] 4 Applied: in [[05-sequence-search]], I index a real genome, report its memory per position and its longest lists, and map reads with pigeonhole seeds and verification.
- [ ] 5 Explained: I can teach which layout fits which genome and $k$, why repeats dominate query time, and when to move to sampled ([[Minimizer]]) or compressed ([[FM-Index]]) indexes.

## References

[^ning]: [[Ning 2001 - SSAHA - A Fast Search Method for Large DNA Databases]], *Genome Research* 11(10):1725-1729: the DNA database organized into a hash table of k-tuple positions.
[^altschul]: [[Altschul 1990 - Basic Local Alignment Search Tool]], *Journal of Molecular Biology* 215(3):403-410: seeds from short word matches, extended into high-scoring segment pairs.
[^xin]: [[Xin 2016 - Optimal Seed Solver]], *Bioinformatics* 32(11):1632-1642, background: $e + 1$ non-overlapping seeds in hash-table-based mappers, sensitivity and seed frequency.
[^clrs11]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 11 "Hash Tables": chaining, load factor and expected $O(1)$ operations.
[^6006]: [[MIT 6.006 - Introduction to Algorithms]], Spring 2020, lecture 4 "Hashing": hash tables with resizing, expected and amortized bounds.
[^bioc]: [[Bioconductor]], package Biostrings 2.70.2: dataset `phiX174Phage` (six versions of the phiX174 genome, the first from GenBank NC_001422.1) and dataset `yeastSEQCHR1` (*S. cerevisiae* chromosome I from the Saccharomyces Genome Database), as described in the package documentation. Tool documentation, used only for data provenance.
[^goffeau]: [[Goffeau 1996 - Life with 6000 Genes]], *Science* 274(5287): 12,068 kb on 16 chromosomes.
[^blattner]: [[Blattner 1997 - The Complete Genome Sequence of Escherichia coli K-12]], *Science* 277(5331):1453-1462: 4,639,221 bp.
[^nurk]: [[Nurk 2022 - The Complete Sequence of a Human Genome]], *Science*: 3.055 Gbp T2T-CHM13 assembly.
[^langmead]: [[Langmead 2009 - Ultrafast and Memory-Efficient Alignment of Short DNA Sequences to the Human Genome]], *Genome Biology* 10(3):R25, abstract: Burrows-Wheeler index of the human genome with a memory footprint of about 1.3 GB.
