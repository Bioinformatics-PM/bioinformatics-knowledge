---
aliases:
  - BWT
  - Block-Sorting Transform
  - Transformée de Burrows-Wheeler
tags:
  - type/algorithm
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Suffix Array]]"
  - "[[Sorting]]"
  - "[[String]]"
  - "[[Big O Notation]]"
related:
  - "[[Suffix Tree]]"
  - "[[FM-Index]]"
  - "[[Data Compression]]"
  - "[[Run-Length Burrows-Wheeler Transform]]"
  - "[[Wheeler Graph]]"
  - "[[Suffix Array Construction]]"
  - "[[Radix Sort]]"
  - "[[Read Mapping]]"
  - "[[Space Complexity]]"
projects:
  - "[[05-sequence-search]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Burrows 1994 - A Block-Sorting Lossless Data Compression Algorithm]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Kärkkäinen 2003 - Simple Linear Work Suffix Array Construction]]"
  - "[[Langmead 2009 - Ultrafast and Memory-Efficient Alignment of Short DNA Sequences to the Human Genome]]"
  - "[[Li 2009 - Fast and Accurate Short Read Alignment with Burrows-Wheeler Transform]]"
---

# Burrows-Wheeler Transform

> [!abstract]
> The Burrows-Wheeler transform permutes the letters of a text so that letters preceding the same context end up side by side: it is computed from the suffix array, inverted with the last-to-first mapping, turns the repeats of a sequence into runs of identical letters, and is the core of the FM-index read mappers.

## Problem

- **Input**: a text $S$ of length $n$ over $\Sigma$, terminated by `$`, a symbol absent from $S$ and smaller than every letter.
- **Output**: the string $L = \mathrm{BWT}(S\$)$ of length $n + 1$: the last column of the matrix of all rotations of $S\$$ sorted in lexicographic order. Conversely, the **inverse** problem recovers $S\$$ from $L$ alone.
- **Biological use**: Burrows and Wheeler designed the transform for lossless compression: it reorders a block of text without compressing it, so that a simple coder such as move-to-front then compresses it well.[^burrows] In bioinformatics it became the basis of genome indexes: Bowtie stores the human genome as a Burrows-Wheeler index of about 1.3 GB,[^langmead] and BWA aligns reads with mismatches and gaps by backward search over the BWT of the reference.[^li2009] Compeau and Pevzner introduce it after suffix trees and suffix arrays as the memory-saving answer to [[Read Mapping]].[^compeau]

## Intuition

Write every rotation of the text, sort them, and keep only the last column. Each row starts with a context (what follows a position) and ends with the letter that precedes that context. Sorting brings identical contexts together, and in a repetitive text an identical context is usually preceded by the same letter: equal letters cluster into runs. Nothing is lost, because the first column is just the sorted letters, and the $i$-th `T` of the last column is the same text letter as the $i$-th `T` of the first column. Hopping between the two columns spells the text backwards.

![[bwt-last-to-first-mapping.svg]]

## Mathematical formulation

**Matrix.** Let $S\$ = s_0 \dots s_n$ with $s_n = \$$, and $R_i = s_i \dots s_n s_0 \dots s_{i-1}$ the rotation starting at $i$. Sort the rotations into the rows of the matrix $M$; $F[k] = M[k][0]$ and $L[k] = M[k][n]$ are its first and last columns.

**From the suffix array.** Two rotations differ at the latest where the shorter of the two suffixes hits its `$`, which is unique and smaller than every letter, so rotations sort exactly like suffixes: row $k$ is $R_{\mathrm{SA}[k]}$ ([[Suffix Array]]), and

$$L[k] = s_{(\mathrm{SA}[k] - 1) \bmod (n+1)},$$

the letter just before suffix $\mathrm{SA}[k]$, with `$` for the row of suffix 0.

> [!tip] In plain words
> Each row is the text rotated, so its last letter is the one that comes right before its first letter in the text. A row that starts at position 5 of the text ends with the letter at position 4.

**Last-to-first (LF) mapping.** Let $C[c]$ be the number of letters of $S\$$ smaller than $c$, and $\mathrm{rank}_c(L, k)$ the number of occurrences of $c$ in $L[0..k)$. Then

$$\mathrm{LF}(k) = C[c] + \mathrm{rank}_c(L, k), \quad c = L[k],$$

