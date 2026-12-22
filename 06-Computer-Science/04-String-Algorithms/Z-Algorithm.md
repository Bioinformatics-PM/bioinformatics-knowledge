---
aliases:
  - Z-Function
  - Z-Array
  - Z-Values
  - Fundamental Preprocessing
  - Algorithme Z
tags:
  - type/algorithm
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Exact Pattern Matching]]"
  - "[[String]]"
  - "[[Big O Notation]]"
  - "[[Loop Invariant]]"
related:
  - "[[Knuth-Morris-Pratt Algorithm]]"
  - "[[Boyer-Moore Algorithm]]"
  - "[[Amortized Analysis]]"
  - "[[Suffix Array]]"
  - "[[Repeat Masking]]"
projects:
  - "[[05-sequence-search]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Algorithms on Strings, Trees, and Sequences (Gusfield)]]"
---

# Z-Algorithm

> [!abstract]
> The Z-algorithm computes, for every position $i$ of a string, the length $Z[i]$ of the longest substring starting at $i$ that matches a prefix of the string, in $O(n)$ time, by reusing the rightmost interval already known to copy the prefix (the Z-box). Run on `pattern $ text`, it finds every exact occurrence in $O(n + m)$ worst case, and Gusfield builds the classical matchers on it as their "fundamental preprocessing".

## Problem

- **Input**: a string $S$ of length $n$ over an alphabet $\Sigma$.
- **Output**: the array $Z[0..n)$ with $Z[i] = \max\{\ell \ge 0 : S[i..i+\ell) = S[0..\ell)\}$ for $1 \le i < n$ (0-based, half-open intervals), and $Z[0] = n$ by convention. Gusfield calls these values the **Z-values** and their computation **fundamental preprocessing**; his book is 1-based ($Z_i$ for $i > 1$).[^gus1]
- **Matching**: with a separator $\$ \notin \Sigma$, a pattern $P$ of length $m$ occurs in a text $T$ at $j$ exactly when $Z[m + 1 + j] = m$ in $S = P\$T$.[^gus1]
- **Biological use**: exact search for a motif, primer or restriction site ([[Exact Pattern Matching]]) with a worst-case linear bound, including the self-similar patterns (`ATATAT`, poly-A) on repetitive sequence that make the naive method quadratic; periods of a read, to recognize a microsatellite (Exercise 3); the preprocessing step of [[Knuth-Morris-Pratt Algorithm]] and [[Boyer-Moore Algorithm]].

## Intuition

$Z[i]$ asks: if I restart reading at $i$, how long does the string agree with its own beginning? Computing each value from scratch is the naive algorithm run on $S$ against itself, $O(n^2)$ in the worst case. The saving comes from one observation. Once we know that $S[l..r)$ is a copy of $S[0..r-l)$ (a **Z-box**), every position $i$ inside the box sees, up to $r$, the same letters as position $i' = i - l$ near the start, whose value is already computed. So $Z[i]$ is copied from $Z[i']$, and letters are compared explicitly only from $r$ on, where nothing is known yet. Since $r$ only moves right, each letter of $S$ is matched successfully at most once.

![[z-algorithm-z-box.svg]]

## Mathematical formulation

Let $[l, r)$ be the Z-box with the largest right end among the boxes $[j, j + Z[j])$, $1 \le j < i$ (initially $l = r = 0$). By definition $S[l..r) = S[0..r-l)$. For the next position $i$:

