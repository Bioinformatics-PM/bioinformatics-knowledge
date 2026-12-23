---
aliases:
  - De Novo Motif Discovery
  - Motif Discovery
  - Motif Finding Problem
  - Recherche de motifs
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - domain/computer-science
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Sequence Motif]]"
  - "[[Position Weight Matrix]]"
  - "[[Hamming Distance]]"
  - "[[Greedy Algorithm]]"
  - "[[Randomized Algorithm]]"
  - "[[Multinomial Distribution]]"
related:
  - "[[Sequence Logo]]"
  - "[[Transcription Factor]]"
  - "[[Gibbs Sampling]]"
  - "[[Expectation-Maximization Algorithm]]"
  - "[[Markov Chain Monte Carlo]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Low-Complexity Region]]"
  - "[[ChIP-Seq]]"
  - "[[Multiple Sequence Alignment]]"
projects: []
sources:
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Das 2007 - A Survey of DNA Motif Finding Algorithms]]"
  - "[[Lawrence 1993 - Detecting Subtle Sequence Signals - A Gibbs Sampling Strategy for Multiple Alignment]]"
  - "[[Bailey 1994 - Fitting a Mixture Model by Expectation Maximization to Discover Motifs in Biopolymers]]"
  - "[[MIT 6.047 - Computational Biology]]"
  - "[[Johnson 2007 - Genome-Wide Mapping of in Vivo Protein-DNA Interactions]]"
  - "[[Lambert 2018 - The Human Transcription Factors]]"
---

# Motif Finding

> [!abstract]
> Motif finding discovers, without knowing it in advance, a short pattern hidden with variations in many sequences; because trying every combination of candidate sites is impossible, practical methods iterate between a profile and the sites it explains, greedily, randomly, by Gibbs sampling or by expectation maximization.

## Definition

**De novo motif finding** (motif discovery) takes a set of sequences believed to share a functional signal, such as the promoters of co-regulated genes or orthologous regions of related species, and searches for a pattern that is statistically over-represented in them, without prior knowledge of the pattern.[^das] It is the inverse of motif scanning: scanning looks for a known [[Position Weight Matrix]]; discovery estimates the matrix and its sites at the same time.

Two standard formulations:[^compeau][^bailey]

- **Combinatorial**: choose one $k$-mer in each of the $t$ sequences so that the chosen $k$-mers (the motif matrix) are as similar as possible, measured by $\mathrm{Score}(\text{Motifs})$, the number of letters that differ from the column-wise consensus.
- **Probabilistic**: model each sequence as background plus motif occurrences drawn from a profile, and fit the profile and the positions by maximum likelihood.

## Why it matters

- **Regulatory grammar.** Binding sites of [[Transcription Factor|transcription factors]] are found by discovering motifs shared by co-regulated promoters or conserved across species (phylogenetic footprinting).[^das][^mit6047]
- **Peaks to motifs.** A ChIP-seq experiment located NRSF binding at 1,946 places in the human genome, a resolution good enough to recover its motif inside the peaks ([[ChIP-Seq]]).[^johnson]
- **Catalogues.** Of more than 1,600 likely human transcription factors, motifs are known for about two-thirds; discovery fills the gap and matches new motifs to known factors.[^lambert]
- **Algorithms.** Motif finding is the textbook playground for greedy, randomized and sampling algorithms, and for EM on sequence data ([[Randomized Algorithm]], [[Gibbs Sampling]], [[Expectation-Maximization Algorithm]]).[^compeau][^mit6047]

## Core (L2)

### Why brute force fails

With $t$ sequences of length $L$ and motif width $k$, there are $(L - k + 1)^t$ ways to pick one site per sequence: $93^{10} \approx 4.8 \times 10^{19}$ for 10 sequences of 100 bp and $k = 8$. A smarter exhaustive search tests every possible consensus pattern instead (a **median string**, the pattern minimizing the summed [[Hamming Distance]] to its best match in each sequence):[^compeau] $4^k$ patterns, each compared with every window, $O(4^k\, t\, L\, k)$, feasible for $k = 8$ ($65{,}536$ patterns) but not for the 15-20 bp motifs of many factors. Real motifs are also **subtle**: each instance differs from the consensus at a few positions, so no single word occurs exactly in all sequences.

### Profiles and profile-most probable $k$-mers

