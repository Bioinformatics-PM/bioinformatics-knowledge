---
aliases:
  - Control (Experimental)
  - Positive Control
  - Negative Control
  - Vehicle Control
  - Spike-In Control
  - Témoin expérimental
tags:
  - type/concept
  - domain/scientific-practice
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Controlled Experiment]]"
  - "[[Causality]]"
  - "[[Measurement Error]]"
related:
  - "[[Blinding]]"
  - "[[Randomization]]"
  - "[[Confounding]]"
  - "[[Quantitative Polymerase Chain Reaction]]"
  - "[[Count Normalization]]"
  - "[[Size Factor Estimation]]"
  - "[[Batch Effect]]"
  - "[[Technical Replicate]]"
projects: []
sources:
  - "[[Introductory Statistics (OpenStax)]]"
  - "[[Experimental Design for Laboratory Biologists (Lazic)]]"
  - "[[Jiang 2011 - Synthetic Spike-In Standards for RNA-Seq Experiments]]"
  - "[[Brennecke 2013 - Accounting for Technical Noise in Single-Cell RNA-Seq Experiments]]"
  - "[[Lovén 2012 - Revisiting Global Gene Expression Analysis]]"
  - "[[Anders 2010 - Differential Expression Analysis for Sequence Count Data]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
---

# Experimental Control

> [!abstract]
> A control is a sample run alongside the real ones whose result you already know, chosen so that its outcome rules out one specific alternative explanation: "it would have happened anyway", "the solvent did it", "the assay could not have seen it", "the samples were measured differently".

## Definition

An **experimental control** is a condition or sample processed in parallel with the treated samples, identical except for a known feature, and whose expected result is known in advance. A **negative control** omits the active factor (no treatment, a placebo or the vehicle alone) and shows what happens without it; a **positive control** receives a treatment known to produce the effect and shows that the assay can detect one.[^stat1][^lazic] A **spike-in control** is a known quantity of exogenous material added to every sample, so that differences in its measured signal reveal technical differences between samples.[^jiang] Each control tests one assumption on which the interpretation of the result depends.

## Why it matters

- **Every omics protocol carries controls.** qPCR plates hold no-template and no-reverse-transcription reactions ([[Quantitative Polymerase Chain Reaction]]); RNA-seq libraries can carry the ERCC spike-ins, 96 synthetic RNAs of known concentration used to measure sensitivity, accuracy and biases.[^jiang]
- **Spike-ins underpin single-cell noise models.** The technical variability expected at each mean expression can be fitted on spike-ins, and genes more variable than that are candidates for real biological variation ([[Highly Variable Gene]]).[^brennecke]
- **A missing control can change the biology.** Standard normalization assumes the same total mRNA per cell; cells with high c-Myc can contain two to three times more RNA, a global increase that conventional analysis masks and spike-ins reveal.[^loven] The simulation below reproduces the effect.
- **Controls must be concurrent.** A control processed on another day or in another batch differs from the treated samples by the batch as well as the treatment ([[Batch Effect]]).[^leek]

## Core (L2)

### What each control rules out

| Control | What it is | Rules out | Example |
|---|---|---|---|
| Negative (untreated) | units without the treatment | "the outcome happens anyway" (baseline, background) | wild-type cells next to the knockout |
| Vehicle | the delivery medium alone | "the solvent or the delivery did it" | cells given DMSO only, when the drug is dissolved in DMSO |
| Non-targeting reagent | the same kind of reagent without the specific target | "any reagent of this kind does it" | control siRNA or guide RNA against no gene |
| Placebo, sham | an inert treatment that mimics the procedure | the effect of being treated or handled; with [[Blinding]], expectation effects[^stat1] | sham surgery; placebo pill |
| Positive | a treatment known to work | "the assay could not have detected an effect" (false negative) | a known activator of the reporter |
| Blank, no-template | the assay without any sample material | contamination, reagent signal | qPCR well without template |
| Spike-in | a known amount of foreign molecules in every sample | technical differences between samples; non-linearity of the signal[^jiang] | ERCC RNAs added to each RNA sample |

