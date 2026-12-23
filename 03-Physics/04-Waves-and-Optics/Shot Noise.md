---
aliases:
  - Photon Noise
  - Poisson Noise
  - Photon Shot Noise
  - Counting Noise
  - Bruit de grenaille
  - Bruit de photons
tags:
  - type/concept
  - domain/physics
  - domain/statistics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Photon]]"
  - "[[Poisson Distribution]]"
  - "[[Variance]]"
  - "[[Fluorescence Microscopy]]"
  - "[[Confocal Microscopy]]"
related:
  - "[[Super-Resolution Microscopy]]"
  - "[[Poisson Process]]"
  - "[[Normal Distribution]]"
  - "[[Central Limit Theorem]]"
  - "[[Variance-Stabilizing Transformation]]"
  - "[[Negative Binomial Distribution]]"
  - "[[Förster Resonance Energy Transfer]]"
  - "[[Flow Cytometry]]"
  - "[[Base Calling]]"
  - "[[Linear Regression]]"
projects: []
sources:
  - "[[Waters 2009 - Accuracy and Precision in Quantitative Fluorescence Microscopy]]"
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[Shendure 2008 - Next-Generation DNA Sequencing]]"
---

# Shot Noise

> [!abstract]
> Light arrives as photons, at random times: a pixel that receives on average $N$ photons per exposure records $N \pm \sqrt N$, so the signal-to-noise ratio of any optical measurement is at best $\sqrt N$.

## Definition

**Shot noise** (photon noise, Poisson noise) is the random fluctuation in the number of discrete quanta, photons or the photoelectrons they release, detected during a fixed time. Because the quanta arrive independently, the count follows a [[Poisson Distribution]], whose variance equals its mean;[^blitz] the standard deviation of the count is therefore the square root of the number of detected photons. Shot noise is intrinsic to counting photons: no detector removes it, and only collecting more photons makes it relatively smaller.[^waters]

## Why it matters

- **Every fluorescence image is an array of counts.** Each pixel of a camera or of a [[Confocal Microscopy|confocal]] scan is a photon count with Poisson noise. Quantifying intensities, denoising, deconvolving and segmenting all start from that noise model.
- **It sets the precision of optical measurements.** The precision of a quantitative fluorescence measurement is limited by the signal-to-noise ratio (SNR) of the image.[^waters] The same $\sqrt N$ sets the localization precision of [[Super-Resolution Microscopy]] and the smallest intensity difference that can be trusted.
- **Sequencers count photons too.** Cyclic-array sequencers read each cycle by imaging the fluorescence of immobilized clusters ([[Next-Generation Sequencing]]),[^shendure] so the signals that [[Base Calling]] interprets obey the same counting statistics: dimmer signals are relatively noisier.
- **A baseline for count data.** Poisson variance is the floor; variance above it ([[Negative Binomial Distribution]]) is where biological variability shows up, in images, in [[Flow Cytometry]] and in sequencing counts.

## Core (L2)

### Photon counts are Poisson

Model photon arrivals at a pixel as a [[Poisson Process]] of rate $\Phi$ photons per second: arrivals are independent, at a constant average rate. The number arriving during an exposure $t$ is then Poisson with mean $\Phi t$.[^blitz] The detector registers each photon independently with probability $\eta$, its quantum efficiency; keeping each event of a Poisson count independently with probability $\eta$ gives again a Poisson count, with mean $\eta\Phi t$.[^blitz] So the recorded count is

$$N \sim \mathrm{Pois}(\lambda), \qquad \lambda = \eta\,\Phi\,t, \qquad E[N] = \operatorname{Var}(N) = \lambda.$$

> [!tip] In plain words
> The average count multiplies three things: the share of photons detected, the photons arriving per second, and the seconds of exposure. With 0.5, 200 and 4, it is 400. The variance is also 400, so the typical fluctuation is its square root, 20.

The [[Photon]] note shows how a beam power converts to $\Phi$.

### The signal-to-noise ratio is $\sqrt N$

The SNR is the mean divided by the standard deviation:

$$\mathrm{SNR} = \frac{\lambda}{\sqrt\lambda} = \sqrt\lambda, \qquad \mathrm{CV} = \frac{1}{\sqrt\lambda}.$$

> [!tip] In plain words
> The signal grows with the number of photons, its fluctuations only with the square root of that number. Quality improves slowly: four times more light gives an image only twice as clean. CV is the inverse, the noise as a share of the signal.

