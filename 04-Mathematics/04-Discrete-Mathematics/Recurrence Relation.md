---
aliases:
  - Recurrence
  - Recurrence Equation
  - Difference Equation
  - Linear Recurrence
  - Characteristic Equation
  - Fibonacci Sequence
  - Relation de récurrence
  - Suite récurrente
tags:
  - type/concept
  - domain/mathematics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Function]]"
  - "[[Mathematical Induction]]"
  - "[[Combinatorics]]"
  - "[[Exponential Function]]"
  - "[[Recursion]]"
related:
  - "[[Dynamic Programming]]"
  - "[[Master Theorem]]"
  - "[[Divide and Conquer]]"
  - "[[Needleman-Wunsch Algorithm]]"
  - "[[Nussinov Algorithm]]"
  - "[[RNA Secondary Structure]]"
  - "[[Generating Function]]"
  - "[[Catalan Number]]"
  - "[[Exponential Growth]]"
  - "[[Eigenvalues and Eigenvectors]]"
projects:
  - "[[04-alignment-engine]]"
sources:
  - "[[Mathematics for Computer Science (Lehman)]]"
  - "[[Introduction to Algorithms (Cormen)]]"
  - "[[MIT 6.006 - Introduction to Algorithms]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Zuker 1981 - Optimal Computer Folding of Large RNA Sequences]]"
  - "[[Introduction to Linear Algebra (Strang)]]"
  - "[[Rosalind]]"
---

# Recurrence Relation

> [!abstract]
> A recurrence relation defines each term of a sequence from earlier terms plus starting values; rabbit populations, the running time of recursive algorithms, the score of an optimal alignment and the number of RNA structures are all defined this way, and solving or evaluating the recurrence answers the question.

## Definition

A **recurrence relation** for a sequence $a_0, a_1, a_2, \dots$ is an equation $a_n = f(n, a_{n-1}, \dots, a_{n-k})$ valid for all $n \ge k$; together with the **initial conditions** $a_0, \dots, a_{k-1}$ it determines the sequence uniquely (by induction on $n$). The recurrence has **order** $k$. It is **linear with constant coefficients** if $a_n = c_1 a_{n-1} + \dots + c_k a_{n-k} + g(n)$ with constants $c_i$, and **homogeneous** if moreover $g(n) = 0$.[^lehman] **Solving** a recurrence means finding a closed form or an asymptotic estimate for $a_n$; **evaluating** it means computing the terms, which is what programs do.

Recurrences also come in several variables: the alignment score $F(i, j)$ depends on $F(i-1, j-1)$, $F(i-1, j)$ and $F(i, j-1)$.[^durbin2]

## Why it matters

