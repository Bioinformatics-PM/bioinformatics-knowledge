---
aliases:
  - K-mer Histogram
  - K-mer Frequency Spectrum
  - K-mer Profile
  - GenomeScope Analysis
  - Spectre des k-mers
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[K-mer]]"
  - "[[Poisson Distribution]]"
  - "[[Lander-Waterman Model]]"
  - "[[Reverse Complement]]"
  - "[[Hash Table]]"
related:
  - "[[Genome Assembly]]"
  - "[[De Bruijn Graph]]"
  - "[[Sequencing Coverage]]"
  - "[[Negative Binomial Distribution]]"
  - "[[Mixture Model]]"
  - "[[Least Squares]]"
  - "[[Heterozygosity]]"
  - "[[Genome Size]]"
  - "[[Ploidy]]"
  - "[[Sequencing Error]]"
  - "[[Read Mapping]]"
  - "[[Genome]]"
projects: []
sources:
  - "[[Vurture 2017 - GenomeScope - Fast Reference-Free Genome Profiling from Short Reads]]"
  - "[[Zerbino 2008 - Velvet - Algorithms for De Novo Short Read Assembly Using De Bruijn Graphs]]"
  - "[[Lander 1988 - Genomic Mapping by Fingerprinting Random Clones]]"
---

# K-mer Spectrum

> [!abstract]
> The k-mer spectrum counts how many distinct k-mers of a read set occur once, twice, three times and so on; its peaks reveal, before any assembly or reference, the genome's size, its heterozygosity and the sequencing error rate.

## Definition

Count every k-mer of a set of reads, merging each k-mer with its [[Reverse Complement]] (the **canonical** k-mer). The **k-mer spectrum** (or histogram) is the function

$$h(m) = \#\{\text{distinct k-mers seen exactly } m \text{ times}\}, \qquad m = 1, 2, \dots$$

> [!tip] In plain words
> First count how many times each k-mer appears, then count how many k-mers share each count. If AAC and ACC are seen 3 times each and CTA once, then $h(3) = 2$ and $h(1) = 1$.

For shotgun reads ([[Shotgun Sequencing]]) it has a peak of sequencing errors at $m = 1$ and, for a diploid genome, peaks of genomic k-mers near the k-mer coverage of one haplotype and of both. Fitting a model to these peaks estimates genome size, heterozygosity and error rate from unprocessed reads, as GenomeScope does.[^vurture]

## Why it matters

- **Before assembly.** Genome size and heterozygosity decide how much sequencing to buy and which assembler settings to use, and for a new species no reference exists to tell you ([[Genome Assembly]]).
- **Quality control.** An unexpected spectrum flags contamination, a wrong ploidy assumption or unusually many errors before any compute is spent.
- **Error filtering.** The valley after the error peak gives the count cutoff below which k-mers are treated as errors, as in de Bruijn assemblers' coverage cutoffs ([[De Bruijn Graph#Errors: tips and bubbles]]).[^zerbino]
- **A model-fitting lesson.** The spectrum is a histogram explained by a [[Mixture Model]] of count distributions: a small, complete example of statistical estimation on genomic data.

## Core (L2)

![[k-mer-spectrum-diploid-simulated.svg]]

The figure is the spectrum of the simulation below: an invented diploid genome of 100 kb, heterozygous at about 1% of sites, sequenced at 15× per haplotype with 0.5% errors, counted with $k = 21$.

**Three populations.**

1. **Errors** ($m$ = 1, 2, ...). A substitution creates up to $k$ new k-mers that occur nowhere in the genome, almost all seen once: 230,347 of the 352,831 distinct k-mers (65%) are singletons.
2. **Heterozygous k-mers** (peak at $\lambda \approx 11$). A k-mer overlapping a heterozygous site exists on one haplotype only, so it receives the reads of one haplotype.
3. **Homozygous k-mers** (peak at $2\lambda \approx 22$). A k-mer shared by both haplotypes receives the reads of both.

