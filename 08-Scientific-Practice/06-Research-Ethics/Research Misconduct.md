---
aliases:
  - Scientific Misconduct
  - Scientific Fraud
  - FFP
  - Fabrication, Falsification and Plagiarism
  - Fraude scientifique
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Research Integrity]]"
  - "[[Empirical Evidence]]"
  - "[[Scientific Paper]]"
related:
  - "[[Plagiarism]]"
  - "[[Questionable Research Practice]]"
  - "[[Retraction]]"
  - "[[Data Integrity]]"
  - "[[Peer Review]]"
  - "[[Reproducibility Crisis]]"
  - "[[Gel Electrophoresis]]"
  - "[[Correlation]]"
projects: []
sources:
  - "[[Office of Research Integrity]]"
  - "[[ALLEA European Code of Conduct for Research Integrity]]"
  - "[[On Being a Scientist (National Academies)]]"
  - "[[Fanelli 2009 - How Many Scientists Fabricate and Falsify Research - A Systematic Review and Meta-Analysis of Survey Data]]"
  - "[[Bik 2016 - The Prevalence of Inappropriate Image Duplication in Biomedical Research Publications]]"
  - "[[Committee on Publication Ethics]]"
---

# Research Misconduct

> [!abstract]
> Research misconduct is fabricating data, falsifying data or plagiarizing, the three most serious breaches of research integrity; duplicated or edited images and impossible data patterns are how it is most often detected.

## Definition

In the US federal definition, **research misconduct** means fabrication, falsification or plagiarism (FFP) in proposing, performing or reviewing research, or in reporting research results:[^ori]

- **Fabrication**: making up data or results and recording or reporting them.
- **Falsification**: manipulating research materials, equipment or processes, or changing or omitting data or results, so that the research is not accurately represented in the research record.
- **Plagiarism**: appropriating another person's ideas, processes, results or words without giving appropriate credit ([[Plagiarism]]).

Misconduct does not include honest error or differences of opinion. A finding requires a significant departure from the accepted practices of the research community, committed intentionally, knowingly or recklessly, and proven by a preponderance of the evidence.[^ori] The European code also names FFP as the most serious violations of research integrity.[^allea]

## Why it matters

- **Bioinformaticians reuse published data.** A fabricated dataset in a public archive contaminates every meta-analysis, benchmark and training set built on it.
- **Bioinformaticians are in a position to falsify.** Dropping samples without reporting them, editing a count matrix or a VCF by hand, or rerunning until the result fits are falsification when they misrepresent the record. Scripted, version-controlled analyses make such edits visible ([[Computational Reproducibility]]).
- **Bioinformaticians can detect it.** Duplicate detection, correlation and hashing, the same tools used on sequences, find copied images and copied data.

## Core (L2)

### FFP with lab and computational examples

| Type | Wet-lab example | Computational example |
|---|---|---|
| Fabrication | Reporting a replicate that was never run | Presenting simulated data as measured; reporting a benchmark run that never happened |
| Falsification | Cropping a gel ([[Gel Electrophoresis]]) to hide a band; reusing a blot image for another condition | Deleting inconvenient samples without reporting it; editing values in a results table by hand |
| Plagiarism | Copying a methods section or a figure without credit | Copying code or a pipeline without credit or against its license |

### What is not misconduct

```mermaid
flowchart LR
    A["Honest error<br/>(correct it)"] --> B["Questionable practices:<br/>selective reporting, HARKing,<br/>undisclosed flexibility"] --> C["Misconduct: FFP,<br/>intentional, knowing<br/>or reckless"]
```

Honest error and scientific disagreement are excluded.[^ori] [[Questionable Research Practice|Questionable practices]] (such as [[P-Hacking]]) are a grey zone: harmful, often unintentional, and usually handled by correction and training rather than by a misconduct finding. Recklessness counts, though: not checking is not a defence.

### How common is it?

- **Surveys.** In a meta-analysis of surveys of scientists, a pooled 1.97 % admitted having fabricated, falsified or modified data at least once, and 14.12 % reported falsification by colleagues; the author considers these estimates conservative.[^fanelli]
- **Images.** A visual screen of 20,621 papers from 40 journals (1995 to 2014) found inappropriately duplicated images in 3.8 % of them, at least half with features suggesting deliberate manipulation.[^bik]

### How manipulation is detected

Bik and colleagues classify inappropriate image duplication in three categories:[^bik]

![[image-duplication-categories.svg]]