| Mean photons $\lambda$ | Noise $\sqrt\lambda$ | SNR | Relative noise |
|---:|---:|---:|---:|
| 1 | 1 | 1 | 100 % |
| 100 | 10 | 10 | 10 % |
| 10,000 | 100 | 100 | 1 % |

Three consequences follow.

1. **Square-root returns.** Doubling the SNR needs four times the photons: four times the exposure or intensity, or a better collection efficiency (objective NA, filters, detector $\eta$). More light also means more photobleaching and photodamage ([[Confocal Microscopy]]), so every experiment trades SNR against a photon budget.
2. **Signal-dependent noise.** Brighter pixels fluctuate more in absolute counts ($\sqrt\lambda$) but less in relative terms. Image noise is heteroscedastic: the variance differs from pixel to pixel with the signal.
3. **Large counts look normal.** For large $\lambda$, $\mathrm{Pois}(\lambda) \approx \mathcal N(\lambda, \lambda)$ ([[Central Limit Theorem]], [[Normal Distribution]]). Two independent counts then differ significantly when $z = (N_1 - N_2)/\sqrt{N_1 + N_2}$ exceeds about 2: 1000 against 900 photons gives $z = 100/\sqrt{1900} = 2.29$.

### Other noise sources add in variance

A real pixel also collects **background** photons (autofluorescence, out-of-focus and stray light), which carry their own shot noise, plus detector noise: **dark** counts of thermal origin and **read noise** from the electronics, added once per readout whatever the signal.[^waters] Independent noise sources add in variance. For a pixel with expected signal $S$, background $B$ and dark counts $D$ (all in photoelectrons) and read noise of standard deviation $\sigma_r$, after subtracting the mean background:

$$\mathrm{SNR} = \frac{S}{\sqrt{S + B + D + \sigma_r^2}}.$$

> [!tip] In plain words
> Divide the signal by the total noise. Every source adds its variance under the root. With 100 counts of signal, 200 of background, 75 of dark counts and a read noise of 5, the root of 400 is 20 and the SNR is 5.

- **Shot-noise-limited** ($S \gg B + D + \sigma_r^2$): $\mathrm{SNR} \approx \sqrt S$, the best possible.
- **Read-noise-limited** ($S \ll \sigma_r^2$): $\mathrm{SNR} \approx S/\sigma_r$, which grows linearly with $S$: a dim image is much worse than its photon count alone predicts.

![[shot-noise-snr-regimes.svg]]

## Advanced (L3)

### From gray levels to photoelectrons

A camera does not output photon counts but gray levels (ADU): $\text{ADU} = \text{offset} + g\,(N + \text{read noise})$, with gain $g$ in ADU per electron. Then $E[\text{ADU}] - \text{offset} = g\lambda$ and $\operatorname{Var}(\text{ADU}) = g^2\lambda + g^2\sigma_r^2$, so the variance is a straight line in the mean with slope $g$. Imaging a uniform field at several intensities and fitting that line ([[Linear Regression]]) measures the gain (the **photon transfer** method, Exercise 4); detector specifications give nominal values.[^waters] Only after dividing by $g$ do Poisson statistics apply: on raw ADU the variance is not equal to the mean.

### Variance stabilization

Because $\operatorname{Var}(N) = \lambda$ depends on the mean, methods that assume constant noise (thresholds, least squares, PCA) treat bright and dim regions unequally. The delta method with $h(x) = 2\sqrt x$ gives $\operatorname{Var}(2\sqrt N) \approx h'(\lambda)^2\lambda = 1$, independent of $\lambda$ ([[Variance-Stabilizing Transformation]]). The approximation fails at very low counts (Exercise 6), where the discreteness of the Poisson matters.

### Ratios

Ratiometric measurements divide two counts, for instance two emission channels in [[Förster Resonance Energy Transfer]] experiments. For independent counts, the delta method gives

$$\mathrm{CV}^2\!\left(\frac{N_1}{N_2}\right) \approx \frac{1}{\lambda_1} + \frac{1}{\lambda_2}:$$

a ratio is noisier than either count, and its noise is dominated by the dimmer channel. Two channels of 400 photons give a ratio known to only 7 % (Exercise 6).

> [!tip] In plain words
> Square the relative error of each count, add, then take the square root at the end. With 100 and 900 photons, the errors are 10 % and 3.3 %, and the ratio is known to about 10.5 %: the weaker channel decides almost alone.

### Poisson is the floor, not the total

