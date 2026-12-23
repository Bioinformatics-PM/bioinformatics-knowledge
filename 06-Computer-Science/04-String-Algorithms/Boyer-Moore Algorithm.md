---
aliases:
  - Boyer-Moore
  - BM Algorithm
  - Bad Character Rule
  - Good Suffix Rule
  - Algorithme de Boyer-Moore
tags:
  - type/algorithm
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Exact Pattern Matching]]"
  - "[[Z-Algorithm]]"
  - "[[Expected Value]]"
related:
  - "[[Knuth-Morris-Pratt Algorithm]]"
  - "[[Aho-Corasick Algorithm]]"
  - "[[Rabin-Karp Algorithm]]"
  - "[[Geometric Distribution]]"
  - "[[Amino Acid]]"
  - "[[Bit-Parallel String Matching]]"
projects:
  - "[[05-sequence-search]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Algorithms on Strings, Trees, and Sequences (Gusfield)]]"
  - "[[Boyer 1977 - A Fast String Searching Algorithm]]"
---

# Boyer-Moore Algorithm

> [!abstract]
> The Boyer-Moore algorithm compares the pattern with each text window from right to left and, after a mismatch, shifts the pattern by the larger of two precomputed jumps, the bad-character and good-suffix rules, so that most text letters are never read. On large alphabets it inspects a small fraction of the text, fewer as the pattern gets longer; on DNA's four letters the bad-character rule saturates and the gain is smaller.

## Problem

- **Input**: a text $T$ of length $n$ and a pattern $P$ of length $m \ge 1$ over an alphabet of $\sigma$ letters.
- **Output**: every occurrence of $P$ in $T$ (0-based starts, overlapping included), as in [[Exact Pattern Matching]]. The original paper searched for the first occurrence.[^boyer]
- **Promise**: on average, fewer than $n$ text letters are inspected, and the number inspected decreases as $m$ grows.[^boyer] Gusfield treats Boyer-Moore as the practical method of choice for exact matching.[^gus2]
- **Biological use**: searching protein sequences or long DNA patterns (a known insertion, a probe, a vector sequence) in large files; understanding why the classic "sublinear" search is less effective on nucleotide data, and how to recover the gain ([[05-sequence-search]]).

## Intuition

Align $P$ under the text and compare its **last** letter first. If the text letter there is, say, `W` and `W` does not occur in $P$, no alignment that covers this position can match: the pattern jumps past it, $m$ positions at once, after a single comparison. In general the mismatching text letter tells how far to shift to bring a copy of it in $P$ under it (**bad-character rule**), and the matched suffix tells how far to shift to bring another copy of that suffix under it (**good-suffix rule**). Both shifts depend on $P$ only, so they are tabulated in advance. The longer the pattern, the longer the possible jumps; the larger the alphabet, the more often the text letter is absent from the end of the pattern.

## Mathematical formulation

At shift $s$, compare $P[j]$ with $T[s + j]$ for $j = m - 1, m - 2, \dots$ until a mismatch at position $j$, with text letter $c = T[s + j]$ and matched **good suffix** $t = P[j+1..m)$, or until $j < 0$ (occurrence).

**Bad-character rule.** Let $R(c)$ be the rightmost position of $c$ in $P$ ($-1$ if absent). Shift by $\max(1, j - R(c))$: the smallest shift that puts a $c$ of $P$ under $T[s + j]$, when that $c$ lies left of $j$.[^gus2] The **extended** version uses the rightmost $c$ strictly left of $j$, which always gives a positive shift (Exercise 4).[^gus2]

**Strong good-suffix rule.** Shift $P$ so that the rightmost copy of $t$ in $P$ **not preceded by $P[j]$** lies under the matched text; if there is none, shift so that the longest prefix of $P$ that is a suffix of $t$ lies under the end of the matched text; after an occurrence, shift by the smallest period of $P$.[^gus2] With 0-based tables computed from $P$ alone:

$$\text{shift}_{gs}(j) = \begin{cases} m - 1 - L[j+1] & \text{if } L[j+1] \ge 0,\\ m - \ell'[j+1] & \text{otherwise,} \end{cases}$$

