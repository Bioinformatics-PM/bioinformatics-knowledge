---
aliases:
  - KMP
  - KMP Algorithm
  - Knuth-Morris-Pratt
  - Prefix Function
  - Failure Function
  - Algorithme de Knuth-Morris-Pratt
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
  - "[[Amortized Analysis]]"
  - "[[Loop Invariant]]"
related:
  - "[[State Machine]]"
  - "[[Boyer-Moore Algorithm]]"
  - "[[Aho-Corasick Algorithm]]"
  - "[[Reverse Complement]]"
  - "[[FASTA Format]]"
projects:
  - "[[01-dna-engine]]"
  - "[[05-sequence-search]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[Algorithms on Strings, Trees, and Sequences (Gusfield)]]"
  - "[[Knuth 1977 - Fast Pattern Matching in Strings]]"
---

# Knuth-Morris-Pratt Algorithm

> [!abstract]
> The Knuth-Morris-Pratt (KMP) algorithm finds every occurrence of a pattern in a text in $O(n + m)$ worst-case time, reading each text letter once and never moving back: after a mismatch it falls back to the longest border of the part already matched, given by a failure function precomputed from the pattern alone in $O(m)$.

## Problem

- **Input**: a text $T$ of length $n$ and a pattern $P$ of length $m \ge 1$ over an alphabet $\Sigma$.
- **Output**: every shift $i$ with $T[i..i+m) = P$ (0-based, overlapping occurrences included), as in [[Exact Pattern Matching]].
- **Constraint that defines KMP**: the text is read **once, left to right**; no text letter is read again after the next one. Knuth, Morris and Pratt published the method in 1977, with a running time proportional to the sum of the two lengths.[^knuth]
- **Biological use**: scanning a genome or a stream of reads for a motif, primer or restriction site with a worst-case guarantee and $O(m)$ memory, chunk by chunk as the file is read ([[FASTA Format]], [[01-dna-engine]], [[05-sequence-search]]); the single-pattern case of the [[Aho-Corasick Algorithm]].

## Intuition

When the naive algorithm fails after matching $q$ letters, it slides the pattern by one and re-reads $q - 1$ letters it has already seen. But those letters are known: they are $P[0..q)$. The largest safe jump therefore depends on the pattern only: slide $P$ until a **prefix** of $P$ lines up with a **suffix** of the matched part $P[0..q)$, i.e. onto its longest **border**. Precompute, for every $q$, the length $\pi[q]$ of that border, and the matcher only ever moves its position in the pattern, never its position in the text.