1. **Simple duplication**: the same panel shown for two different experiments. It can come from a file mix-up, so it must be checked, not assumed to be fraud.
2. **Duplication with repositioning**: overlapping regions reused after shifting, rotating, mirroring or rescaling.
3. **Duplication with alteration**: regions copied within or between panels (stamped bands or cells), or erased with a patch.

Detection combines **visual screening** by trained eyes, as in the 2016 screen,[^bik] **computational comparison** of panels (below), **checks on the data** (numbers that independent measurements cannot produce, such as identical columns), and **requests for raw data**. When a concern reaches a journal, COPE flowcharts guide the editor: ask the authors for an explanation and the original data, then contact their institution, which investigates.[^cope] The outcome can be a correction or a [[Retraction]].

## Advanced (L3)

- **What detectors cannot see.** A duplicate leaves two copies to compare; a well-made fabricated image or a plausible invented table leaves none. Detection finds careless manipulation, so measured prevalences are lower bounds.
- **The search inflates similarity.** Sliding one panel over another and keeping the best match is a search over many offsets; the best score between independent panels is higher than a single comparison would suggest (exercise 4), the same problem as [[Multiple Testing Correction|multiple testing]]. Thresholds must be calibrated on independent panels.
- **From allegation to finding.** An allegation is first assessed, then investigated by the institution; a finding needs evidence of intent, knowledge or recklessness, not only of a duplicated panel.[^ori] Good faith matters on both sides: responding to suspected violations is a duty, and so is fairness to the accused.[^obas]

## Mathematical representation

The **normalized cross-correlation** of two image patches $a$ and $b$ of $n$ pixels, with means $\bar a$ and $\bar b$, is the [[Correlation|Pearson correlation]] of their pixel values:

$$
r(a, b) = \frac{\sum_{i=1}^{n} (a_i - \bar a)(b_i - \bar b)}{\sqrt{\sum_{i=1}^{n} (a_i - \bar a)^2 \, \sum_{i=1}^{n} (b_i - \bar b)^2}} \in [-1, 1].
$$

> [!tip] In plain words
> Remove the average brightness of each patch, then check whether the pixels go up and down together. The same pattern gives 1, unrelated patterns give about 0, and a photographic negative gives −1.

By the Cauchy-Schwarz inequality, $r = 1$ exactly when $b_i = \alpha a_i + \beta$ for some $\alpha > 0$: a panel copied and then made brighter ($\beta$) or more contrasted ($\alpha$) still scores 1. Mirroring or shifting breaks the pixel correspondence, so a detector compares $a$ with transformed versions of $b$ (flipped, shifted) and keeps the best score.

For data, the logic is probabilistic. Two independent Poisson counts with mean 50 are equal with probability $\sum_k P(K = k)^2 \approx 0.04$; 200 genes all equal by chance has probability about $0.04^{200}$, so two identical sample columns are copies, not coincidence (exercise 3).

## Computational representation

A toy detector on invented blot panels (NumPy): normalized cross-correlation for categories 1 and 2, exact tile hashing for category 3. It is a teaching model, not a forensic tool.

```python
import numpy as np

rng = np.random.default_rng(7)

def toy_blot(rng: np.random.Generator, lanes: int = 6, width: int = 12, height: int = 30) -> np.ndarray:
    """Invented grey-scale 'blot': one band per lane at a random height and intensity, plus noise."""
    img = rng.normal(0.1, 0.02, size=(height, lanes * width))
    for lane in range(lanes):
        row = int(rng.integers(4, height - 4))
        img[row - 2:row + 2, lane * width + 2:(lane + 1) * width - 2] += rng.uniform(0.4, 0.9)
    return img

def ncc(a: np.ndarray, b: np.ndarray) -> float:
    """Normalized cross-correlation (Pearson r over pixels) of two equal-size arrays."""
    a, b = a - a.mean(), b - b.mean()
    return float((a * b).sum() / np.sqrt((a * a).sum() * (b * b).sum()))

control = toy_blot(rng)                       # panel labelled "control"
treated = toy_blot(rng)                       # an honest, independent panel
reused = 1.4 * control[:, ::-1] + 0.05        # category 2: control mirrored, contrast and brightness changed
print("independent:", round(ncc(control, treated), 3))
print("reused, as shown:", round(ncc(control, reused), 3))
print("reused, after un-mirroring:", round(ncc(control, reused[:, ::-1]), 3))
```

```text
independent: 0.004
reused, as shown: 0.292
reused, after un-mirroring: 1.0
```

A reused region shifted inside a new panel is found by sliding; a region stamped inside one panel is found by hashing all small tiles and looking for exact repeats:

