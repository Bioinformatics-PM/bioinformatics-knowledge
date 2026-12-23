---
aliases:
  - Dot-Bracket Notation
  - Dot-Bracket
  - RNA Fold
  - Pseudoknot
  - Structure secondaire de l'ARN
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[RNA]]"
  - "[[Base Pairing]]"
  - "[[Non-Coding RNA]]"
  - "[[Stack]]"
related:
  - "[[Nussinov Algorithm]]"
  - "[[RNA Secondary Structure Prediction]]"
  - "[[Stochastic Context-Free Grammar]]"
  - "[[Transfer RNA]]"
  - "[[Dynamic Programming]]"
  - "[[Recurrence Relation]]"
  - "[[Catalan Number]]"
  - "[[Mutual Information]]"
  - "[[Dot Plot]]"
  - "[[Protein Secondary Structure]]"
projects: []
sources:
  - "[[ViennaRNA Package]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Zuker 1981 - Optimal Computer Folding of Large RNA Sequences]]"
---

# RNA Secondary Structure

> [!abstract]
> The secondary structure of an RNA is the list of base pairs it forms with itself: stems of stacked pairs separated by loops. When no two pairs cross, it is written as a line of matching brackets and dots under the sequence (dot-bracket notation); crossing pairs, called pseudoknots, need extra bracket types.

## Definition