The **vehicle** is the most often forgotten. If a drug is dissolved in DMSO, the treated cells received drug plus DMSO, so the comparison that isolates the drug is drug plus DMSO against DMSO alone, not against untreated cells. Untreated cells may be added to show the vehicle's own effect.

### Reading results with controls

A positive control and a negative control together bracket the result:

| Positive control | Negative control | Treated differs from negative | Conclusion |
|---|---|---|---|
| signal | clean | yes | an effect of the treatment |
| signal | clean | no | no effect large enough for this assay to detect |
| no signal | clean | no | the assay failed: the null result means nothing |
| any | signal | any | contamination or artifact: fix before interpreting |

The third row is why positive controls matter most when the treatment seems to do nothing. A negative result without a positive control cannot distinguish "no effect" from "an assay that detects nothing".

### Spike-in controls

The ERCC spike-ins were made by in vitro transcription of synthetic sequences or of DNA from *Bacillus subtilis* and the archaeon *Methanocaldococcus jannaschii*, vary in length and GC content, span a wide range of concentrations, and share minimal sequence homology with transcripts of sequenced eukaryotes, so their reads are told apart from the sample's.[^jiang] Because their input is known, they answer three questions that endogenous genes cannot:

1. **Is the signal linear in input?** Read density was linear with RNA input over the detection range.[^jiang]
2. **What is the technical noise?** Spike-in counts vary only for technical reasons: in the original study, more than pure Poisson sampling predicts.[^jiang] Fitted against the mean, this noise is the null model for gene variability in single cells.[^brennecke]
3. **Did the total amount change?** Added in proportion to cell number, spike-ins measure endogenous mRNA per cell instead of per sequenced read (Advanced).[^loven]

A spike-in sees only the steps after it was added: added to purified RNA, it says nothing about extraction yield.

## Advanced (L3)

**Normalization is a hidden control assumption.** Median-of-ratios size factors divide each sample by the median ratio of its counts to a per-gene reference, an estimate that stays reasonable as long as no more than half of the genes are differentially expressed.[^anders] When **every** gene doubles per cell and each library is sequenced to the same depth, the shares of reads are unchanged: endogenous genes alone cannot see the change, and normalization on them reports none. Spike-ins added per cell drop to half their share of reads in the doubled samples, and size factors computed on them restore the per-cell fold change (simulation). This is the c-Myc case.[^loven]

**Spike-ins have limits.** They are naked RNAs that skip the cell, so they do not report lysis or extraction efficiency; their measurement shows the same protocol biases with GC content and length as endogenous transcripts;[^jiang] and the global comparison works only if they were added in proportion to cell number, information that most public datasets lack.[^loven]

**Controls are units too.** A control is a treatment level: it needs the same replication, randomization and processing as the treated arm. Three treated cultures and one control culture are not a balanced design, and a control from last month's batch is confounded with the batch.[^leek][^lazic]

## Mathematical representation

Let $m_{gj}$ be the number of molecules of endogenous gene $g$ in sample $j$, $m_{sj}$ that of spike-in $s$, and $D$ the number of reads per library. With proportional sampling of molecules,

$$E[K_{gj}] = D\,\frac{m_{gj}}{M_j}, \qquad M_j = \sum_{g} m_{gj} + \sum_{s} m_{sj},$$

where $K_{gj}$ is the read count. Suppose the treated samples have $m_{gj} = c\,m_{g0}$ for every gene (a global factor $c$) and the same spike-in amounts $m_s$. If spike-ins are a small share of the molecules, $M_j \approx c \sum_g m_{g0}$, so

- endogenous counts are unchanged, $E[K_{gj}] \approx D\, m_{g0} / \sum_g m_{g0}$: any normalization based on endogenous genes estimates a fold change of 1;
- spike-in counts fall by the factor $c$: their size factor $\hat s_j \propto 1/c$, and $K_{gj} / \hat s_j$ recovers the factor $c$ per cell.

