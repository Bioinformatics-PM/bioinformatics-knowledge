---
aliases:
  - PWM
  - Position-Specific Scoring Matrix
  - PSSM
  - Position Frequency Matrix
  - Motif Profile
  - Matrice poids-position
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Sequence Motif]]"
  - "[[Multiple Sequence Alignment]]"
  - "[[Substitution Matrix]]"
  - "[[Logarithm]]"
  - "[[Conditional Probability]]"
  - "[[Reverse Complement]]"
related:
  - "[[Transcription Factor]]"
  - "[[Sequence Logo]]"
  - "[[Motif Finding]]"
  - "[[Kullback-Leibler Divergence]]"
  - "[[Maximum A Posteriori Estimation]]"
  - "[[Shannon Entropy]]"
  - "[[Profile Hidden Markov Model]]"
  - "[[PSI-BLAST]]"
  - "[[P-Value]]"
  - "[[False Discovery Rate]]"
projects: []
sources:
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Das 2007 - A Survey of DNA Motif Finding Algorithms]]"
  - "[[Grant 2011 - FIMO - Scanning for Occurrences of a Given Motif]]"
  - "[[Wasserman 2004 - Applied Bioinformatics for the Identification of Regulatory Elements]]"
---

# Position Weight Matrix

> [!abstract]
> A position weight matrix turns a set of aligned motif instances into one log-odds score per base and position; adding the scores of a window measures, in bits, how much better the motif model explains it than the background does, and the score's distribution under the background turns any threshold into a p-value.

## Definition

A **position weight matrix (PWM)**, or position-specific scoring matrix (PSSM), is a $k \times |\Sigma|$ table built from $N$ aligned instances of a motif of length $k$: the counts of each letter at each position give a probability profile, and the weight of letter $b$ at position $i$ is the log-odds $W_{i,b} = \log_2(p_{i,b}/q_b)$ against a background frequency $q_b$. The score of a word is the sum of its letters' weights, which assumes that positions contribute independently.[^compeau][^durbin5] It replaces the yes-or-no answer of a consensus or regular expression ([[Sequence Motif]]) by a graded one.

The same pipeline goes by several names: **count matrix** (raw counts), **position frequency** or **probability matrix** (the profile $p_{i,b}$), **weight** or **scoring matrix** (the log-odds $W_{i,b}$). Check which one a file contains before using it.

## Why it matters

- **Binding preferences.** The specificity of a [[Transcription Factor]] is stored as a matrix and drawn as a [[Sequence Logo]]; scanning promoters or ChIP-seq peaks with it proposes binding sites.[^compeau]
- **Statistical scanning.** FIMO, the scanner of the MEME Suite, scores every position of DNA or protein sequences with a log-likelihood ratio, converts each score into a p-value by dynamic programming and into a q-value by false discovery rate analysis ([[False Discovery Rate]]).[^grant]
- **Discovery output.** De novo [[Motif Finding]] algorithms return their motif as a profile, which is then reused as a PWM.[^das]
- **Proteins.** Position-specific score matrices of protein families are the ungapped ancestor of profile models; [[Profile Hidden Markov Model|profile HMMs]] add insert and delete states, and [[PSI-BLAST]] iterates searches with such a matrix.[^durbin5]
- **Caution.** Site predictors built on matrices are plagued by poor predictive specificity in genomes; analysing clusters of sites in regulatory modules gives more reliable predictions.[^wasserman]

## Core (L2)

### From aligned sites to weights

Take the ten invented binding sites of [[Transcription Factor]] (`ATGACGTA`, `ATGACGTC`, ...).

1. **Count** each base at each position: position 1 has A 7, C 1, G 1, T 1.
2. **Estimate probabilities** with a pseudocount $\alpha$ per base, $p_{i,b} = (N_{i,b} + \alpha)/(N + 4\alpha)$, so that an unseen base has a small probability instead of 0 ([[Maximum A Posteriori Estimation]]).[^compeau] With $\alpha = 0.5$: $p_{1,A} = 7.5/12 = 0.625$.
3. **Take log-odds** against the background: $W_{1,A} = \log_2(0.625/0.25) = 1.32$ bits.