where $L[i]$ is the end position of that rightmost copy of $P[i..m)$ ($-1$ if none) and $\ell'[i]$ the length of the longest suffix of $P[i..m)$ that is a prefix of $P$. Both come from $N[k]$, the length of the longest suffix of $P[0..k]$ that is also a suffix of $P$, which is the Z-array of the reversed pattern read backwards ([[Z-Algorithm#Advanced (L3)]]):[^gus2] a copy ending at $k$ with $N[k] = m - i$ exactly is a copy of $P[i..m)$ whose preceding letter differs from $P[i-1]$.

> [!tip] In plain words
> Some letters at the end of the pattern have matched: slide the pattern until another copy of them falls under the same text. The first case measures that slide. The second, without a copy, lines up the longest beginning of the pattern that still agrees.

**Safety.** Each rule moves $P$ to the nearest alignment that is consistent with what has been read (the letter $c$, or the suffix $t$ and the fact that $P[j]$ mismatched); every skipped alignment contradicts it. Both rules are safe, so their maximum is safe, and no occurrence is missed.[^gus2]

**Why the alphabet matters (bad-character rule alone).** Take a long random pattern and an i.i.d. uniform text. In most windows the first comparison, at $j = m - 1$, fails (probability $(\sigma - 1)/\sigma$); the shift is then the distance from the end of $P$ to the rightmost copy of $c$ in $P[0..m-1)$, a [[Geometric Distribution|geometric]] variable of mean about $\sigma$. With probability $1/\sigma$ the last letters match, and the shift is usually small. So the mean shift is about $\sigma - 1$ and, as in the naive analysis, a window costs about $\sigma/(\sigma - 1)$ comparisons, giving roughly

$$\frac{\sigma/(\sigma - 1)}{\sigma - 1} = \frac{\sigma}{(\sigma - 1)^2} \text{ comparisons per text letter, independent of } m.$$

> [!tip] In plain words
> Divide the cost of one window, about $\sigma/(\sigma - 1)$ comparisons, by the distance jumped, about $\sigma - 1$ letters. A larger alphabet means longer jumps. A result below 1 means that some letters of the text are never looked at.

For proteins ($\sigma = 20$) that is $0.055$, twenty times fewer than the naive $1.05$; for DNA ($\sigma = 4$) it is $0.44$, only three times fewer than $1.33$. The measured curves below agree: on DNA the bad-character rule alone does not improve with $m$, and only the good-suffix rule, whose shifts grow with the length of the matched suffix, keeps the cost decreasing.

![[boyer-moore-alphabet-size.svg]]

## Algorithm

```text
BOYER-MOORE(T, P)
1  R = rightmost position of each letter in P            // bad-character table, O(m + sigma)
2  L, l' = good-suffix tables from Z(reverse(P))          // O(m)
3  s = 0
4  while s <= n - m
5      j = m - 1
6      while j >= 0 and P[j] = T[s + j]: j = j - 1         // right to left
7      if j < 0
8          report s; s = s + m - l'[1]                    // shift by the smallest period
9      else
10         bc = max(1, j - R[T[s + j]])
11         gs = good-suffix shift for P[j+1 .. m)  (0 if j = m - 1)
12         s = s + max(bc, gs)
```

## Complexity

| | Time | Space |
|---|---|---|
| Preprocessing | $O(m + \sigma)$[^gus2] | $O(m + \sigma)$ |
| Search, typical (large $\sigma$) | sublinear: about $\sigma/(\sigma-1)^2$ comparisons per letter or less (measured) | $O(1)$ extra |
| Search, worst case as written | $\Theta(nm)$ when $P$ occurs at every position (`A`$^m$ in `A`$^n$, measured below) | |
| With Galil's rule | $O(n + m)$ worst case[^gusI] | |
| [[Knuth-Morris-Pratt Algorithm]] | $O(n + m)$, every letter read | $O(m)$ |

## Implementation

