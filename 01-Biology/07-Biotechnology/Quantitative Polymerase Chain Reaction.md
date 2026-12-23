---
aliases:
  - qPCR
  - Real-Time PCR
  - RT-qPCR
  - Quantitative PCR
  - PCR quantitative en temps réel
tags:
  - type/technique
  - domain/biology
  - domain/bioinformatics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Polymerase Chain Reaction]]"
  - "[[Exponential Growth]]"
  - "[[Reverse Transcription]]"
  - "[[Gene Expression]]"
  - "[[Logarithm]]"
related:
  - "[[Nucleic Acid Hybridization]]"
  - "[[Microarray]]"
  - "[[RNA Sequencing]]"
  - "[[Van 't Hoff Equation]]"
  - "[[Technical Replicate]]"
  - "[[Biological Replicate]]"
  - "[[Student's t-Test]]"
  - "[[Geometric Mean]]"
projects: []
sources:
  - "[[Livak 2001 - Analysis of Relative Gene Expression Data Using Real-Time Quantitative PCR]]"
  - "[[Bustin 2009 - The MIQE Guidelines]]"
  - "[[Pfaffl 2001 - A New Mathematical Model for Relative Quantification in Real-Time RT-PCR]]"
  - "[[Vandesompele 2002 - Accurate Normalization of Real-Time Quantitative RT-PCR Data by Geometric Averaging of Multiple Internal Control Genes]]"
  - "[[Biochemistry (Berg)]]"
---

# Quantitative Polymerase Chain Reaction

> [!abstract]
> qPCR follows PCR cycle by cycle with a fluorescent signal: the cycle at which the signal crosses a threshold is a logarithm of the starting amount of template, so a few cycles of difference between samples measure a fold change.

## Purpose

How much of one specific DNA sequence a sample contains: a transcript after reverse transcription (RT-qPCR, gene expression), a pathogen genome, a gene copy. Most often the answer is **relative**: the target in a treated sample compared with a control, each normalized to a reference gene.[^livak]

## Why it matters