Measured on many cells, intensities vary more than Poisson: expression and labelling differ between cells. By the law of total variance, $\operatorname{Var}(N) = E[\lambda] + \operatorname{Var}(\lambda)$ ([[Poisson Distribution]]). The shot-noise part is known from the mean count, so whatever exceeds it is biological or technical variability. This is the logic behind separating measurement noise from cell-to-cell variation in imaging and [[Flow Cytometry]] data, as in count models of sequencing data ([[Negative Binomial Distribution]]).

## Mathematical representation

- Count: $N \sim \mathrm{Pois}(\lambda)$, $P(N = k) = e^{-\lambda}\lambda^k/k!$, $\lambda = \eta\Phi t$; thinning: $\mathrm{Pois}(\mu)$ arrivals each kept with probability $\eta$ give $\mathrm{Pois}(\eta\mu)$.[^blitz]
- SNR: $\sqrt\lambda$; with background, dark counts and read noise, $S/\sqrt{S + B + D + \sigma_r^2}$.
- Estimating $\lambda$ from $k$ independent frames: the maximum-likelihood estimate is the mean count, with variance $\lambda/k$; $k$ frames of exposure $t$ carry the same shot noise as one frame of $kt$, but $k$ readouts add $k\sigma_r^2$ instead of $\sigma_r^2$.
- Delta method: $\operatorname{Var}\,h(N) \approx h'(\lambda)^2\lambda$; $h = 2\sqrt{x}$ gives 1; ratio: $\mathrm{CV}^2 \approx 1/\lambda_1 + 1/\lambda_2$.
- Camera: $\operatorname{Var}(\text{ADU}) = g\,(E[\text{ADU}] - \text{offset}) + g^2\sigma_r^2$.

## Computational representation

The standard library has no Poisson sampler; Knuth's method multiplies uniform numbers until the product falls below $e^{-\lambda}$ (fine for small $\lambda$; NumPy's `Generator.poisson` covers all cases).

```python
import math
import random
import statistics

random.seed(7)


def poisson_sample(lam: float) -> int:
    """Draw one Poisson(lam) count (Knuth's method: multiply uniforms until below e^-lam)."""
    limit, k, product = math.exp(-lam), 0, random.random()
    while product > limit:
        k += 1
        product *= random.random()
    return k


for lam in (4, 100):
    counts = [poisson_sample(lam) for _ in range(20_000)]
    m, sd = statistics.fmean(counts), statistics.stdev(counts)
    print(f"mean photons {lam:>3}: sample mean {m:7.2f}, variance {sd ** 2:7.2f}, SNR {m / sd:5.2f} (sqrt = {math.sqrt(lam):5.2f})")


def snr(signal: float, background: float = 0.0, dark: float = 0.0, read_sd: float = 0.0) -> float:
    """SNR of a background-subtracted pixel: independent variances add (all in photoelectrons)."""
    return signal / math.sqrt(signal + background + dark + read_sd ** 2)


for s in (1, 10, 100, 1000, 10000):
    print(f"S = {s:>5}   shot only {snr(s):7.2f}   read noise 10 e- {snr(s, read_sd=10):7.2f}   "
          f"+ background 100 {snr(s, background=100, read_sd=10):7.2f}")
```

```text
mean photons   4: sample mean    3.98, variance    3.96, SNR  2.00 (sqrt =  2.00)
mean photons 100: sample mean  100.00, variance   99.16, SNR 10.04 (sqrt = 10.00)
S =     1   shot only    1.00   read noise 10 e-    0.10   + background 100    0.07
S =    10   shot only    3.16   read noise 10 e-    0.95   + background 100    0.69
S =   100   shot only   10.00   read noise 10 e-    7.07   + background 100    5.77
S =  1000   shot only   31.62   read noise 10 e-   30.15   + background 100   28.87
S = 10000   shot only  100.00   read noise 10 e-   99.50   + background 100   99.01
```

The simulated variance matches the mean, and the SNR matches $\sqrt\lambda$. With 10 electrons of read noise, a 10-photon signal has an SNR below 1 instead of 3.2; above about 1000 photons the extra noise barely matters.

## Worked example

> [!example] Is the vesicle there, and how bright is it? (invented numbers)
> A GFP-labelled vesicle gives on average $S = 50$ photoelectrons in its brightest pixel per 100 ms exposure, on a background of $B = 20$; the camera's read noise is $\sigma_r = 2$ e⁻ (dark counts negligible).
>
> 1. **Detection.** Without the vesicle, the pixel fluctuates with standard deviation $\sqrt{B + \sigma_r^2} = \sqrt{24} = 4.9$. The signal exceeds that by $50/4.9 = 10.2$ standard deviations: clearly detected.
> 2. **Quantification.** $\mathrm{SNR} = 50/\sqrt{50 + 20 + 4} = 5.81$: one pixel measures the brightness to about 17 %.
> 3. **Target 10 %.** SNR must reach 10. Shot noise scales as $\sqrt{t}$, so expose four times longer: $S = 200$, $B = 80$, $\mathrm{SNR} = 200/\sqrt{284} = 11.87$. The cost: four times the light dose, or four times fewer time points in a movie.
> 4. **Alternative.** Summing the counts of several pixels of the vesicle also raises $S$ without more light, at the price of spatial detail.