```python
import random

def z_array(s: str) -> list[int]:                  # from the Z-Algorithm note
    n = len(s)
    z = [0] * n
    if n:
        z[0] = n
    l = r = 0
    for i in range(1, n):
        if i < r:
            z[i] = min(r - i, z[i - l])
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1
        if i + z[i] > r:
            l, r = i, i + z[i]
    return z

def bad_character_table(p: str) -> dict:
    """R[c] = rightmost position of letter c in p; letters absent from p count as -1."""
    return {c: j for j, c in enumerate(p)}

def good_suffix_tables(p: str):
    """L[i]: end of the rightmost copy of p[i:] whose preceding letter differs from p[i-1] (-1 if none);
    lp[i]: length of the longest suffix of p[i:] that is also a prefix of p."""
    m = len(p)
    N = z_array(p[::-1])[::-1]                     # N[j] = longest suffix of p[:j+1] that is a suffix of p
    L = [-1] * (m + 1)
    for j in range(m - 1):
        if N[j] > 0:
            L[m - N[j]] = j                        # increasing j keeps the rightmost copy
    lp, best = [0] * (m + 1), 0
    for i in range(m - 1, -1, -1):
        if N[m - i - 1] == m - i:                  # p[i:] is a prefix of p
            best = m - i
        lp[i] = best
    return L, lp

def boyer_moore(text: str, pattern: str, good_suffix: bool = True):
    """All occurrences, comparing right to left in each window; returns (hits, letter comparisons)."""
    n, m = len(text), len(pattern)
    R = bad_character_table(pattern)
    L, lp = good_suffix_tables(pattern)
    hits, comps, s = [], 0, 0                      # s = shift (start of the current window)
    while s <= n - m:
        j = m - 1
        while j >= 0:
            comps += 1
            if pattern[j] != text[s + j]:
                break
            j -= 1
        if j < 0:                                  # occurrence: shift by the smallest period
            hits.append(s)
            s += m - lp[1] if m > 1 else 1
            continue
        shift = max(1, j - R.get(text[s + j], -1)) # bad-character rule
        if good_suffix and j < m - 1:              # good-suffix rule for the matched p[j+1:]
            shift = max(shift, m - 1 - L[j + 1] if L[j + 1] >= 0 else m - lp[j + 1])
        s += shift
    return hits, comps

def naive_matches(text, pattern):
    return [i for i in range(len(text) - len(pattern) + 1) if text[i:i + len(pattern)] == pattern]

print(good_suffix_tables("GCAGAGAG"))
print(boyer_moore("AACATGAGCCAAACGCCTTAAGG", "GCCTTAA"), boyer_moore("GATATATGCATATAC", "ATA"))
random.seed(12)
for _ in range(3000):
    t = "".join(random.choices("AC", k=random.randint(0, 40)))
    p = "".join(random.choices("AC", k=random.randint(1, 6)))
    for gs in (True, False):
        assert boyer_moore(t, p, gs)[0] == naive_matches(t, p)
print("both versions agree with the naive oracle on 3000 random cases")
for m in (8, 32):
    hits, comps = boyer_moore("A" * 10_000, "A" * m)
    print(m, len(hits), comps, m * (10_000 - m + 1))
```

```text
([-1, -1, -1, -1, 5, -1, 3, 0, -1], [8, 1, 1, 1, 1, 1, 1, 1, 0])
([14], 13) ([1, 3, 9, 11], 15)
both versions agree with the naive oracle on 3000 random cases
8 9993 79944 79944
32 9969 319008 319008
```

What the output shows:

