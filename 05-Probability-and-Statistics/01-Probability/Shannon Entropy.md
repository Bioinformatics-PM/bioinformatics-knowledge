---
aliases:
  - Information Entropy
  - Entropy (Information Theory)
  - H(X)
  - Entropie de Shannon
tags:
  - type/concept
  - domain/statistics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Probability Distribution]]"
  - "[[Random Variable]]"
  - "[[Expected Value]]"
  - "[[Logarithm]]"
related:
  - "[[Kullback-Leibler Divergence]]"
  - "[[Mutual Information]]"
  - "[[Multinomial Distribution]]"
  - "[[Sequence Logo]]"
  - "[[Position Weight Matrix]]"
  - "[[Sequence Motif]]"
  - "[[Transcription Factor]]"
  - "[[Low-Complexity Region]]"
  - "[[Microbial Ecology]]"
  - "[[Data Compression]]"
  - "[[Boltzmann Entropy]]"
  - "[[Thermodynamic Entropy]]"
projects: []
sources:
  - "[[Shannon 1948 - A Mathematical Theory of Communication]]"
  - "[[Information Theory, Inference, and Learning Algorithms (MacKay)]]"
  - "[[Schneider 1990 - Sequence Logos - A New Way to Display Consensus Sequences]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
---

# Shannon Entropy

> [!abstract]
> Shannon entropy measures, in bits, how uncertain the outcome of a random variable is: 0 when the outcome is certain, 2 bits for a perfectly random DNA base, and in between it tells how strongly a motif position, a sequence window or a microbial community is dominated by a few symbols.

## Definition

For a discrete random variable $X$ with probability mass function $p(x)$, the **Shannon entropy** is[^shannon][^mackay]

$$H(X) = -\sum_{x} p(x) \log_2 p(x) = E\big[-\log_2 p(X)\big],$$

with the convention $0 \log 0 = 0$. With base-2 logarithms the unit is the **bit**; with natural logarithms it is the **nat**. Entropy depends only on the probabilities, not on the labels of the outcomes: it is a property of a distribution.

> [!tip] In plain words
> An outcome with chance 1/2 is worth 1 bit of surprise, 1/4 is worth 2, 1/8 is worth 3: the rarer, the more surprising. Entropy is the average surprise. A fair coin has 1 bit; a coin showing heads 90 % of the time has 0.47.

## Why it matters

- **Motif positions and sequence logos.** The information content of a DNA motif position is $2 - H$ bits; a sequence logo draws it as the height of each letter stack ([[Sequence Logo]], [[Position Weight Matrix]], [[Transcription Factor]]).[^schneider][^compeau]
- **Low-complexity sequence.** Poly-A tracts and microsatellites have a low entropy of composition. They create spurious alignment hits, so search pipelines detect and mask them ([[Low-Complexity Region]]).
- **Diversity of a microbiome.** The Shannon index of a community is the entropy of the relative abundances of its taxa ([[Microbial Ecology]], [[Microbiome]]).
- **Compression.** Entropy is the lower bound on the average number of bits per symbol of any lossless code, which is why a DNA base needs at most 2 bits and why compressors of sequence files exploit skewed and context-dependent statistics ([[Data Compression]]).[^shannon][^mackay]
- **Gateway quantity.** [[Kullback-Leibler Divergence|Relative entropy]] and [[Mutual Information]] are built from it.

## Core (L2)

### Surprise and its average

The **surprisal** of an outcome of probability $p$ is $-\log_2 p$ bits: a fair coin flip gives 1 bit, a base drawn uniformly from four gives 2 bits, an event of probability $1/1024$ gives 10 bits. Entropy is the average surprisal. The logarithm makes surprisal additive for independent events, whose probabilities multiply. Shannon showed that requiring continuity in the $p_i$, growth with the number of equally likely outcomes, and consistency when a choice is split into successive choices forces the form $-K\sum p_i \log p_i$; the constant $K$ only fixes the unit.[^shannon]

> [!info] History
> Shannon's 1948 paper, written at Bell Labs to analyse communication systems, introduced entropy as the measure of the information produced by a source and used the bit, short for binary digit, as its unit.[^shannon]

### Range and shape

For a variable with $K$ possible values, $0 \le H \le \log_2 K$. $H = 0$ exactly when one outcome is certain; $H = \log_2 K$ exactly when all outcomes are equally likely (proof in Mathematical representation). A DNA position ranges from 0 to 2 bits, a protein position from 0 to $\log_2 20 = 4.32$ bits. For two outcomes, $H$ is the binary entropy function:

![[binary-entropy-function.svg]]

The curve is steep near 0 and 1: going from $p = 0$ to $p = 0.01$ adds 0.08 bit, while going from 0.4 to 0.5 adds only 0.03 bit. Entropy is very sensitive to rare outcomes appearing at all.

### Units

$H_{\text{nats}} = H_{\text{bits}} \ln 2$ (1 bit = 0.693 nat). Information theory and sequence logos use bits; the Shannon index of ecology is often computed with $\ln$ (as in [[Microbial Ecology]]). Values computed in different bases cannot be compared directly.

### Bio 1: information content of a motif position

If a binding site is drawn as aligned instances, each column $\ell$ has base frequencies $f(b, \ell)$ and entropy $H(\ell)$. Its **information content** against a uniform background is[^schneider]

$$R(\ell) = \log_2 4 - H(\ell) = 2 - H(\ell) \text{ bits.}$$

> [!tip] In plain words
> Not knowing the base at all is 2 bits of uncertainty: two yes-or-no questions pick one letter among four. Subtract the uncertainty that remains in the column. If only A and G occur, equally often, 1 bit remains, so the column carries 1 bit.

In a sequence logo the stack at position $\ell$ has height $R(\ell)$, and each letter's height is $f(b, \ell)\,R(\ell)$.[^schneider][^compeau] A fully conserved position carries 2 bits; a position where all four bases are equally used carries 0. Summed over positions, $R$ measures how specific the whole site is (worked example). When the genome itself is not uniform, the right quantity is the relative entropy against the background ([[Kullback-Leibler Divergence]]).

### Bio 2: low-complexity sequence

Computing $H$ of the base composition in a sliding window flags low-complexity stretches (code below): a poly-A window has 0 bits, a $(\mathrm{CA})_n$ repeat 1 bit, ordinary sequence close to 2 bits. Composition alone misses ordered repeats: $(\mathrm{ACGT})_n$ uses the four bases equally and reaches the maximum of 2 bits, although it is as repetitive as poly-A. Entropy of **k-mers** in the window exposes it. Real masking tools are described in [[Low-Complexity Region]].

### Bio 3: diversity of a community

With $p_i$ the relative abundance of taxon $i$, $H = -\sum p_i \log p_i$ combines richness and evenness. Its exponential, $2^{H}$ (or $e^{H}$ in nats), is the **effective number** of taxa: the number of equally abundant taxa that would give the same entropy. Richness, Simpson's index and Hill numbers are compared in [[Microbial Ecology]].

### Estimating entropy from counts

From $n$ observations with counts $n_x$, the **plug-in** estimate uses $\hat p(x) = n_x/n$. It is biased downward: $H$ is concave in $p$ and $E[\hat p] = p$, so by Jensen's inequality $E[H(\hat p)] \le H(p)$. Unseen outcomes contribute nothing, so small samples look more conserved (or less diverse) than they are. Logo programs therefore subtract a small-sample correction, which can make a logo of very few sequences flat.[^schneider] In microbiome data, the same bias makes the Shannon index depend on sequencing depth.

## Advanced (L3)

### Joint, conditional entropy and the chain rule

For two variables, $H(X, Y) = -\sum_{x,y} p(x, y)\log_2 p(x, y)$ and the **conditional entropy** $H(Y \mid X) = \sum_x p(x)\, H(Y \mid X = x)$ is the uncertainty left about $Y$ once $X$ is known. The **chain rule** $H(X, Y) = H(X) + H(Y \mid X)$ follows from $p(x, y) = p(x)p(y \mid x)$. Conditioning never increases entropy on average, $H(Y \mid X) \le H(Y)$, with equality iff $X$ and $Y$ are independent; the gap is the [[Mutual Information]].[^shannon][^mackay] In the 100-base toy sequence of the code below, the dinucleotide entropy is 3.494 bits and the entropy of the first base 1.861 bits, so the next base, given the current one, has $H = 1.633$ bits: the repeats make neighbouring bases predictable.

### Entropy of a sequence: k-mers and entropy rate