## Common misconceptions

> [!warning] "A better camera removes the noise"
> Shot noise is in the light, not in the detector. A perfect detector (every photon counted, no read noise) still records $N \pm \sqrt N$.[^waters] A better detector raises $\eta$ (more of the photons counted) and lowers read noise; it cannot beat $\sqrt N$.

> [!warning] "Averaging four frames equals one exposure four times longer"
> For shot noise, yes: the photons are the same. But each readout adds read noise, so four frames add $4\sigma_r^2$ against $\sigma_r^2$ (Exercise 5). In the read-noise-limited regime, one long exposure wins.

> [!warning] "Pixel values are photon counts"
> Gray levels include an offset and a gain. Testing whether the variance equals the mean on raw values, or applying Poisson models to them, is wrong until they are converted to photoelectrons.

> [!warning] "Doubling the exposure doubles the SNR"
> It doubles the signal and multiplies the noise by $\sqrt 2$: the SNR grows by $\sqrt 2 \approx 1.41$.

## Exercises

> [!question] Exercise 1 (L2)
> A pixel records on average 2500 photons. What are its SNR and relative noise? How many photons are needed for a relative noise of 5 %?

> [!success]- Solution
> $\mathrm{SNR} = \sqrt{2500} = 50$, relative noise $1/50 = 2$ %. For 5 %: $1/\sqrt\lambda = 0.05$, so $\lambda = 400$ photons.

> [!question] Exercise 2 (L2)
> After a drug treatment, a cell gives 1000 photons in a region where the control cell gave 900 (one measurement each, shot noise only). Is the difference larger than counting noise? Does it show that the drug works?

> [!success]- Solution
> $z = (1000 - 900)/\sqrt{1000 + 900} = 2.29 > 1.96$: larger than shot noise alone would usually produce. It does not show a drug effect: two cells differ biologically far more than Poisson predicts (variance above the Poisson floor). The comparison needs many cells per condition, with the variance estimated from the cells ([[Hypothesis Testing]]).

> [!question] Exercise 3 (L2)
> A camera has a read noise of 10 e⁻ and no background. At what signal does the read-noise variance equal the shot-noise variance? Compare the SNR at $S = 10$ with and without read noise.

> [!success]- Solution
> Equal variances when $S = \sigma_r^2 = 100$ photoelectrons. At $S = 10$: $\sqrt{10} = 3.16$ without read noise, $10/\sqrt{10 + 100} = 0.95$ with it (table above). Below about 100 photoelectrons per pixel this camera is read-noise-limited; binning pixels or a lower-noise detector helps more than a longer exposure would at high signal.

> [!question] Exercise 4 (L3, Python)
> Simulate an invented camera (gain 0.5 ADU/e⁻, offset 100 ADU, read noise 3 e⁻): pairs of frames of a uniform field at 50, 200, 800 and 3200 photoelectrons per pixel. Estimate the gain from the slope of variance against mean, using the difference of two frames to cancel fixed pixel-to-pixel patterns.

> [!success]- Solution
> ```python
> import numpy as np
>
> rng = np.random.default_rng(3)
> GAIN, OFFSET, READ_E = 0.5, 100.0, 3.0          # invented camera: ADU per electron, offset, read noise
> means, variances = [], []
> for level in (50, 200, 800, 3200):                # mean photoelectrons per pixel
>     electrons = rng.poisson(level, size=(2, 256, 256)) + rng.normal(0, READ_E, size=(2, 256, 256))
>     frames = OFFSET + GAIN * electrons            # two frames of a uniform field
>     diff = frames[0] - frames[1]                  # differencing removes fixed pattern
>     means.append(frames.mean() - OFFSET)
>     variances.append(diff.var() / 2)
> slope, intercept = np.polyfit(means, variances, 1)
> print("means ADU", [round(float(m), 1) for m in means])
> print("variances ADU^2", [round(float(v), 1) for v in variances])
> print(f"fitted gain {slope:.3f} ADU/e- (true {GAIN}); intercept {intercept:.2f} ADU^2 "
>       f"(read noise term {(GAIN * READ_E) ** 2:.2f})")
> ```
> Output:
> ```text
> means ADU [25.0, 100.0, 399.9, 1600.1]
> variances ADU^2 [14.9, 52.2, 202.6, 806.8]
> fitted gain 0.503 ADU/e- (true 0.5); intercept 1.95 ADU^2 (read noise term 2.25)
> ```
> The variance of a difference of two independent frames is twice the variance of one, hence the division by 2. The slope recovers the gain, and the intercept estimates $g^2\sigma_r^2$. Dividing (ADU − offset) by 0.503 converts any image of this camera to photoelectrons, where the Poisson model applies.