Given a set of candidate sites, build their profile $p_{i,b}$ with pseudocounts ([[Position Weight Matrix]]). The probability of a $k$-mer $x$ under the profile is $\prod_i p_{i, x_i}$, and the **profile-most probable $k$-mer** of a sequence is the window maximizing it.[^compeau] All the methods below alternate between these two moves: sites → profile, profile → sites.

### Four strategies

1. **Greedy** (GreedyMotifSearch). For each $k$-mer of the first sequence, add the profile-most probable $k$-mer of the second sequence, rebuild the profile, move to the third, and so on; keep the best motif matrix. Without pseudocounts one unseen base sets a probability to 0 and the search stalls, so pseudocounts are essential.[^compeau]
2. **Randomized** (RandomizedMotifSearch). Pick a random $k$-mer in every sequence, then iterate: profile of the current sites, replace **every** site by the profile-most probable $k$-mer, until the score stops improving. Repeat from many random starts and keep the best.[^compeau]
3. **Gibbs sampling**. Change one sequence at a time: remove sequence $j$, build the profile from the others, and **sample** a new site in sequence $j$ with probability proportional to the profile probability of each window, rather than taking the best one.[^lawrence][^compeau] Sampling lets the search accept worse moves and leave poor local optima.
4. **Expectation maximization (MEME)**. Replace the hard choice of a site by a probability for every window (E-step), re-estimate the profile from these weighted windows (M-step), and repeat. MEME fits a two-component mixture (motif and background), then probabilistically erases the occurrences found and repeats to discover further motifs.[^bailey]

```mermaid
flowchart TB
    S["current sites<br/>(one window per sequence)"] -->|"count + pseudocounts"| P["profile p"]
    P -->|"greedy / randomized:<br/>best window"| S
    P -->|"Gibbs: sample a window<br/>in one left-out sequence"| S
    P -->|"EM: probability of<br/>every window"| W["weighted windows"]
    W -->|"expected counts"| P
```

| Method | Per iteration | Deterministic | Typical failure |
|---|---|---|---|
| Greedy | adds one sequence's best window | yes | early wrong choice fixed forever |
| Randomized | replaces all sites by best windows | per start | local optimum, phase shift |
| Gibbs | resamples one site | no | slow mixing; needs restarts |
| EM (MEME) | soft-assigns all windows | per start | local maximum of the likelihood |

## Advanced (L3)

- **Gibbs as Markov chain Monte Carlo.** Each step draws a site from its conditional distribution given all other sites, the defining move of a Gibbs sampler; the chain visits motif matrices roughly in proportion to how well they fit, so good motifs are visited often and the best one seen is kept ([[Gibbs Sampling]], [[Markov Chain Monte Carlo]]).[^lawrence] A single chain can still stay trapped: restarts are part of the method (Exercise 5).
- **EM climbs the likelihood.** Each EM iteration does not decrease the likelihood, so it converges to a local maximum that depends on the starting profile ([[Expectation-Maximization Algorithm]]). The remedy is to start from many profiles, for example one built from each substring of the data, and keep the best fit; our toy EM starts from every $k$-mer of the first sequence.
- **Occurrence models.** Assuming exactly one site per sequence is convenient but false for real promoter sets; MEME's two-component mixture allows zero or more non-overlapping occurrences per sequence.[^bailey]
- **Phase shifts and width.** A motif found shifted by one or two positions often scores almost as well as the true one, because it keeps most informative columns (the worked example shows one). The width $k$ is a parameter: too short loses information, too long adds noise columns; methods scan several widths and compare them with a significance measure.
- **Over-represented is relative.** A pattern is "over-represented" only against a background model: base composition, repeats and [[Low-Complexity Region|low-complexity regions]] create strong but meaningless motifs, so sequences are masked and backgrounds matched to the genome before discovery ([[GC Content]], [[K-mer]]).

## Frontier (M1)

Genome-wide binding assays changed the input: instead of a dozen promoters, hundreds to thousands of peak sequences in which the factor was observed to bind ([[ChIP-Seq]]).[^johnson] Discovery then becomes a question of statistics at scale (motif enrichment against matched background regions) and of interpretation: the discovered motif must be compared with catalogues, which still lack motifs for about a third of human factors, and similar motifs are shared by related factors.[^lambert] EM and Gibbs sampling for motifs are still part of graduate computational biology courses, as the foundations on which these tools are built.[^mit6047]

## Mathematical representation

Let $s_1, \dots, s_t$ be the sequences, $a = (a_1, \dots, a_t)$ the chosen start positions and $x^{(j)} = s_j[a_j .. a_j + k - 1]$ the chosen sites.