- **Counting.** The number of objects of size $n$ often satisfies a recurrence obtained by a case analysis on the last step: rabbit pairs (Rosalind's FIB problem generalizes the classic puzzle to $k$ pairs per litter),[^rosalind] alignments of two sequences, secondary structures of an RNA. Counting tells you whether an exhaustive search is possible ([[Combinatorics]]).
- **Running time.** A recursive algorithm's cost satisfies a recurrence: $T(n) = 2T(n/2) + \Theta(n)$ for merge sort, solved by recursion trees or the [[Master Theorem]].[^clrs4] [[Recursion]] and [[Divide and Conquer]] develop that side.
- **Optimal values.** Every [[Dynamic Programming]] algorithm is a recurrence on the optimal value of subproblems, evaluated in an order that respects its dependencies.[^6006][^clrs14] Pairwise alignment ([[Needleman-Wunsch Algorithm]], [[Smith-Waterman Algorithm]]) recurs on prefixes;[^durbin2][^compeau] RNA folding recurs on intervals ([[Nussinov Algorithm]], and Zuker's minimum free energy method).[^durbin10][^zuker] Writing the recurrence is the hard part of designing such an algorithm; the code follows. This is the core of [[04-alignment-engine]].
- **Discrete-time models.** A population counted once per generation, an mRNA pool sampled at fixed intervals, allele frequencies under selection: $x_{t+1} = f(x_t)$ is a first-order recurrence ([[Exponential Growth]]).

## Core (L2)

### Setting up a recurrence: rabbits

Start with one newborn pair. A pair is mature one month after birth, and from then on every mature pair produces $k$ new pairs each month; no rabbit dies. Let $F_n$ be the number of pairs in month $n$. Case analysis on month $n$: every pair alive in month $n - 1$ is still there ($F_{n-1}$), and every pair alive in month $n - 2$ is mature by month $n - 1$ and produces $k$ pairs in month $n$ ($k F_{n-2}$):

$$F_n = F_{n-1} + k\,F_{n-2} \quad (n \ge 3), \qquad F_1 = F_2 = 1.$$

> [!tip] In plain words
> This month's pairs are last month's pairs, all still alive, plus the newborns. Only pairs that already existed two months ago are old enough to breed, and each adds $k$. With $k = 3$, after 1 and 4 comes 4 + 3 × 1 = 7.

With $k = 1$ this is the Fibonacci sequence 1, 1, 2, 3, 5, 8, 13, …; with $k = 3$ it gives 1, 1, 4, 7, 19, 40, 97 (code below). The recipe is general: **choose the state** (here, the month), **split the objects by their last step** (survivors, newborns), **write each case in terms of smaller states**, and **state the base cases**.

```mermaid
flowchart LR
    Y["newborn pair<br/>(month n)"] -- "one month" --> M["mature pair<br/>(month n+1)"]
    M -- "stays" --> M
    M -- "k newborn pairs each month" --> Y
```

### Solving linear homogeneous recurrences

Try $a_n = r^n$ in $a_n = c_1 a_{n-1} + \dots + c_k a_{n-k}$ and divide by $r^{n-k}$: $r^n$ is a solution exactly when $r$ is a root of the **characteristic equation**

$$r^k = c_1 r^{k-1} + c_2 r^{k-2} + \dots + c_k.$$

> [!tip] In plain words
> Guess that each term is the one before multiplied by a fixed factor $r$. Put into the recurrence, the guess leaves one equation for $r$. Each $r$ that solves it gives a sequence that obeys the rule.

Because the recurrence is linear, any combination of solutions is a solution. If the roots $r_1, \dots, r_k$ are distinct, the general solution is $a_n = \alpha_1 r_1^n + \dots + \alpha_k r_k^n$; a root $r$ of multiplicity $m$ contributes $(\alpha_0 + \alpha_1 n + \dots + \alpha_{m-1} n^{m-1})\,r^n$. The constants $\alpha_i$ are fixed by the $k$ initial conditions.[^lehman]

For the rabbits, $r^2 = r + k$ gives $r_{1,2} = \frac{1 \pm \sqrt{1 + 4k}}{2}$, and $F_1 = F_2 = 1$ give

$$F_n = \frac{r_1^n - r_2^n}{\sqrt{1 + 4k}}.$$

> [!tip] In plain words
> A shortcut to month $n$ that skips the months before. Two sequences, each multiplied by its own factor every month, are combined, and the larger factor $r_1$ ends up dominating. For $k = 1$ and $n = 6$, the square roots cancel and give exactly 8.

Since $|r_2| < r_1$, $F_n$ grows like $r_1^n / \sqrt{1+4k}$: a growth factor of $\frac{1+\sqrt5}{2} \approx 1.618$ per month for $k = 1$ and $\frac{1+\sqrt{13}}{2} \approx 2.303$ for $k = 3$. The largest root sets the growth rate, the smaller ones fade.

### Non-homogeneous: an mRNA pool

Toy model (invented parameters): at each time step 20 % of the mRNA molecules of a gene are degraded and 50 new ones are made, so $m_{t+1} = 0.8\,m_t + 50$. The general solution is a particular solution plus the general solution of the homogeneous part.[^lehman] The constant particular solution $m^* = 0.8\,m^* + 50$ is the **steady state** $m^* = 250$, and the homogeneous part $m_{t+1} = 0.8\,m_t$ gives $C \cdot 0.8^t$:

$$m_t = 250 + (m_0 - 250)\,0.8^t.$$

> [!tip] In plain words
> The level is 250 plus the starting gap, and 20 % of that gap closes at each step. Starting from 0, the gap is 250 below. After 5 steps, 33 % of it is left, and the level is about 168.

From $m_0 = 0$ the pool approaches 250 geometrically; any starting value converges because $|0.8| < 1$. The same algebra gives the equilibrium of any first-order linear model, and its speed: the deviation shrinks by the factor 0.8 per step.

### Recognizing the recurrence behind an algorithm

Three kinds of recurrence describe one algorithm, and mixing them up is a classic error:

| Recurrence for… | Example | Solved how |
|---|---|---|
| the **value** computed | $F(i, j) = \max\{F(i-1, j-1) + \sigma(s_i, t_j),\ F(i-1, j) - d,\ F(i, j-1) - d\}$[^durbin2] | evaluated, cell by cell |
| the **cost** of computing it | $T(n) = 2T(n/2) + cn$ for merge sort[^clrs4] | solved: $\Theta(n \log n)$ |
| the **number** of objects | $A(m, n) = A(m-1, n) + A(m, n-1) + A(m-1, n-1)$ alignments (Advanced) | solved or computed |

The alignment value recurrence has three terms, but a table stores each $F(i, j)$ once, so the cost is $\Theta(nm)$, not $3^{n+m}$: recursion plus memoization is dynamic programming.[^6006] The same recurrence evaluated by naive recursion recomputes shared subproblems. For the rabbits, naive recursion makes $C(n) = C(n-1) + C(n-2) + 1$ calls, which is $2F_n - 1$ (Exercise 4): exponential, while the loop below is linear.

**RNA folding.** Nussinov's algorithm maximizes the number of base pairs $N(i, j)$ in the subsequence $x_i \dots x_j$. Position $i$ is unpaired, or $j$ is unpaired, or $i$ pairs with $j$, or the interval splits into two independent parts:[^durbin10]

$$N(i, j) = \max\begin{cases} N(i+1, j) \\ N(i, j-1) \\ N(i+1, j-1) + \delta(i, j) \\ \max_{i < k < j} \big[N(i, k) + N(k+1, j)\big] \end{cases}$$

> [!tip] In plain words
> To find the most pairs between positions $i$ and $j$, try every case: leave $i$ alone, leave $j$ alone, pair the two (one more pair if they fit), or cut the stretch in two and add both results. Keep the best.

with $\delta(i, j) = 1$ if $x_i, x_j$ can pair, else 0, and $N(i, i) = 0$. Zuker's algorithm keeps this interval structure but minimizes a free energy built from stacking and loop terms.[^zuker] Each entry depends only on **shorter** intervals, which dictates the evaluation order:

![[recurrence-dependency-shapes.svg]]

*Dependency shapes of three recurrences. An evaluation order is valid if every entry comes after the entries it uses: increasing $n$, rows of the alignment grid, or increasing interval length for RNA.*

## Advanced (L3)

### Matrix form and fast evaluation

A linear recurrence of order $k$ is a first-order recurrence on vectors. For the rabbits,

$$\begin{pmatrix} F_{n+1} \\ F_n \end{pmatrix} = \begin{pmatrix} 1 & k \\ 1 & 0 \end{pmatrix} \begin{pmatrix} F_n \\ F_{n-1} \end{pmatrix} = M^{n-1} \begin{pmatrix} F_2 \\ F_1 \end{pmatrix}.$$

> [!tip] In plain words
> Pack two months in a row into one column. One multiplication moves both forward by a month: the top line applies the rabbit rule, the bottom line copies the current month. Repeating it $n - 1$ times is a power of the table.

The characteristic polynomial of $M$, $\det(M - rI) = r^2 - r - k$, is the characteristic equation of the recurrence, and diagonalizing $M = X \Lambda X^{-1}$ gives $M^n = X \Lambda^n X^{-1}$: the closed form is the eigenvalue decomposition in disguise ([[Eigenvalues and Eigenvectors]]).[^strang] Computing $M^{n-1}$ by repeated squaring takes $O(\log n)$ matrix products, with exact integers ([[Matrix Multiplication]]). The same vector form describes age-structured populations: the next exercise on mortal rabbits is a recurrence on the vector of age classes.

### Counting alignments

An alignment of sequences of lengths $m$ and $n$ ends with a column that pairs the last two letters, puts the last letter of the first sequence against a gap, or the last letter of the second against a gap. Removing that column leaves an alignment of shorter prefixes, so

$$A(m, n) = A(m-1, n) + A(m, n-1) + A(m-1, n-1), \qquad A(m, 0) = A(0, n) = 1.$$

> [!tip] In plain words
> Three cases for the last column, three counts to add. For two sequences of one letter each: 1 + 1 + 1 = 3 alignments. For two sequences of two letters: 5 + 5 + 3 = 13.

This is the alignment-score recurrence with $\max$ replaced by $+$: the same case analysis counts objects or optimizes over them. The code below gives $A(n, n) = 1, 3, 13, 63, 321, \dots$; $A(100, 100)$ has 76 digits and the ratio $A(n+1, n+1)/A(n, n)$ approaches $3 + 2\sqrt2 \approx 5.83$. Enumerating alignments is hopeless; the dynamic program examines $(m+1)(n+1)$ cells.

### Non-linear recurrences: RNA structures

Let $S(n)$ count the secondary structures (sets of non-crossing base pairs, ignoring which bases can pair) on $n$ positions with at least $h$ unpaired positions inside every hairpin. The last position is unpaired, or paired with some $k$, which splits the chain into an independent outside part and inside part:

$$S(n) = S(n-1) + \sum_{k=1}^{n-h-1} S(k-1)\,S(n-k-1), \qquad S(0) = 1.$$

> [!tip] In plain words
> If the last position is unpaired, count the structures on the others. If it pairs with $k$, multiply the count for the part before $k$ by the count for the part inside the pair: any choice on one side goes with any on the other.

Products of earlier terms make it non-linear; such recurrences are solved with [[Generating Function|generating functions]], and the closely related count of non-crossing structures is the [[Catalan Number]] family ([[RNA Secondary Structure]]). Computed with $h = 3$: $S(20) = 2481$ and $S(200)$ has 69 digits, so folding algorithms must, like alignment, optimize over the recurrence rather than enumerate.

## Mathematical representation

- **Order-$k$ linear recurrence**: $a_n = \sum_{i=1}^{k} c_i a_{n-i} + g(n)$ for $n \ge k$, with initial values $a_0, \dots, a_{k-1}$; existence and uniqueness follow by strong induction ([[Mathematical Induction]]).
- **Characteristic polynomial**: $p(r) = r^k - c_1 r^{k-1} - \dots - c_k$. Roots $r_j$ of multiplicity $m_j$ give the homogeneous solution $\sum_j \left(\sum_{\ell < m_j} \alpha_{j\ell}\, n^\ell\right) r_j^n$.[^lehman]
- **Non-homogeneous**: $a_n = a_n^{(h)} + a_n^{(p)}$, any particular solution plus the general homogeneous solution. For $a_{n} = c\,a_{n-1} + d$ with $c \ne 1$: $a^{(p)} = d/(1-c)$ and $a_n = \frac{d}{1-c} + \left(a_0 - \frac{d}{1-c}\right) c^n$.
- **Growth**: if one root $r_1$ is strictly largest in modulus and its coefficient is non-zero, $a_n = \Theta(r_1^n)$.
- **Matrix form**: $\mathbf{x}_n = (a_n, \dots, a_{n-k+1})^{\mathsf T}$, $\mathbf{x}_{n+1} = M \mathbf{x}_n$ with $M$ the companion matrix; $\det(rI - M) = p(r)$.
- **Multivariate**: a recurrence on a finite set of subproblems is well defined if the dependency relation "uses" has no cycle; any order compatible with it ([[Directed Acyclic Graph]], [[Topological Sort]]) is a valid evaluation order.

## Computational representation

Evaluate iteratively with exact integers; use the closed form for reasoning about growth, not for exact values.

```python
import math

def rabbits(n: int, k: int = 1) -> int:
    """F_1 = F_2 = 1, F_n = F_(n-1) + k F_(n-2): rabbit pairs after n months, k pairs per litter."""
    a, b = 1, 1                       # F_1, F_2
    for _ in range(n - 2):
        a, b = b, b + k * a
    return a if n == 1 else b

print([rabbits(n) for n in range(1, 13)])
print([rabbits(n, k=3) for n in range(1, 8)])

def binet(n: int, k: int = 1) -> float:
    """Closed form from the characteristic roots r = (1 +- sqrt(1 + 4k)) / 2."""
    s = math.sqrt(1 + 4 * k)
    r1, r2 = (1 + s) / 2, (1 - s) / 2
    return (r1 ** n - r2 ** n) / s

print([round(binet(n, 3)) for n in range(1, 8)])
first_bad = next(n for n in range(1, 200) if round(binet(n)) != rabbits(n))
print("float closed form first wrong at n =", first_bad)

def mat_mult(X, Y):
    return [[sum(X[i][t] * Y[t][j] for t in range(2)) for j in range(2)] for i in range(2)]

def rabbits_fast(n: int, k: int = 1) -> int:
    """[F_(n+1), F_n]^T = M^(n-1) [F_2, F_1]^T with M = [[1, k], [1, 0]]; O(log n) products."""
    result, M, e = [[1, 0], [0, 1]], [[1, k], [1, 0]], n - 1
    while e:
        if e & 1:
            result = mat_mult(result, M)
        M = mat_mult(M, M)
        e >>= 1
    return result[1][0] + result[1][1]          # F_n = row 2 of M^(n-1) times [1, 1]

print(all(rabbits_fast(n, k) == rabbits(n, k) for n in range(1, 60) for k in range(1, 6)),
      rabbits_fast(100))

def mrna(t: int, m0: float = 0.0, keep: float = 0.8, s: float = 50.0) -> float:
    """m_(t+1) = keep * m_t + s (invented: 20 % degraded per step, 50 molecules made)."""
    m = m0
    for _ in range(t):
        m = keep * m + s
    return m

print([round(mrna(t), 1) for t in (0, 1, 2, 5, 10, 11, 30)])
print([round(250 + (0 - 250) * 0.8 ** t, 1) for t in (0, 1, 2, 5, 10, 11, 30)])
```

```text
[1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144]
[1, 1, 4, 7, 19, 40, 97]
[1, 1, 4, 7, 19, 40, 97]
float closed form first wrong at n = 71
True 354224848179261915075
[0.0, 50.0, 90.0, 168.1, 223.2, 228.5, 249.7]
[0.0, 50.0, 90.0, 168.1, 223.2, 228.5, 249.7]
```

The loop, the rounded closed form and the matrix power agree, until floating point betrays the closed form: from $n = 71$ the 53-bit mantissa can no longer hold $F_n$ exactly. Python integers are exact at any size, so the loop and the matrix power stay correct ($F_{100}$ has 21 digits). The simulated mRNA pool matches the closed form to the printed precision.

## Worked example

> [!example] Rabbits with two pairs per litter ($k = 2$)
> 1. **Recurrence**: $F_n = F_{n-1} + 2F_{n-2}$, $F_1 = F_2 = 1$. First terms: 1, 1, 3, 5, 11, 21, 43, 85.
> 2. **Characteristic equation**: $r^2 = r + 2$, so $(r - 2)(r + 1) = 0$ and $r_1 = 2$, $r_2 = -1$.
> 3. **General solution**: $F_n = \alpha\,2^n + \beta\,(-1)^n$.
> 4. **Constants**: $F_1 = 2\alpha - \beta = 1$ and $F_2 = 4\alpha + \beta = 1$. Adding, $6\alpha = 2$, so $\alpha = 1/3$ and $\beta = -1/3$.
> 5. **Closed form**: $F_n = \dfrac{2^n - (-1)^n}{3}$. Check: $F_5 = (32 + 1)/3 = 11$ and $F_8 = (256 - 1)/3 = 85$, as listed. The population roughly doubles each month, with a correction of $\pm 1/3$ that alternates in sign.
> 6. **Induction check** ([[Mathematical Induction]]): if the formula holds for $n - 1$ and $n - 2$, then $F_{n-1} + 2F_{n-2} = \frac{2^{n-1} + 2 \cdot 2^{n-2} - (-1)^{n-1} - 2(-1)^{n-2}}{3} = \frac{2^n - (-1)^{n-2}(2 - 1)}{3} = \frac{2^n - (-1)^n}{3}$.

## Common misconceptions

> [!warning] "The recurrence defines the sequence"
> Only with its initial conditions. $F_n = F_{n-1} + F_{n-2}$ starting from 2, 1 gives 2, 1, 3, 4, 7, 11, …, another sequence with the same growth rate. In a dynamic program, wrong base cases (for example zeros instead of gap penalties in the first row of [[Needleman-Wunsch Algorithm]]) silently change the problem solved.

> [!warning] "Implementing the recurrence recursively is the algorithm"
> Naive recursion re-solves shared subproblems: $2F_{25} - 1 = 150{,}049$ calls for $F_{25}$, against 23 loop iterations. The recurrence specifies **what** to compute; memoization or a bottom-up table in a dependency-respecting order specifies **how** ([[Recursion]], [[Dynamic Programming]]).

> [!warning] "A closed form is always better"
> It shows the growth rate, but computing $\left(\frac{1+\sqrt5}{2}\right)^n$ in floating point loses exactness (wrong from $n = 71$ above), and many useful recurrences (the alignment score with its $\max$) have no closed form at all. Evaluate exactly; solve to understand.

> [!warning] "Three recursive terms mean $3^n$ work"
> That is a statement about a **cost** recurrence of naive recursion, not about the **value** recurrence. With a table, the alignment recurrence costs one constant-time step per cell, $\Theta(nm)$ in total.

## Exercises

> [!question] Exercise 1 (L2)
> Solve $a_n = 4a_{n-1} - 4a_{n-2}$ with $a_0 = 1$, $a_1 = 4$.

> [!success]- Solution
> $r^2 - 4r + 4 = (r - 2)^2$: a double root $r = 2$, so $a_n = (\alpha + \beta n)\,2^n$. $a_0 = \alpha = 1$ and $a_1 = 2(1 + \beta) = 4$ give $\beta = 1$: $a_n = (1 + n)\,2^n$. Check: $a_2 = 4 \cdot 4 - 4 \cdot 1 = 12 = 3 \cdot 4$. The computed terms 1, 4, 12, 32, 80, 192, 448, 1024 match the formula.

> [!question] Exercise 2 (L2)
> In the invented mRNA model $m_{t+1} = 0.8\,m_t + 50$ with $m_0 = 0$, how many steps until the pool reaches 90 % of its steady state? Does the answer depend on the synthesis rate?

> [!success]- Solution
> $m_t / 250 = 1 - 0.8^t \ge 0.9$ requires $0.8^t \le 0.1$, so $t \ge \ln 0.1 / \ln 0.8 = 10.32$: 11 steps (simulation: 89.3 % after 10 steps, 91.4 % after 11). The synthesis rate sets the steady-state level but cancels from the fraction: only the retention factor 0.8, that is the degradation rate, sets the time to approach steady state.

> [!question] Exercise 3 (L2, Python)
> Mortal rabbits: with $k = 1$, every pair now dies after living $m$ months. Model the population as a vector of age classes, compute the totals for $m = 3$ and $n = 1, \dots, 10$, and find a recurrence for the total.

> [!success]- Solution
> ```python
> def mortal(n: int, m: int) -> int:
>     """Rabbit pairs after n months when each pair lives m months (k = 1)."""
>     ages = [1] + [0] * (m - 1)          # ages[i] = pairs of age i months, month 1
>     for _ in range(n - 1):
>         newborns = sum(ages[1:])        # every pair aged >= 1 month reproduces
>         ages = [newborns] + ages[:-1]   # everyone ages; the oldest die
>     return sum(ages)
>
> print([mortal(n, 3) for n in range(1, 11)])
> ```
> Output: `[1, 1, 2, 2, 3, 4, 5, 7, 9, 12]`. For $m = 3$, the newborns $b_n$ are the pairs aged 1 and 2 in month $n - 1$, which were born in months $n - 2$ and $n - 3$: $b_n = b_{n-2} + b_{n-3}$. The total $M_n = b_n + b_{n-1} + b_{n-2}$ is a sum of shifted copies, so it satisfies the same recurrence $M_n = M_{n-2} + M_{n-3}$; computing it from 1, 1, 2 reproduces the list. Rosalind's Bioinformatics Stronghold has rabbit problems of this kind, checked automatically.[^rosalind]

> [!question] Exercise 4 (L3)
> Naive recursive Fibonacci makes $C(1) = C(2) = 1$ calls for the base cases and $C(n) = 1 + C(n-1) + C(n-2)$ otherwise. Prove $C(n) = 2F_n - 1$.

> [!success]- Solution
> Set $D(n) = C(n) + 1$. Then $D(n) = C(n-1) + 1 + C(n-2) + 1 = D(n-1) + D(n-2)$ with $D(1) = D(2) = 2$: $D$ satisfies the Fibonacci recurrence with doubled initial values, so $D(n) = 2F_n$ by induction, and $C(n) = 2F_n - 1$. Shifting by the fixed point $-1$ removed the constant term, as in the mRNA model. The code counted 109, 13,529 and 150,049 calls for $n = 10, 20, 25$, equal to $2F_n - 1$; the call count grows like $1.618^n$.

> [!question] Exercise 5 (L3, Python)
> Implement $S(n)$, the number of RNA secondary structures on $n$ positions with minimum hairpin size $h$ (Advanced section). Check the first terms for $h = 0$ by hand, then compute $S(n)$ for $h = 3$ and the growth ratio $S(200)/S(199)$.

> [!success]- Solution
> ```python
> def n_structures(N: int, h: int = 3) -> list:
>     """S(n): sets of non-crossing pairs on n positions, at least h unpaired inside each hairpin."""
>     S = [1] * (N + 1)
>     for n in range(1, N + 1):
>         S[n] = S[n - 1] + sum(S[k - 1] * S[n - k - 1] for k in range(1, n - h))
>     return S
>
> print(n_structures(10, h=0)[:8])
> S = n_structures(200, h=3)
> print(S[:16], round(S[200] / S[199], 3), len(str(S[200])))
> ```
> Output: `[1, 1, 2, 4, 9, 21, 51, 127]`, then `[1, 1, 1, 1, 1, 2, 4, 8, 16, 32, 65, 133, 274, 568, 1184, 2481] 2.272 69`. By hand with $h = 0$: 3 positions allow the empty structure and the pairs (1,2), (2,3), (1,3), so $S(3) = 4$. With $h = 3$ the first pair needs 5 positions, hence $S(5) = 2$. The ratio near 2.27 means each extra nucleotide roughly doubles the number of structures, which is why folding uses dynamic programming over the recurrence ([[Nussinov Algorithm]]).

## Mastery checklist

- [ ] 1 Recognized: I can define a recurrence, its order and initial conditions, and tell linear, homogeneous and constant-coefficient recurrences apart.
- [ ] 2 Understood: I can derive the rabbit recurrence by case analysis, explain why the characteristic roots give the solution, and distinguish value, cost and counting recurrences of one algorithm.
- [ ] 3 Practiced: I can solve order-2 linear recurrences (distinct and repeated roots, constant forcing term) and evaluate recurrences exactly in Python, including by matrix powers.
- [ ] 4 Applied: I wrote the alignment recurrence of [[04-alignment-engine]] with its base cases and evaluation order, and solved a Rosalind rabbit problem.
- [ ] 5 Explained: I can teach the link between recurrences, dynamic programming, eigenvalues and generating functions, and show why counting alignments or RNA structures rules out enumeration.

## References

[^lehman]: [[Mathematics for Computer Science (Lehman)]], 2017 revision, chapter "Recurrences" (linear recurrences: characteristic equation, repeated roots, inhomogeneous recurrences; divide-and-conquer recurrences).
[^clrs4]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 4 "Divide-and-Conquer" (recurrences; substitution, recursion-tree and master methods).
[^clrs14]: [[Introduction to Algorithms (Cormen)]], 4th ed. (2022), ch. 14 "Dynamic Programming".
[^6006]: [[MIT 6.006 - Introduction to Algorithms]], Spring 2020, lecture 15 "Dynamic Programming, Part 1" (SRTBOT, Fibonacci, DAGs).
[^durbin2]: [[Biological Sequence Analysis (Durbin)]], ch. 2 "Pairwise alignment" (the dynamic programming recurrence for global alignment).
[^durbin10]: [[Biological Sequence Analysis (Durbin)]], ch. 10 "RNA structure analysis" (base-pair maximization by dynamic programming).
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Compare Biological Sequences?" (alignment as dynamic programming).
[^zuker]: [[Zuker 1981 - Optimal Computer Folding of Large RNA Sequences]], *Nucleic Acids Research* 9:133-148.
[^strang]: [[Introduction to Linear Algebra (Strang)]], eigenvalues and diagonalization (powers of a diagonalizable matrix).
[^rosalind]: [[Rosalind]], Bioinformatics Stronghold (problem FIB and related rabbit problems).