> [!question] Exercise 5 (L3)
> A camera with 5 e⁻ read noise records a dim signal of 25 photoelectrons per frame. Compare the SNR of the sum of 4 frames with that of a single exposure 4 times longer (no background).

> [!success]- Solution
> Both collect $S = 100$ photoelectrons. Sum of 4 frames: $100/\sqrt{100 + 4 \times 25} = 100/\sqrt{200} = 7.07$. One long frame: $100/\sqrt{100 + 25} = 100/\sqrt{125} = 8.94$. The long exposure wins because read noise is paid once; at high signal the difference vanishes. Frames still have advantages (motion correction, rejecting a bad frame).

> [!question] Exercise 6 (L3, Python)
> Continuing with `rng` from Exercise 4: (a) check that $2\sqrt N$ has variance close to 1 for Poisson counts, and find where the approximation fails; (b) check the ratio formula for two independent counts of mean 400.

> [!success]- Solution
> ```python
> for lam in (2, 10, 100, 1000):
>     x = rng.poisson(lam, size=200_000)
>     print(f"lambda {lam:>4}: var(x) {x.var():8.1f}   var(2 sqrt x) {np.var(2 * np.sqrt(x)):.3f}")
>
> n1 = rng.poisson(400, size=100_000)
> n2 = rng.poisson(400, size=100_000)
> r = n1 / n2
> print(f"ratio mean {r.mean():.4f}, CV {r.std() / r.mean():.4f}, predicted sqrt(1/400 + 1/400) = {math.sqrt(2 / 400):.4f}")
> ```
> Output:
> ```text
> lambda    2: var(x)      2.0   var(2 sqrt x) 1.559
> lambda   10: var(x)     10.0   var(2 sqrt x) 1.045
> lambda  100: var(x)    100.0   var(2 sqrt x) 1.004
> lambda 1000: var(x)   1001.9   var(2 sqrt x) 1.002
> ratio mean 1.0025, CV 0.0710, predicted sqrt(1/400 + 1/400) = 0.0707
> ```
> (a) The raw variance tracks $\lambda$ while $2\sqrt N$ stays near 1 from $\lambda \approx 10$ on; at $\lambda = 2$ the delta method fails (1.56). (b) The ratio's CV, 7.1 %, matches $\sqrt{2/400}$: although each count is known to 5 %, their ratio is known only to 7 %.

## Mastery checklist

- [ ] 1 Recognized: I can say that photon counts are Poisson and that the SNR of $N$ photons is $\sqrt N$.
- [ ] 2 Understood: I can explain why shot noise cannot be removed, why noise depends on the signal, and how background, dark counts and read noise add in variance.
- [ ] 3 Practiced: I can compute SNRs and detection limits, simulate Poisson counts, and estimate a camera's gain by photon transfer.
- [ ] 4 Applied: I converted a real image to photoelectrons and judged whether an intensity difference between cells exceeds counting noise.
- [ ] 5 Explained: I can teach the photon budget of an imaging experiment, the read-noise regime, variance stabilization, and why Poisson is the floor of biological variability.

## References

[^waters]: [[Waters 2009 - Accuracy and Precision in Quantitative Fluorescence Microscopy]], Waters JC, *Journal of Cell Biology* 185(7):1135-1148 (Poisson noise as the intrinsic uncertainty of photon counting, with a standard deviation equal to the square root of the detected photons; more photons raise the SNR; thermal and readout noise of the detector; detector specifications; precision limited by the SNR).
[^blitz]: [[Introduction to Probability (Blitzstein)]], 2nd ed., treatment of the Poisson distribution (mean and variance, splitting of a Poisson count) and of the Poisson process.
[^shendure]: [[Shendure 2008 - Next-Generation DNA Sequencing]], Shendure J, Ji H, *Nature Biotechnology* 26(10):1135-1145 (cyclic-array sequencing: iterative cycles of enzymatic steps and imaging-based data collection on immobilized templates).