- **Case 1, $i \ge r$.** No information: compare $S[i + k]$ with $S[k]$ for $k = 0, 1, \dots$ until a mismatch or the end of $S$.
- **Case 2, $i < r$.** Let $i' = i - l$ and $\beta = S[i..r)$, of length $r - i$. Then $\beta = S[i'..r-l)$, so $S$ agrees with its prefix for at least $\min(Z[i'], r - i)$ letters after $i$.
  - **2a, $Z[i'] < r - i$**: then $Z[i] = Z[i']$. The mismatch $S[i' + Z[i']] \ne S[Z[i']]$ that stopped $Z[i']$ lies inside the copy, so $S[i + Z[i']] = S[i' + Z[i']] \ne S[Z[i']]$ and the match at $i$ stops at the same offset.
  - **2b, $Z[i'] \ge r - i$**: then $Z[i] \ge r - i$, and comparisons resume at $S[r]$ against $S[r - i]$.
- If $i + Z[i] > r$, the box becomes $[i, i + Z[i])$.

These are Gusfield's cases.[^gus1] Code merges them into one line, $Z[i] \leftarrow \min(Z[i - l], r - i)$ followed by extension: in case 2a the first extension comparison fails at once.

**Linear time.** Each iteration makes at most one *mismatching* comparison, the one that ends its extension: fewer than $n$ in all. Every *matching* comparison reads a position at or beyond the current $r$ (case 1 starts at $i \ge r$, case 2b at $r$), and the update then moves $r$ past it; since $r \le n$ never decreases, there are at most $n$ of them. Hence fewer than $2n$ comparisons, $O(n)$ time.[^gus1] The bound is nearly reached by `A`$^{n-1}$`C` (Exercise 2).

**Matching.** Since $\$$ occurs only at index $m$ of $S = P\$T$, no match with the prefix can cross it, so $Z[i] \le m$ for every $i > m$, and $Z[m + 1 + j] = m$ if and only if $T[j..j+m) = P$. Total cost $O(n + m)$.[^gus1]

**Periods and borders.** $d$ ($1 \le d < n$) is a **period** of $S$, meaning $S[k] = S[k + d]$ for all $0 \le k < n - d$, if and only if $Z[d] = n - d$: the suffix starting at $d$ is a prefix, i.e. $S[0..n-d)$ is a **border** (both a prefix and a suffix). Periods are what allows occurrences of a pattern to overlap ([[Exact Pattern Matching#Mathematical formulation]]).

## Algorithm

```text
Z-ALGORITHM(S)                                   // n = |S|
1  Z[0] = n; l = r = 0                           // Z-box [l, r): S[l..r) = S[0..r-l)
2  for i = 1 to n - 1
3      if i < r: Z[i] = min(Z[i - l], r - i)     // case 2: copy from the prefix, capped at r
4      else:     Z[i] = 0                        // case 1
5      while i + Z[i] < n and S[Z[i]] = S[i + Z[i]]
6          Z[i] = Z[i] + 1                       // explicit comparisons, at or beyond r
7      if i + Z[i] > r: l = i; r = i + Z[i]      // the box reaching furthest right
8  return Z

Z-MATCH(T, P):  Z = Z-ALGORITHM(P $ T);  return { i - m - 1 : m < i, Z[i] = m }
```

## Complexity

| | Time | Space |
|---|---|---|
| Z-algorithm on $S$ | $O(n)$, fewer than $2n$ comparisons[^gus1] | $O(n)$ for the array |
| Z-matching on $P\$T$ | $O(n + m)$ worst case[^gus1] | $O(n + m)$, or $O(m)$ with the pattern-only scan (Exercise 4) |
| Naive matching | $\Theta(nm)$ worst case | $O(1)$ |
| [[Knuth-Morris-Pratt Algorithm]] | $O(n + m)$ worst case, online | $O(m)$ |

## Implementation

```python
import random

def z_array(s: str) -> list[int]:
    """Z[i] = length of the longest common prefix of s and s[i:]; Z[0] = len(s) by convention."""
    n = len(s)
    z = [0] * n
    if n:
        z[0] = n
    l = r = 0                                  # Z-box [l, r): s[l:r] == s[:r - l], r maximal so far
    for i in range(1, n):
        if i < r:                              # inside the Z-box: copy from i - l, capped at the box end
            z[i] = min(r - i, z[i - l])
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1                          # explicit comparisons
        if i + z[i] > r:
            l, r = i, i + z[i]                 # a Z-box reaching further right
    return z

def z_matches(text: str, pattern: str, sep: str = "$") -> list[int]:
    """Occurrences of pattern in text: positions where Z(pattern + sep + text) equals len(pattern)."""
    m = len(pattern)
    z = z_array(pattern + sep + text)          # sep must not occur in pattern or text
    return [i - m - 1 for i in range(m + 1, len(z)) if z[i] == m]

def naive_matches(text, pattern):              # the oracle of Exact Pattern Matching
    return [i for i in range(len(text) - len(pattern) + 1) if text[i:i + len(pattern)] == pattern]

print(z_array("ACAGACACAGACAT"))
print(z_matches("GATATATGCATATAC", "ATA"))
random.seed(3)
for _ in range(2000):
    t = "".join(random.choices("AC", k=random.randint(0, 40)))
    p = "".join(random.choices("AC", k=random.randint(1, 5)))
    assert z_matches(t, p) == naive_matches(t, p)
print("agrees with the naive oracle on 2000 random cases")
```

```text
[14, 0, 1, 0, 3, 0, 7, 0, 1, 0, 3, 0, 1, 0]
[1, 3, 9, 11]
agrees with the naive oracle on 2000 random cases
```

The overlapping occurrences of `ATA` at 1, 3, 9 and 11 are the ones the naive oracle reports on the same invented text in [[Exact Pattern Matching#Implementation]]. Random tests over the two-letter alphabet `AC` produce many periodic patterns, the inputs where a wrong box update would show.

## Worked example

> [!example] Z-values of `ACAGACACAGACAT` (invented, $n = 14$)
> Each row gives the case, the comparisons made by the code above (`=` match, `x` mismatch) and the box afterwards.
>
> | $i$ | case | reasoning | comparisons | $Z[i]$ | box $[l, r)$ |
> |---:|---|---|---|---:|---|
> | 1 | 1 | `A` vs `C` | x | 0 | $[0, 0)$ |
> | 2 | 1 | `A`=`A`, then `C` vs `G` | = x | 1 | $[2, 3)$ |
> | 3 | 1 | `A` vs `G` | x | 0 | $[2, 3)$ |
> | 4 | 1 | `ACA` matches, then `G` vs `C` | = = = x | 3 | $[4, 7)$ |
> | 5 | 2a | $i' = 1$: $Z[1] = 0 < r - i = 2$ | x | 0 | $[4, 7)$ |
> | 6 | 2b | $i' = 2$: $Z[2] = 1 \ge 1$; resume at $S[7]$ | = = = = = = x | 7 | $[6, 13)$ |
> | 7 | 2a | $Z[1] = 0 < 6$ | x | 0 | $[6, 13)$ |
> | 8 | 2a | $Z[2] = 1 < 5$ | x | 1 | $[6, 13)$ |
> | 9 | 2a | $Z[3] = 0 < 4$ | x | 0 | $[6, 13)$ |
> | 10 | 2b | $Z[4] = 3 \ge 3$; $S[3]$ = `G` vs $S[13]$ = `T` | x | 3 | $[6, 13)$ |
> | 11 | 2a | $Z[5] = 0 < 2$ | x | 0 | $[6, 13)$ |
> | 12 | 2b | $Z[6] = 7 \ge 1$; $S[1]$ = `C` vs $S[13]$ = `T` | x | 1 | $[6, 13)$ |
> | 13 | 1 | `A` vs `T` | x | 0 | $[6, 13)$ |
>
> Totals: 10 matching comparisons (all at positions never matched before) and 13 mismatches, 23 comparisons for $n = 14$, below $2n = 28$. Values from 7 to 12 cost one comparison each because the box $[6, 13)$, a copy of `ACAGACA`, already holds their answer (figure above).

## Limitations

> [!warning] "`Z[i] == m` is the test, whatever the concatenation"
> Only with a separator that occurs in neither string. With a plain `P + T`, a match can run past the end of the pattern into the text, so $Z$ can exceed $m$: for $P$ = `AC`, $T$ = `ACAC`, $Z$(`ACACAC`) $= [6, 0, 4, 0, 2, 0]$ and the test `== m` misses the occurrence at 0. Test $Z[i] \ge m$ for $i \ge m$ instead, or use a separator outside the alphabet; `N` is a bad choice in sequence data, where it is a real symbol ([[IUPAC Nucleotide Code]]).

> [!warning] "Linear time makes it faster than the naive search"
> On random DNA the naive method already makes fewer than $4/3$ comparisons per position ([[Exact Pattern Matching#Mathematical formulation]]); the Z-algorithm makes about $1.27$ per position (Exercise 2) and allocates an integer per position of $P\$T$. What it buys is the **guarantee** on repetitive sequence (poly-A tracts, microsatellites), where the naive method is quadratic.

- **Memory.** `z_matches` builds an array as long as the text; on a chromosome, use the pattern-only scan of Exercise 4 or [[Knuth-Morris-Pratt Algorithm]], which keep $O(m)$.
- **One pattern, one text.** Several patterns call for [[Aho-Corasick Algorithm]]; many queries against a fixed genome call for an index ([[Suffix Array]], [[FM-Index]]).
- **Exact only.** One sequencing error hides an occurrence: see [[Hamming Distance]] and [[Approximate Pattern Matching]].

## Advanced (L3)

- **Fundamental preprocessing.** Gusfield presents the Z-algorithm first because the preprocessing of the classical methods can be derived from Z-values: the KMP failure values from the Z-array of $P$, and the Boyer-Moore good-suffix table from the Z-array of the reversed pattern.[^gus1][^gus2] Exercise 5 performs the first conversion in $O(m)$; [[Boyer-Moore Algorithm]] implements the second.
- **Z-values are one row of LCP information.** $Z[i]$ is the length of the longest common prefix of the suffixes $S[0..)$ and $S[i..)$. A [[Suffix Tree]], or a [[Suffix Array]] with its [[Longest Common Prefix Array]], answers this question for every pair of suffixes; the Z-array answers it for pairs involving the first suffix only, which is all single-pattern matching needs.
- **Periods of reads.** The smallest $d$ with $Z[d] = n - d$ is the smallest period; when it is much shorter than the read, the read is a tandem repeat of $S[0..d)$, the kind of low-complexity sequence that [[Repeat Masking]] flags (Exercise 3).

## Variants and successors

- **Same bound, streaming**: [[Knuth-Morris-Pratt Algorithm]] reads the text once, left to right, with $O(m)$ memory.
- **Skipping text**: [[Boyer-Moore Algorithm]] uses Z-values of the reversed pattern for its good-suffix rule.
- **Hashing**: [[Rabin-Karp Algorithm]] over a [[Rolling Hash]]; **sets of patterns**: [[Aho-Corasick Algorithm]].
- **Both strands**: run Z-matching for $P$ and for its [[Reverse Complement]], as for any exact matcher.

## Exercises

> [!question] Exercise 1 (L2)
> Compute by hand the Z-array of `GAGAGTGAG`, marking which values come from case 2a. What do $Z[2]$ and $Z[6]$ say about the string?

> [!success]- Solution
> $Z = [9, 0, 3, 0, 1, 0, 3, 0, 1]$ (checked with `z_array`). $Z[2] = 3$ opens the box $[2, 5)$; $i = 3$ is case 2a ($Z[1] = 0 < 2$); $i = 4$ is case 2b ($Z[2] = 3 \ge 1$), extended by one comparison, `A` vs `T`, which fails, so $Z[4] = 1$. Then $Z[6] = 3$ (case 1, box $[6, 9)$), $i = 7$ is case 2a and $i = 8$ case 2b ($Z[2] = 3 \ge 1$, stopped by the end of the string). $Z[2] = 3$ means `GAG` reappears at 2; $Z[6] = 3 = n - 6$ means `GAG` is a border, so 6 is a period of the string.

> [!question] Exercise 2 (L2)
> Prove that case 2a needs no new information, then count the comparisons of the algorithm on `A`$^n$, `(AC)`$^{n/2}$, random DNA and `A`$^{n-1}$`C` for $n = 100{,}000$. Which input comes closest to $2n$, and why?

> [!success]- Solution
> Case 2a: shown in the Mathematical formulation, the mismatch ending $Z[i']$ sits at offset $i' + Z[i'] < r - l$, inside the copied prefix, so it also ends $Z[i]$. Counting version:
> ```python
> def z_array_counted(s):
>     n, comps = len(s), 0
>     z = [0] * n
>     l = r = 0
>     for i in range(1, n):
>         if i < r:
>             z[i] = min(r - i, z[i - l])
>         while i + z[i] < n:
>             comps += 1
>             if s[z[i]] != s[i + z[i]]:
>                 break
>             z[i] += 1
>         if i + z[i] > r:
>             l, r = i, i + z[i]
>     return comps
> random.seed(4)
> n = 100_000
> for name, s in [("A^n", "A" * n), ("(AC)^n/2", "AC" * (n // 2)),
>                 ("random DNA", "".join(random.choices("ACGT", k=n))),
>                 ("A^(n-1)C", "A" * (n - 1) + "C")]:
>     print(f"{name:12s} {z_array_counted(s):7d} comparisons, 2n = {2 * n}")
> ```
> ```text
> A^n            99999 comparisons, 2n = 200000
> (AC)^n/2      149998 comparisons, 2n = 200000
> random DNA    126513 comparisons, 2n = 200000
> A^(n-1)C      199997 comparisons, 2n = 200000
> ```
> `A`$^{n-1}$`C` is the worst: $i = 1$ matches $n - 2$ letters (box $[1, n-1)$), then every later $i$ inherits $Z[i] = r - i$ (case 2b) and spends exactly one comparison, the failing `A` vs `C` at position $n - 1$: about $(n - 2) + (n - 1)$ comparisons. On `A`$^n$ the extensions stop at the end of the string without a mismatch, which saves the second $n$.

> [!question] Exercise 3 (L2, Python)
> Use the Z-array to compute the smallest period of a string, and classify the invented reads `CAGCAGCAGCAGCAGCA`, `ACACACACACAC`, `GATTACAGATTACA` and `ACGTTGCA`: which are tandem repeats of a short unit?

> [!success]- Solution
> ```python
> def smallest_period(s: str) -> int:
>     """Smallest d >= 1 such that s[i] == s[i + d] for all valid i (d = len(s) if none smaller)."""
>     z = z_array(s)
>     return next((d for d in range(1, len(s)) if z[d] == len(s) - d), len(s))
> for read in ["CAGCAGCAGCAGCAGCA", "ACACACACACAC", "GATTACAGATTACA", "ACGTTGCA"]:   # invented reads
>     d = smallest_period(read)
>     print(read, d, read[:d], round(len(read) / d, 2))
> ```
> ```text
> CAGCAGCAGCAGCAGCA 3 CAG 5.67
> ACACACACACAC 2 AC 6.0
> GATTACAGATTACA 7 GATTACA 2.0
> ACGTTGCA 7 ACGTTGC 1.14
> ```
> The first two are microsatellite-like: units of 3 and 2 repeated about 6 times (the first ends in a partial copy, which a period allows). The third is an exact duplication of a 7-mer. The last has period 7 only because it starts and ends with `A` (border of length 1): a ratio $n/d$ close to 1 means no repeat structure.

> [!question] Exercise 4 (L3, Python)
> Keep the Z-array of the pattern only and scan the text left to right, maintaining a box $[l, r)$ in the text such that $T[l..r) = P[0..r-l)$. Implement it, test it against the oracle, and state its memory use.

> [!success]- Solution
> Inside the box, $T[i..r) = P[i - l..r - l)$, so $\min(Z_P[i - l], r - i)$ letters are known to match $P$; extend from there as before.
> ```python
> def z_scan(text: str, pattern: str) -> list[int]:
>     """Occurrences using Z-values of the pattern only: O(m) extra memory, text read left to right."""
>     zp, m = z_array(pattern), len(pattern)
>     l = r = 0                                  # text[l:r] == pattern[:r - l]
>     hits = []
>     for i in range(len(text)):
>         k = min(r - i, zp[i - l]) if i < r else 0
>         while k < m and i + k < len(text) and pattern[k] == text[i + k]:
>             k += 1
>         if i + k > r:
>             l, r = i, i + k
>         if k == m:
>             hits.append(i)
>     return hits
> random.seed(5)
> for _ in range(2000):
>     t = "".join(random.choices("AC", k=random.randint(0, 40)))
>     p = "".join(random.choices("AC", k=random.randint(1, 5)))
>     assert z_scan(t, p) == naive_matches(t, p)
> print(z_scan("GATATATGCATATAC", "ATA"), "and 2000 random cases agree")
> ```
> ```text
> [1, 3, 9, 11] and 2000 random cases agree
> ```
> Memory: $O(m)$ for $Z_P$ plus the output; the box never exceeds $m$ letters, so $i - l < m$ indexes $Z_P$ safely. Time stays $O(n + m)$ by the same argument ($r$ only moves right). The text can be a stream, but the scan may look up to $m - 1$ letters ahead, so it needs a buffer of $m$ letters: [[Knuth-Morris-Pratt Algorithm]] avoids even that.

> [!question] Exercise 5 (L3, Python)
> The KMP failure function is $\pi[q]$ = length of the longest proper border of $P[0..q)$. Show that $\pi[q] = q - \min\{i \ge 1 : i + Z[i] \ge q\}$ (or 0 if no such $i < q$), and compute $\pi$ from $Z$ in $O(m)$.

> [!success]- Solution
> $P[0..q)$ has a border of length $t$ iff $P[q - t..q) = P[0..t)$, i.e. $Z[q - t] \ge t$. Writing $i = q - t$, the longest border corresponds to the smallest $i$ with $i + Z[i] \ge q$. Processing $i$ in increasing order and assigning each still-unset $q \in (i, i + Z[i]]$ gives exactly that; scanning $q$ downward from $i + Z[i]$ can stop at the first set entry, because an earlier $i''$ that set $q$ covered the whole interval $(i'', q] \supseteq (i, q]$. Each entry is set once: $O(m)$.
> ```python
> def failure_from_z(p: str) -> list[int]:
>     """pi[q] = longest proper border of p[:q], q = 0..m, computed from the Z-array in O(m)."""
>     m, z = len(p), z_array(p)
>     pi = [0] * (m + 1)
>     done = [False] * (m + 1)
>     for i in range(1, m):                      # smallest i first = longest border
>         for t in range(z[i], 0, -1):           # p[i:i+t] is a prefix: border of length t for p[:i+t]
>             if done[i + t]:
>                 break                          # i+1 .. i+t already set by an earlier, longer border
>             pi[i + t], done[i + t] = t, True
>     return pi
> def failure_direct(p):
>     return [0] + [max(b for b in range(q) if p[:b] == p[q - b:q]) for q in range(1, len(p) + 1)]
> print(failure_from_z("ACACAGA"))
> random.seed(6)
> assert all(failure_from_z(w) == failure_direct(w)
>            for w in ("".join(random.choices("AC", k=random.randint(1, 12))) for _ in range(2000)))
> print("matches the definition on 2000 random words")
> ```
> ```text
> [0, 0, 0, 1, 2, 3, 0, 1]
> matches the definition on 2000 random words
> ```
> These are the failure values of `ACACAGA` used in [[Knuth-Morris-Pratt Algorithm#Worked example]].

## Mastery checklist

- [ ] 1 Recognized: I can define $Z[i]$ and say how Z-values of $P\$T$ reveal the occurrences of $P$.
- [ ] 2 Understood: I can explain cases 1, 2a and 2b with the Z-box picture and prove the $2n$ comparison bound.
- [ ] 3 Practiced: I can implement the Z-algorithm, Z-matching and the pattern-only scan, tested against the naive oracle on periodic patterns.
- [ ] 4 Applied: I can use Z-values on real reads to find periods and tandem repeats, and search motifs on both strands of a genome in [[05-sequence-search]].
- [ ] 5 Explained: I can explain why Z-values are the fundamental preprocessing behind KMP and Boyer-Moore, when the separator matters, and what linear time does and does not buy on DNA.

## References

[^gus1]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], ch. 1 "Exact Matching: Fundamental Preprocessing and First Algorithms" (the naive method, Z-values and their computation in linear time, the simplest linear-time exact matching algorithm on $P\$T$).
[^gus2]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], ch. 2 "Exact Matching: Classical Comparison-Based Methods" (Boyer-Moore and Knuth-Morris-Pratt, whose preprocessing of the pattern is obtained from fundamental preprocessing).