is the row of the rotation starting one position earlier: $\mathrm{SA}[\mathrm{LF}(k)] = \mathrm{SA}[k] - 1 \pmod{n+1}$. *Proof.* The rows ending with $c$ are the rotations $R_j$ with $s_{j-1} = c$, listed in the order of $R_j$. The rows starting with $c$ are the rotations $R_{j-1} = c\,R_j'$, where $R_j'$ is $R_j$ without its last letter; they occupy ranks $C[c]$ to $C[c] + (\text{number of } c) - 1$ and, since they share the first letter, they are ordered by $R_j'$, hence by $R_j$. Both lists are therefore in the same order, and the $i$-th $c$ of $L$ is the $i$-th $c$ of $F$.

> [!tip] In plain words
> The first column is sorted, so the rows starting with $c$ form a block that begins at row $C[c]$, after all the smaller letters. Move down by the number of $c$ seen earlier in the last column. With $C[c] = 5$ and 2 seen: row 7.

**Inversion.** Row 0 is $R_n = \$S$, so $L[0] = s_{n-1}$. With $k_0 = 0$ and $k_{t+1} = \mathrm{LF}(k_t)$, the letter $L[k_t]$ is $s_{n-1-t}$: $n$ steps rebuild $S$ from right to left.

**Why it compresses.** $L[k]$ is the letter preceding the context $M[k]$. If a context $\alpha$ occurs $r$ times and is preceded by the same letter $c$ each time, the $r$ rows starting with $\alpha$ are consecutive and all end with $c$: a run of length $r$ in $L$. In a text made of near-identical copies, almost every long context recurs once per copy with the same left neighbour, so $L$ consists of long runs. Move-to-front coding turns runs into zeros, which an entropy coder then stores in few bits.[^burrows]

## Algorithm

```text
BWT(S$)                          // $ unique and smallest
1  SA = SUFFIX-ARRAY(S$)
2  for k = 0 to n
3      L[k] = S$[SA[k] - 1]      // cyclic: S$[-1] = $
4  return L

INVERSE-BWT(L)                   // |L| = n + 1, exactly one $
1  for each letter c: C[c] = number of letters of L smaller than c
2  for k = 0 to n: rank[k] = number of k' < k with L[k'] = L[k]
3  k = 0                         // row 0 is the rotation "$S"
4  for t = n - 1 downto 0
5      S[t] = L[k]
6      k = C[L[k]] + rank[k]     // LF mapping: one letter to the left
7  return S$
```

## Complexity

| | Time | Space |
|---|---|---|
| Sorting the rotations as strings (the definition) | $O(n^2 \log n)$ worst case | $\Theta(n^2)$ if the rotations are materialized |
| From a suffix array | $O(n)$ after the array | $n + 1$ letters, plus the array while building |
| Suffix array by the skew algorithm | $O(n)$[^karkkainen] | $O(n)$ integers |
| Inversion with $C$ and rank arrays | $O(n)$ for a fixed alphabet | $O(n)$ integers |

The output has the same length and the same letters as the input; any space saving comes from coding it afterwards, or from the compressed rank structures of the [[FM-Index]].

## Implementation

```python
import math
import random
from collections import Counter


def suffix_array(s: str) -> list[int]:
    return sorted(range(len(s)), key=lambda i: s[i:])


def bwt_rotations(s: str) -> str:
    """Definition: last column of the sorted rotations (s ends with a unique, smallest '$')."""
    rotations = sorted(s[i:] + s[:i] for i in range(len(s)))
    return "".join(row[-1] for row in rotations)


def bwt_from_sa(s: str, sa: list[int]) -> str:
    """L[k] = letter before suffix SA[k]; s[-1] is '$' when SA[k] = 0."""
    return "".join(s[i - 1] for i in sa)


def inverse_bwt(L: str) -> str:
    """Rebuild the text from its BWT with the last-to-first (LF) mapping."""
    counts, rank = Counter(), []
    for c in L:                       # rank[k] = occurrences of L[k] in L[0..k)
        rank.append(counts[c])
        counts[c] += 1
    C, total = {}, 0
    for c in sorted(counts):          # C[c] = number of letters smaller than c
        C[c], total = total, total + counts[c]
    k, out = 0, []                    # row 0 starts with '$': L[0] is the last letter of the text
    for _ in range(len(L) - 1):
        out.append(L[k])
        k = C[L[k]] + rank[k]         # LF: the row of the rotation starting one letter earlier
    return "".join(reversed(out)) + "$"


s = "TTAGTTAC$"
sa = suffix_array(s)
L = bwt_from_sa(s, sa)
print(L, bwt_rotations(s) == L, inverse_bwt(L))

random.seed(2)
for n in (10, 100, 1000):
    t = "".join(random.choice("ACGT") for _ in range(n)) + "$"
    assert inverse_bwt(bwt_from_sa(t, suffix_array(t))) == t == inverse_bwt(bwt_rotations(t))
print("round trips OK")
```