The **secondary structure** of an RNA molecule is the set of base pairs $(i, j)$ formed between positions of the same strand when it folds back on itself, ignoring the 3D arrangement of the resulting helices. Paired segments form short double helices (**stems**) closed by unpaired **loops**; besides A-U and G-C, RNA helices commonly contain G-U pairs.[^alberts] In the formal model of [[RNA#Mathematical representation]], each position pairs at most once and pairs are **nested**; such a structure is written in **dot-bracket notation**, with matching parentheses for paired positions and dots for unpaired ones.[^vienna] Pairs that cross, $i < k < j < l$, form a **pseudoknot**: they fall outside the nested model and are written with further bracket types such as `[]`, `{}` and `<>`.[^vienna][^durbin]

## Why it matters

- **Function from structure.** Transfer RNAs, ribosomal RNAs and many other non-coding RNAs act through their fold ([[Non-Coding RNA]], [[Transfer RNA]]); their genes are recognized by structure rather than by codons.
- **One text format for all tools.** Folding programs read sequences and write structures as dot-bracket lines; ViennaRNA has used this notation since its early versions.[^vienna] Parsing, validating and comparing such lines is everyday code.
- **Nested structures make algorithms possible.** Because nested pairs split a sequence into independent intervals, optimal structures can be found by [[Dynamic Programming]] over intervals: the [[Nussinov Algorithm]] maximizes pairs, Zuker's algorithm minimizes a free energy built from stacking and loop energies.[^zuker][^durbin] Pseudoknots break this decomposition ([[RNA Secondary Structure Prediction]]).
- **Comparative evidence.** Conserved structures keep pairing while sequences change, which leaves covariation between paired alignment columns ([[Mutual Information]]).

## Core (L2)

### Elements of a structure

![[rna-dot-bracket-arc-diagram.svg]]

Every nested structure decomposes into stems and loops, each loop being closed by one pair $(i, j)$ and classified by what lies inside it:[^alberts][^zuker]

| Element | Pattern | Inside the closing pair $(i, j)$ |
|---|---|---|
| Stacked pair (stem) | `((...))` | exactly the pair $(i+1, j-1)$ |
| Hairpin loop | `(....)` | unpaired bases only |
| Bulge | `((.((...))))` | one inner pair, unpaired bases on one side |
| Interior loop | `((..((...)).))` | one inner pair, unpaired bases on both sides |
| Multi-branch loop (multiloop) | `((..((...))..((...))))` | two or more inner pairs |
| Exterior loop | `..((...))..` | the unpaired bases outside every pair |

The invented 49-nucleotide example of the figure contains each element (Computational representation). tRNA is the textbook natural case: its pairing draws a cloverleaf of four stems around a multiloop, and the cloverleaf folds further into an L-shaped 3D structure, which the secondary structure alone does not describe ([[Transfer RNA]]).[^alberts]

### Dot-bracket notation

One symbol per nucleotide, aligned under the sequence: `(` opens a pair, the matching `)` closes it, `.` is unpaired.[^vienna]

```text
5' AAGCAGGUCGUGCACAAUUGCUGAAGGUCAAGGUCACUGGACACUGCUA 3'   (invented)
   ..((((.(((.(((....))))))..(((..((...)).))).))))..
```

The partner of a `)` is the most recent unmatched `(`: reading the line with a [[Stack]] recovers every pair in one pass, exactly as in bracket matching. The same structure can be stored as a **pair table** ($\pi(i) = j$ if $i$ pairs with $j$, 0 if unpaired; $O(1)$ access to a partner) or drawn as an **arc diagram** (one arc per pair, figure), where nested pairs give arcs that never cross.

A dot-bracket line is meaningful only together with its sequence: each pair must be allowed (A-U, G-C or G-U) and hairpin loops must have a minimal length ($j - i > m$ with commonly $m = 3$, [[RNA#Mathematical representation]]).

### Pseudoknots

In the H-type pseudoknot of the figure, part of a hairpin loop pairs with bases downstream of its stem: pairs $(1, 15)$ and $(7, 20)$ cross because $1 < 7 < 15 < 20$. With one bracket type the line would be read wrongly; the extended notation gives each set of mutually nested pairs its own bracket type, and brackets of different types are not required to nest with each other.[^vienna] Pseudoknots occur in real RNAs, but nested-structure grammars and interval dynamic programming exclude them by construction.[^durbin]

```text
GCAGAAUCGAACUGCAAUGA   (invented)
((((..[[[..))))..]]]
```

## Advanced (L3)

- **Loops are the energy units.** Zuker's model sums favourable stacking energies of adjacent pairs and destabilizing energies of loops;[^zuker] the loop decomposition computed below is therefore the skeleton of any free energy evaluation, and the recursion of minimum free energy folding follows the same cases (hairpin, stack or bulge or interior loop, multiloop) ([[RNA Secondary Structure Prediction]]).
- **Too many structures to enumerate.** The number of nested structures on $n$ positions (any sequence, hairpins of at least 3) is 65 for $n = 10$ and about $6.3 \times 10^{32}$ for $n = 100$ (Exercise 4): exhaustive search is impossible, interval dynamic programming is polynomial ([[Nussinov Algorithm]], [[Catalan Number]], [[Recurrence Relation]]).
- **Comparing structures.** The base-pair distance counts pairs present in only one of two structures (Exercise 3); ViennaRNA also compares structures by tree editing and alignment, treating a nested structure as a tree of loops.[^vienna]
- **Nested structures are a context-free language.** Balanced brackets need a stack, not a finite automaton; Durbin et al. model nested RNA structures with context-free grammars, the basis of probabilistic family models ([[Stochastic Context-Free Grammar]]); crossing pairs fall outside that model.[^durbin]

## Mathematical representation

On top of the definitions of [[RNA#Mathematical representation]] (structure $S$ as a set of pairs $(i, j)$, $i < j$, allowed pairs, minimal hairpin $m$):

- **Pair table**: $\pi : \{1, \dots, n\} \to \{0, 1, \dots, n\}$ with $\pi(i) = j \iff \pi(j) = i \iff (\min(i,j), \max(i,j)) \in S$, and $\pi(i) = 0$ for unpaired $i$.
- **Crossing**: $(i, j)$ and $(k, l)$ cross iff $i < k < j < l$. $S$ is nested iff no two of its pairs cross; then the dot-bracket word is balanced over one bracket type.
- **Loop of a pair** $(i, j)$: the positions $i < k < j$ not enclosed by any pair $(p, q) \in S$ with $i < p < q < j$, together with the **inner pairs** $(p, q)$ that are maximal (enclosed by no other pair inside $(i, j)$). With $r$ inner pairs and $u$ unpaired loop positions: hairpin if $r = 0$; stack if $r = 1$, $u = 0$; bulge or interior loop if $r = 1$, $u > 0$ (one side or both); multiloop if $r \ge 2$.
- **Base-pair distance**: $d_{BP}(S, T) = \lvert S \,\triangle\, T \rvert = \lvert S \setminus T \rvert + \lvert T \setminus S \rvert$, a metric on structures of one sequence.
- **Counting** nested structures on $n$ positions with minimal hairpin $m$: either position $n$ is unpaired, or it pairs with some $k \le n - m - 1$, which splits the rest into $[1, k-1]$ and $[k+1, n-1]$:
$$C(n) = C(n-1) + \sum_{k=1}^{n-m-1} C(k-1)\, C(n-k-1), \qquad C(0) = 1.$$
  > [!tip] In plain words
  > If the last position is unpaired, count the structures of the rest. If it pairs with $k$, the pair separates two parts that fold independently: multiply their counts, and add up over $k$. With $m = 3$, 5 positions allow 2 structures: open, or the pair 1-5.

## Computational representation

Parsing with one stack per bracket type, validation against the sequence, and crossing detection. Sequences and structures are invented.

```python
OPEN, CLOSE = "([{<", ")]}>"
ALLOWED = {"AU", "UA", "GC", "CG", "GU", "UG"}


def pair_table(db):
    """Partner index of each position (0-based, -1 if unpaired); one stack per bracket type."""
    stacks = {c: [] for c in OPEN}
    pt = [-1] * len(db)
    for i, c in enumerate(db):
        if c in OPEN:
            stacks[c].append(i)
        elif c in CLOSE:
            opener = OPEN[CLOSE.index(c)]
            if not stacks[opener]:
                raise ValueError(f"unmatched {c!r} at position {i + 1}")
            j = stacks[opener].pop()
            pt[i], pt[j] = j, i
        elif c != ".":
            raise ValueError(f"unexpected symbol {c!r}")
    left = [s[-1] + 1 for s in stacks.values() if s]
    if left:
        raise ValueError(f"unclosed bracket at position {left[0]}")
    return pt


def base_pairs(db):
    """Set of 1-based pairs (i, j), i < j."""
    return {(i + 1, j + 1) for i, j in enumerate(pair_table(db)) if j > i}


def crossing(pairs):
    """Pairs (i, j), (k, l) with i < k < j < l: pseudoknotted."""
    return [(a, b) for a in sorted(pairs) for b in sorted(pairs) if a[0] < b[0] < a[1] < b[1]]


def problems(seq, db, min_loop=3):
    """Pairs that are neither Watson-Crick nor G-U, and hairpins shorter than min_loop."""
    out = []
    for i, j in sorted(base_pairs(db)):
        if seq[i - 1] + seq[j - 1] not in ALLOWED:
            out.append(f"{i}-{j} {seq[i - 1]}{seq[j - 1]} not allowed")
        if j - i - 1 < min_loop and all(c == "." for c in db[i:j - 1]):
            out.append(f"{i}-{j} hairpin of {j - i - 1} nt")
    return out


seq = "AAGCAGGUCGUGCACAAUUGCUGAAGGUCAAGGUCACUGGACACUGCUA"   # invented
db = "..((((.(((.(((....))))))..(((..((...)).))).)))).."
print(len(seq), len(db), len(base_pairs(db)), problems(seq, db))
print(pair_table("((..))"), sorted(base_pairs("((..))")))

pk = "((((..[[[..))))..]]]"                                 # H-type pseudoknot
print(len(base_pairs(pk)), len(crossing(base_pairs(pk))), crossing(base_pairs(db)))
for bad in ("(((..))", "((..)))", "((..]]"):
    try:
        pair_table(bad)
    except ValueError as e:
        print(bad, "->", e)
```

```text
49 49 15 []
[5, 4, -1, -1, 1, 0] [(1, 6), (2, 5)]
7 12 []
(((..)) -> unclosed bracket at position 1
((..))) -> unmatched ')' at position 7
((..]] -> unmatched ']' at position 5
```

The 49-nt structure has 15 pairs, all allowed, no short hairpin and no crossing; the pseudoknot's 4 `()` pairs each cross its 3 `[]` pairs. Next, the loop decomposition: for each pair, walk its interior, jumping over enclosed helices with the pair table.

```python
from collections import Counter


def loops(db):
    """Classify the loop closed by each pair of a nested structure (1-based closing pairs)."""
    pt = pair_table(db)
    out = []
    for i, j in enumerate(pt):
        if j <= i:
            continue
        inner, k = [], i + 1
        while k < j:                       # walk the loop, jumping over enclosed helices
            if pt[k] > k:
                inner.append((k, pt[k]))
                k = pt[k] + 1
            else:
                k += 1
        unpaired = (j - i - 1) - sum(q - p + 1 for p, q in inner)
        if not inner:
            kind = "hairpin"
        elif len(inner) > 1:
            kind = "multiloop"
        else:
            left, right = inner[0][0] - i - 1, j - inner[0][1] - 1
            kind = "stack" if left == right == 0 else "bulge" if 0 in (left, right) else "interior"
        out.append((i + 1, j + 1, kind, unpaired))
    return out


L = loops(db)
print(Counter(kind for *_, kind, _ in L))
print([x for x in L if x[2] != "stack"])
```

```text
Counter({'stack': 10, 'hairpin': 2, 'multiloop': 1, 'bulge': 1, 'interior': 1})
[(6, 44, 'multiloop', 4), (10, 22, 'bulge', 1), (14, 19, 'hairpin', 4), (29, 40, 'interior', 3), (33, 37, 'hairpin', 3)]
```

Each pair is visited once and the walk inside it skips enclosed helices, so the decomposition costs $O(n)$ overall.

## Worked example

> [!example] Reading `GCAGAGAAAUUGC` / `((.((....))))` by hand (invented)
> 1. **Stack trace.** Push positions 1, 2 (`(`), skip 3 (`.`), push 4, 5, skip 6 to 9. At 10, pop 5: pair (5, 10). At 11, pop 4: (4, 11). At 12, pop 2: (2, 12). At 13, pop 1: (1, 13). The stack ends empty: the line is balanced.
> 2. **Pairs and sequence.** (1, 13) G-C, (2, 12) C-G, (4, 11) G-U (a wobble pair, allowed in RNA helices),[^alberts] (5, 10) A-U. Hairpin (5, 10) encloses 4 unpaired bases, $\ge 3$: valid.
> 3. **Loops.** (1, 13) encloses exactly (2, 12): stack. (2, 12) encloses (4, 11) and the single unpaired base 3 on the 5' side: a 1-nt bulge. (4, 11) encloses (5, 10): stack. (5, 10) encloses GAAA only: hairpin loop.
> 4. **Arcs.** Four arcs, each inside the previous one: nested, so one bracket type suffices.

## Common misconceptions

> [!warning] "Secondary structure is the shape of the RNA"
> It is the pairing pattern only. The helices it defines pack in 3D into a tertiary structure, such as the L shape of tRNA, which dot-bracket notation does not record.[^alberts]

> [!warning] "Parentheses can write any structure"
> Only nested ones. A pseudoknot written with one bracket type is read back as different, nested pairs; extended notation with `[]`, `{}`, `<>` is needed.[^vienna]

> [!warning] "RNA pairs are Watson-Crick only"
> G-U pairs are common inside RNA helices,[^alberts] and every folding tool allows them ([[Base Pairing]]).

## Exercises

> [!question] Exercise 1 (L2)
> Write the dot-bracket line of length 12 with pairs $(1, 10)$, $(2, 9)$, $(3, 8)$. Which loop types does it contain?

> [!success]- Solution
> `(((....)))..`. Two stacked pairs ((1, 10) on (2, 9), and (2, 9) on (3, 8)), a hairpin loop of 4 closed by (3, 8), and an exterior loop of 2 unpaired bases (11, 12).

> [!question] Exercise 2 (L2)
> Do the pairs $(1, 8)$, $(3, 12)$, $(4, 11)$ on 12 positions form a nested structure? Write them in dot-bracket notation.

> [!success]- Solution
> $(1, 8)$ and $(3, 12)$ cross: $1 < 3 < 8 < 12$; likewise $(1, 8)$ and $(4, 11)$. $(3, 12)$ and $(4, 11)$ nest. One type for $(1, 8)$ and another for the other two: `(.[[...)..]]`, which `pair_table` parses back into the same three pairs.

> [!question] Exercise 3 (L3, Python)
> Refold the second branch of the 49-nt structure as `((((.......)))).` (positions 27 to 42) and compute the base-pair distance to the original, and to the unfolded chain.

> [!success]- Solution
> ```python
> def bp_distance(db1, db2):
>     """Number of base pairs in exactly one of the two structures."""
>     return len(base_pairs(db1) ^ base_pairs(db2))
>
>
> alt = "..((((.(((.(((....))))))..((((.......))))..)))).."   # second branch refolded
> print(len(alt), bp_distance(db, alt), bp_distance(db, "." * len(db)))
> ```
> ```text
> 49 9 15
> ```
> The original branch has 5 pairs, the new one 4, and none is shared: distance $5 + 4 = 9$. The distance to the open chain is the number of pairs, 15. A local refolding changes a few pairs; the distance counts them, whatever the 3D consequences.

> [!question] Exercise 4 (L3, Python)
> Implement the counting recurrence of the Mathematical representation. Check it against brute-force enumeration of all words over `(.)` for $n \le 10$ (with $m = 3$), print the counts for $m = 0$ and $n = 1, \dots, 8$, and the counts for $n = 10, 20, 50, 100$ with $m = 3$.

> [!success]- Solution
> ```python
> from itertools import product
>
>
> def count_structures(n, min_loop=3):
>     """Number of nested secondary structures on n positions (any sequence)."""
>     S = [1] * (n + 1)
>     for length in range(1, n + 1):
>         total = S[length - 1]                       # last position unpaired
>         for k in range(1, length - min_loop):       # last position paired with k
>             total += S[k - 1] * S[length - k - 1]
>         S[length] = total
>     return S[n]
>
>
> def brute_force(n, min_loop=3):
>     count = 0
>     for w in product("(.)", repeat=n):
>         try:
>             pairs = base_pairs("".join(w))
>         except ValueError:
>             continue
>         count += all(j - i - 1 >= min_loop for i, j in pairs)
>     return count
>
>
> print([count_structures(n, 0) for n in range(1, 9)])
> print(all(count_structures(n) == brute_force(n) for n in range(1, 11)))
> print([count_structures(n) for n in (10, 20, 50, 100)])
> ```
> ```text
> [1, 2, 4, 9, 21, 51, 127, 323]
> True
> [65, 106633, 1814639658614945, 631986335936396855341222902079183]
> ```
> The recurrence agrees with enumeration. The counts grow exponentially, about $6.3 \times 10^{32}$ structures for 100 nucleotides: scoring them one by one is hopeless, while interval dynamic programming visits $O(n^2)$ intervals ([[Nussinov Algorithm]]).

## Mastery checklist

- [ ] 1 Recognized: I can name stems, hairpins, bulges, interior loops, multiloops and pseudoknots on a drawing.
- [ ] 2 Understood: I can explain nested versus crossing pairs, read and write dot-bracket by hand, and say why the sequence must be checked too.
- [ ] 3 Practiced: I can parse, validate, decompose and compare structures in Python, including extended brackets.
- [ ] 4 Applied: I parsed the structures produced by a folding tool for real RNAs and compared alternative folds.
- [ ] 5 Explained: I can explain why nested structures allow dynamic programming, why pseudoknots break it, and what secondary structure leaves out.

## References

[^vienna]: [[ViennaRNA Package]], reference manual pages "Dot-Bracket Notation of Secondary Structures" and "RNA Structures" (extended bracket types for pseudoknots); key publication Hofacker et al. 1994 (structure comparison by tree editing and alignment).
[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 9 "Transformational grammars" and ch. 10 "RNA structure analysis".
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002): RNA folding into stems and loops, G-U pairs in RNA helices, tRNA cloverleaf and L-shaped structure.
[^zuker]: [[Zuker 1981 - Optimal Computer Folding of Large RNA Sequences]], *Nucleic Acids Research*.