**Combinatorial score.** With $c_{i,b}(a)$ the count of base $b$ in column $i$ of the motif matrix,
$$\mathrm{Score}(a) = \sum_{i=1}^{k} \Big( t - \max_b c_{i,b}(a) \Big), \qquad \text{consensus}_i = \arg\max_b c_{i,b}(a).$$

> [!tip] In plain words
> In each column, find the most common base: it goes into the consensus, and every other letter counts as one mismatch. Add up over the $k$ columns. With 10 sequences, a column of 7 A, 2 G and 1 T adds 3.

**Profile.** $p_{i,b} = (c_{i,b} + \beta)/(t + 4\beta)$ with pseudocount $\beta$, and $\Pr(x \mid p) = \prod_{i=1}^{k} p_{i, x_i}$.

**Gibbs step.** Choose $j$ uniformly; build $p^{(-j)}$ from the sites of all sequences except $j$; draw
$$P(a_j = m) = \frac{\Pr\big(s_j[m .. m+k-1] \mid p^{(-j)}\big)}{\sum_{m'} \Pr\big(s_j[m' .. m'+k-1] \mid p^{(-j)}\big)}.$$

> [!tip] In plain words
> Score every possible start in the sequence by its resemblance to the motif built from the other sequences, then draw one at random in proportion to these scores. Good places are chosen often but not always, which helps the search out of dead ends.

(With a non-uniform background $q$, the probabilities are divided by $\prod_i q_{x_i}$, a likelihood ratio.)

**EM, one occurrence per sequence.** With a uniform background, the E-step computes the posterior of each start,
$$Z_{j,m} = \frac{\Pr(s_j[m .. m+k-1] \mid p) / 4^{-k}}{\sum_{m'} \Pr(s_j[m' .. m'+k-1] \mid p) / 4^{-k}},$$
and the M-step sets $p_{i,b} \propto \beta + \sum_{j,m} Z_{j,m}\, \mathbb{1}[s_j[m + i - 1] = b]$. The log-likelihood ratio against pure background, $\sum_j \log \big( \frac{1}{L - k + 1} \sum_m \Pr(s_j[m..] \mid p) / 4^{-k} \big)$, does not decrease from one iteration to the next.

> [!tip] In plain words
> For each possible start, measure how much better the motif explains these $k$ letters than chance does, then divide by the total over all starts to get shares. With values 6, 3 and 1, the shares are 60 %, 30 % and 10 %.

## Computational representation

Invented data: ten random sequences of 100 bp, each with one site drawn from the profile of the toy motif of [[Transcription Factor]] (consensus `ATGACGTA`). The four strategies run on the same data; a method succeeds if it recovers the planted positions.

```python
import math
import random

BASES = "ACGT"
PROFILE = [  # base probabilities of the toy motif (sites of the Transcription Factor note, pseudocount 0.5)
    {"A": .625, "C": .125, "G": .125, "T": .125}, {"A": .042, "C": .042, "G": .042, "T": .875},
    {"A": .042, "C": .042, "G": .792, "T": .125}, {"A": .875, "C": .042, "G": .042, "T": .042},
    {"A": .042, "C": .875, "G": .042, "T": .042}, {"A": .042, "C": .042, "G": .792, "T": .125},
    {"A": .042, "C": .125, "G": .042, "T": .792}, {"A": .708, "C": .125, "G": .125, "T": .042}]
K = len(PROFILE)


def make_data(t: int, length: int, seed: int):
    """Invented data: t uniform random sequences, each with one site drawn from PROFILE."""
    rng = random.Random(seed)
    seqs, starts = [], []
    for _ in range(t):
        s = [rng.choice(BASES) for _ in range(length)]
        start = rng.randrange(length - K + 1)
        for i, column in enumerate(PROFILE):
            s[start + i] = rng.choices(BASES, weights=[column[b] for b in BASES])[0]
        seqs.append("".join(s))
        starts.append(start)
    return seqs, starts


def profile_of(motifs: list[str], pseudocount: float = 1.0):
    n = len(motifs)
    return [{b: (col.count(b) + pseudocount) / (n + 4 * pseudocount) for b in BASES} for col in zip(*motifs)]


def prob(word: str, profile) -> float:
    return math.prod(column[b] for column, b in zip(profile, word))


def most_probable(seq: str, profile) -> int:
    return max(range(len(seq) - K + 1), key=lambda i: prob(seq[i:i + K], profile))


def score(motifs: list[str]) -> int:
    """Compeau's Score: mismatches to the column-wise consensus (lower is better)."""
    return sum(len(col) - max(col.count(b) for b in BASES) for col in zip(*motifs))


def consensus(motifs: list[str]) -> str:
    return "".join(max(BASES, key=col.count) for col in zip(*motifs))


def greedy(seqs: list[str]) -> list[int]:
    best = None
    for i in range(len(seqs[0]) - K + 1):               # every k-mer of the first sequence
        starts = [i]
        for seq in seqs[1:]:
            profile = profile_of([s[p:p + K] for s, p in zip(seqs, starts)])
            starts.append(most_probable(seq, profile))
        if best is None or score(words(seqs, starts)) < score(words(seqs, best)):
            best = starts
    return best


def words(seqs, starts):
    return [s[p:p + K] for s, p in zip(seqs, starts)]


def randomized(seqs: list[str], rng: random.Random, restarts: int = 200) -> list[int]:
    best = None
    for _ in range(restarts):
        starts = [rng.randrange(len(s) - K + 1) for s in seqs]
        while True:
            profile = profile_of(words(seqs, starts))
            new = [most_probable(s, profile) for s in seqs]
            if score(words(seqs, new)) >= score(words(seqs, starts)):
                break
            starts = new
        if best is None or score(words(seqs, starts)) < score(words(seqs, best)):
            best = starts
    return best


def gibbs(seqs: list[str], rng: random.Random, runs: int = 20, steps: int = 400) -> list[int]:
    best = None
    for _ in range(runs):
        starts = [rng.randrange(len(s) - K + 1) for s in seqs]
        for _ in range(steps):
            j = rng.randrange(len(seqs))                 # leave one sequence out
            profile = profile_of([w for i, w in enumerate(words(seqs, starts)) if i != j])
            weights = [prob(seqs[j][p:p + K], profile) for p in range(len(seqs[j]) - K + 1)]
            starts[j] = rng.choices(range(len(weights)), weights=weights)[0]   # sample, not argmax
            if best is None or score(words(seqs, starts)) < score(words(seqs, best)):
                best = list(starts)
    return best


def em_oops(seqs: list[str], iterations: int = 30):
    """EM for the one-occurrence-per-sequence model, started from every k-mer of seqs[0]."""
    best = None
    for i in range(len(seqs[0]) - K + 1):
        profile = profile_of([seqs[0][i:i + K]], pseudocount=0.25)
        for _ in range(iterations):
            posts, loglik = [], 0.0
            for s in seqs:                               # E-step: P(site starts at p | s)
                lr = [prob(s[p:p + K], profile) / 0.25 ** K for p in range(len(s) - K + 1)]
                z = sum(lr)
                posts.append([x / z for x in lr])
                loglik += math.log(z / len(lr))
            counts = [{b: 0.25 for b in BASES} for _ in range(K)]
            for s, post in zip(seqs, posts):             # M-step: expected counts
                for p, w in enumerate(post):
                    for c, b in zip(counts, s[p:p + K]):
                        c[b] += w
            profile = [{b: c[b] / sum(c.values()) for b in BASES} for c in counts]
        if best is None or loglik > best[0]:
            best = (loglik, [max(range(len(post)), key=post.__getitem__) for post in posts])
    return best[1]


seqs, truth = make_data(t=10, length=100, seed=4)
rng = random.Random(0)
print("planted:   ", consensus(words(seqs, truth)), "score", score(words(seqs, truth)))
for name, starts in (("greedy", greedy(seqs)), ("randomized", randomized(seqs, rng)),
                     ("gibbs", gibbs(seqs, rng)), ("em (oops)", em_oops(seqs))):
    found = sum(p == q for p, q in zip(starts, truth))
    print(f"{name:<11}", consensus(words(seqs, starts)), "score", score(words(seqs, starts)),
          f"planted sites recovered {found}/10")
```

Output:

```text
planted:    ATGACGTA score 17
greedy      GAATGACG score 19 planted sites recovered 0/10
randomized  TGACGTAA score 15 planted sites recovered 0/10
gibbs       ATGACGTA score 15 planted sites recovered 8/10
em (oops)   ATGACGTA score 16 planted sites recovered 7/10
```

The functions are the textbook procedures in minimal form;[^compeau] real tools add both strands, background models, several widths and significance estimates.

## Worked example

> [!example] Reading the four results (invented data)
> 1. **Planted truth.** The ten planted sites, drawn from the profile, differ from `ATGACGTA` at 17 letters in total (score 17); two of them, `TTAACGTA` and `TAGAGTGA`, are weak.
> 2. **Greedy** returns `GAATGACG` (score 19), the motif cut on the wrong side, and no planted position. Its first choices, made from one or two sequences, were never revisited.
> 3. **Randomized** returns `TGACGTAA`, the motif **shifted by one position**: in 7 of the 10 sequences its window starts one base after the planted site. Its score, 15, is **better** than the truth's 17, because the extra column happened to agree in this random data. Score optimality does not imply biological truth.
> 4. **Gibbs** recovers the consensus and 8 of 10 planted sites (score 15): in the two others it chose windows that match the profile better than the weak planted sites do.
> 5. **EM** recovers the consensus and 7 of 10 sites. Its likelihood is a different objective from the score, so its best solution has score 16.
> 6. **Lesson.** Different strategies, same data, four answers. Report the motif with its sites, compare runs, and check shifts and weak sites before trusting any one output.

## Common misconceptions

> [!warning] "The best-scoring motif is the true motif"
> The score rewards agreement, including chance agreement of flanking bases: the shifted motif beat the planted one (15 against 17). With short sequences and few sites, random patterns can outscore real ones; significance against a background is needed.[^das]

> [!warning] "One run of a stochastic method is enough"
> A single Gibbs chain on the example recovered the motif in 1 run out of 10 (Exercise 5). Randomized methods are designed to be restarted; a result is credible when independent runs converge on it.

> [!warning] "EM finds the maximum-likelihood motif"
> It finds a local maximum near its starting point. Trying many starting points helps but gives no guarantee ([[Expectation-Maximization Algorithm]]).

> [!warning] "Any over-represented pattern is a binding site"
> Repeats, low-complexity sequence, composition bias and the way the sequence set was chosen all create over-represented words. Mask, use a matched background, and validate with independent data.

## Exercises

> [!question] Exercise 1 (L2)
> Four chosen sites are `ATGACG`, `ATGACT`, `CTGACG`, `ATTACG`. Give the consensus and $\mathrm{Score}(\text{Motifs})$.

> [!success]- Solution
> Columns: A 3 / C 1 → 1 mismatch; T 4 → 0; G 3 / T 1 → 1; A 4 → 0; C 4 → 0; G 3 / T 1 → 1. Consensus `ATGACG`, score 3.

> [!question] Exercise 2 (L2)
> A 3-column profile is: position 1 (A .5, C .2, G .2, T .1), position 2 (A .1, C .1, G .7, T .1), position 3 (A .2, C .5, G .1, T .2). In `AGCTGGGC`, find the profile-most probable 3-mer, then the probability that a Gibbs step samples it.

> [!success]- Solution
> Window probabilities: AGC $0.5 \times 0.7 \times 0.5 = 0.175$, GCT 0.004, CTG 0.002, TGG 0.007, GGG 0.014, GGC 0.07; total 0.272. Greedy and randomized search take AGC (start 0). A Gibbs step samples AGC with probability $0.175 / 0.272 = 0.643$, GGC with 0.257, and the others with the remaining 0.10.

> [!question] Exercise 3 (L2)
> For 10 sequences of 100 bp and $k = 8$, compare the number of site combinations with the work of a median-string search ($4^k$ patterns $\times$ $t$ sequences $\times$ $(L - k + 1)$ windows $\times$ $k$ comparisons). Redo the median-string count for $k = 15$.

> [!success]- Solution
> Combinations: $93^{10} = 4.8 \times 10^{19}$. Median string, $k = 8$: $65{,}536 \times 10 \times 93 \times 8 = 4.9 \times 10^8$ letter comparisons, seconds in C, minutes in Python. $k = 15$: $4^{15} \times 10 \times 86 \times 15 = 1.4 \times 10^{13}$, out of reach for a script. Exhaustive pattern search is exact but limited to short motifs; longer ones need the iterative methods.

> [!question] Exercise 4 (L3)
> Explain why the Gibbs sampler samples a window instead of taking the profile-most probable one, and why it changes one sequence at a time while randomized search changes all of them.

> [!success]- Solution
> Taking the best window is a deterministic hill climb: from a poor profile it converges to the nearest local optimum and stops. Sampling occasionally accepts a worse window, which lets the search leave that optimum, and the profile built from the other $t - 1$ sites makes each draw a draw from the conditional distribution of one site given the others, the Gibbs move.[^lawrence] Changing one site at a time keeps $t - 1$ sites fixed, so a good partial motif is not destroyed by a single bad profile, whereas replacing all sites at once can jump between unrelated solutions.[^compeau]

> [!question] Exercise 5 (L3, Python)
> With the functions above, run ten independent single-chain Gibbs samplers (`runs=1`, seeds 0 to 9) on the same data and count the planted sites each recovers. How many restarts would give a 95 % chance of at least one success if each chain succeeded independently with the observed frequency?

> [!success]- Solution
> ```python
> results = []
> for seed in range(10):
>     chain = gibbs(seqs, random.Random(seed), runs=1, steps=400)
>     results.append(sum(p == q for p, q in zip(chain, truth)))
> print(results)
> # [0, 0, 0, 0, 0, 0, 0, 0, 8, 0]
> ```
> One chain in ten finds the motif. With success probability $0.1$ per chain, $1 - 0.9^r \ge 0.95$ needs $r \ge \ln 0.05 / \ln 0.9 = 28.4$, so 29 restarts. The default of the function (20 runs) succeeds with probability $1 - 0.9^{20} = 0.88$: it worked here, but not by a wide margin.

> [!question] Exercise 6 (M1)
> For the one-occurrence-per-sequence model with a uniform background, derive the E-step posterior $Z_{j,m}$ and the M-step update of the profile. Then explain how MEME's probabilistic erasing lets the same machinery find a second motif.

> [!success]- Solution
> Let the hidden variable $A_j$ be the start of the site in $s_j$, uniform a priori over the $L - k + 1$ positions. Given $A_j = m$, the window has probability $\Pr(w_m \mid p)$ and all other letters $1/4$, so $P(s_j \mid A_j = m) \propto \Pr(w_m \mid p)/4^{-k}$. Bayes' theorem gives $Z_{j,m} = P(A_j = m \mid s_j, p)$, the normalized ratio of the Mathematical representation. The expected complete-data log-likelihood is $\sum_{j,m} Z_{j,m} \sum_i \log p_{i, s_j[m+i-1]} + \text{const}$, maximized under $\sum_b p_{i,b} = 1$ by expected counts, $p_{i,b} \propto \sum_{j,m} Z_{j,m}\, \mathbb{1}[s_j[m+i-1] = b]$ (plus a pseudocount for a MAP estimate). After convergence, MEME down-weights each position by the probability that it belongs to an occurrence of the motif found, so the next fit is pulled toward patterns not yet explained, and the process repeats.[^bailey]

## Mastery checklist

- [ ] 1 Recognized: I can state the motif finding problem, its combinatorial and probabilistic forms, and name the four strategies.
- [ ] 2 Understood: I can explain profile-most probable $k$-mers, why pseudocounts are needed, and how greedy, randomized, Gibbs and EM searches differ.
- [ ] 3 Practiced: I implemented the four strategies, ran them with restarts on planted data and diagnosed shifts and missed sites.
- [ ] 4 Applied: I ran a standard discovery tool on real promoters or ChIP-seq peaks with a matched background and compared the result with a known motif catalogue.
- [ ] 5 Explained: I can teach Gibbs sampling as MCMC, EM as likelihood ascent, and why the best-scoring pattern need not be the biological signal.

## References

[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "Which DNA Patterns Play the Role of Molecular Clocks?" (motif finding problem and Score, median string, profile-most probable k-mers, greedy motif search with pseudocounts, randomized motif search, Gibbs sampler).
[^das]: [[Das 2007 - A Survey of DNA Motif Finding Algorithms]], *BMC Bioinformatics* 8(Suppl 7):S21.
[^lawrence]: [[Lawrence 1993 - Detecting Subtle Sequence Signals - A Gibbs Sampling Strategy for Multiple Alignment]], *Science* 262(5131):208-214.
[^bailey]: [[Bailey 1994 - Fitting a Mixture Model by Expectation Maximization to Discover Motifs in Biopolymers]], *Proc Int Conf Intell Syst Mol Biol* 2:28-36.
[^mit6047]: [[MIT 6.047 - Computational Biology]], networks part (EM and Gibbs sampling, motifs, regulatory genomics).
[^johnson]: [[Johnson 2007 - Genome-Wide Mapping of in Vivo Protein-DNA Interactions]], *Science* 316:1497-1502.
[^lambert]: [[Lambert 2018 - The Human Transcription Factors]], *Cell* 172:650-665.