```text
CTTAATTG$ True TTAGTTAC$
round trips OK
```

To see the compression effect, compare an invented random text with an invented repeat-rich one (20 copies of a 1000-base unit, each copy with 1 % random substitutions), counting runs and the order-0 entropy of the move-to-front output:

```python
def runs(x: str) -> int:
    return 1 + sum(x[i] != x[i - 1] for i in range(1, len(x)))


def move_to_front(x: str, alphabet: str = "$ACGT") -> list[int]:
    """Replace each letter by its position in a list that moves the letter to the front."""
    table, out = list(alphabet), []
    for c in x:
        r = table.index(c)
        out.append(r)
        table.insert(0, table.pop(r))
    return out


def entropy(symbols) -> float:
    """Order-0 empirical entropy, in bits per symbol."""
    n, counts = len(symbols), Counter(symbols)
    return -sum(c / n * math.log2(c / n) for c in counts.values())


def mutate(x: str, rate: float) -> str:
    return "".join(random.choice("ACGT".replace(c, "")) if random.random() < rate else c for c in x)


random.seed(4)
unit = "".join(random.choice("ACGT") for _ in range(1000))
texts = {
    "random": "".join(random.choice("ACGT") for _ in range(20000)),
    "20 copies, 1% divergence": "".join(mutate(unit, 0.01) for _ in range(20)),
}
for name, t in texts.items():
    t += "$"
    L = bwt_from_sa(t, suffix_array(t))
    print(f"{name:25s} runs: text {runs(t):5d}  BWT {runs(L):5d}   "
          f"MTF entropy: text {entropy(move_to_front(t)):.2f}  BWT {entropy(move_to_front(L)):.2f} bits/base")
```

```text
random                    runs: text 14987  BWT 14991   MTF entropy: text 2.00  BWT 2.00 bits/base
20 copies, 1% divergence  runs: text 14787  BWT  2118   MTF entropy: text 2.00  BWT 0.65 bits/base
```

On random DNA the transform changes nothing: 2 bits per base is already the entropy. On the repeat-rich text, the runs drop sevenfold and the move-to-front output falls to 0.65 bits per base, while the same coder applied to the text itself still sees 2 bits: the transform exposes redundancy that a letter-by-letter coder cannot see.

## Worked example