> [!tip] In plain words
> Sequencing shares out a fixed number of reads: each gene receives its portion of all the molecules in the tube. With 1,000,000 reads, a gene that makes up 2 % of the molecules gets about 20,000 on average.

The median-of-ratios size factor of sample $j$ is $\hat s_j = \operatorname{median}_g \dfrac{K_{gj}}{\left(\prod_{l=1}^{J} K_{gl}\right)^{1/J}}$, over the genes (or spike-ins) with no zero count, $J$ being the number of samples.[^anders]

## Computational representation

The interpretation table as a function:

```python
def interpret(positive_ok: bool, negative_clean: bool, treated_differs: bool) -> str:
    """Read a treatment result in the light of its positive and negative controls."""
    if not negative_clean:
        return "signal without the active factor: contamination or artifact, fix before reading"
    if not positive_ok:
        return "assay did not detect a known effect: a null result is uninterpretable"
    return "effect of the treatment" if treated_differs else "no effect large enough for this assay to detect"


for pos, neg, trt in [(True, True, True), (True, True, False), (False, True, False), (True, False, True)]:
    print(f"positive ok={pos!s:5} negative clean={neg!s:5} treated differs={trt!s:5} -> {interpret(pos, neg, trt)}")
```

```text
positive ok=True  negative clean=True  treated differs=True  -> effect of the treatment
positive ok=True  negative clean=True  treated differs=False -> no effect large enough for this assay to detect
positive ok=False negative clean=True  treated differs=False -> assay did not detect a known effect: a null result is uninterpretable
positive ok=True  negative clean=False treated differs=True  -> signal without the active factor: contamination or artifact, fix before reading
```

A global doubling of mRNA per cell, invented RNA-seq data with NumPy: 2,000 genes, 50 spike-ins added in the same amount to each sample (same cell number), every library sequenced to 10 million reads.

```python
import numpy as np

rng = np.random.default_rng(7)
n_genes, n_spikes = 2_000, 50
per_cell = rng.lognormal(mean=3, sigma=1.5, size=n_genes)   # invented mRNA per cell
spike_amount = rng.lognormal(mean=3, sigma=1.5, size=n_spikes)
fold = np.array([1, 1, 1, 2, 2, 2])          # samples 4-6: twice the mRNA of EVERY gene
depth = 10_000_000                            # each library sequenced to the same depth

counts = []
for f in fold:
    molecules = np.concatenate([per_cell * f, spike_amount])  # same cell number, same spike-in volume
    counts.append(rng.poisson(depth * molecules / molecules.sum()))
counts = np.array(counts).T                   # rows = genes then spike-ins, columns = samples
genes, spikes = counts[:n_genes], counts[n_genes:]


def median_of_ratios(c):
    """Size factor per sample: median ratio to the per-row geometric mean (rows with zeros dropped)."""
    keep = (c > 0).all(axis=1)
    log_c = np.log(c[keep])
    return np.exp(np.median(log_c - log_c.mean(axis=1, keepdims=True), axis=0))


print("spike-in share of reads:", np.round(spikes.sum(0) / counts.sum(0), 4))
for name, sf in (("endogenous genes", median_of_ratios(genes)), ("spike-ins", median_of_ratios(spikes))):
    norm = genes / sf
    lfc = np.log2(norm[:, 3:].mean(1) + 1) - np.log2(norm[:, :3].mean(1) + 1)
    print(f"size factors from {name:16s}: {np.round(sf, 2)} -> median log2 fold change {np.median(lfc):+.2f}")
```

```text
spike-in share of reads: [0.021  0.021  0.0209 0.0105 0.0106 0.0106]
size factors from endogenous genes: [0.99 0.99 0.99 1.01 1.01 1.01] -> median log2 fold change +0.00
size factors from spike-ins       : [1.41 1.41 1.4  0.71 0.71 0.71] -> median log2 fold change +1.00
```