```python
def best_shift(a: np.ndarray, b: np.ndarray, min_overlap: int = 36) -> tuple[int, float]:
    """Horizontal shift of b against a that maximizes NCC over at least min_overlap columns."""
    best = (0, -1.0)
    for s in range(-(a.shape[1] - min_overlap), a.shape[1] - min_overlap + 1):
        lo, hi = max(0, s), min(a.shape[1], b.shape[1] + s)
        if hi - lo < min_overlap:
            continue
        best = max(best, (s, ncc(a[:, lo:hi], b[:, lo - s:hi - s])), key=lambda t: t[1])
    return best

def cloned_tiles(img: np.ndarray, k: int = 6) -> list[tuple[tuple[int, int], tuple[int, int]]]:
    """Pairs of positions whose k x k tiles are bit-for-bit identical."""
    seen, hits = {}, []
    for i in range(img.shape[0] - k + 1):
        for j in range(img.shape[1] - k + 1):
            key = img[i:i + k, j:j + k].tobytes()
            if key in seen:
                hits.append((seen[key], (i, j)))
            else:
                seen[key] = (i, j)
    return hits

cropped = control[:, 24:]                     # category 2: lanes 3-6 of control reused as a new panel
for label, panel in (("cropped reuse", cropped), ("independent", treated)):
    s, r = best_shift(control, panel)
    print(label, s, round(r, 3))

altered = control.copy()
altered[2:10, 50:62] = altered[2:10, 2:14]    # category 3: a patch stamped elsewhere in the panel
hits = cloned_tiles(altered)
print(len(cloned_tiles(control)), len(hits), hits[0])
```

```text
cropped reuse 24 1.0
independent 24 0.301
0 21 ((2, 2), (2, 50))
```

The cropped panel matches perfectly at a shift of 24 columns (two lanes). The clean panel has no repeated 6 × 6 tile, while the altered one has 21, all pointing from row 2, column 2 to row 2, column 50. Real images are compressed and rescaled, so real detectors use approximate matching and must control false positives on featureless background.

## Worked example

> [!example] Reading the toy results as an editor would
> 1. The "treated" panel of figure 2 correlates at 0.29 with the control as published, which looks unremarkable. After mirroring it back, $r = 1.0$: the panel is the control, flipped and with contrast changed (category 2).
> 2. Category 1 or 2 alone does not prove intent: the next step is to ask the authors for the original, uncropped images, as the COPE flowchart prescribes.[^cope]
> 3. The 21 identical tiles of figure 3 are a different matter: a patch copied inside a panel requires a deliberate editing step (category 3). The case goes to the authors' institution, which decides whether it is misconduct.[^ori]

## Common misconceptions

> [!warning] "Any error in a paper is misconduct"
> Honest error and differences of opinion are excluded by definition; a finding needs intent, knowledge or recklessness.[^ori] Treating every error as fraud discourages the corrections that integrity requires.

> [!warning] "A duplicated image proves fraud"
> In the 2016 screen, at least half of the problematic papers showed signs of deliberate manipulation,[^bik] which also means that some duplications are mix-ups. Raw data and an investigation decide.

> [!warning] "Detection software convicts"
> Software flags similarity. Whether it is misconduct is decided by a human process with a standard of evidence.[^ori]

> [!warning] "Plagiarism is a minor offence next to fabrication"
> Plagiarism is one of the three components of misconduct in both the US definition and the European code.[^ori][^allea]

## Exercises

> [!question] Exercise 1 (L2)
> Classify as fabrication, falsification, plagiarism, questionable practice or honest error: (a) a student fills two missing time points of a growth curve with plausible values; (b) a postdoc removes three samples after seeing that they weaken the result, and reports only the remaining nine; (c) a typo in a table gives 0.32 instead of 0.23; (d) an analyst tries five normalizations and reports the one with most significant genes, mentioning that others were tried; (e) a methods paragraph is copied from another group's paper without citation.

> [!success]- Solution
> (a) Fabrication: invented values recorded as data. (b) Falsification: data omitted so that the record misrepresents the study. (c) Honest error: correct it. (d) A questionable practice ([[P-Hacking]]); disclosure reduces but does not remove the problem. (e) Plagiarism.

> [!question] Exercise 2 (L2)
> Assign each case to a category of image duplication: (a) the same microscopy field appears in figure 1 as "day 1" and in figure 4 as "day 5"; (b) two blot panels share half their lanes, one shifted; (c) two cells in one micrograph are pixel-identical.

> [!success]- Solution
> (a) Simple duplication (category 1). (b) Duplication with repositioning (category 2). (c) Duplication with alteration (category 3): a region copied inside an image.