> [!example] Transform and invert `TTAGTTAC$` (invented)
> 1. **Sorted rotations** (row $k$ = rotation starting at $\mathrm{SA}[k]$, the order of the [[Suffix Array#Core (L2)|suffix array]]):
> ```text
> k  SA  F  (middle)   L
> 0   8  $  TTAGTTA    C
> 1   6  A  C$TTAGT    T
> 2   2  A  GTTAC$T    T
> 3   7  C  $TTAGTT    A
> 4   3  G  TTAC$TT    A
> 5   5  T  AC$TTAG    T
> 6   1  T  AGTTAC$    T
> 7   4  T  TAC$TTA    G
> 8   0  T  TAGTTAC    $
> ```
> $L$ = `CTTAATTG$`, 6 runs for 9 letters. The run `TT` at rows 5-6 comes from the repeat `TTA` (positions 0 and 4): the contexts `TAC$` and `TAG...` are both preceded by `T`.
> 2. **Tables.** Letter counts: `$` 1, `A` 2, `C` 1, `G` 1, `T` 4, so $C$ = {`$`: 0, `A`: 1, `C`: 3, `G`: 4, `T`: 5}. Ranks of $L$: `C`0 `T`0 `T`1 `A`0 `A`1 `T`2 `T`3 `G`0 `$`0.
> 3. **LF** $= C[L[k]] + \mathrm{rank}[k]$: rows 0..8 map to 3, 5, 6, 1, 2, 7, 8, 4, 0.
> 4. **Inversion** from row 0: read `C` (go to 3), `A` (go to 1), `T` (5), `T` (7), `G` (4), `A` (2), `T` (6), `T` (8). Reversed: `TTAGTTAC`, then `$`.

## Limitations

> [!warning] The transform alone does not compress
> $L$ is a permutation of $S\$$: same length, same letter counts. Burrows and Wheeler describe it as a reordering that only makes the block easier to compress by a following coder.[^burrows] Gains also need large blocks (a few kilobytes at least, in their report).[^burrows]

> [!warning] Random sequence gains nothing
> For independent, uniform bases no permutation can beat 2 bits per base (measured above). Real genomes compress through their repeats and through similarity between genomes, not through the transform itself ([[Data Compression]]).

> [!warning] Building it needs the suffix order
> Computing $L$ requires the suffix array or an equivalent sort, which at genome scale is a memory problem (4 to 8 bytes per base while building) solved by dedicated constructions ([[Suffix Array Construction]], [[Space Complexity]]).

> [!warning] Sequencing data are not a single clean string
> Several chromosomes, `N` runs, two strands and lowercase masking must be mapped onto one alphabet and one terminal symbol (or one separator per sequence) before transforming, and positions translated back afterwards.

## Variants and successors

- **Explicit row index instead of a sentinel.** The original report transforms a block without `$` and outputs the pair $(L, I)$, where $I$ is the row of the original text in the sorted matrix.[^burrows] The sentinel version is standard for indexes because it makes rotation order equal suffix order.
- **Compression pipelines**: BWT, then move-to-front, then an entropy coder,[^burrows] compared with Huffman and LZ77 in [[Data Compression]].
- **Search index**: the [[FM-Index]] adds rank structures and a sampled suffix array to $L$ to count and locate patterns; it is the index behind Bowtie and BWA.[^langmead][^li2009]
- **Repetitive collections and graphs**: indexes whose size depends on the number of runs of $L$ ([[Run-Length Burrows-Wheeler Transform]]), and the extension of the transform from strings to graphs ([[Wheeler Graph]]).

## Advanced (L3)

**From the transform to an index.** The LF proof says more than "one row maps to one row": it maps **blocks**. If the rows starting with $\alpha$ form the interval $[\mathit{lo}, \mathit{hi})$, the rows starting with $c\alpha$ are the LF images of the rows of that interval whose last letter is $c$, and they are consecutive:

$$[\,C[c] + \mathrm{rank}_c(L, \mathit{lo}),\; C[c] + \mathrm{rank}_c(L, \mathit{hi})\,).$$

> [!tip] In plain words
> Both ends of the block move by the same rule. The new block has as many rows as there are $c$ in the last column between $\mathit{lo}$ and $\mathit{hi}$. If there are none, the two ends meet: $c\alpha$ does not occur in the text.

Starting from the whole matrix and prepending the letters of a pattern from right to left gives the [[Suffix Array]] interval of the pattern in $m$ steps, using only $L$, $C$ and rank counts: no text, no binary search (Exercise 5). This is **backward search**, the engine of BWA,[^li2009] made practical by the rank and sampling structures of the [[FM-Index]].

**Why the reference is transformed, not the reads.** A mapper queries one reference with millions of reads, so the cost of building the index is paid once; what matters is that the index fits in memory. A 4-byte suffix array of the human genome takes 12.2 GB, while Bowtie's Burrows-Wheeler index takes about 1.3 GB ([[Space Complexity]]).[^langmead]

## Exercises

> [!question] Exercise 1 (L2)
> Compute the BWT of `ACAACG$` by writing and sorting its rotations. Check with `bwt_from_sa`.

> [!success]- Solution
> Sorted rotations: `$ACAACG`, `AACG$AC`, `ACAACG$`, `ACG$ACA`, `CAACG$A`, `CG$ACAA`, `G$ACAAC`. Last letters: $L$ = `GC$AAAC`, which `bwt_from_sa("ACAACG$", suffix_array("ACAACG$"))` prints. The three `A`s of $L$ (rows 3 to 5) precede the contexts `ACG$`, `CAACG$` and `CG$`, which are adjacent in sorted order.

> [!question] Exercise 2 (L2)
> Invert $L$ = `ACTGA$TA` by hand with the LF mapping.

> [!success]- Solution
> Counts: `$` 1, `A` 3, `C` 1, `G` 1, `T` 2, so $C$ = {`$`: 0, `A`: 1, `C`: 4, `G`: 5, `T`: 6}. Ranks: `A`0 `C`0 `T`0 `G`0 `A`1 `$`0 `T`1 `A`2. LF: 0→1, 1→4, 2→6, 3→5, 4→2, 5→0, 6→7, 7→3. From row 0: `A` (→1), `C` (→4), `A` (→2), `T` (→6), `T` (→7), `A` (→3), `G` (→5): 7 letters. Reversed: `GATTACA`, so the text is `GATTACA$` (and `bwt_from_sa("GATTACA$", ...)` returns `ACTGA$TA`).

> [!question] Exercise 3 (L2)
> Prove $L[k] = s_{\mathrm{SA}[k] - 1}$. Then show that without a terminal symbol, `ATAT` and `TATA` have the same sorted rotations, and say what the original report outputs to make inversion possible.

> [!success]- Solution
> With the unique, smallest `$`, rotations compare like suffixes (Mathematical formulation), so row $k$ is the rotation starting at $\mathrm{SA}[k]$, whose last letter is the one before that start. Without `$`, the rotations of `ATAT` are `ATAT`, `TATA`, `ATAT`, `TATA`, the same multiset as for `TATA`: both give `TTAA` and the inverse cannot tell them apart (the code prints the same sorted list twice). Burrows and Wheeler output $(L, I)$, with $I$ the row of the original string, so inversion starts from that row.[^burrows]

> [!question] Exercise 4 (L3, Python)
> Predict the BWT of `AAAAAAAA$` and of `ACACACAC$`, then check with the code. Explain why the 20-copy text above has about 2100 runs rather than about 15,000, and what would happen with 0 % divergence.

> [!success]- Solution
> `AAAAAAAA$` gives `AAAAAAAA$` (every context is preceded by `A`, except the full text, preceded by `$`): 2 runs. `ACACACAC$` gives `CCCC$AAAA`: contexts starting with `A` are preceded by `C` and vice versa, so 3 runs. In the 20-copy text, a context of a dozen letters inside the unit occurs once per copy and is preceded by the same letter in all copies, except where a substitution sits just before it: runs break only near the roughly $20 \times 1000 \times 0.01 = 200$ substitutions and near copy boundaries. With 0 % divergence (the same unit repeated 20 times, seed 4), the BWT has 790 runs, against 787 for one copy alone: the number of runs measures the **distinct** content, not the length.

> [!question] Exercise 5 (L3)
> Using only $L$ = `CTTAATTG$` and $C$ from the worked example, find the rows starting with `TA`, then with `TTA`, by the interval formula of the Advanced section. Compare with the [[Suffix Array]] search for `TA`.

> [!success]- Solution
> Rows starting with `A`: $[C[A], C[C]) = [1, 3)$. Prepend `T`: $\mathrm{rank}_T(L, 1) = 0$ and $\mathrm{rank}_T(L, 3) = 2$ (`C T T`), so $[5 + 0, 5 + 2) = [5, 7)$, the interval found by binary search in [[Suffix Array#Worked example]]. Prepend `T` again: $\mathrm{rank}_T(L, 5) = 2$, $\mathrm{rank}_T(L, 7) = 4$, so $[7, 9)$: two rows, the rotations starting at 4 and 0, the two occurrences of `TTA`. Three steps, each a pair of rank counts, and the text was never read.

## Mastery checklist

- [ ] 1 Recognized: I can say what the BWT is, who introduced it and why read mappers use it.
- [ ] 2 Understood: I can explain why rotation order equals suffix order with a sentinel, and prove the LF mapping.
- [ ] 3 Practiced: I can compute the BWT from a suffix array and invert it in Python, and do both by hand on a short text.
- [ ] 4 Applied: I measured runs and move-to-front entropy on real repetitive sequence (a repeat-rich genome region, or several strains of one species) in [[05-sequence-search]] or [[bio-algorithms]].
- [ ] 5 Explained: I can explain why the transform compresses repeats but not random sequence, how its LF property becomes backward search, and why a reference genome is indexed this way.

## References

[^burrows]: [[Burrows 1994 - A Block-Sorting Lossless Data Compression Algorithm]], SRC Research Report 124, Digital Systems Research Center (the transformation, its inverse, move-to-front coding, block size).
[^langmead]: [[Langmead 2009 - Ultrafast and Memory-Efficient Alignment of Short DNA Sequences to the Human Genome]], *Genome Biology* 10(3):R25, abstract (Burrows-Wheeler index of the human genome, about 1.3 GB).
[^li2009]: [[Li 2009 - Fast and Accurate Short Read Alignment with Burrows-Wheeler Transform]], *Bioinformatics* 25(14):1754-1760 (backward search over the BWT, with mismatches and gaps).
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Locate Disease-Causing Mutations?" (suffix trees, suffix arrays, Burrows-Wheeler transform, read mapping).
[^karkkainen]: [[Kärkkäinen 2003 - Simple Linear Work Suffix Array Construction]], ICALP 2003, LNCS 2719:943-955.