The endogenous size factors are all about 1: the doubling has vanished. The spike-ins' share of reads halves in the treated samples, and normalizing on them gives the true log2 fold change of 1.

## Worked example

> [!example] Controls for a knockdown experiment (invented design)
> Question: does knocking down gene *X* with an siRNA reduce the expression of a luciferase reporter?
> 1. **Negative, non-targeting:** cells transfected with a control siRNA against no gene. Rules out "transfection and RNA interference machinery alone lower the reporter". This, not untransfected cells, is the comparison for the effect of *X*.
> 2. **Untransfected cells:** show the effect of transfection itself; optional for the main question.
> 3. **Positive control:** an siRNA against the luciferase gene itself. If the reporter does not fall, the assay or the transfection failed, and a null result for *X* means nothing.
> 4. **Check of the manipulation:** qPCR of *X* mRNA in each culture. Without it, "no effect" could mean "no knockdown".
> 5. **Blank wells:** medium only, for background luminescence.
> 6. **Replication and order:** each arm in independently transfected cultures, randomized on the plate and processed together ([[Experimental Unit]], [[Randomization]]).
>
> Reading: if the positive control drops the signal by 90 %, blanks are at background, *X* mRNA falls in the targeted cultures and the reporter is unchanged versus non-targeting, the experiment supports "knocking down *X* does not lower this reporter by an amount this assay can detect".

## Common misconceptions

> [!warning] "Untreated cells are the negative control for a drug"
> If the drug is delivered in a solvent, the treated cells differ from untreated ones by drug and solvent. The vehicle control isolates the drug; untreated cells only add information about the vehicle.

> [!warning] "A positive control is needed only when you expect a positive result"
> It is most needed when the result is negative: without it, an assay that cannot detect anything and a treatment that does nothing give the same data.

> [!warning] "Spike-ins correct every technical difference"
> They report only the steps after their addition, they share the protocol's biases with GC content and length,[^jiang] and they reveal global changes only if added per cell.[^loven] They are a measurement, with its own noise, not ground truth.

> [!warning] "A control from an earlier experiment will do"
> Historical controls differ from the treated samples by date, reagent lot and operator as well as treatment; when batch and condition coincide, their effects cannot be separated.[^leek]

## Exercises

> [!question] Exercise 1 (L2)
> A compound dissolved in ethanol is tested on the growth of a bacterial strain, measured by optical density. List the controls you would include and what each rules out.