- **Tables of the toy pattern `GCAGAGAG`.** $L[4] = 5$: the good suffix `AGAG` has another copy ending at 5, preceded by `C` instead of `G`. $L[5] = -1$: the copy of `GAG` ending at 5 is preceded by `A`, like the suffix itself, so the strong rule rejects it. $\ell'[i] = 1$ for $1 \le i \le 7$: only `G` is both a prefix and a suffix.
- **Fewer comparisons.** 15 comparisons for `ATA` in the 15-letter text where the naive method needs 23 ([[Exact Pattern Matching#Algorithm]]); 13 instead of 27 in the worked example below.
- **The worst case is real.** For `A`$^m$ in `A`$^{10\,000}$, each of the $n - m + 1$ occurrences is verified letter by letter and the period shift is 1: exactly $m(n - m + 1)$ comparisons, like the naive method.

The figure was measured with the same function on simulated sequences (uniform i.i.d. letters; protein letters are the 20 standard [[Amino Acid|amino acids]] drawn uniformly, which real proteins are not):

```python
AMINO = "ACDEFGHIKLMNPQRSTVWY"
n = 100_000
random.seed(13)
dna = "".join(random.choices("ACGT", k=n))         # simulated, uniform i.i.d.
prot = "".join(random.choices(AMINO, k=n))
for m in (4, 8, 16, 32, 64, 128):
    row = [m]
    for txt, alphabet in ((dna, "ACGT"), (prot, AMINO)):
        pats = ["".join(random.choices(alphabet, k=m)) for _ in range(30)]
        for gs in (False, True):
            row.append(round(sum(boyer_moore(txt, p, gs)[1] for p in pats) / 30 / n, 3))
    print(row)
```

```text
[4, 0.578, 0.487, 0.289, 0.285]
[8, 0.506, 0.361, 0.159, 0.156]
[16, 0.454, 0.279, 0.094, 0.093]
[32, 0.473, 0.254, 0.067, 0.066]
[64, 0.471, 0.216, 0.056, 0.053]
[128, 0.383, 0.174, 0.055, 0.052]
```

Columns: $m$; DNA with the bad-character rule only, then with both rules; protein, same two versions. On protein the good-suffix rule adds almost nothing and the cost settles at $\sigma/(\sigma - 1)^2 \approx 0.055$; on DNA the bad-character rule alone stays near $0.4$-$0.5$ and the good-suffix rule brings the cost down to $0.17$ at $m = 128$.

## Worked example

> [!example] Searching `GCCTTAA` in an invented 23-letter text
> Uppercase letters were compared and matched, `x` is the mismatch, lowercase letters were not read.
> ```text
> position   0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22
> text       A A C A T G A G C C A  A  A  C  G  C  C  T  T  A  A  G  G
> s = 0      g c c t t x A
> s = 5                g c c t x A  A
> s = 12                               g  c  c  t  t  a  x
> s = 14                                     G  C  C  T  T  A  A
> ```
> 1. $s = 0$: `A` matches, then $P[5]$ = `A` vs `G`. Bad character: the rightmost `G` of $P$ is at 0, shift $5 - 0 = 5$. Good suffix `A`: its copy ending at 5 is preceded by `T` $\ne P[5]$, shift $6 - 5 = 1$. Shift 5.
> 2. $s = 5$: `AA` matches, then $P[4]$ = `T` vs `C`. Bad character: rightmost `C` at 2, shift 2. Good suffix `AA`: no other copy, and no suffix of `AA` is a prefix of $P$ (which starts with `G`), so $\ell' = 0$ and the shift is $m = 7$. Shift 7.
> 3. $s = 12$: $P[6]$ = `A` vs `T` at once. Bad character: rightmost `T` at 4, shift $6 - 4 = 2$; no good suffix. Shift 2.
> 4. $s = 14$: all 7 letters match: occurrence at 14. The period shift is $7 - \ell'[1] = 7$, beyond the last window.
>
> Total: 4 windows and 13 comparisons, against 17 windows and 27 comparisons for the naive method. Each rule won once at least: the bad character at $s = 0$ and $s = 12$, the good suffix at $s = 5$.

## Limitations

> [!warning] "Boyer-Moore is sublinear, so it is always the fastest"
> The sublinear behaviour is an average over random text and needs a large alphabet or a long pattern. On DNA the bad-character rule saturates near $0.44$ comparisons per letter whatever $m$ (figure), and on repetitive sequence with frequent occurrences the algorithm as written is $\Theta(nm)$. Short DNA patterns ($m \le 8$) still inspect 0.36 to 0.49 letters per text letter (table below): a factor of about 3 over the naive scan, not the factor of 20 seen on proteins.

> [!warning] "The bad-character rule alone is Boyer-Moore"
> Without the good-suffix rule, a mismatch at $j < m - 1$ often yields a shift of 1, because the rightmost copy of the text letter lies to the right of $j$. On DNA this keeps the cost flat in $m$ (figure, dashed orange). Simplified versions that use only a character-based shift recover large jumps by keying the shift on more context, such as the last $q$ letters (Exercise 5).

- **Exact, one pattern.** Errors and variants break exact matches ([[Approximate Pattern Matching]]); sets of patterns call for [[Aho-Corasick Algorithm]]; repeated queries on one genome for an index ([[Suffix Array]], [[FM-Index]]).
- **Not streaming.** Windows are read right to left and the text is skipped, so the whole window must be in memory, unlike [[Knuth-Morris-Pratt Algorithm]].
- **Real sequences are not i.i.d.** Composition bias (AT-rich genomes) and low-complexity regions change the shift distribution; benchmark on real data.

## Advanced (L3)

- **Linear worst case.** After an occurrence, the shift by the period $p = m - \ell'[1]$ leaves a prefix of length $m - p$ already known to match; Galil's rule stops the next right-to-left scan there, which bounds the total work by $O(n + m)$ even when $P$ occurs everywhere.[^gusI] Other refinements, such as remembering matched intervals in every window (Apostolico-Giancarlo), give the same bound.[^gusI]
- **Fundamental preprocessing again.** The good-suffix tables above are the Z-array of $P$ reversed, read backwards: the same $O(m)$ computation as KMP's failure function, applied to the other end of the pattern ([[Z-Algorithm#Advanced (L3)]]).[^gus2]
- **Larger effective alphabet.** Keying the character shift on the last $q$ letters turns DNA into an alphabet of $4^q$ symbols: with $q = 3$ or $4$, shifts approach $m - q + 1$ and the cost drops well below that of full Boyer-Moore on long patterns (Exercise 5). The table has up to $4^q$ entries, so $q$ is chosen with $4^q$ comparable to $m$ or to the cache.
- **Sets of patterns.** Boyer-Moore-style skipping extends to several patterns, but the multi-pattern standard in sequence analysis is the automaton of [[Aho-Corasick Algorithm]], which reads every letter once.

## Variants and successors

- [[Knuth-Morris-Pratt Algorithm]] and [[Z-Algorithm]]: linear worst case, every letter read, streaming-friendly.
- [[Rabin-Karp Algorithm]]: hash comparisons over a [[Rolling Hash]].
- [[Bit-Parallel String Matching]]: word-level parallelism for short patterns and small alphabets, a better fit for DNA than character skipping.
- Text indexes ([[Suffix Array]], [[FM-Index]]) when the same genome is searched many times.

## Exercises

> [!question] Exercise 1 (L2)
> For the toy pattern `GCAGAGAG` (tables printed above), give the shift after: (a) a mismatch at $j = 7$ against text letter `T`; (b) at $j = 7$ against `C`; (c) at $j = 3$ against `T`, after matching `AGAG`; (d) a full occurrence.

> [!success]- Solution
> $R$(`G`) $= 7$, $R$(`A`) $= 6$, $R$(`C`) $= 1$, `T` absent.
> (a) Bad character $7 - (-1) = 8$: `T` does not occur, the pattern jumps past it. No good suffix. **8**.
> (b) $7 - 1 = 6$, bringing the `C` at 1 under the text `C`. **6**.
> (c) Bad character $3 - (-1) = 4$. Good suffix `AGAG` ($i = 4$): $L[4] = 5$, shift $8 - 1 - 5 = 2$. **4**, the bad character wins.
> (d) Shift by the smallest period $8 - \ell'[1] = 8 - 1 = 7$: the final `G` may start the next occurrence.

> [!question] Exercise 2 (L2)
> Using the estimate $\sigma/(\sigma - 1)^2$, predict the comparisons per letter of the bad-character rule alone for DNA, for proteins and for an 8-bit byte alphabet, and compare the first two with the measured table. Why does the estimate not depend on $m$?

> [!success]- Solution
> DNA: $4/9 = 0.44$; proteins: $20/361 = 0.055$; bytes: $256/255^2 \approx 0.0039$ (an ideal case, since real text uses far fewer than 256 letters uniformly). Measured: DNA $0.38$-$0.58$, proteins $0.052$-$0.29$, approaching $0.055$ from $m = 32$ on. The estimate assumes the shift is set by the distance to the rightmost copy of the text letter, about $\sigma$ when $m \gg \sigma$: once $m$ exceeds a few times $\sigma$, every letter occurs near the end of $P$ and a longer pattern cannot shift further. For $m$ close to $\sigma$ (short protein patterns) the letter is often absent from $P$, the shift is capped by $m$, and the cost is higher, as the table shows for $m = 4$ and $8$.

> [!question] Exercise 3 (L2)
> Show that the strong good-suffix rule never skips an occurrence, and explain why the weak rule (any other copy of $t$, whatever precedes it) is also safe but shifts less.

> [!success]- Solution
> Suppose an occurrence starts at $s' \in (s, s + \text{shift})$. Under it, the matched text $T[s + j + 1..s + m)$ equals $t$, so $P$ contains a copy of $t$ (or, if $s'$ shifts past the start of the matched text, a prefix of $P$ equal to a suffix of $t$) ending at a position to the right of the one the rule chose, which contradicts "rightmost copy" or "longest prefix", unless that copy is preceded by $P[j]$: then the letter under $T[s + j]$ would be $P[j]$, which mismatched $T[s + j]$, so $s'$ is not an occurrence. The weak rule ignores the preceding-letter condition: it may choose a copy preceded by $P[j]$, an alignment known to fail, hence a smaller, still safe, shift.

> [!question] Exercise 4 (L3, Python)
> Implement the extended bad-character rule (rightmost copy of the text letter strictly left of $j$) without the good-suffix rule, and compare it on simulated DNA with the simple rule and with full Boyer-Moore.

> [!success]- Solution
> ```python
> def extended_bad_character(p: str) -> list[dict]:
>     """occ[j][c] = rightmost position < j of letter c in p (absent: -1)."""
>     occ, last = [], {}
>     for c in p:
>         occ.append(dict(last))
>         last[c] = len(occ) - 1
>     return occ
> def bad_character_only(text, pattern, extended):
>     n, m = len(text), len(pattern)
>     R, occ = bad_character_table(pattern), extended_bad_character(pattern)
>     hits, comps, s = [], 0, 0
>     while s <= n - m:
>         j = m - 1
>         while j >= 0:
>             comps += 1
>             if pattern[j] != text[s + j]:
>                 break
>             j -= 1
>         if j < 0:
>             hits.append(s)
>             s += 1
>             continue
>         c = text[s + j]
>         s += j - occ[j].get(c, -1) if extended else max(1, j - R.get(c, -1))
>     return hits, comps
> random.seed(14)
> for _ in range(2000):
>     t = "".join(random.choices("ACG", k=random.randint(0, 40)))
>     p = "".join(random.choices("ACG", k=random.randint(1, 6)))
>     assert bad_character_only(t, p, True)[0] == naive_matches(t, p)
> for m in (8, 32, 128):
>     pats = ["".join(random.choices("ACGT", k=m)) for _ in range(30)]
>     simple = sum(bad_character_only(dna, p, False)[1] for p in pats) / 30 / n
>     ext = sum(bad_character_only(dna, p, True)[1] for p in pats) / 30 / n
>     full = sum(boyer_moore(dna, p)[1] for p in pats) / 30 / n
>     print(m, round(simple, 3), round(ext, 3), round(full, 3))
> ```
> ```text
> 8 0.467 0.426 0.355
> 32 0.476 0.411 0.252
> 128 0.411 0.369 0.172
> ```
> The extended rule saves 9% to 14% on DNA (it removes the shifts of 1 when the rightmost copy lies right of $j$) but stays flat in $m$; the good-suffix rule is what makes long DNA patterns cheaper. The table costs $O(m\sigma)$ memory, cheap for DNA.

> [!question] Exercise 5 (L3, Python)
> Key the shift on the last $q$ letters of the window (a character-only rule over an alphabet of $4^q$ symbols) and measure $q = 1, \dots, 4$ on simulated DNA for $m = 16$ and $m = 64$, against full Boyer-Moore.

> [!success]- Solution
> The shift brings the rightmost copy of the window's last $q$-gram (excluding the copy at the very end of $P$) under it, or $m - q + 1$ if there is none.
> ```python
> def qgram_bad_character(text: str, pattern: str, q: int = 2):
>     """Shift on the last q letters of each window (an alphabet of 4**q symbols on DNA)."""
>     n, m = len(text), len(pattern)
>     shift = {pattern[j - q + 1:j + 1]: m - 1 - j for j in range(q - 1, m - 1)}  # rightmost copy wins
>     hits, comps, s = [], 0, 0
>     while s <= n - m:
>         j = m - 1
>         while j >= 0:
>             comps += 1
>             if pattern[j] != text[s + j]:
>                 break
>             j -= 1
>         if j < 0:
>             hits.append(s)
>         s += shift.get(text[s + m - q:s + m], m - q + 1)
>     return hits, comps
> random.seed(15)
> for _ in range(2000):
>     t = "".join(random.choices("AC", k=random.randint(0, 40)))
>     p = "".join(random.choices("AC", k=random.randint(3, 6)))
>     for q in (1, 2, 3):
>         assert qgram_bad_character(t, p, q)[0] == naive_matches(t, p)
> for m in (16, 64):
>     pats = ["".join(random.choices("ACGT", k=m)) for _ in range(30)]
>     per_q = [round(sum(qgram_bad_character(dna, p, q)[1] for p in pats) / 30 / n, 3) for q in (1, 2, 3, 4)]
>     print(m, per_q, round(sum(boyer_moore(dna, p)[1] for p in pats) / 30 / n, 3))
> ```
> ```text
> 16 [0.383, 0.141, 0.107, 0.105] 0.289
> 64 [0.404, 0.092, 0.034, 0.025] 0.214
> ```
> With $q = 1$ the rule is the plain bad-character shift on the window's last letter (about $0.4$). Each extra letter multiplies the effective alphabet by 4: for $m = 64$, $q = 4$ inspects $0.025$ letters per text letter, eight times fewer than full Boyer-Moore and fifty times fewer than the naive scan. On DNA, the alphabet, not the algorithm, was the bottleneck.

## Mastery checklist

- [ ] 1 Recognized: I can state the two shift rules and why comparing right to left allows skipping text.
- [ ] 2 Understood: I can compute both shifts by hand from the tables, prove they are safe, and derive the $\sigma/(\sigma-1)^2$ estimate.
- [ ] 3 Practiced: I can implement Boyer-Moore with the strong good-suffix rule from Z-values and test it against the naive oracle.
- [ ] 4 Applied: I can benchmark it against KMP and the naive scan on a real genome and a real proteome in [[05-sequence-search]], and explain the differences by alphabet and composition.
- [ ] 5 Explained: I can explain its worst case and Galil's fix, why DNA limits the bad-character rule, and when a $q$-gram shift, an automaton or an index is the better choice.

## References

[^boyer]: [[Boyer 1977 - A Fast String Searching Algorithm]]: right-to-left comparison with precomputed shift tables; the average number of characters inspected decreases as the pattern length increases.
[^gus2]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], ch. 2 "Exact Matching: Classical Comparison-Based Methods": the Boyer-Moore algorithm (bad-character, extended bad-character and strong good-suffix rules, good-suffix preprocessing from fundamental preprocessing), treated as the practical method of choice.
[^gusI]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], Part I "Exact String Matching: The Fundamental String Problem": linear worst-case refinements of Boyer-Moore (Galil's rule, the Apostolico-Giancarlo variant).