For a sequence source, let $H_k$ be the entropy of its k-mers. For independent bases $H_k = kH_1$. Dependence between neighbours makes $H_k < kH_1$, and the conditional entropy $h_k = H_k - H_{k-1}$ of a base given the $k-1$ previous ones decreases with $k$; its limit is the **entropy rate**, the true information per base. For a Markov chain of order $m$ ([[Markov Chain]]), $h_k$ is constant for $k > m$. This is the quantity a context-aware compressor approaches.

### Entropy and compression

Shannon's source coding theorem states that no lossless code has an average length below $H$ bits per symbol, and that coding long blocks gets arbitrarily close to $H$.[^shannon][^mackay] A symbol-by-symbol prefix code (Huffman) is within 1 bit of $H$. For an AT-rich composition (A, T 0.35; G, C 0.15), $H = 1.881$ bits while the naive code uses 2 bits per base (Exercise 6). DNA compressors gain far more by modelling context (the entropy rate) than composition ([[Data Compression]]).

### Same formula, other sciences

Up to the factor $k_B \ln 2$, the same functional form is the Gibbs entropy of statistical mechanics; the physical meaning and units differ ([[Boltzmann Entropy]], [[Thermodynamic Entropy]]).

## Mathematical representation

Let $X$ take values in a finite set $\mathcal{X}$, $|\mathcal{X}| = K$, with pmf $p$.

- **Definition**: $H(X) = -\sum_{x \in \mathcal{X}} p(x)\log_2 p(x)$; in nats replace $\log_2$ by $\ln$.
- **Non-negativity**: $-\log_2 p(x) \ge 0$ for $p(x) \le 1$, so $H \ge 0$, with equality iff some $p(x) = 1$.
- **Maximum**: with $u$ the uniform pmf, $\log_2 K - H(X) = \sum_x p(x)\log_2\frac{p(x)}{1/K} = D(p \,\|\, u) \ge 0$ by Gibbs' inequality ([[Kullback-Leibler Divergence]]), with equality iff $p = u$.
- **Additivity**: if $X$ and $Y$ are independent, $\log p(x, y) = \log p(x) + \log p(y)$, so $H(X, Y) = H(X) + H(Y)$.
- **Grouping**: $H(p_1, p_2, p_3) = H(p_1,\, p_2 + p_3) + (p_2 + p_3)\, H\!\left(\frac{p_2}{p_2 + p_3}, \frac{p_3}{p_2 + p_3}\right)$, Shannon's third requirement.[^shannon]
- **Concavity**: $H(\lambda p + (1-\lambda) q) \ge \lambda H(p) + (1 - \lambda) H(q)$; mixing distributions increases uncertainty.
- **Motif position** (DNA, uniform background): $R(\ell) = 2 - H(\ell)$; total site information $R = \sum_\ell R(\ell)$.
- **Effective number (perplexity)**: $2^{H}$, between 1 and $K$.

## Computational representation

Counts in, bits out. The plug-in estimate is a few lines of standard Python; `scipy.stats.entropy` gives the same result and normalizes counts itself.

```python
import math
from collections import Counter

def entropy(counts, base: float = 2.0) -> float:
    """Plug-in Shannon entropy of a list or Counter of counts (zero counts contribute 0)."""
    values = counts.values() if isinstance(counts, dict) else counts
    n = sum(values)
    return 0.0 - sum(c / n * math.log(c / n, base) for c in values if c > 0)   # 0.0 - avoids printing -0.0

print(round(entropy([1, 1, 1, 1]), 3), "bits: four equally likely bases")
print(round(entropy([97, 1, 1, 1]), 3), "bits: one base dominates")
print(round(entropy([1] * 20), 3), "bits: twenty equally likely amino acids")
print(round(entropy([1, 1, 1, 1], base=math.e), 3), "nats = 2 bits x ln 2")

def window_entropy(seq: str, w: int, k: int = 1, step: int = 1):
    """Yield (start, entropy in bits) of the k-mer composition of each window of length w."""
    for i in range(0, len(seq) - w + 1, step):
        win = seq[i:i + w]
        yield i, entropy(Counter(win[j:j + k] for j in range(w - k + 1)))

SEQ = "GATTCGACTGCATGCCTAGG" + "CA" * 10 + "A" * 20 + "ACGT" * 5 + "TGCGTAACGGATCTCAGTCA"   # invented
for i, h1 in window_entropy(SEQ, w=20, step=20):
    h2 = dict(window_entropy(SEQ, w=20, k=2, step=20))[i]
    print(f"{i:2d}-{i + 19:2d} {SEQ[i:i + 20]}  H1 = {h1:.2f}  H2 = {h2:.2f} bits")
```