> [!success]- Solution
> Ethanol alone at the same final concentration (vehicle: rules out an effect of ethanol); untreated cultures (shows the vehicle's own effect); a known antibiotic (positive: shows that growth inhibition is detectable in this assay); medium without bacteria (blank: background optical density and contamination). All in replicate cultures processed in parallel.

> [!question] Exercise 2 (L2)
> For each outcome, say what you conclude. (a) The positive control shows no effect, the treatment shows no effect. (b) The no-template qPCR well amplifies. (c) The positive control works, the vehicle and the treatment give the same result.

> [!success]- Solution
> (a) The assay failed: no conclusion about the treatment. (b) Contamination or primer artifacts: the plate cannot be interpreted until the source is removed. (c) No effect detectable by this assay at this dose, a valid negative result, whose size is limited by the assay's precision and the number of replicates ([[Statistical Power]]).

> [!question] Exercise 3 (L2)
> ERCC spike-ins are added to purified RNA before library preparation. Which differences between samples can they reveal, and which not?

> [!success]- Solution
> They reveal differences arising in the steps after addition: library preparation efficiency, the linearity of read counts with input, sequencing depth and the technical noise of counting.[^jiang] They cannot reveal differences in cell lysis, RNA extraction yield or degradation before addition, and they reflect the amount of RNA per cell only if they were added per cell, not per microgram of RNA.

> [!question] Exercise 4 (L3, Python)
> Rerun the simulation with only 30 % of the genes doubled and the rest unchanged. Do the two normalizations now agree? Why?

> [!success]- Solution
> ```python
> # Only the first 600 genes (30 %) double; the other 70 % are unchanged.
> changed = np.zeros(n_genes, bool)
> changed[:600] = True
> counts2 = []
> for f in fold:
>     molecules = np.concatenate([per_cell * np.where(changed, f, 1), spike_amount])
>     counts2.append(rng.poisson(depth * molecules / molecules.sum()))
> counts2 = np.array(counts2).T
> genes2, spikes2 = counts2[:n_genes], counts2[n_genes:]
> for name, sf in (("endogenous genes", median_of_ratios(genes2)), ("spike-ins", median_of_ratios(spikes2))):
>     norm = genes2 / sf
>     lfc = np.log2(norm[:, 3:].mean(1) + 1) - np.log2(norm[:, :3].mean(1) + 1)
>     print(f"{name:16s}: median log2FC unchanged genes {np.median(lfc[~changed]):+.2f}, "
>           f"changed genes {np.median(lfc[changed]):+.2f}")
> ```
> Output: `endogenous genes: median log2FC unchanged genes -0.03, changed genes +0.97`, then `spike-ins       : median log2FC unchanged genes -0.00, changed genes +1.00`. They nearly agree: with most genes unchanged, the median ratio is set by unchanged genes, the assumption of median-of-ratios holds,[^anders] and the residual bias of $-0.03$ is the small composition shift from the 30 %. Spike-ins matter when the majority of genes move in the same direction.

> [!question] Exercise 5 (L3)
> A lab adds spike-ins at a fixed amount per microgram of total RNA instead of per number of cells. Can it detect a global doubling of mRNA per cell? Write the expected spike-in share of reads in both cases.

> [!success]- Solution
> Per microgram of RNA, the spike-in amount scales with total RNA, $m_s \propto c$, so the share $m_s / M_j$ is the same in all samples and the global factor cancels: the lab reimposes the equal-total assumption and cannot detect the doubling. Per cell, $m_s$ is constant and its share falls as $1/c$, which is what reveals the change (Mathematical representation).[^loven]

## Mastery checklist

- [ ] 1 Recognized: I can name positive, negative, vehicle, blank and spike-in controls.
- [ ] 2 Understood: I can say which alternative explanation each control rules out and read a result from its controls.
- [ ] 3 Practiced: I can design the controls of a drug, knockdown or qPCR experiment and simulate spike-in normalization.
- [ ] 4 Applied: I checked the controls of a real dataset (spike-ins, blanks, vehicle samples) before analyzing it, and normalized with spike-ins where the design justified it.
- [ ] 5 Explained: I can explain why normalization hides global changes, what spike-ins cannot see, and why controls need the same replication and processing as treatments.

## References

[^stat1]: [[Introductory Statistics (OpenStax)]], 2nd ed., ch. 1 "Sampling and Data", experimental design (control group, placebo, blinding).
[^lazic]: [[Experimental Design for Laboratory Biologists (Lazic)]], material on controlling biological and technical sources of bias.
[^jiang]: [[Jiang 2011 - Synthetic Spike-In Standards for RNA-Seq Experiments]], Jiang L et al., *Genome Research* 21(9):1543-1551.
[^brennecke]: [[Brennecke 2013 - Accounting for Technical Noise in Single-Cell RNA-Seq Experiments]], Brennecke P et al., *Nature Methods* 10:1093-1095.
[^loven]: [[Lovén 2012 - Revisiting Global Gene Expression Analysis]], Lovén J et al., *Cell* 151(3):476-482.
[^anders]: [[Anders 2010 - Differential Expression Analysis for Sequence Count Data]], Anders S, Huber W, *Genome Biology* 11(10):R106 (median-of-ratios size factors).
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], Leek JT et al., *Nature Reviews Genetics* 11(10):733-739.