| pos | A | C | G | T |
|---:|---:|---:|---:|---:|
| 1 | **1.32** | −1.00 | −1.00 | −1.00 |
| 2 | −2.58 | −2.58 | −2.58 | **1.81** |
| 3 | −2.58 | −2.58 | **1.66** | −1.00 |
| 4 | **1.81** | −2.58 | −2.58 | −2.58 |
| 5 | −2.58 | **1.81** | −2.58 | −2.58 |
| 6 | −2.58 | −2.58 | **1.66** | −1.00 |
| 7 | −2.58 | −1.00 | −2.58 | **1.66** |
| 8 | **1.50** | −1.00 | −1.00 | −2.58 |

A positive weight means "more frequent in sites than in the background", a negative one "rarer". Rare-but-seen bases (T at position 3, seen once) get −1.00; unseen bases get −2.58, a penalty fixed by the pseudocount.

### Scoring a word

The score of $x = x_1 \dots x_k$ is $S(x) = \sum_i W_{i, x_i}$. Because the motif model treats positions as independent,

$$S(x) = \log_2 \frac{P(x \mid \text{motif})}{P(x \mid \text{background})},$$

the evidence in bits that the word was drawn from the motif rather than from the background ([[Kullback-Leibler Divergence]]). The consensus `ATGACGTA` scores the maximum, 13.24 bits; `ATGACTTC` scores $1.32 + 1.81 + 1.66 + 1.81 + 1.81 - 1.00 + 1.66 - 1.00 = 8.07$ bits; the minimum possible is −19.09. Scanning a sequence means scoring every window on both strands; [[Transcription Factor#Computational representation]] implements it.

> [!tip] In plain words
> How many times more likely the word is under the motif than under the background, counted in doublings. A score of 3 means 8 times more likely, 0 means that both explain it equally well, and a negative score favors the background.

### From a score to a p-value

A threshold in bits is meaningless until compared with what random sequence scores. Under the background model, the score of a random $k$-mer is a sum of $k$ independent position scores, so its exact distribution is a **convolution** that dynamic programming computes position by position; FIMO converts scores to p-values in this way, assuming a zero-order background.[^grant] For the toy matrix:

| threshold $t$ | p-value $P_0(S \ge t)$ | sensitivity $P(S \ge t \mid \text{site})$ | chance hits per Mb, both strands |
|---:|---:|---:|---:|
| 6 | $2.6 \times 10^{-3}$ | 0.74 | 5,157 |
| 8 | $7.0 \times 10^{-4}$ | 0.57 | 1,404 |
| 10 | $1.4 \times 10^{-4}$ | 0.36 | 275 |
| 12 | $1.5 \times 10^{-5}$ | 0.15 | 31 |

![[pwm-score-distributions.svg]]

Raising the threshold trades sensitivity for specificity, and even the strictest threshold leaves about 31 chance matches per megabase: a short motif cannot be specific in a genome on its own ([[Transcription Factor#Advanced (L3)]]).

```mermaid
flowchart LR
    A["aligned sites"] --> B["count matrix"]
    B -->|"+ pseudocounts"| C["probability matrix p"]
    C -->|"log2 p / q"| D["weight matrix W"]
    Q["background q"] --> D
    D --> E["scan windows,<br/>both strands"]
    D --> F["null score distribution<br/>(dynamic programming)"]
    E --> G["scores"]
    F --> H["p-values, then q-values"]
    G --> H
```

## Advanced (L3)

- **Why log-odds is the right score.** For a fixed false-positive rate, the most powerful test of "motif" against "background" rejects when the likelihood ratio exceeds a threshold (the Neyman-Pearson lemma, [[Hypothesis Testing]]). Under independence that ratio is exactly $2^{S(x)}$, so ranking windows by $S$ is optimal **if** the model is right.
- **Averages are divergences.** $E[S \mid \text{motif}] = \sum_i D(p_i \,\|\, q)$ and $E[S \mid \text{background}] = -\sum_i D(q \,\|\, p_i)$: the information of the motif ([[Sequence Logo]]) predicts how far apart the two distributions of the figure are ([[Kullback-Leibler Divergence]]).
- **The background is part of the matrix.** In an AT-rich genome, G and C are rarer, so the same profile gives larger weights to G and C and smaller ones to A and T. Using a uniform background on a biased genome miscalibrates p-values (Exercise 4). Higher-order (Markov) backgrounds also capture dinucleotide composition, which a zero-order background ignores.
- **Independence is an approximation.** A PWM cannot represent a preference for "AT or TA but not AA or TT" at two positions (Exercise 6); dinucleotide or more general models can, at the cost of more parameters to estimate from few sites. Under a thermodynamic reading, additive weights correspond to additive binding energies ([[Transcription Factor#Mathematical representation]]).
- **Genomes are large, sites are few.** Single-site predictions have poor specificity; requiring clusters of sites for several factors in a cis-regulatory module, or conservation across species, improves predictions.[^wasserman][^das] Multiple testing over millions of windows is handled with q-values.[^grant]
- **Protein profiles.** With 20 letters per column, a protein PSSM has 20 weights per position. Allowing insertions and deletions between columns leads to profile HMMs, the probabilistic model behind family databases ([[Profile Hidden Markov Model]], [[Protein Family]]).[^durbin5]

## Mathematical representation

Let $N_{i,b}$ be the count of letter $b \in \Sigma$ at position $i \in \{1, \dots, k\}$ among $N$ aligned sites, $\alpha > 0$ a pseudocount and $q$ the background distribution on $\Sigma$.

$$p_{i,b} = \frac{N_{i,b} + \alpha}{N + |\Sigma|\,\alpha}, \qquad W_{i,b} = \log_2 \frac{p_{i,b}}{q_b}, \qquad S(x) = \sum_{i=1}^{k} W_{i, x_i}.$$

> [!tip] In plain words
> Turn the counts into frequencies, with a little $\alpha$ added everywhere so that none is zero. Compare each frequency with the background, in doublings: positive if the letter is more common than expected. The score of a word adds up the weights of its letters.

**Score range.** $S_{\min} = \sum_i \min_b W_{i,b} \le S(x) \le S_{\max} = \sum_i \max_b W_{i,b}$.

**Null distribution.** Let $X$ be a random $k$-mer with independent letters drawn from $q$. Rounding weights to a grid of step $\delta$, the probability mass function $f_i$ of the partial score $S_i = \sum_{j \le i} W_{j, X_j}$ satisfies

$$f_0 = \mathbb{1}_{\{0\}}, \qquad f_i(s) = \sum_{b \in \Sigma} q_b\, f_{i-1}(s - W_{i,b}),$$

and the p-value of a threshold $t$ is $P_0(S \ge t) = \sum_{s \ge t} f_k(s)$. Replacing $q_b$ by $p_{i,b}$ gives the law under the motif model (sensitivity). The cost is $O(k\,|\Sigma|\,R/\delta)$ for a score range $R$, instead of $|\Sigma|^k$ for enumeration.

> [!tip] In plain words
> Build the distribution one position at a time. To have a total $s$ after position $i$, the word had some total before and then received letter $b$: multiply the two chances, and add up over the letters. The total surely starts at 0.

**Expected chance matches.** Scanning both strands of a sequence of length $L$: $E[\#\text{hits}] = 2(L - k + 1)\,P_0(S \ge t)$. This expected count plays the role of an [[E-Value]] in database search ([[BLAST]]): a per-window p-value multiplied by the number of windows tested.

## Computational representation

A matrix is a list of $k$ dictionaries (or a $k \times 4$ array). The code builds the weight matrix of the toy sites, computes exact score distributions by dynamic programming, checks them against brute-force enumeration of all $4^8 = 65{,}536$ words, and converts thresholds to p-values.

```python
import itertools
import math
from collections import defaultdict

SITES = ["ATGACGTA", "ATGACGTC", "GTGACGTA", "ATGACGCA", "ATGACTTA",   # invented sites of the
         "CTGACGTA", "ATGACGTA", "ATTACGTA", "TTGACGTG", "ATGACGTA"]   # Transcription Factor note
BASES = "ACGT"


def count_matrix(sites: list[str]) -> list[dict[str, int]]:
    return [{b: column.count(b) for b in BASES} for column in zip(*sites)]


def log_odds_matrix(counts, background: dict[str, float], pseudocount: float = 0.5):
    """W[i][b] = log2(p_ib / q_b) with p_ib = (n_ib + pseudocount) / (N + 4 pseudocount)."""
    n = sum(counts[0].values())
    return [{b: math.log2((c[b] + pseudocount) / (n + 4 * pseudocount) / background[b]) for b in BASES}
            for c in counts]


def score(word: str, W) -> float:
    return sum(W[i][b] for i, b in enumerate(word))


def score_distribution(W, probs, resolution: float = 0.001) -> dict[int, float]:
    """Exact law of the score of a random word, positions independent with base laws probs[i]:
    a convolution over positions on scores rounded to `resolution` bits (dynamic programming)."""
    dist = {0: 1.0}
    for i, column in enumerate(W):
        new = defaultdict(float)
        for s, p in dist.items():
            for b in BASES:
                new[s + round(column[b] / resolution)] += p * probs[i][b]
        dist = new
    return dist


def tail(dist: dict[int, float], threshold: float, resolution: float = 0.001) -> float:
    t = round(threshold / resolution)
    return sum(p for s, p in dist.items() if s >= t)


uniform = {b: 0.25 for b in BASES}
counts = count_matrix(SITES)
W = log_odds_matrix(counts, uniform)
print("pos " + "".join(f"{b:>7}" for b in BASES))
for i, column in enumerate(W, start=1):
    print(f"{i:>3} " + "".join(f"{column[b]:7.2f}" for b in BASES))
best = sum(max(c.values()) for c in W)
worst = sum(min(c.values()) for c in W)
print(f"score range: {worst:.2f} to {best:.2f} bits")

background_law = [uniform] * len(W)
n = len(SITES)
motif_law = [{b: (c[b] + 0.5) / (n + 2) for b in BASES} for c in counts]
null = score_distribution(W, background_law)
site = score_distribution(W, motif_law)

# check the dynamic programming against brute force over all 4^8 = 65,536 words
brute = sum(score("".join(w), W) >= 8 for w in itertools.product(BASES, repeat=8)) / 4 ** 8
print(f"P0(S >= 8): DP {tail(null, 8):.3e}, enumeration {brute:.3e}")
for t in (6, 8, 10, 12):
    p0, p1 = tail(null, t), tail(site, t)
    print(f"t = {t:>2} bits: p-value {p0:.2e}, sensitivity {p1:.3f}, "
          f"chance hits per Mb (both strands) {2e6 * p0:,.0f}")
for word in ("ATGACGTA", "ATGACTTC", "CCGACGTA"):
    s = score(word, W)
    print(word, f"score {s:.2f}", f"p-value {tail(null, s - 1e-9):.2e}")
```

Output:

```text
pos       A      C      G      T
  1    1.32  -1.00  -1.00  -1.00
  2   -2.58  -2.58  -2.58   1.81
  3   -2.58  -2.58   1.66  -1.00
  4    1.81  -2.58  -2.58  -2.58
  5   -2.58   1.81  -2.58  -2.58
  6   -2.58  -2.58   1.66  -1.00
  7   -2.58  -1.00  -2.58   1.66
  8    1.50  -1.00  -1.00  -2.58
score range: -19.09 to 13.24 bits
P0(S >= 8): DP 7.019e-04, enumeration 7.019e-04
t =  6 bits: p-value 2.58e-03, sensitivity 0.742, chance hits per Mb (both strands) 5,157
t =  8 bits: p-value 7.02e-04, sensitivity 0.573, chance hits per Mb (both strands) 1,404
t = 10 bits: p-value 1.37e-04, sensitivity 0.357, chance hits per Mb (both strands) 275
t = 12 bits: p-value 1.53e-05, sensitivity 0.147, chance hits per Mb (both strands) 31
ATGACGTA score 13.24 p-value 1.53e-05
ATGACTTC score 8.07 p-value 6.10e-04
CCGACGTA score 6.52 p-value 1.48e-03
```

The p-value of a word is $P_0(S \ge S(x))$ (the `- 1e-9` keeps the word itself in the tail despite rounding). The consensus is the only word scoring above 12, so its p-value is $4^{-8} = 1.53 \times 10^{-5}$.

## Worked example

> [!example] Choosing a threshold for a promoter scan (toy matrix, invented setting)
> A screen scans 2,000 promoters of 500 bp on both strands with the toy matrix: about $2 \times 2{,}000 \times 493 \approx 1.97 \times 10^6$ windows.
> 1. **Threshold 8 bits.** p-value $7.0 \times 10^{-4}$: about $1.97 \times 10^6 \times 7.0 \times 10^{-4} \approx 1{,}380$ chance hits. Sensitivity 0.57: a true site drawn from the motif model passes 57 % of the time.
> 2. **Threshold 12 bits.** p-value $1.5 \times 10^{-5}$: about 30 chance hits, but only 15 % of true sites pass.
> 3. **A candidate.** `ATGACTTC` scores 8.07 bits, p-value $6.1 \times 10^{-4}$: unremarkable among two million windows. Reporting it as a site needs more evidence (a q-value,[^grant] clustering with other sites, conservation, binding data).
> 4. **Lesson.** No threshold gives both high sensitivity and few false positives for an 8-bp motif with about 12 bits of information: the limit is the motif, not the scanner.

## Common misconceptions

> [!warning] "A high-scoring match is a binding site"
> The score measures similarity to a profile, not binding in a cell. Genome-wide, predictions based on single matrices have poor specificity; chromatin, cooperating factors and site clusters matter.[^wasserman]

> [!warning] "Scores of different matrices are comparable"
> A score of 10 bits is easy for a long, degenerate matrix and impossible for a short one (the toy matrix tops at 13.24). Compare p-values computed from each matrix's own null distribution, as FIMO does,[^grant] not raw scores.

> [!warning] "A PWM is a consensus with a mismatch budget"
> Mismatches are weighted: a T at position 3 costs $1.66 - (-1.00) = 2.66$ bits, an A there $1.66 - (-2.58) = 4.24$ bits. Two windows with one mismatch each can differ by several bits.

> [!warning] "Pseudocounts are a detail"
> Without them, a base unseen in ten sites gets weight $-\infty$ and vetoes any window containing it. Their size sets the penalty for unseen bases ($-2.58$ bits here) and is a modelling choice ([[Maximum A Posteriori Estimation]]).

## Exercises

> [!question] Exercise 1 (L2)
> A position has counts A 6, C 0, G 4, T 0 in $N = 10$ sites. With a pseudocount of 0.5 per base and a uniform background, compute the probabilities and log-odds weights.

> [!success]- Solution
> Denominator $10 + 4 \times 0.5 = 12$. $p_A = 6.5/12 = 0.542$, $p_G = 4.5/12 = 0.375$, $p_C = p_T = 0.5/12 = 0.042$. Weights: $\log_2(0.542/0.25) = 1.115$, $\log_2(0.375/0.25) = 0.585$, $\log_2(0.042/0.25) = -2.585$ bits for C and T.

> [!question] Exercise 2 (L2)
> Using the weight table above, score `CTGACGTA` and `ATGACGTC` by hand. Which is the better site, and by what likelihood ratio?

> [!success]- Solution
> `CTGACGTA` differs from the consensus at position 1: $13.24 - 1.32 + (-1.00) = 10.92$ bits. `ATGACGTC` differs at position 8: $13.24 - 1.50 + (-1.00) = 10.74$ bits. The first is better by $0.18$ bits, a likelihood ratio of $2^{0.18} \approx 1.13$: practically equivalent.

> [!question] Exercise 3 (L2)
> A screen of 1,000 promoters of 1 kb (both strands) must have at most one expected chance hit. What p-value threshold does this need? Can the toy matrix reach it? What does that say about its information content?

> [!success]- Solution
> About $2 \times 10^6$ windows, so $p \le 5 \times 10^{-7}$. The smallest p-value the toy matrix can produce is that of its consensus, $4^{-8} = 1.5 \times 10^{-5}$: even a perfect match is expected about 30 times by chance. An 8-bp motif cannot carry more than 16 bits, and this one carries about 12; a target of $5 \times 10^{-7}$ needs about $\log_2(2 \times 10^6) \approx 21$ bits, so the motif alone cannot do it.

> [!question] Exercise 4 (L3, Python)
> The scanned genome is AT-rich, $q = (0.35, 0.15, 0.15, 0.35)$ for A, C, G, T. Using the functions above, compute (a) the true p-value of $t = 8$ when the uniform-background matrix `W` is used on this genome, and (b) the matrix rebuilt against $q$, its maximum score, p-value and sensitivity at $t = 8$.

> [!success]- Solution
> ```python
> at = {"A": 0.35, "C": 0.15, "G": 0.15, "T": 0.35}
> W_at = log_odds_matrix(counts, at)
> print(f"{tail(score_distribution(W, [at] * 8), 8):.2e}")      # 7.57e-04
> print(round(sum(max(c.values()) for c in W_at), 2))           # 13.02
> print(f"{tail(score_distribution(W_at, [at] * 8), 8):.2e}",   # 5.22e-04
>       round(tail(score_distribution(W_at, motif_law), 8), 3)) # 0.552
> ```
> (a) The uniform matrix computed $7.0 \times 10^{-4}$ but the real rate of chance hits is $7.6 \times 10^{-4}$, 8 % more: AT-rich words resemble the A/T-rich motif more often than the uniform model assumes. (b) Against the true background, G and C weights rise and A and T weights fall; the same threshold now has p-value $5.2 \times 10^{-4}$ and sensitivity 0.55. State the background with every PWM result.

> [!question] Exercise 5 (L3)
> Prove that $E[S(X)] = -\sum_i D(q \,\|\, p_i)$ when $X$ is drawn from the background, and $E[S(X)] = \sum_i D(p_i \,\|\, q)$ when $X$ is drawn from the motif model. Why are both always on the correct side of 0?

> [!success]- Solution
> By linearity, $E[S] = \sum_i E[W_{i, X_i}]$. Under the background, $E[W_{i,X_i}] = \sum_b q_b \log_2(p_{i,b}/q_b) = -D(q \,\|\, p_i)$. Under the motif, $\sum_b p_{i,b} \log_2(p_{i,b}/q_b) = D(p_i \,\|\, q)$. Divergences are non-negative (Gibbs' inequality), so the mean background score is $\le 0$ and the mean site score $\ge 0$, with equality only if a column equals the background ([[Kullback-Leibler Divergence]]).

> [!question] Exercise 6 (L3, Python)
> A factor binds `AT` and `TA` equally (5 sites each) but never `AA` or `TT`. Build the PWM of the ten sites (pseudocount 0.5, uniform background) and score the four words. What goes wrong, and what model would fix it?

> [!success]- Solution
> ```python
> sites = ["AT"] * 5 + ["TA"] * 5
> W2 = log_odds_matrix(count_matrix(sites), {b: .25 for b in "ACGT"})
> print({w: round(score(w, W2), 2) for w in ("AT", "TA", "AA", "TT")})
> # {'AT': 1.75, 'TA': 1.75, 'AA': 1.75, 'TT': 1.75}
> ```
> Each column is half A, half T, so the independent-position model gives the forbidden `AA` and `TT` the same score as real sites. The information is in the pair, not in the columns. A model with dinucleotide terms (16 weights for the position pair) or a mixture of two matrices represents it, at the cost of more parameters per site.

## Mastery checklist

- [ ] 1 Recognized: I can distinguish count, probability and weight matrices and state what a PWM score means in bits.
- [ ] 2 Understood: I can explain pseudocounts, the background, the independence assumption and why a score needs a p-value.
- [ ] 3 Practiced: I can build a PWM, compute exact score distributions by dynamic programming and convert thresholds into p-values and expected chance hits.
- [ ] 4 Applied: I scanned real promoters or peaks with a published matrix, a background matched to the genome and q-values, and compared hits with binding data.
- [ ] 5 Explained: I can teach why log-odds is optimal under the model, why specificity is limited by the motif's information, and when dependencies between positions break the model.

## References

[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "Which DNA Patterns Play the Role of Molecular Clocks?" (count and profile matrices, pseudocounts, profile-most probable k-mers).
[^durbin5]: [[Biological Sequence Analysis (Durbin)]], ch. 5 "Profile HMMs for sequence families" (ungapped position-specific score matrices as the starting point of profile HMMs).
[^das]: [[Das 2007 - A Survey of DNA Motif Finding Algorithms]], *BMC Bioinformatics* 8(Suppl 7):S21.
[^grant]: [[Grant 2011 - FIMO - Scanning for Occurrences of a Given Motif]], *Bioinformatics* 27(7):1017-1018.
[^wasserman]: [[Wasserman 2004 - Applied Bioinformatics for the Identification of Regulatory Elements]], *Nature Reviews Genetics* 5:276-287.