- **The validation assay of genome-wide studies.** Changes found by [[RNA Sequencing]] or [[Microarray|microarrays]] are commonly checked for a few genes by RT-qPCR; reading those figures requires knowing what a $\Delta\Delta C_q$ assumes.[^livak]
- **Log-scale data in practice.** $C_q$ values live on a $\log_{1+E}$ scale ([[Exponential Growth#Core (L1)]]): statistics are done on cycles, not on fold changes, which is the same logic as log fold changes in [[Log Fold Change|RNA-seq]].
- **Reporting matters.** qPCR is easy to run and easy to over-interpret; the MIQE checklist states what must be reported for a result to be judged and repeated.[^miqe]

## Principle

The reaction is an ordinary [[Polymerase Chain Reaction]] run in an instrument that reads fluorescence at every cycle. The signal comes either from a **dye that fluoresces when bound to double-stranded DNA**, which reports every double-stranded product, including primer dimers, or from a **sequence-specific fluorescent probe** that must hybridize to the product between the primers, which adds the specificity of [[Nucleic Acid Hybridization]].[^miqe]

As long as the product grows exponentially, fluorescence is proportional to $N_0 (1 + E)^c$ after $c$ cycles, with $N_0$ the starting copies and $E$ the efficiency ($E = 1$: doubling). The **quantification cycle** $C_q$, the fractional cycle at which the background-subtracted signal crosses a fixed threshold, therefore satisfies $C_q = \log_{1+E}(N_\theta/N_0)$: the more template, the earlier the crossing.[^livak] MIQE recommends the term $C_q$ for what was called threshold cycle ($C_t$), crossing point ($C_p$) or take-off point.[^miqe] The derivation, the standard curve and the efficiency formula $E = 10^{-1/\text{slope}} - 1$ are in [[Exponential Growth#Deeper (L2)]].

![[qpcr-amplification-curves-ct.svg]]

**Melt curve.** With a dye, the instrument heats the products slowly after the last cycle; fluorescence drops when each duplex melts, and the derivative $-dF/dT$ shows one peak per product. A duplex's melting temperature rises with its length and G-C content, so a specific amplicon and a short primer dimer give separate peaks ([[Van 't Hoff Equation]]).[^berg]

![[qpcr-melt-curve-peaks.svg]]

## Protocol overview

```mermaid
flowchart LR
    A["RNA extraction<br/>(DNase treatment)"] --> B["Reverse transcription<br/>+ no-RT control"]
    B --> C["Plate: target and reference<br/>genes, replicates, NTC,<br/>dilution series"]
    C --> D["Cycling with fluorescence<br/>read every cycle"]
    D --> E["Baseline, threshold,<br/>Cq per well"]
    E --> F["QC: efficiency, melt curve,<br/>controls"]
    F --> G["Relative quantification<br/>(ΔΔCq or efficiency-corrected)"]
```

Controls: a **no-template control** (NTC) detects contamination and primer dimers; a **no-reverse-transcription control** (no-RT) detects amplification of contaminating genomic DNA; a dilution series measures efficiency; replicate wells measure pipetting noise ([[Technical Replicate]]), independent samples the biology ([[Biological Replicate]]).[^miqe]

## Data produced

- Per well: fluorescence at each cycle (raw and baseline-corrected), the $C_q$, and for dye-based assays a melt curve. Wells that never cross the threshold have no $C_q$ ("undetermined"), which is a missing value, not zero expression.
- Per assay: the standard curve (slope, intercept, efficiency, $r^2$, linear dynamic range), which MIQE lists as essential information.[^miqe]
- MIQE recommends the $C_q$ term following the RDML data standard.[^miqe] Keeping the raw curves, not only the $C_q$ values, lets anyone recompute them with another baseline or threshold.

## Analysis

1. **Baseline.** Subtract the background fluorescence, estimated from early cycles before any product is detectable.
2. **Threshold.** Place it where all curves are in their exponential phase: on a log axis, the curves are parallel there, so $C_q$ differences do not depend on the exact threshold (Computational representation).
3. **Quality control.** Efficiency from the standard curve; a single melt peak at the expected temperature; NTC without signal (or only a primer-dimer peak); no-RT far later than +RT; replicate wells within a fraction of a cycle.[^miqe]
4. **Relative quantification.** With efficiencies near 100 % and similar for both genes, $2^{-\Delta\Delta C_q}$; otherwise the efficiency-corrected ratio, which uses each assay's measured efficiency and needs no calibration curve for the samples.[^livak][^pfaffl]
5. **Several reference genes.** Normalize to the geometric mean of several validated reference genes rather than to one.[^vandesompele]
6. **Statistics on the log scale.** Average and test $\Delta C_q$ values across biological replicates, then convert the estimate and its confidence interval to a fold change (Exercise 5).

## Mathematical representation

Let $C_{g,s}$ be the mean $C_q$ of gene $g$ in sample $s$, $E_g$ the efficiency of its assay, $t$ the target, $r$ the reference gene, $T$ the treated sample and $K$ the control (calibrator).

- **Quantity from cycles.** $N_0 \propto (1 + E_g)^{-C_{g,s}}$ for a fixed threshold. The change of gene $g$ from control to treated is $Q_g = (1 + E_g)^{C_{g,K} - C_{g,T}}$.
- **Efficiency-corrected ratio** (Pfaffl's model, in the vault's notation where Pfaffl writes $1 + E$ as $E$):[^pfaffl]
$$\text{ratio} = \frac{Q_t}{Q_r} = \frac{(1 + E_t)^{C_{t,K} - C_{t,T}}}{(1 + E_r)^{C_{r,K} - C_{r,T}}}.$$
  > [!tip] In plain words
  > How much the target gene changed, divided by how much the reference gene changed. With perfect doubling, a target seen 3 cycles earlier rose 8-fold; if the reference also came 1 cycle earlier (2-fold), the real change is 8 divided by 2, so 4-fold.
- **$\Delta\Delta C_q$ as a special case.** With $E_t = E_r = 1$: ratio $= 2^{-[(C_{t,T} - C_{r,T}) - (C_{t,K} - C_{r,K})]} = 2^{-\Delta\Delta C_q}$.[^livak]
- **Several reference genes.** With $k$ reference genes, the normalization factor is the geometric mean $\mathrm{NF} = \big(\prod_{j=1}^{k} Q_{r_j}\big)^{1/k}$,[^vandesompele] and ratio $= Q_t/\mathrm{NF}$. On the log scale, $\log \mathrm{NF}$ is the arithmetic mean of the $\log Q_{r_j}$: a gene that drifts by a factor $f$ moves NF by only $f^{1/k}$ (Exercise 4).
- **Uncertainty.** With $n_K$ and $n_T$ biological replicates of $\Delta C_q$ (sample standard deviations $s_K$, $s_T$), $\widehat{\Delta\Delta C_q} \pm t_{0.975,\,\nu}\sqrt{s_K^2/n_K + s_T^2/n_T}$ is a confidence interval in cycles, with $\nu = n_K + n_T - 2$ when the variances are similar ([[Student's t-Test]]). Applying $x \mapsto 2^{-x}$ to its ends gives an **asymmetric** interval for the fold change.

## Computational representation

A simulated reaction (invented parameters: exponential growth that slows as product accumulates, a different plateau height in each well, Gaussian read noise) and a $C_q$ caller, standard library only:

```python
import math
import random


def amplification_curve(n0: float, efficiency: float = 0.95, cycles: int = 40, capacity: float = 1e11,
                        background: float = 100.0, gain: float = 1e-8, noise: float = 0.5, seed: int = 0):
    """Invented model: product grows by 1 + E(1 - N/capacity) per cycle (exponential, then plateau);
    fluorescence = background + gain * N + Gaussian noise. Returns cycles 1..cycles."""
    rng = random.Random(seed)
    n, fluorescence = n0, []
    for _ in range(cycles):
        n *= 1 + efficiency * (1 - n / capacity)
        fluorescence.append(background + gain * n + rng.gauss(0, noise))
    return fluorescence


def quantification_cycle(fluorescence: list[float], threshold: float, baseline=range(2, 12)) -> float:
    """Subtract the mean of baseline cycles (3-12), then interpolate on a log scale
    the fractional cycle at which the signal first crosses the threshold."""
    base = sum(fluorescence[i] for i in baseline) / len(baseline)
    f = [v - base for v in fluorescence]
    for i in range(1, len(f)):
        if f[i - 1] < threshold <= f[i]:             # list index i is cycle i + 1
            lo = max(f[i - 1], 1e-9)
            return i + (math.log(threshold) - math.log(lo)) / (math.log(f[i]) - math.log(lo))
    return float("nan")


# three wells of a tenfold dilution series; plateau heights differ between wells (invented)
wells = [(1e4, 1.0e11), (1e3, 0.7e11), (1e2, 1.2e11)]
curves = [amplification_curve(n0, capacity=cap, seed=k) for k, (n0, cap) in enumerate(wells)]
for threshold in (5, 20, 100, 600):
    cqs = [quantification_cycle(c, threshold) for c in curves]
    print(f"threshold {threshold:>3}: Cq " + "  ".join(f"{v:5.2f}" for v in cqs)
          + f"   steps {cqs[1] - cqs[0]:.2f} {cqs[2] - cqs[1]:.2f}")
print(f"expected step for tenfold at E = 0.95: {math.log(10) / math.log(1.95):.2f}")
```

```text
threshold   5: Cq 16.21  19.58  23.16   steps 3.37 3.58
threshold  20: Cq 18.33  21.71  25.22   steps 3.38 3.51
threshold 100: Cq 20.78  24.26  27.66   steps 3.48 3.40
threshold 600: Cq 24.03  28.14  30.79   steps 4.11 2.65
expected step for tenfold at E = 0.95: 3.45
```

At thresholds 20 and 100 (exponential phase) the tenfold steps are close to the expected 3.45 cycles; at 5 the read noise blurs them; at 600 the curves are bending into plateaus of different heights and the steps (4.11, 2.65) are wrong. The absolute $C_q$ depends on the threshold; differences do not, as long as the threshold is in the exponential window. Interpolating on a log scale follows from the exponential model: between two cycles, $\log F$ is linear in $c$.

## Worked example

> [!example] Relative expression with two reference genes (invented mean Cq values)
> | | target | ref1 | ref2 |
> |---|---|---|---|
> | control | 25.0 | 18.0 | 21.0 |
> | treated | 22.6 | 18.3 | 20.9 |
> | efficiency $E$ (standard curve) | 0.92 | 0.98 | 0.95 |
>
> 1. **$2^{-\Delta\Delta C_q}$ with ref1 only.** $\Delta C_q$: control $25.0 - 18.0 = 7.0$, treated $22.6 - 18.3 = 4.3$; $\Delta\Delta C_q = -2.7$; ratio $2^{2.7} = 6.50$.
> 2. **Per-gene changes with their efficiencies.** $Q_t = 1.92^{25.0 - 22.6} = 4.785$, $Q_{r1} = 1.98^{18.0 - 18.3} = 0.815$, $Q_{r2} = 1.95^{21.0 - 20.9} = 1.069$.
> 3. **Efficiency-corrected, ref1 only.** $4.785 / 0.815 = 5.87$: the 92 % target efficiency lowers the estimate from 6.50.
> 4. **Geometric mean of two references.** $\mathrm{NF} = \sqrt{0.815 \times 1.069} = 0.933$; ratio $4.785 / 0.933 = 5.13$.
> 5. **Read the spread.** The same data give 6.50, 5.87 or 5.13 depending on two choices (efficiency correction, reference genes): report both choices with the result.[^miqe] The code:
> ```python
> import math
>
> cq = {"control": {"target": 25.0, "ref1": 18.0, "ref2": 21.0},
>       "treated": {"target": 22.6, "ref1": 18.3, "ref2": 20.9}}      # invented means
> eff = {"target": 0.92, "ref1": 0.98, "ref2": 0.95}                   # from standard curves
> ddcq = (cq["treated"]["target"] - cq["treated"]["ref1"]) - (cq["control"]["target"] - cq["control"]["ref1"])
> print(f"2^-ddCq with ref1 only: ddCq = {ddcq:.1f}, ratio {2 ** -ddcq:.2f}")
> change = {g: (1 + eff[g]) ** (cq["control"][g] - cq["treated"][g]) for g in eff}
> print({g: round(v, 3) for g, v in change.items()})
> nf = math.prod(change[g] for g in ("ref1", "ref2")) ** 0.5
> print(f"efficiency-corrected, ref1 only: {change['target'] / change['ref1']:.2f}; "
>       f"geometric mean of ref1, ref2: NF {nf:.3f}, ratio {change['target'] / nf:.2f}")
> ```
> ```text
> 2^-ddCq with ref1 only: ddCq = -2.7, ratio 6.50
> {'target': 4.785, 'ref1': 0.815, 'ref2': 1.069}
> efficiency-corrected, ref1 only: 5.87; geometric mean of ref1, ref2: NF 0.933, ratio 5.13
> ```

## Limitations and biases

> [!warning] Where a Cq can mislead
> - **Efficiency.** Converting cycles with base 2 when the true efficiency is lower overestimates ratios, more so for large $\Delta C_q$ ([[Exponential Growth#Deeper (L2)]]); the $2^{-\Delta\Delta C_q}$ method assumes near-100 % and similar efficiencies.[^livak]
> - **Reference genes.** A reference gene that responds to the treatment turns its own change into a false change of the target; the method assumes it does not, and normalizing to several validated genes reduces the risk.[^livak][^vandesompele]
> - **Specificity.** A dye reports any double-stranded product: primer dimers and genomic DNA amplicons add signal. Melt curves, NTC and no-RT controls detect them.[^miqe]
> - **Low template.** Near the detection limit, which molecules enter a well and which get copied in early cycles are random, so replicate $C_q$ values spread ([[Exponential Growth#Advanced (L3)]]); late $C_q$ values close to the NTC are not quantitative.
> - **Upstream steps.** RNA quality and reverse transcription are part of the measurement: a different RT yield between samples is a change of $C_q$ that no PCR analysis can remove ([[Reverse Transcription]]).

## Common misconceptions

> [!warning] "A lower Cq means less expression"
> The opposite: more template crosses the threshold earlier. And a $C_q$ is a logarithm: a gene at $C_q$ 20 is not "twice" a gene at $C_q$ 40; with doubling it has about $2^{20}$ times more template (if both assays had equal efficiency and threshold, which different genes do not).

> [!warning] "Average the fold changes of the replicates"
> Fold changes are on a multiplicative scale: the mean of 0.5 and 2 is 1.25, although the two changes cancel. Average and test $\Delta C_q$ (log scale), then convert; the result is a geometric mean of fold changes.

> [!warning] "A housekeeping gene is stable by definition"
> Stability must be shown for each tissue and treatment; the $2^{-\Delta\Delta C_q}$ result is only as good as this assumption.[^livak][^vandesompele]

> [!warning] "The plateau shows how much template there was"
> End-point signal depends on when and how each reaction runs out of reagents: wells with the same starting amount can plateau at different heights (Computational representation). Quantification uses the exponential phase.

## History and variants

- **Relative quantification methods, 2001.** Livak and Schmittgen derived the $2^{-\Delta\Delta C_T}$ method and its assumptions;[^livak] Pfaffl published an efficiency-corrected model the same year.[^pfaffl]
- **Multiple reference genes, 2002.** Vandesompele and colleagues proposed normalizing to the geometric mean of several internal control genes (geNorm).[^vandesompele]
- **Reporting, 2009.** The MIQE guidelines set the minimum information for publishing qPCR experiments and recommended the term $C_q$.[^miqe]
- **Absolute quantification** reads unknown samples off a standard curve of known copy numbers instead of comparing them with a calibrator ([[Exponential Growth#Worked example]]).

## Advanced (L3)

- **Efficiency per well.** The slope of $\log F$ in the exponential window of each curve estimates its own efficiency without a dilution series ([[Exponential Growth#Computational representation]]); comparing it with the standard-curve estimate detects inhibition in individual samples.
- **Design of the experiment.** Technical replicates (wells) estimate pipetting noise; only biological replicates support a claim about the condition ([[Pseudoreplication]]). Plate effects can be confounded with groups if all controls share one plate: spread samples across plates.
- **Choosing reference genes from data.** Genes with stable expression across the samples of interest can be selected from RNA-seq data of the same system; geNorm-type analyses rank candidates by the stability of their pairwise expression ratios.[^vandesompele]
- **Beyond $\Delta\Delta C_q$.** Linear models on $C_q$ values (gene, sample, plate effects) generalize the subtraction scheme to many genes, plates and conditions ([[Linear Models]]).

## Exercises

> [!question] Exercise 1 (L2)
> Dye-based RT-qPCR plate: sample wells have $C_q$ 24.1 with one melt peak at 84.5 °C; the NTC has $C_q$ 35.8 with a melt peak at 75 °C; the no-RT control of the same RNA has $C_q$ 31.2. Is the assay usable? Quantify the genomic DNA contribution.

> [!success]- Solution
> The NTC signal is a primer dimer (lower, separate melt peak, as in the melt-curve figure), not contamination with the amplicon: acceptable, as long as sample wells show only the 84.5 °C peak.[^miqe] The no-RT control crosses $31.2 - 24.1 = 7.1$ cycles later, so genomic DNA contributes about $2^{-7.1} \approx 0.7\,\%$ of the template (with doubling): negligible for most purposes. Had no-RT been only 2 cycles behind, a quarter of the signal would come from DNA.

> [!question] Exercise 2 (L2)
> Baseline-subtracted fluorescence (invented) for cycles 18 to 26: 0.2, 0.1, 0.3, 0.6, 1.4, 2.9, 5.6, 11.0, 21.3. With the threshold at 10, compute the $C_q$ by log-linear interpolation. Check the exponential behaviour of the last points.

> [!success]- Solution
> The crossing lies between cycle 24 (5.6) and cycle 25 (11.0): $C_q = 24 + \dfrac{\ln 10 - \ln 5.6}{\ln 11.0 - \ln 5.6} = 24 + \dfrac{0.580}{0.675} = 24.86$ (Python: `24.85882664545949`). From 5.6 to 11.0 to 21.3 the ratio is about 1.96 per cycle: efficiency about 96 %, exponential phase, a valid place for the threshold.

> [!question] Exercise 3 (L2)
> In the worked example, which result would you report, and what else must the report state? What would $2^{-\Delta\Delta C_q}$ with ref2 only give?

> [!success]- Solution
> The efficiency-corrected ratio normalized to both references, 5.13, if both references were validated as stable and the efficiencies come from good standard curves. The report must give the efficiencies (slope, $r^2$, range), the reference genes and how their stability was checked, the number of biological replicates and the method of calculation.[^miqe][^vandesompele] With ref2 only: $\Delta C_q$ control $= 4.0$, treated $= 1.7$, $\Delta\Delta C_q = -2.3$, ratio $2^{2.3} \approx 4.92$. The spread between 4.92 and 6.50 comes from the two reference genes moving in opposite directions.

> [!question] Exercise 4 (L3, Python)
> A target truly increases 4-fold. Of three reference genes, ref2 secretly drops 2-fold with the treatment. Compute the estimated ratio when normalizing to ref1, to ref2, to the geometric mean of ref1 and ref2, and of all three.

> [!success]- Solution
> ```python
> import math
>
> true_target = 4.0
> refs = {"ref1": 1.0, "ref2": 0.5, "ref3": 1.0}     # invented true changes of the reference genes
> for chosen in (["ref1"], ["ref2"], ["ref1", "ref2"], ["ref1", "ref2", "ref3"]):
>     nf = math.prod(refs[g] for g in chosen) ** (1 / len(chosen))
>     print(chosen, round(true_target / nf, 2))
> ```
> ```text
> ['ref1'] 4.0
> ['ref2'] 8.0
> ['ref1', 'ref2'] 5.66
> ['ref1', 'ref2', 'ref3'] 5.04
> ```
> One unstable reference doubles the answer; averaging dilutes its error to $2^{1/k}$ (1.41 with two genes, 1.26 with three) but does not remove it. Averaging helps; validating stability is what fixes the problem.[^vandesompele]

> [!question] Exercise 5 (L3, Python)
> Three biological replicates per group (invented $\Delta C_q$ = target − reference): control 7.1, 6.8, 7.3; treated 4.0, 4.6, 4.4. Estimate $\Delta\Delta C_q$ with a 95 % confidence interval, convert to a fold change, and test the difference.

> [!success]- Solution
> ```python
> import math
> from statistics import mean, stdev
> from scipy import stats
>
> d_control = [7.1, 6.8, 7.3]      # invented dCq (target - reference), biological replicates
> d_treated = [4.0, 4.6, 4.4]
> diff = mean(d_treated) - mean(d_control)
> se = math.sqrt(stdev(d_control) ** 2 / 3 + stdev(d_treated) ** 2 / 3)
> t = stats.t.ppf(0.975, df=4)
> lo, hi = diff - t * se, diff + t * se
> print(f"ddCq {diff:.2f}, SE {se:.3f}, t {t:.3f}, CI [{lo:.2f}, {hi:.2f}]")
> print(f"fold change {2 ** -diff:.2f}, CI [{2 ** -hi:.2f}, {2 ** -lo:.2f}]")
> res = stats.ttest_ind(d_treated, d_control)
> print(f"Student t = {res.statistic:.2f}, p = {res.pvalue:.5f}")
> ```
> ```text
> ddCq -2.73, SE 0.229, t 2.776, CI [-3.37, -2.10]
> fold change 6.65, CI [4.28, 10.32]
> Student t = -11.96, p = 0.00028
> ```
> The interval is symmetric in cycles and asymmetric in fold change (4.28 to 10.32 around 6.65), because $2^{-x}$ is convex. With equal group sizes, this standard error equals the pooled one of the Student test, which is why the test statistic is $-2.73/0.229 \approx -11.96$. Base 2 assumes doubling; with measured efficiencies, convert with $1 + E$ instead.

## Mastery checklist

- [ ] 1 Recognized: I can say what qPCR measures, what a $C_q$ is and what the NTC, no-RT and reference genes are for.
- [ ] 2 Understood: I can explain why $C_q$ is a logarithm of the starting amount, where to place a threshold, how dye and probe chemistries differ and what a melt curve shows.
- [ ] 3 Practiced: I can compute $C_q$ from a curve, $2^{-\Delta\Delta C_q}$, efficiency-corrected ratios with several reference genes, and a confidence interval on the log scale.
- [ ] 4 Applied: I analysed a real plate export (raw curves, standard curve, controls) and validated an RNA-seq result with it.
- [ ] 5 Explained: I can explain how efficiency, reference-gene instability, genomic DNA and low template bias a result, and what MIQE requires to make it checkable.

## References

[^livak]: [[Livak 2001 - Analysis of Relative Gene Expression Data Using Real-Time Quantitative PCR]], *Methods* 25(4):402-408 (exponential model, threshold cycle, $2^{-\Delta\Delta C_T}$ and its assumptions).
[^miqe]: [[Bustin 2009 - The MIQE Guidelines]], *Clinical Chemistry* 55(4):611-622 (the $C_q$ term and the RDML standard; calibration items: slope, efficiency, $r^2$, linear dynamic range; detection chemistry, controls and specificity checks, cited at paper level).
[^pfaffl]: [[Pfaffl 2001 - A New Mathematical Model for Relative Quantification in Real-Time RT-PCR]], *Nucleic Acids Research* 29(9):e45 (ratio from efficiencies and crossing-point deviations, without calibration curve).
[^vandesompele]: [[Vandesompele 2002 - Accurate Normalization of Real-Time Quantitative RT-PCR Data by Geometric Averaging of Multiple Internal Control Genes]], *Genome Biology* 3(7):research0034.
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of DNA structure (higher melting temperature of G-C-rich DNA).