Output:

```text
2.0 bits: four equally likely bases
0.242 bits: one base dominates
4.322 bits: twenty equally likely amino acids
1.386 nats = 2 bits x ln 2
 0-19 GATTCGACTGCATGCCTAGG  H1 = 1.99  H2 = 3.72 bits
20-39 CACACACACACACACACACA  H1 = 1.00  H2 = 1.00 bits
40-59 AAAAAAAAAAAAAAAAAAAA  H1 = 0.00  H2 = 0.00 bits
60-79 ACGTACGTACGTACGTACGT  H1 = 2.00  H2 = 1.99 bits
80-99 TGCGTAACGGATCTCAGTCA  H1 = 2.00  H2 = 3.68 bits
```

`H1` (bases) cannot tell the $(\mathrm{ACGT})_5$ window from random sequence; `H2` (dinucleotides, maximum 4 bits) can: the repeat uses only 4 of the 16 dinucleotides. The chain-rule numbers of the Advanced section come from the same sequence:

```python
pairs = Counter(SEQ[i:i + 2] for i in range(len(SEQ) - 1))
firsts = Counter(SEQ[i] for i in range(len(SEQ) - 1))
print(round(entropy(pairs), 3), round(entropy(firsts), 3), round(entropy(pairs) - entropy(firsts), 3))
# 3.494 1.861 1.633
```

## Worked example

> [!example] Information content of an invented binding site
> The ten aligned toy sites of [[Transcription Factor]] (`ATGACGTA`, `ATGACGTC`, ...). For each column, count bases, compute $H$ and $R = 2 - H$ (no pseudocounts):
>
> ```python
> SITES = ["ATGACGTA", "ATGACGTC", "GTGACGTA", "ATGACGCA", "ATGACTTA",   # invented binding sites
>          "CTGACGTA", "ATGACGTA", "ATTACGTA", "TTGACGTG", "ATGACGTA"]   # (as in Transcription Factor)
> total = 0.0
> for pos, column in enumerate(zip(*SITES), start=1):
>     counts = Counter(column)
>     h = entropy(counts)
>     total += 2 - h
>     print(pos, "".join(column), dict(sorted(counts.items())), f"H = {h:.3f}", f"R = {2 - h:.3f}")
> print("total information", round(total, 2), "bits; 2^total =", round(2 ** total))
> ```
>
> ```text
> 1 AAGAACAATA {'A': 7, 'C': 1, 'G': 1, 'T': 1} H = 1.357 R = 0.643
> 2 TTTTTTTTTT {'T': 10} H = 0.000 R = 2.000
> 3 GGGGGGGTGG {'G': 9, 'T': 1} H = 0.469 R = 1.531
> 4 AAAAAAAAAA {'A': 10} H = 0.000 R = 2.000
> 5 CCCCCCCCCC {'C': 10} H = 0.000 R = 2.000
> 6 GGGGTGGGGG {'G': 9, 'T': 1} H = 0.469 R = 1.531
> 7 TTTCTTTTTT {'C': 1, 'T': 9} H = 0.469 R = 1.531
> 8 ACAAAAAAGA {'A': 8, 'C': 1, 'G': 1} H = 0.922 R = 1.078
> total information 12.31 bits; 2^total = 5093
> ```
>
> 1. **Columns 2, 4, 5** are invariant: 2 bits each, the tallest stacks of the logo.
> 2. **Column 1** is the most variable (7 A of 10) and carries only 0.64 bit.
> 3. **The whole site** carries 12.3 of a possible 16 bits. In effective-number terms, the profile allows about $2^{16 - 12.31} \approx 13$ of the $4^8 = 65{,}536$ 8-mers, a fraction $2^{-12.31} \approx 1/5{,}000$.
> 4. **Caveats**: ten sites is a small sample, so these $R$ values are biased upward (the plug-in $H$ is biased downward); the logo in [[Transcription Factor]] uses pseudocounts, which lowers every $R$ slightly.

## Common misconceptions

> [!warning] "This sequence has an entropy of 2 bits"
> Entropy belongs to a distribution. Computing it from a sequence's base composition treats the bases as independent draws and ignores their order: $(\mathrm{ACGT})_n$ has maximal composition entropy and is nevertheless a trivial repeat. State the model (composition, k-mers, Markov chain).