> [!question] Exercise 3 (L2, Python)
> Write `identical_columns(m)` returning the pairs of identical columns of a count matrix. Test it on an invented 200 × 6 Poisson matrix in which sample 6 is a copy of sample 3, then compute how likely two independent columns of Poisson(50) counts are to be equal.

> [!success]- Solution
> ```python
> counts = rng.poisson(50, size=(200, 6))       # invented: 200 genes x 6 samples
> counts[:, 5] = counts[:, 2]                   # "sample 6" is a copy of sample 3
>
> def identical_columns(m: np.ndarray) -> list[tuple[int, int]]:
>     """Pairs of column indices with identical values in every row."""
>     seen, pairs = {}, []
>     for j in range(m.shape[1]):
>         key = m[:, j].tobytes()
>         if key in seen:
>             pairs.append((seen[key], j))
>         else:
>             seen[key] = j
>     return pairs
>
> print(identical_columns(counts))
>
> from scipy.stats import poisson
> k = np.arange(0, 200)
> p_equal = float((poisson.pmf(k, 50) ** 2).sum())
> print(round(p_equal, 4), f"{p_equal ** 200:.1e}")
> # [(2, 5)]
> # 0.0399 2.0e-280
> ```
>
> One gene equal by chance happens 4 % of the time; 200 genes, about once in $10^{280}$. Identical columns are copies (a pipeline bug, a mislabelled file or falsification): the check does not say which, but it says where to look.

> [!question] Exercise 4 (L3, Python)
> Using `ncc` and `rng`, show that $r$ is unchanged by $x \mapsto 2.5x + 3$, equals $-1$ for $x \mapsto -x$, and drops with added noise. Then explain why the best shift score between two independent panels (0.301 above) is higher than their unshifted score (0.004), and what this implies for a detection threshold.

> [!success]- Solution
> ```python
> x = rng.normal(size=100)
> print(round(ncc(x, 2.5 * x + 3), 6), round(ncc(x, -x), 6), round(ncc(x, x + rng.normal(0, 1, 100)), 3))
> # 1.0 -1.0 0.676
> ```
>
> Brightness and contrast changes leave $r = 1$; inversion gives $-1$, so a detector should also test $|r|$ or inverted panels; noise lowers $r$ but a copy with noise still scores far above independent panels. The best-shift score is a maximum over 73 shifts, most with a smaller overlap (fewer pixels, more variance): the maximum of many noisy scores is biased upward. A threshold must therefore be set from the distribution of best scores between known independent panels, not from single comparisons.

> [!question] Exercise 5 (L3)
> Fanelli's meta-analysis reports 1.97 % for self-admitted fabrication or falsification and 14.12 % for colleagues known to have falsified. Give three reasons why the two figures differ and why neither is the prevalence among scientists.

> [!success]- Solution
> (1) Self-reports of a sensitive behaviour are biased downward (social desirability, fear of identification). (2) One misconduct case can be known to many colleagues, so "knowing someone" counts the same case several times. (3) Surveys differ in wording (falsification only vs "modified data"), field and response rate, and those who reply may differ from those who do not. The first figure is a lower bound for individuals; the second measures exposure, not the fraction of scientists.[^fanelli]

## Mastery checklist

- [ ] 1 Recognized: I can define fabrication, falsification and plagiarism and say what is excluded from misconduct.
- [ ] 2 Understood: I can distinguish misconduct from questionable practices and honest error, and give the order of magnitude of its prevalence from surveys and image screens.
- [ ] 3 Practiced: I can classify image duplications in Bik's three categories and detect toy duplicates with correlation and hashing.
- [ ] 4 Applied: I check my own figures and tables for accidental duplicates before submission, and my analyses keep every exclusion visible.
- [ ] 5 Explained: I can explain the path from allegation to finding, the limits of detection (lower bounds, search-inflated scores) and why intent matters.

## References

[^ori]: [[Office of Research Integrity]], definition of research misconduct, honest-error exclusion and requirements for a finding (42 CFR Part 93).
[^allea]: [[ALLEA European Code of Conduct for Research Integrity]], revised edition 2023, violations of research integrity.
[^obas]: [[On Being a Scientist (National Academies)]], 3rd ed. (2009), misconduct and responding to suspected violations.
[^fanelli]: [[Fanelli 2009 - How Many Scientists Fabricate and Falsify Research - A Systematic Review and Meta-Analysis of Survey Data]], *PLoS ONE* 4(5):e5738.
[^bik]: [[Bik 2016 - The Prevalence of Inappropriate Image Duplication in Biomedical Research Publications]], *mBio* 7(3):e00809-16.
[^cope]: [[Committee on Publication Ethics]], flowcharts on fabricated data and on contacting institutions.