The matcher is the string-matching automaton of [[State Machine#The string-matching automaton behind KMP]] in compressed form: state $q$ means "the last $q$ letters read are $P[0..q)$, and no longer prefix fits". Instead of a table of $(m + 1)|\Sigma|$ transitions, KMP stores one failure link per state and follows links until a forward move is possible.[^clrs32]

```mermaid
flowchart LR
  q0((0)) -- A --> q1((1)) -- C --> q2((2)) -- A --> q3((3)) -- C --> q4((4)) -- A --> q5((5)) -- G --> q6((6)) -- A --> q7(("7 = m"))
  q3 -.-> q1
  q4 -.-> q2
  q5 -.-> q3
  q7 -.-> q1
```

*Forward edges and failure links (dashed) of the pattern `ACACAGA`; states 1, 2 and 6 fail to state 0 (links not drawn). After an occurrence (state 7), the link to state 1 keeps the final `A`, which may start the next occurrence.*

## Mathematical formulation

**Borders.** A border of a word $w$ is a word that is both a proper prefix and a suffix of $w$. The **failure function** (CLRS: prefix function) is, for $1 \le q \le m$,

$$\pi[q] = \max\{k < q : P[0..k) = P[q-k..q)\},$$

the length of the longest border of $P[0..q)$.[^clrs32] Gusfield writes $sp_q$ for the same value.[^gus2] A border of length $k$ is equivalent to a **period** $q - k$ of $P[0..q)$, so $m - \pi[m]$ is the smallest period of $P$ (Exercise 1), the minimum distance between two overlapping occurrences.

> [!tip] In plain words
> The length of the longest beginning of $P[0..q)$ that is also its ending, the whole word excluded. For ABCAB it is 2, because AB opens and closes it. After a mismatch, those letters are known to match already and need not be read again.

**Borders of borders.** Every border of $P[0..q)$ is $P[0..q)$'s longest border, or a border of it: the borders are exactly $\pi[q], \pi[\pi[q]], \dots, 0$. Following failure links therefore enumerates all candidate fallback states, longest first.

**Invariant of the matcher.** After reading $T[0..i]$, the state $q$ is the length of the longest prefix of $P$ that is a suffix of $T[0..i]$. On the next letter $c$: if $P[q] = c$, then $q + 1$; otherwise the longest prefix of $P$ ending at the new letter extends a border of $P[0..q)$, and the chain $\pi[q], \pi[\pi[q]], \dots$ visits them longest first, so the first one followed by $c$ gives the new state.[^clrs32] When $q = m$, an occurrence ends at $i$; continuing from $\pi[m]$ keeps overlapping occurrences. This is the invariant of [[State Machine#The string-matching automaton behind KMP]], so no occurrence is missed ([[Loop Invariant]]).

**Computing $\pi$.** The same procedure applied to $P$ against itself: $\pi[q + 1]$ extends a border of $P[0..q)$ by the letter $P[q]$, found by walking the chain from $\pi[q]$. Every value used is already known.[^clrs32] The [[Z-Algorithm]] gives an alternative $O(m)$ computation ([[Z-Algorithm#Exercises]], Exercise 5).

**Linear time (amortized).** Take $q$ as a potential ([[Amortized Analysis]]). Each text letter increases $q$ by at most 1, so over the scan $q$ rises by at most $n$ in total; each failure step decreases $q$ by at least 1, and $q \ge 0$. Hence at most $n$ failure steps in all, and the scan costs $O(n)$, with at most $2n$ letter comparisons (one successful or final per letter, plus one per failure step). The same argument gives $O(m)$ for $\pi$.[^clrs32]

## Algorithm

```text
PREFIX-FUNCTION(P)                       // pi[q] = longest proper border of P[0..q)
1  pi[1] = 0; k = 0
2  for q = 1 to m - 1                     // compute pi[q + 1]
3      while k > 0 and P[k] != P[q]: k = pi[k]
4      if P[k] = P[q]: k = k + 1
5      pi[q + 1] = k
6  return pi

KMP-MATCH(T, P)
1  pi = PREFIX-FUNCTION(P); q = 0        // q = letters of P matched so far
2  for i = 0 to n - 1                     // each text letter read exactly once
3      while q > 0 and P[q] != T[i]: q = pi[q]
4      if P[q] = T[i]: q = q + 1
5      if q = m
6          report i - m + 1; q = pi[m]   // keep the border: overlapping occurrences
```

## Complexity

| | Time | Space |
|---|---|---|
| Failure function | $O(m)$[^clrs32] | $O(m)$ |
| KMP scan | $O(n)$, at most $2n$ comparisons, text read once[^clrs32][^knuth] | $O(m)$, the text can be a stream |
| Automaton table ([[State Machine]]) | $O(m\lvert\Sigma\rvert)$ to build, then exactly one lookup per letter | $O(m\lvert\Sigma\rvert)$ |
| Naive matching | $\Theta(nm)$ worst case | $O(1)$ |
| [[Boyer-Moore Algorithm]] | often sublinear in practice, reads the text right to left inside each window | $O(m + \lvert\Sigma\rvert)$ |

## Implementation

```python
import random

def prefix_function(p: str) -> list[int]:
    """pi[q] = length of the longest proper border of p[:q], for q = 0..m (pi[0] = 0 unused)."""
    m = len(p)
    pi = [0] * (m + 1)
    k = 0                                      # length of the current border of p[:q]
    for q in range(1, m):                      # extend to p[:q+1] with the letter p[q]
        while k > 0 and p[k] != p[q]:
            k = pi[k]                          # fall back to the next shorter border
        if p[k] == p[q]:
            k += 1
        pi[q + 1] = k
    return pi

def kmp_matches(text: str, pattern: str) -> list[int]:
    """All occurrences (0-based starts, overlapping included); the text is read once, left to right."""
    pi, m, q = prefix_function(pattern), len(pattern), 0
    hits = []
    for i, c in enumerate(text):
        while q > 0 and pattern[q] != c:
            q = pi[q]                          # keep the longest prefix of P that still ends here
        if pattern[q] == c:
            q += 1
        if q == m:
            hits.append(i - m + 1)
            q = pi[m]                          # overlapping occurrences continue from the border
    return hits

def kmp_stream(chunks, pattern: str):
    """Same matcher over a stream of chunks (e.g. FASTA lines); the state q crosses chunk boundaries."""
    pi, m, q, offset = prefix_function(pattern), len(pattern), 0, 0
    for chunk in chunks:
        for j, c in enumerate(chunk):
            while q > 0 and pattern[q] != c:
                q = pi[q]
            if pattern[q] == c:
                q += 1
            if q == m:
                yield offset + j - m + 1
                q = pi[m]
        offset += len(chunk)

def naive_matches(text, pattern):
    return [i for i in range(len(text) - len(pattern) + 1) if text[i:i + len(pattern)] == pattern]

print(prefix_function("ACACAGA"))
text = "ACACACAGACACAGA"                           # invented
print(kmp_matches(text, "ACACAGA"))
lines = [text[i:i + 4] for i in range(0, len(text), 4)]
print(lines, list(kmp_stream(lines, "ACACAGA")))
random.seed(7)
for _ in range(2000):
    t = "".join(random.choices("AC", k=random.randint(0, 40)))
    p = "".join(random.choices("AC", k=random.randint(1, 6)))
    assert kmp_matches(t, p) == naive_matches(t, p)
genome = "".join(random.choices("ACGT", k=200_000))     # simulated
chunks = [genome[i:i + 60] for i in range(0, len(genome), 60)]
pat = genome[123_456:123_468]
print(len(chunks), list(kmp_stream(chunks, pat)) == naive_matches(genome, pat), naive_matches(genome, pat))
```

```text
[0, 0, 0, 1, 2, 3, 0, 1]
[2, 8]
['ACAC', 'ACAG', 'ACAC', 'AGA'] [2, 8]
3334 True [123456]
```

Both occurrences of `ACACAGA` span line boundaries of the toy "file", and the streaming matcher finds them because its only memory is the state $q$: nothing has to be re-read from the previous line. On a simulated 200-kb genome cut into 60-letter lines, the streamed scan agrees with the oracle. The 2000 random tests over `AC` exercise long failure chains.

## Worked example

> [!example] Building $\pi$ for `ACACAGA`, then scanning `ACACACAGACACAGA` (invented)
> **Failure function.** $q = 1, 2$: no border, $\pi = 0, 0$. $q = 3, 4, 5$: each new letter extends the current border (`A`, `AC`, `ACA`), $\pi = 1, 2, 3$. $q = 6$: the border `ACA` cannot be extended by `G` ($P[3]$ = `C`), nor `A` ($P[1]$ = `C`), nor the empty border ($P[0]$ = `A`): $\pi[6] = 0$. $q = 7$: `A` = $P[0]$, $\pi[7] = 1$. Result $[0, 0, 1, 2, 3, 0, 1]$, as printed above and as obtained from Z-values in [[Z-Algorithm#Exercises]].
>
> **Scan.** Lowercase letters are known from the previous alignment and are not read again; `x` marks the mismatch.
> ```text
> position   0 1 2 3 4 5 6 7 8 9 10 11 12 13 14
> text       A C A C A C A G A C A  C  A  G  A
> shift 0    A C A C A x                          q = 5; T[5] = C != P[5] = G: q <- pi[5] = 3
> shift 2        a c a C A G A                    T[5] = P[3]: q = 4, 5, 6, 7: occurrence at 2; q <- pi[7] = 1
> shift 8                    a C A  C  A  G  A    q = 2, ..., 7: occurrence at 8
> ```
> The second occurrence overlaps the first on the letter `A` at position 8, kept by $\pi[7] = 1$. Count: 5 comparisons for positions 0-4, 2 for position 5 (fail, then succeed after falling back), 1 each for positions 6-14: **16 comparisons for 15 letters**, with no text letter read twice (the counting version in Exercise 2 gives 16).

## Limitations

> [!warning] "KMP is the fast exact matcher"
> Its strength is the worst case and the streaming discipline, not average speed. On random DNA the naive method already averages under $4/3$ comparisons per letter ([[Exact Pattern Matching#Mathematical formulation]]), and KMP about $1.25$ (Exercise 2): both read every letter. [[Boyer-Moore Algorithm]] skips letters; library searches in C beat a Python loop by large constant factors. Choose KMP for guarantees on repetitive sequence, for streams, and as the basis of automata ([[Aho-Corasick Algorithm]]).

> [!warning] "The failure link of $q$ depends on the text"
> $\pi$ depends on the pattern only: when the mismatch happens, the text letters just read are, by the invariant, $P[0..q)$. This is why preprocessing $P$ once serves every text, every genome and every read.

- **Exact and single-pattern.** Sequencing errors and variants break exact matches ([[Approximate Pattern Matching]]); several patterns call for [[Aho-Corasick Algorithm]], many queries on one genome for an index ([[Suffix Array]], [[FM-Index]]).
- **Delay.** A single text letter can trigger many failure steps (up to $m$ for `A`$^{m-1}$`C`): linear in total, not constant per letter. The automaton table or the strong failure function bounds it better (Exercises 4 and 5).
- **Both strands** need two patterns, $P$ and its [[Reverse Complement]] (Exercise 3), or an Aho-Corasick automaton holding both.

## Advanced (L3)

- **Strong failure function.** If $P[\pi[q]] = P[q]$, falling back to $\pi[q]$ after a mismatch on $P[q]$ is useless: the same letter would be compared again. Skipping such borders gives Gusfield's $sp'$ values, never larger than $sp$.[^gus2] On `A`$^{15}$`C` it cuts the worst delay from 16 comparisons to 2 (Exercise 5).
- **Automaton versus failure links.** The full table $\delta(q, c)$ of [[State Machine]] gives exactly one lookup per letter (real time) at the cost of $(m + 1)|\Sigma|$ entries; for DNA ($|\Sigma| = 4$) it is small, for proteins five times larger. It is built from $\pi$ in $O(m|\Sigma|)$: $\delta(q, c) = q + 1$ if $P[q] = c$, else $\delta(\pi[q], c)$ (Exercise 4).[^clrs32]
- **Generalization to sets.** Replacing the chain of states by a trie of patterns, and borders by "longest suffix that is a node of the trie", gives the [[Aho-Corasick Algorithm]]: KMP is its one-pattern case.
- **Periodicity.** $m - \pi[m]$ is the smallest period of $P$; together with the [[Z-Algorithm]], the failure function is the standard tool to detect tandem structure and to bound the number of overlapping occurrences (at most $\lfloor (n - m)/(m - \pi[m]) \rfloor + 1$ in a text of length $n$).

## Variants and successors

- [[Z-Algorithm]]: same bound, simpler invariant, needs $P\$T$ or a look-ahead buffer.
- [[Boyer-Moore Algorithm]]: compares right to left and skips text; Gusfield emphasizes it as the practical method.[^gus2]
- [[Aho-Corasick Algorithm]]: many patterns, one pass; [[Rabin-Karp Algorithm]]: hashing instead of comparisons.
- [[Bit-Parallel String Matching]]: Shift-And packs the set of active prefix states into a machine word.

## Exercises

> [!question] Exercise 1 (L2)
> Compute by hand the failure function of `ATATAATAT`, `AAAAC` and `GATTACA`, and the smallest period of each. Which of them can have two occurrences closer than its length?

> [!success]- Solution
> | pattern | $\pi[1..m]$ | smallest period $m - \pi[m]$ |
> |---|---|---:|
> | `ATATAATAT` | 0 0 1 2 3 1 2 3 4 | 5 |
> | `AAAAC` | 0 1 2 3 0 | 5 |
> | `GATTACA` | 0 0 0 0 0 0 0 | 7 |
>
> (checked with `prefix_function`). Only `ATATAATAT` has a period shorter than its length: two occurrences can start 5 apart, sharing `ATAT`. In `ATATAATAT`, $\pi[6] = 1$: the border `ATA` of `ATATA` cannot be extended by the sixth letter `A` ($P[3]$ = `T`), nor can `A` ($P[1]$ = `T`), but the empty border can.

> [!question] Exercise 2 (L2)
> Prove the $2n$ bound on comparisons with the potential argument, then count the comparisons on random DNA with `GATTACAG`, on `A`$^n$ with `A`$^7$`C`, and on `(AC)`$^{n/2}$ with `ACACACAG`, for $n = 100{,}000$.

> [!success]- Solution
> Per text letter: one comparison that succeeds or ends the letter's processing, plus one per failure step. Failure steps decrease $q$, which increases by at most 1 per letter and stays $\ge 0$, so they total at most $n$.
> ```python
> def kmp_counted(text, pattern):
>     pi, m, q, comps = prefix_function(pattern), len(pattern), 0, 0
>     for c in text:
>         while True:
>             comps += 1
>             if pattern[q] == c:
>                 q += 1
>                 break
>             if q == 0:
>                 break
>             q = pi[q]
>         if q == m:
>             q = pi[m]
>     return comps
> n = 100_000
> random.seed(8)
> for name, t, p in [("random DNA", "".join(random.choices("ACGT", k=n)), "GATTACAG"),
>                    ("A^n, A^7C", "A" * n, "A" * 7 + "C"),
>                    ("(AC)^n/2, ACACACAG", "AC" * (n // 2), "ACACACAG")]:
>     print(f"{name:20s} {kmp_counted(t, p):6d} comparisons, 2n = {2 * n}")
> ```
> ```text
> random DNA           124716 comparisons, 2n = 200000
> A^n, A^7C            199993 comparisons, 2n = 200000
> (AC)^n/2, ACACACAG   149997 comparisons, 2n = 200000
> ```
> On `A`$^n$, from position 7 on every letter costs two comparisons (`A` vs `C` fails in state 7, falls back to $\pi[7] = 6$, then `A` = `A`): the bound is reached. The naive algorithm needs $8(n - 7) = 799{,}944$ comparisons on the same input ([[Exact Pattern Matching#Implementation]]).

> [!question] Exercise 3 (L2, Python)
> Write a both-strand search with KMP that reports `(start, strand)` in plus-strand coordinates and reports a reverse palindrome once. Check it on `ATGCATGATCAT` with `ATG` and `GATC`.

> [!success]- Solution
> ```python
> COMP = str.maketrans("ACGT", "TGCA")
> def rc(s): return s.translate(COMP)[::-1]
> def kmp_both_strands(text, pattern):
>     """(start, strand) hits; one pass per orientation, a reverse palindrome reported once as '±'."""
>     plus, minus = kmp_matches(text, pattern), kmp_matches(text, rc(pattern))
>     if pattern == rc(pattern):
>         return [(i, "±") for i in plus]
>     return sorted([(i, "+") for i in plus] + [(i, "-") for i in minus])
> print(kmp_both_strands("ATGCATGATCAT", "ATG"), kmp_both_strands("ATGCATGATCAT", "GATC"))
> ```
> ```text
> [(0, '+'), (3, '-'), (4, '+'), (9, '-')] [(6, '±')]
> ```
> The same hits as the worked example of [[Exact Pattern Matching]]: the matcher changed, the specification did not. Scanning for $P$ and $\mathrm{rc}(P)$ in a single pass is the two-pattern case of [[Aho-Corasick Algorithm]].

> [!question] Exercise 4 (L3, Python)
> Build the full transition table $\delta(q, c)$ from $\pi$ in $O(m|\Sigma|)$ and compare it with the automaton for `ATA` drawn in [[State Machine]]. How many table entries does a 20-letter protein motif need?

> [!success]- Solution
> ```python
> def kmp_automaton(p: str, alphabet: str = "ACGT") -> list[dict]:
>     """delta[q][c] for q = 0..m, built from pi in O(m * sigma)."""
>     pi, m = prefix_function(p), len(p)
>     delta = [dict() for _ in range(m + 1)]
>     for q in range(m + 1):
>         for c in alphabet:
>             if q < m and p[q] == c:
>                 delta[q][c] = q + 1
>             else:
>                 delta[q][c] = 0 if q == 0 else delta[pi[q]][c]
>     return delta
> for q, row in enumerate(kmp_automaton("ATA")):
>     print(q, row)
> def dfa_matches(text, pattern):
>     d, m, q, hits = kmp_automaton(pattern), len(pattern), 0, []
>     for i, c in enumerate(text):
>         q = d[q][c]                            # exactly one lookup per letter
>         if q == m:
>             hits.append(i - m + 1)
>     return hits
> random.seed(10)
> assert all(dfa_matches(t, p) == naive_matches(t, p)
>            for t, p in (("".join(random.choices("ACGT", k=40)), "".join(random.choices("AC", k=3))) for _ in range(2000)))
> print("automaton agrees on 2000 random cases")
> ```
> ```text
> 0 {'A': 1, 'C': 0, 'G': 0, 'T': 0}
> 1 {'A': 1, 'C': 0, 'G': 0, 'T': 2}
> 2 {'A': 3, 'C': 0, 'G': 0, 'T': 0}
> 3 {'A': 1, 'C': 0, 'G': 0, 'T': 2}
> automaton agrees on 2000 random cases
> ```
> Exactly the diagram of [[State Machine#The string-matching automaton behind KMP]] ($\delta(3, T) = 2$, $\delta(3, A) = 1$). Row $q$ copies row $\pi[q]$, already computed since $\pi[q] < q$, and changes one entry. A 20-residue motif over 20 amino acids needs $21 \times 20 = 420$ entries, against 21 failure links.

> [!question] Exercise 5 (L3, Python)
> Define the strong failure function (longest border $b$ of $P[0..q)$ with $P[b] \ne P[q]$) and measure, for both versions, the worst number of comparisons spent on one text letter for `A`$^{15}$`C`, `(AC)`$^8$, the first 21 letters of a Fibonacci word over `{A, C}`, and a random 16-mer.

> [!success]- Solution
> ```python
> def strong_failure(p: str) -> list[int]:
>     """next[q]: longest border b of p[:q] with p[b] != p[q] (-1 if none); next[m] = pi[m]."""
>     pi, m = prefix_function(p), len(p)
>     nxt = [-1] * (m + 1)
>     for q in range(1, m + 1):
>         b = pi[q]
>         nxt[q] = b if q == m or p[b] != p[q] else nxt[b]
>     return nxt
> def max_delay(p, links, alphabet="ACGT"):
>     """Worst number of letter comparisons spent on a single text letter, over all states and letters."""
>     worst = 0
>     for q in range(len(p)):
>         for c in alphabet:
>             steps, s = 0, q
>             while s >= 0:
>                 steps += 1
>                 if p[s] == c:
>                     break
>                 s = links[s] if s > 0 else -1
>             worst = max(worst, steps)
>     return worst
> fib = ["C", "A"]
> while len(fib[-1]) < 30:
>     fib.append(fib[-1] + fib[-2])
> random.seed(11)
> for p in ["A" * 15 + "C", "AC" * 8, fib[-1][:21], "".join(random.choices("ACGT", k=16))]:
>     print(f"{p:22s} weak {max_delay(p, prefix_function(p))}  strong {max_delay(p, strong_failure(p))}")
> ```
> ```text
> AAAAAAAAAAAAAAAC       weak 16  strong 2
> ACACACACACACACAC       weak 9  strong 2
> ACAACACAACAACACAACACA  weak 6  strong 6
> CGTCGGAGGTACATGA       weak 3  strong 3
> ```
> On runs and short tandem repeats, the strong links skip whole chains of useless borders. On the Fibonacci word, consecutive borders are already followed by different letters, so nothing is skipped and both versions need 6 comparisons on some letter. A random DNA pattern has short borders anyway. The automaton of Exercise 4 is the only version with delay 1 on every input.

## Mastery checklist

- [ ] 1 Recognized: I can state what the failure function stores and why KMP never moves back in the text.
- [ ] 2 Understood: I can compute $\pi$ by hand, trace a scan with overlapping occurrences, and prove the $O(n + m)$ bound with a potential argument.
- [ ] 3 Practiced: I can implement the failure function, the matcher and a streaming version, tested against the naive oracle on periodic patterns.
- [ ] 4 Applied: I can scan a FASTA file chunk by chunk on both strands in [[05-sequence-search]] and confirm the hits on a real genome against the oracle.
- [ ] 5 Explained: I can relate KMP to the matching automaton, the Z-algorithm and Aho-Corasick, and explain when it beats, and when it loses to, naive search and Boyer-Moore.

## References

[^clrs32]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 32 "String Matching": string matching with finite automata, the Knuth-Morris-Pratt algorithm with the prefix function $\pi$, its correctness and its amortized $O(m)$ preprocessing and $O(n)$ matching time.
[^gus2]: [[Algorithms on Strings, Trees, and Sequences (Gusfield)]], ch. 2 "Exact Matching: Classical Comparison-Based Methods": the Knuth-Morris-Pratt shift rule with the $sp$ and $sp'$ values, and Boyer-Moore, which the chapter treats as the practical method of choice.
[^knuth]: [[Knuth 1977 - Fast Pattern Matching in Strings]]: the published algorithm, finding all occurrences of a string in another in time proportional to the sum of their lengths.