> [!warning] "High information content means high entropy"
> In a logo, information content is $R = 2 - H$: a conserved position has **low** entropy and **high** information. Shannon presents $H$ itself as a measure of information, choice and uncertainty of a source;[^shannon] both uses are correct, so read which one a text means.

> [!warning] "Entropy from a handful of sequences is accurate"
> The plug-in estimate is biased downward. With 5 sequences of a truly random position, its average is 1.46 bits instead of 2 (Exercise 5): small alignments look conserved, and shallow microbiome samples look less diverse.

> [!warning] "A Shannon index of 1.4 is lower than one of 2.0"
> Only if both use the same logarithm base. 1.4 nats is 2.02 bits. Check the base before comparing values from different papers or tools.

## Exercises

> [!question] Exercise 1 (L2)
> Compute by hand the entropy and the information content $R = 2 - H$ of two motif columns with counts (A, C, G, T) = (5, 0, 5, 0) and (4, 2, 1, 1).

> [!success]- Solution
> (5, 0, 5, 0): two equally likely bases, $H = 1$ bit, $R = 1$ bit.
> (4, 2, 1, 1): $p = (1/2, 1/4, 1/8, 1/8)$, $H = \frac12 \cdot 1 + \frac14 \cdot 2 + 2 \cdot \frac18 \cdot 3 = 1.75$ bits, $R = 0.25$ bit. Dyadic probabilities make the logarithms integers: each surprisal is the number of yes/no questions needed in an optimal guessing scheme.

> [!question] Exercise 2 (L2)
> What is the maximum entropy of a protein alignment column (20 amino acids, gaps ignored)? A column is entirely tryptophan: what are its entropy and information content? Why does the y-axis of a protein logo go up to about 4.3 bits?

> [!success]- Solution
> $\log_2 20 = 4.32$ bits. An invariant Trp column has $H = 0$ and $R = 4.32 - 0 = 4.32$ bits. The stack height of a protein logo is $\log_2 20 - H$, so its maximum is 4.32 bits, against 2 bits for DNA.

> [!question] Exercise 3 (L2, Python)
> The invented sequence `"TTGACCGTAGCATGACTCAG" + "CAG" * 8 + "GATCCATGGTACTGAAGCTT"` contains a triplet repeat. Using `window_entropy`, scan it with windows of 24 bases, step 10, for $k = 1$ and $k = 3$. Which statistic locates the repeat best, and what is the largest possible value of $H_3$ in a 24-base window?

> [!success]- Solution
> ```python
> SEQ3 = "TTGACCGTAGCATGACTCAG" + "CAG" * 8 + "GATCCATGGTACTGAAGCTT"   # invented
> for i, h1 in window_entropy(SEQ3, w=24, step=10):
>     h3 = dict(window_entropy(SEQ3, w=24, k=3, step=10))[i]
>     print(f"{i:2d} {SEQ3[i:i + 24]}  H1 = {h1:.2f}  H3 = {h3:.2f}")
> ```
>
> ```text
>  0 TTGACCGTAGCATGACTCAGCAGC  H1 = 1.99  H3 = 3.88
> 10 CATGACTCAGCAGCAGCAGCAGCA  H1 = 1.86  H3 = 2.88
> 20 CAGCAGCAGCAGCAGCAGCAGCAG  H1 = 1.58  H3 = 1.58
> 30 AGCAGCAGCAGCAGGATCCATGGT  H1 = 1.92  H3 = 3.37
> 40 GCAGGATCCATGGTACTGAAGCTT  H1 = 1.99  H3 = 4.46
> ```
>
> The pure repeat window uses three bases (C, A, G) and three trinucleotides (CAG, AGC, GCA) equally: $H_1 = H_3 = \log_2 3 = 1.58$. $H_3$ separates it far more (1.58 against up to 4.46) than $H_1$ (1.58 against 1.99). A 24-base window holds only 22 trinucleotides, so $H_3 \le \log_2 22 = 4.46$ bits, reached when all 22 are distinct, far below the theoretical $\log_2 64 = 6$: short windows cap k-mer entropy.

> [!question] Exercise 4 (L3)
> Prove the chain rule $H(X, Y) = H(X) + H(Y \mid X)$, and deduce that $H(X, Y) = H(X) + H(Y)$ when $X$ and $Y$ are independent.