Repeats add further peaks at multiples ($3\lambda$, $4\lambda$, ...), absent from this invented genome.

**Where the peaks are.** With $c$ reads per base per haplotype, a k-mer is covered by $c_k = c(L - k + 1)/L$ reads ([[Lander-Waterman Model#The k-mer version]]), and is counted only if the read is error-free over those $k$ bases, with probability $(1 - \varepsilon)^k$. Here $c_k = 15 \times 80/100 = 12$ and $(0.995)^{21} = 0.90$, so $\lambda = 10.8$ and $2\lambda = 21.6$.

**Genome size.** Each position of each haplotype starts one k-mer, seen about $\lambda$ times. So the total number of genomic k-mer occurrences, the counts summed above the error valley, is about $2G\lambda$:

$$G \approx \frac{\sum_{m \ge m_{\min}} m\, h(m)}{2\lambda}.$$

> [!tip] In plain words
> Multiply each count by the number of k-mers that have it, and add up: all the genomic k-mers read. Each position of the genome was read about $2\lambda$ times, over its two haplotypes, so dividing gives the number of positions.

For a haploid genome the denominator is the single peak $\lambda$. This needs no assembly and no reference; Exercise 1 does it by hand.

**Heterozygosity.** The relative size of the two peaks measures how many k-mers overlap a heterozygous site, which grows with the heterozygosity $r$ and with $k$ (Mathematical representation).

**Error rate.** The fraction of k-mer occurrences below the valley estimates $1 - (1 - \varepsilon)^k$, hence $\varepsilon$.

## Advanced (L3)

- **Overdispersion.** The Poisson peaks assume reads land uniformly at random ([[Poisson Distribution]], [[Lander 1988 - Genomic Mapping by Fingerprinting Random Clones|Lander-Waterman]] assumptions).[^lw] Real coverage varies more, so GenomeScope models each peak with a [[Negative Binomial Distribution]], whose variance exceeds its mean (the gamma-Poisson mixture of [[Lander-Waterman Model#Where the model breaks]]).[^vurture]
- **GenomeScope's model.** Four evenly spaced negative binomial terms, for unique heterozygous, unique homozygous, two-copy heterozygous and two-copy homozygous k-mers, fitted by minimizing the residual sum of squares; the error k-mers are not fitted by the model.[^vurture] It was validated on 324 simulated and 16 real data sets.[^vurture] The two-copy terms are what lets repeated k-mers enter the genome-size estimate (Exercise 5).
- **Choice of $k$.** $k$ must be large enough that random k-mers rarely recur in a genome of size $G$ (about $4^k \gg G$, see [[K-mer]]), but larger $k$ lowers $\lambda$ (fewer error-free k-mers) and raises the fraction of heterozygous k-mers, which can make the heterozygous peak the taller one (Exercise 3).
- **Polyploids and mixtures.** For ploidy $P$ the peaks sit at $\lambda, 2\lambda, \dots, P\lambda$, and their relative heights reflect the allele configuration ([[Ploidy]]). Contamination by another organism adds a peak at an unrelated depth.

## Mathematical representation

- **Coverage.** Per haplotype, $c$ reads per base of length $L$; k-mer coverage $c_k = c(L - k + 1)/L$; counted (error-free) coverage $\lambda = c_k (1 - \varepsilon)^k$.
- **Counts.** A k-mer present once in one haplotype is seen $X \sim \mathrm{Poisson}(\lambda)$ times; once in both, $\mathrm{Poisson}(2\lambda)$; in $n$ copies in total, $\mathrm{Poisson}(n\lambda)$ (negative binomial if overdispersed).
- **Heterozygous k-mers.** With SNPs at rate $r$ per base, independent, the k-mer starting at a position covers a heterozygous site with probability $p = 1 - (1 - r)^k$. A genome of $G$ positions per haplotype then has $G(1 - p)$ distinct homozygous k-mers and $2Gp$ distinct heterozygous ones (one per allele):
$$D = G(1 + p), \qquad w = \frac{2p}{1 + p}, \qquad p = \frac{w}{2 - w}, \qquad r = 1 - (1 - p)^{1/k}.$$
  > [!tip] In plain words
  > A position without a variant gives one distinct k-mer; a position with one gives two, one per allele. Hence $D$, a little more than $G$, and the share $w$ of variant k-mers. The last two go backward, from $w$ to the variant rate $r$.
- **Model.** Above the error valley,
$$h(m) \approx D\,\big[w\,\mathrm{Pois}(m; \lambda) + (1 - w)\,\mathrm{Pois}(m; 2\lambda)\big],$$
fitted for $(D, w, \lambda)$ by least squares ([[Least Squares]]); then $G = D/(1 + p)$.
  > [!tip] In plain words
  > The curve is the sum of two bumps: one around $\lambda$, for the k-mers carried by a single haplotype, and one around $2\lambda$, for those carried by both. $w$ shares the k-mers between the bumps, and $D$ sets the total size.
- **Genome size by moments.** $\mathbb{E}\big[\sum_m m\,h(m)\big] = 2G\lambda$ over genomic k-mers, whatever $p$ and whatever the repeat content, since every position of every haplotype contributes $\lambda$ on average.
- **Error rate.** The fraction of all k-mer occurrences that contain an error is $f = 1 - (1 - \varepsilon)^k$, so $\varepsilon = 1 - (1 - f)^{1/k}$, with $f$ estimated by the occurrences below the valley.
- **Peak ratio.** Heterozygous over homozygous distinct k-mers: $2p/(1 - p)$, which exceeds 1 when $p > 1/3$.

## Computational representation

The first block simulates the invented diploid genome and its reads, counts canonical 21-mers and reads the spectrum by hand.

```python
import random
from collections import Counter

COMPLEMENT = str.maketrans("ACGT", "TGCA")


def reverse_complement(s):
    return s.translate(COMPLEMENT)[::-1]


def canonical_kmer_counts(reads, k):
    counts = Counter()
    for r in reads:
        rc, L = reverse_complement(r), len(r)
        for i in range(L - k + 1):
            a, b = r[i:i + k], rc[L - k - i:L - i]      # b is the reverse complement of a
            counts[a if a < b else b] += 1
    return counts


def spectrum(counts):
    """h[m] = number of distinct k-mers seen exactly m times."""
    return Counter(counts.values())


# ---- invented diploid genome and reads ----
rng = random.Random(2024)
G, r_het, L, cov_hap, eps, k = 100_000, 0.01, 100, 15, 0.005, 21
hap1 = "".join(rng.choices("ACGT", k=G))
hap2 = list(hap1)
snps = 0
for i in range(G):
    if rng.random() < r_het:
        hap2[i] = rng.choice([b for b in "ACGT" if b != hap1[i]])
        snps += 1
hap2 = "".join(hap2)
reads = []
for hap in (hap1, hap2):
    for _ in range(cov_hap * G // L):
        s = rng.randrange(G - L + 1)
        read = "".join(b if rng.random() >= eps else rng.choice([x for x in "ACGT" if x != b])
                       for b in hap[s:s + L])
        reads.append(read if rng.random() < 0.5 else reverse_complement(read))
counts = canonical_kmer_counts(reads, k)
h = spectrum(counts)
print(f"{len(reads)} reads, {snps} SNPs, {len(counts):,} distinct canonical {k}-mers")
print("h(m):", {m: h[m] for m in (1, 2, 3, 4, 6, 8, 10, 12, 14, 18, 22, 24, 26, 30, 36)})

# ---- by hand: valley, peaks, genome size, error rate ----
m_min = next(m for m in range(2, 60) if h[m + 1] > h[m])                 # first valley after the error peak
hom_peak = max(range(m_min, 200), key=lambda m: h[m])                  # tallest peak after the valley
het_peak = max(range(m_min, int(0.75 * hom_peak)), key=lambda m: h[m])  # a shoulder near half of it
total = sum(m * n for m, n in h.items() if m >= m_min)
print(f"valley at m = {m_min}, peaks at m = {het_peak} and {hom_peak}")
print(f"genome size = {total:,} / {hom_peak} = {total / hom_peak:,.0f} bp (true {G:,})")
c_k = cov_hap * (L - k + 1) / L
print(f"expected peaks: c_k (1 - eps)^k = {c_k * (1 - eps) ** k:.1f} (one haplotype), "
      f"{2 * c_k * (1 - eps) ** k:.1f} (both)")
f_low = sum(m * n for m, n in h.items() if m < m_min) / sum(m * n for m, n in h.items())
print(f"low-count instances {f_low:.3f}, error rate estimate {1 - (1 - f_low) ** (1 / k):.4f} (true {eps})")
```

```text
30000 reads, 993 SNPs, 352,831 distinct canonical 21-mers
h(m): {1: 230347, 2: 3886, 3: 169, 4: 392, 6: 1529, 8: 3759, 10: 4706, 12: 4935, 14: 4069, 18: 6172, 22: 6648, 24: 5764, 26: 4086, 30: 1531, 36: 97}
valley at m = 3, peaks at m = 11 and 20
genome size = 2,161,881 / 20 = 108,094 bp (true 100,000)
expected peaks: c_k (1 - eps)^k = 10.8 (one haplotype), 21.6 (both)
low-count instances 0.099, error rate estimate 0.0050 (true 0.005)
```

The second block fits the two-peak model, a simplified GenomeScope with Poisson instead of negative binomial terms and no repeat terms.

```python
import numpy as np
from scipy.optimize import curve_fit
from scipy.stats import poisson


def model(m, D, w, lam):
    """D distinct genomic k-mers; a fraction w is heterozygous (one haplotype, mean lam), the rest at 2 lam."""
    return D * (w * poisson.pmf(m, lam) + (1 - w) * poisson.pmf(m, 2 * lam))


def fit_spectrum(h, m_min, m_max, lam0, k):
    """Least-squares fit of the two-peak model; returns D, w, lambda, p, heterozygosity, genome size."""
    m_fit = np.arange(m_min, m_max + 1)
    y_fit = np.array([h[m] for m in m_fit], dtype=float)
    (D, w, lam), _ = curve_fit(model, m_fit, y_fit, p0=(y_fit.sum(), 0.3, lam0))
    p = w / (2 - w)                       # w = 2p / (1 + p)
    return D, w, lam, p, 1 - (1 - p) ** (1 / k), D / (1 + p)


D, w, lam, p, r_hat, G_hat = fit_spectrum(h, m_min, 60, het_peak, k)
print(f"fit: lambda = {lam:.2f}, w = {w:.3f} -> p = {p:.3f}, heterozygosity = {r_hat:.4f} "
      f"(true {snps / G:.4f}), genome = {G_hat:,.0f} bp")
print(f"genome from total / (2 lambda) = {total / (2 * lam):,.0f} bp")
```

```text
fit: lambda = 10.83, w = 0.321 -> p = 0.191, heterozygosity = 0.0101 (true 0.0099), genome = 99,729 bp
genome from total / (2 lambda) = 99,824 bp
```

The fit recovers $\lambda = 10.83$ (expected 10.8), the heterozygosity within 2% and the genome size within 0.3%, from reads alone.

## Worked example

> [!example] Reading the simulated spectrum by hand
> Using only the printed histogram and the sum of counts:
> 1. **Error valley.** $h$ falls from 230,347 at $m = 1$ to 169 at $m = 3$, then rises: $m_{\min} = 3$. Everything below it is treated as error.
> 2. **Peaks.** The tallest peak is at $m = 20$, a shoulder at $m = 11$, about half: homozygous ($2\lambda$) and heterozygous ($\lambda$) k-mers.
> 3. **Genome size.** The counts above the valley sum to 2,161,881 occurrences. Dividing by the homozygous peak, $2{,}161{,}881 / 20 = 108{,}094$ bp: 8% too high, because the observed mode (20) sits below the true mean $2\lambda = 21.6$. With the fitted $2\lambda = 21.66$: $99{,}824$ bp. Peak positions read by eye are the main source of error.
> 4. **Heterozygosity.** The fit puts $w = 0.321$ of distinct genomic k-mers in the heterozygous peak; $p = w/(2 - w) = 0.191$ and $r = 1 - (1 - 0.191)^{1/21} = 0.0101$: about one heterozygous site per 100 bases.
> 5. **Errors.** 9.9% of all k-mer occurrences lie below the valley, so $\varepsilon = 1 - (0.901)^{1/21} = 0.0050$.

## Common misconceptions

> [!warning] "The tallest peak is the homozygous one"
> The heterozygous peak grows with heterozygosity and with $k$; it is the taller one once $p > 1/3$ (Exercise 3). Taking it for $2\lambda$ doubles the genome-size estimate. Check that the peaks' positions, not their heights, are in ratio 1:2.

> [!warning] "The number of distinct k-mers is the genome size"
> Here 352,831 distinct k-mers came from a 100 kb genome: 65% are errors, and each heterozygous site contributes the k-mers of both alleles, $D = G(1 + p)$.

> [!warning] "Coverage peaks are Poisson"
> Only under uniform random sampling. Real libraries are overdispersed, so peaks are wider and Poisson fits misplace them; GenomeScope uses negative binomial terms for that reason.[^vurture]

> [!warning] "The spectrum does not depend on k"
> $\lambda$ falls with $k$ through $(L - k + 1)/L$ and $(1 - \varepsilon)^k$, and the heterozygous fraction rises with $k$ through $p = 1 - (1 - r)^k$. Compare spectra at the same $k$ only.

## Exercises

> [!question] Exercise 1 (L2)
> A haploid bacterium is sequenced; above the error valley the k-mer counts sum to $1.25 \times 10^8$ and the single peak is at $m = 25$. Estimate the genome size. How would a second peak at $m = 50$ change your reading?

> [!success]- Solution
> $G \approx 1.25 \times 10^8 / 25 = 5 \times 10^6$ bp (5 Mb). A small peak at $2\lambda = 50$ in a haploid genome means two-copy repeats, not heterozygosity; the moment estimate already counts their occurrences correctly, since each copy contributes $\lambda$ per position.

> [!question] Exercise 2 (L2)
> A diploid genome is sequenced to 30× in total (15× per haplotype) with 150 bp reads and 1% errors. Where do you expect the two peaks for $k = 21$?

> [!success]- Solution
> $c_k = 15 \times 130/150 = 13$, $(0.99)^{21} = 0.81$, so $\lambda = 10.5$ and $2\lambda = 21.1$. The 1% error rate costs about 19% of the counted coverage.

> [!question] Exercise 3 (L2, Python)
> Compute the fraction $p$ of heterozygous k-mer positions and the ratio of heterozygous to homozygous distinct k-mers for heterozygosity 1% at $k = 21$ and $k = 31$, and 2% at $k = 31$.

> [!success]- Solution
> ```python
> for r, kk in ((0.01, 21), (0.01, 31), (0.02, 31)):
>     pp = 1 - (1 - r) ** kk
>     print(f"r = {r}, k = {kk}: p = {pp:.3f}, het/hom distinct k-mer ratio 2p/(1-p) = {2 * pp / (1 - pp):.2f}")
> ```
> ```text
> r = 0.01, k = 21: p = 0.190, het/hom distinct k-mer ratio 2p/(1-p) = 0.47
> r = 0.01, k = 31: p = 0.268, het/hom distinct k-mer ratio 2p/(1-p) = 0.73
> r = 0.02, k = 31: p = 0.465, het/hom distinct k-mer ratio 2p/(1-p) = 1.74
> ```
> At 2% heterozygosity and $k = 31$ there are 1.74 times more heterozygous than homozygous distinct k-mers: the heterozygous peak is the taller one (its peak height also depends on its narrower spread, which favours it further).

> [!question] Exercise 4 (L3, Python)
> Continuing the code above, recount the same reads with $k = 31$ and refit. Predict $\lambda$ first.

> [!success]- Solution
> Prediction: $c_k = 15 \times 70/100 = 10.5$ and $(0.995)^{31} = 0.856$, so $\lambda \approx 9.0$.
> ```python
> h31 = spectrum(canonical_kmer_counts(reads, 31))
> m31 = next(m for m in range(2, 60) if h31[m + 1] > h31[m])
> het31 = max(range(m31, 15), key=lambda m: h31[m])
> D31, w31, lam31, p31, r31, G31 = fit_spectrum(h31, m31, 50, het31, 31)
> print(f"k = 31: valley {m31}, lambda = {lam31:.2f}, w = {w31:.3f}, p = {p31:.3f}, "
>       f"heterozygosity = {r31:.4f}, genome = {G31:,.0f} bp")
> ```
> ```text
> k = 31: valley 3, lambda = 9.05, w = 0.428, p = 0.272, heterozygosity = 0.0102, genome = 99,277 bp
> ```
> The peaks move left ($\lambda$ 10.83 to 9.05), the heterozygous share rises ($w$ 0.321 to 0.428, as $p$ goes from 0.19 to 0.27), and the estimates of $r$ and $G$ hardly change: the model accounts for $k$.

> [!question] Exercise 5 (L3)
> A genome contains a two-copy repeat covering 5% of it. Which of the two genome-size estimates of this note, $\sum m\,h(m)/(2\lambda)$ or $D/(1 + p)$ from the two-peak fit, is biased, in which direction, and how does GenomeScope's model address it?

> [!success]- Solution
> The moment estimate is unbiased: each position of each haplotype still contributes $\lambda$ occurrences on average, so the sum is still $2G\lambda$. The two-peak fit counts each repeated k-mer once, as one distinct k-mer, and its counts at $4\lambda$ fall outside both Poisson terms, so $D$ misses the second copy: the genome is underestimated, by about the 2.5% of positions that are the second copies. GenomeScope adds two-copy terms (at $3\lambda$ and $4\lambda$ in its four evenly spaced components), so those k-mers are counted with their multiplicity.[^vurture]

## Mastery checklist

- [ ] 1 Recognized: I can define the k-mer spectrum and name its error, heterozygous and homozygous peaks.
- [ ] 2 Understood: I can derive the peak positions from coverage, read length, $k$ and the error rate, and the genome size from the sum of counts.
- [ ] 3 Practiced: I can count canonical k-mers, build the histogram, locate the valley and peaks, and fit a two-peak model in Python.
- [ ] 4 Applied: I computed the spectrum of a real read set with a k-mer counter, ran GenomeScope on it, and checked the genome size against the literature value.
- [ ] 5 Explained: I can teach why errors, heterozygosity, repeats, overdispersion and the choice of $k$ each change the spectrum, and what each does to the estimates.

## References

[^vurture]: [[Vurture 2017 - GenomeScope - Fast Reference-Free Genome Profiling from Short Reads]], *Bioinformatics* 33(14):2202-2204.
[^zerbino]: [[Zerbino 2008 - Velvet - Algorithms for De Novo Short Read Assembly Using De Bruijn Graphs]], *Genome Research* 18(5):821-829 (coverage cutoff).
[^lw]: [[Lander 1988 - Genomic Mapping by Fingerprinting Random Clones]], the random-placement model behind Poisson coverage.