> [!success]- Solution
> $H(X, Y) = -\sum_{x,y} p(x,y)\log p(x,y) = -\sum_{x,y} p(x,y)\big[\log p(x) + \log p(y \mid x)\big]$. The first part sums over $y$ to $-\sum_x p(x)\log p(x) = H(X)$. The second is $-\sum_x p(x)\sum_y p(y \mid x)\log p(y \mid x) = \sum_x p(x) H(Y \mid X = x) = H(Y \mid X)$. Under independence $p(y \mid x) = p(y)$, so $H(Y \mid X) = H(Y)$.

> [!question] Exercise 5 (L3, Python)
> Simulate the plug-in estimate of the entropy of a truly uniform DNA position (true $H = 2$ bits) from $n = 5, 10, 20, 100$ sequences, 5,000 replicates each. Explain the bias, and what it implies when comparing the Shannon index of two microbiome samples sequenced at different depths.

> [!success]- Solution
> ```python
> import random
> random.seed(11)
> for n in (5, 10, 20, 100):
>     est = [entropy(Counter(random.choice("ACGT") for _ in range(n))) for _ in range(5000)]
>     print(n, round(sum(est) / len(est), 3))
> # 5 1.457
> # 10 1.756
> # 20 1.886
> # 100 1.978
> ```
>
> The estimate is always too low, and the bias shrinks roughly like $1/n$. Reason: $H$ is concave and $E[\hat p] = p$, so $E[H(\hat p)] \le H(p)$ (Jensen); random fluctuations always make $\hat p$ less even than $p$, and outcomes never observed contribute 0. A shallowly sequenced sample misses rare taxa and is biased toward lower Shannon diversity: compare samples at a common depth (subsampling) or with a bias-aware estimator.

> [!question] Exercise 6 (L3)
> An AT-rich genome has base frequencies A = T = 0.35, G = C = 0.15, bases independent. Compute its entropy per base, build a Huffman code (merge the two least probable symbols repeatedly) and compute its average length. Compare with the 2 bits of the naive code.

> [!success]- Solution
> $H = -2(0.35\log_2 0.35) - 2(0.15\log_2 0.15) = 1.060 + 0.821 = 1.881$ bits. Huffman: merge G and C (0.30), then this node with T (0.65), then with A. Code lengths A = 1, T = 2, G = 3, C = 3, for example A = `0`, T = `10`, G = `110`, C = `111`. Average length $0.35 \cdot 1 + 0.35 \cdot 2 + 0.15 \cdot 3 + 0.15 \cdot 3 = 1.95$ bits. As the source coding theorem requires, $1.881 \le 1.95 < 2$: composition alone saves only 2.5 %, which is why practical DNA compressors model context instead.

## Mastery checklist

- [ ] 1 Recognized: I can write $H = -\sum p \log_2 p$, give its unit, and say that 2 bits is the maximum for a DNA base.
- [ ] 2 Understood: I can explain surprisal, why entropy is maximal for a uniform distribution, the information content $2 - H$ of a motif position, and the downward bias of the plug-in estimate.
- [ ] 3 Practiced: I can compute column entropies, information content and windowed k-mer entropies in Python, in bits or nats.
- [ ] 4 Applied: I can compute the information content of a real motif (for example from JASPAR sites) or the Shannon index of real microbiome samples, with attention to sample size and logarithm base.
- [ ] 5 Explained: I can teach the chain rule, entropy rate and the source coding bound, and the difference between composition entropy and sequence complexity.

## References

[^shannon]: [[Shannon 1948 - A Mathematical Theory of Communication]], *Bell System Technical Journal* 27:379-423 and 623-656 (entropy of a discrete source, its properties and the requirements that fix its form, the bit, joint and conditional entropy, the coding bound).
[^mackay]: [[Information Theory, Inference, and Learning Algorithms (MacKay)]], part on probability and entropy (entropy, joint and conditional entropy) and part on data compression (source coding, symbol codes).
[^schneider]: [[Schneider 1990 - Sequence Logos - A New Way to Display Consensus Sequences]], *Nucleic Acids Research* 18(20):6097-6100 (information content per position in bits, letter heights from base frequencies, small-sample correction).
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "Which DNA Patterns Play the Role of Molecular Clocks?" (motif finding: profile matrices, entropy of a motif, motif logos).
