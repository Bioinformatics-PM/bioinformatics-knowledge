---
aliases:
  - FACS
  - Fluorescence-Activated Cell Sorting
  - Flow Cytometer
  - Cytométrie en flux
tags:
  - type/technique
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Cell]]"
  - "[[Fluorescence]]"
  - "[[Antibody]]"
  - "[[Laser]]"
  - "[[Scatter Plot]]"
  - "[[Logarithm]]"
related:
  - "[[Lymphocyte]]"
  - "[[Immune System]]"
  - "[[Cell Type]]"
  - "[[Cell Cycle]]"
  - "[[Apoptosis]]"
  - "[[Fluorescence Microscopy]]"
  - "[[Single-Cell RNA Sequencing]]"
  - "[[Clustering]]"
  - "[[Inverse Matrix]]"
  - "[[Poisson Distribution]]"
projects: []
sources:
  - "[[Adan 2017 - Flow Cytometry - Basic Principles and Applications]]"
  - "[[Roederer 2001 - Spectral Compensation for Flow Cytometry - Visualization Artifacts, Limitations, and Caveats]]"
  - "[[Herzenberg 2002 - The History and Future of the Fluorescence Activated Cell Sorter and Flow Cytometry]]"
  - "[[Molecular Biology of the Cell (Alberts)]]"
  - "[[Janeway's Immunobiology (Murphy)]]"
---

# Flow Cytometry

> [!abstract]
> Flow cytometry measures cells one at a time as they stream through a laser beam: each cell becomes a row of numbers (how much light it scatters and how brightly its fluorescent labels shine), populations are defined by drawing gates on plots of those numbers, and a sorter can physically collect the cells inside a gate.

## Purpose

It answers "which kinds of cells are in this sample, in what proportions, and what do they express?" for thousands of individual cells per second, and, in a fluorescence-activated cell sorter (FACS), it isolates living cells of a chosen kind.[^adan][^alberts][^herzenberg] Typical questions: the share of helper and cytotoxic T cells in blood ([[Lymphocyte]]), the fraction of cells in each [[Cell Cycle]] phase from their DNA content, the fraction of apoptotic cells ([[Apoptosis]]).[^adan][^alberts17]

## Why it matters

- **Single-cell data before single-cell sequencing.** Cell types are defined by surface markers (CD proteins), the same markers used to annotate clusters in [[Single-Cell RNA Sequencing]] of blood ([[Cell Type Annotation]]).[^jw] Flow measures a few chosen proteins per cell, scRNA-seq the transcripts of many genes: the two views are compared population by population.
- **The data are a matrix.** Events × channels: gating is a classification of points in $\mathbb{R}^d$, compensation is a linear system ([[System of Linear Equations]]), and automated analysis uses [[Clustering]] and embeddings.
- **Sorting and clinical counts.** Cells collected from a gate can be sequenced, cultured or cloned (sorting single cells to clone antibody-producing hybridomas was an early use), and small blood samples, for instance from AIDS patients, are stained and analysed routinely.[^herzenberg]

## Principle

- **Fluidics.** Cells in suspension are carried in a narrow fluid stream so that they cross a focused laser beam one at a time.[^adan][^alberts]
- **Scatter.** Each cell scatters laser light. Light scattered at small angles along the beam, **forward scatter** (FSC), increases with cell size; light collected at a right angle, **side scatter** (SSC), increases with internal complexity (granules, nucleus shape).[^adan]
- **Fluorescence.** Cells are labelled with fluorescent probes, mostly [[Antibody|antibodies]] coupled to fluorochromes against surface proteins, or dyes binding DNA. The laser excites them and each emits at a longer wavelength ([[Fluorescence]]), collected through optical filters by one detector per colour.[^adan][^jw] The 1974 sorter had one laser and two light detectors; modern instruments have several of each.[^herzenberg]
- **Electronics.** Each crossing gives a light pulse in every detector; its height or area becomes one number per detector, so a cell becomes one **event**, a vector of values.[^adan]
- **Sorting.** In a FACS the stream is broken into droplets; a droplet holding a wanted cell receives an electric charge and is deflected by an [[Electric Field]] into a collection tube.[^alberts] Cells arrive at random, so faster sorting means more droplets holding two cells, one unwanted (Exercise 4).

## Protocol overview

```mermaid
flowchart LR
    A["Single-cell suspension<br/>(blood, dissociated tissue)"] --> B["Stain: fluorescent antibodies,<br/>DNA or viability dyes"]
    B --> C["Controls: unstained,<br/>single-stained, FMO"]
    C --> D["Acquire: cells cross the laser,<br/>scatter and fluorescence per event"]
    D --> E["Compensate<br/>spillover"]
    E --> F["Gate hierarchy:<br/>cells, singlets, live, lineage"]
    F --> G["Report frequencies<br/>or sort the gated cells"]
```

## Core (L2)

### Reading a gating plot

Each dot of a gating plot is one event, placed by two of its channels. On FSC against SSC, white blood cells fall into clouds: small cells with low side scatter (lymphocytes), larger ones (monocytes) and cells with high side scatter from their granules (granulocytes).[^adan][^jw] A **gate** is a region drawn around a cloud; only the events inside are passed to the next plot, which displays two other channels. Panel B below keeps the lymphocytes and splits them by CD4 and CD8 into four **quadrants**: helper T cells are CD4⁺, cytotoxic T cells CD8⁺ ([[Lymphocyte]]).[^jw]

![[flow-cytometry-gating-plot.svg]]

Percentages are always **of the parent gate**: "CD4⁺ 50 %" here means 50 % of lymphocytes, which are themselves 50 % of all events, so CD4⁺ T cells are 25 % of the events.

### Spillover and compensation

A fluorochrome's emission spectrum is broad, so a bright dye also sends light into the detectors meant for its neighbours: **spillover**. Without correction, cells carrying only the first dye look positive for the second. **Compensation** subtracts, from each detector, the share of each dye measured on single-stained controls.[^roederer] In the toy data of the Computational representation, every CD4⁺ cell looks CD4⁺CD8⁺ before compensation and none does after. Gate thresholds are set from controls, not by eye: the **fluorescence-minus-one** (FMO) control contains every stain except one, so it shows how far the other dyes push events into the missing dye's channel; the gate for that dye is placed above it.[^roederer]

## Advanced (L3)

- **Compensation removes the mean, not the noise.** Photon counting is noisy ([[Shot Noise]]): a bright dye adds both a mean signal and its fluctuations to a neighbouring detector. Subtracting the mean leaves the fluctuations, so compensated single-positive cells spread around zero, including negative values. Logarithmic axes cannot display values below zero, and compensated data shown on them produce artifacts that are easily misread, for example as "undercompensation".[^roederer] In the toy data, the lowest compensated CD8 value of a CD8-negative cell is −404.
- **High dimensions.** With $d$ channels there are $d(d-1)/2$ two-dimensional plots: manual gating becomes slow and subjective. Treating events as points in $\mathbb{R}^d$ allows [[Clustering]], [[K-Means Clustering]] and [[Uniform Manifold Approximation and Projection|UMAP]] embeddings, the tools of [[Single-Cell Clustering]], to define populations reproducibly; the gates then become cluster labels to be validated against biology.

## Data produced

- **An event matrix:** one row per event, one column per parameter (FSC, SSC, each fluorescence detector, often as pulse height and area), with metadata: channel names, dyes, the spillover matrix.
- **Scale:** tens of thousands to millions of events per sample; the number needed depends on the rarest population of interest (Exercise 3).
- **Error profile:** photon noise, spillover and its spread after compensation,[^roederer] doublets (two cells in one pulse), debris at low FSC.

## Analysis

Compensation, then a gating hierarchy (cells, single cells, live cells, lineage markers, subsets), then frequencies or absolute counts per population and comparison across samples. The same data can be clustered and embedded instead of gated by hand ([[Clustering]], [[Dimensionality Reduction]]), with differential abundance tested across conditions.

## Mathematical representation

- **Events.** Sample $i$ gives $x_1, \dots, x_N \in \mathbb{R}^d$, one vector of detector values per event.
- **Spillover.** For $m$ dyes, write the true dye amounts of an event as a row vector $t \in \mathbb{R}^m$ and the spillover matrix $S \in \mathbb{R}^{m \times d}$, where $S_{jk}$ is the fraction of dye $j$'s signal seen in detector $k$ ($S_{jj} = 1$). The detectors read $y = tS$ (plus noise). If $m = d$ and $S$ is invertible, **compensation** is $\hat t = yS^{-1}$ ([[Inverse Matrix]]); with more detectors than dyes ($d > m$) the system is overdetermined and $\hat t = yS^\top(SS^\top)^{-1}$ ([[Least Squares]]): unmixing a whole emission spectrum.
- **Gates.** A gate is a region $R \subset \mathbb{R}^2$ in two chosen channels; a hierarchy of gates $R_1 \supset R_2 \supset \dots$ defines nested subsets $E_1 \supseteq E_2 \supseteq \dots$ of events. The reported frequency is $f_k = |E_k| / |E_{k-1}|$ (percent of parent), and the share of all events is the product $\prod_k f_k$.
- **Counting precision.** If $n$ events fall in a gate, treating $n$ as Poisson ([[Poisson Distribution]]) gives a coefficient of variation $\sqrt{n}/n = 1/\sqrt{n}$: 100 events give about 10 %.
- **Droplets.** With cells arriving as a [[Poisson Process]] at rate $r$ and droplets formed at frequency $\nu$, the number of cells in a droplet is Poisson with mean $\lambda = r/\nu$: $P(k) = e^{-\lambda}\lambda^k/k!$.

## Computational representation

Invented events for five populations, with a 25 % spillover of the CD4 dye (FITC) into the CD8 detector (PE) and 5 % detector noise. The code gates lymphocytes with a polygon (ray casting), then counts quadrants before and after compensation.

```python
import random

rng = random.Random(3)
SPILL = ((1.00, 0.25),   # FITC dye: seen in FITC detector, and 25 % of it in the PE detector
         (0.02, 1.00))   # PE dye: 2 % of it in the FITC detector


def population(n, fsc, ssc, fitc, pe):
    """n invented events: scatter ~ normal; dye amounts ~ log-normal; 5 % detector noise."""
    events = []
    for _ in range(n):
        f, p = rng.lognormvariate(*fitc), rng.lognormvariate(*pe)
        det_fitc = (f * SPILL[0][0] + p * SPILL[1][0]) * rng.gauss(1, 0.05)
        det_pe = (f * SPILL[0][1] + p * SPILL[1][1]) * rng.gauss(1, 0.05)
        events.append((rng.gauss(*fsc), rng.gauss(*ssc), det_fitc, det_pe))
    return events


def inside(x, y, poly):
    """Ray casting: is (x, y) inside the polygon [(x1, y1), ...]?"""
    hit = False
    for (x1, y1), (x2, y2) in zip(poly, poly[1:] + poly[:1]):
        if (y1 > y) != (y2 > y) and x < x1 + (y - y1) * (x2 - x1) / (y2 - y1):
            hit = not hit
    return hit


def compensate(det_fitc, det_pe):
    """Solve observed = true @ SPILL for the true dye amounts (2 x 2 inverse)."""
    (a, b), (c, d) = SPILL
    det = a * d - b * c
    return ((det_fitc * d - det_pe * c) / det, (det_pe * a - det_fitc * b) / det)


def quadrants(points, cut=500):
    n = len(points)
    q = {"CD4+CD8-": 0, "CD4-CD8+": 0, "CD4+CD8+": 0, "CD4-CD8-": 0}
    for f, p in points:
        q[f"CD4{'+' if f > cut else '-'}CD8{'+' if p > cut else '-'}"] += 1
    return {k: round(100 * v / n, 1) for k, v in q.items()}


# FSC, SSC as (mean, sd) in thousands; dyes as (mu, sigma) of the natural log
events = (population(1500, (45, 6), (12, 3), (8.5, 0.3), (4.0, 0.5))      # CD4 T cells
          + population(900, (45, 6), (12, 3), (4.0, 0.5), (8.0, 0.3))     # CD8 T cells
          + population(600, (45, 6), (12, 3), (4.0, 0.5), (4.0, 0.5))     # other lymphocytes
          + population(700, (85, 9), (40, 6), (4.5, 0.5), (4.5, 0.5))     # monocytes
          + population(2300, (105, 12), (110, 15), (4.5, 0.5), (4.5, 0.5)))  # granulocytes
LYMPH_GATE = [(25, 0), (68, 0), (70, 26), (28, 28)]
lymph = [e for e in events if inside(e[0], e[1], LYMPH_GATE)]
print(f"{len(events)} events, {len(lymph)} in the lymphocyte gate ({100 * len(lymph) / len(events):.1f} %)")
print("raw        ", quadrants([(f, p) for _, _, f, p in lymph]))
comp = [compensate(f, p) for _, _, f, p in lymph]
print("compensated", quadrants(comp))
print("lowest compensated PE value:", round(min(p for _, p in comp)))
```

```text
6000 events, 2994 in the lymphocyte gate (49.9 %)
raw         {'CD4+CD8-': 0.0, 'CD4-CD8+': 30.0, 'CD4+CD8+': 50.0, 'CD4-CD8-': 20.0}
compensated {'CD4+CD8-': 50.0, 'CD4-CD8+': 30.0, 'CD4+CD8+': 0.0, 'CD4-CD8-': 20.0}
lowest compensated PE value: -404
```

The same events, plotted, are the figure above: a matrix, a spillover matrix and a list of polygons are the whole data model.

## Worked example

> [!example] From the gating plot to a CD4 count
> Using the figure and the code output (invented data):
> 1. **Scatter gate:** 2,994 of 6,000 events are lymphocytes: 49.9 %.
> 2. **Quadrants (compensated):** CD4⁺CD8⁻ 50.0 %, CD4⁻CD8⁺ 30.0 %, double negative 20.0 % (B and NK cells in this toy sample), double positive 0 %. Before compensation the CD4⁺ cells sat in the double-positive quadrant: a 25 % spillover of a dye at about 5,000 units adds about 1,250 units to the CD8 detector, above the cut at 500.
> 3. **Share of all events:** $0.499 \times 0.500 = 0.25$.
> 4. **Absolute count:** if a separate blood count gave 2,000 lymphocytes per µL (toy value), CD4⁺ T cells are $0.500 \times 2{,}000 = 1{,}000$ per µL.
> 5. **Precision:** about 1,500 events in the CD4⁺ gate give a counting CV of $1/\sqrt{1500} \approx 2.6$ %.

## Limitations and biases

> [!warning] What the plot does not tell you
> - **Only what you stained.** A panel measures a few chosen proteins; populations without a marker in the panel are invisible.
> - **Gates are decisions.** Frequencies depend on where gates and parent gates are drawn; without FMO and other controls, thresholds are arbitrary.[^roederer]
> - **Spillover spreading** after compensation limits which dye combinations can resolve dim populations.[^roederer]
> - **Doublets** (two cells in one pulse) mimic double positives; a singlet gate removes them (Exercise 5).
> - **Single-cell suspensions only.** Tissues must be dissociated before measurement, and the spatial context of each cell is lost.

## Common misconceptions

> [!warning] "A double-positive cloud is a double-positive cell type"
> It can be uncompensated spillover (Computational representation) or two cells passing together. Check compensation, singlet gating and controls before naming a population.

> [!warning] "Negative fluorescence values mean the data are broken"
> A compensated value is an estimate: for a cell without the dye, the estimate fluctuates around zero, so negative values are expected.[^roederer]

> [!warning] "FSC measures cell size"
> FSC increases with size,[^adan] but it is a scattered-light intensity in instrument units, set by laser power and detector gain. It ranks cells within one run; it is not a diameter.

## History and variants

- **Late 1960s:** the FACS was invented at Stanford by Bonner, Sweet, Hulett, Herzenberg and others to analyse and sort viable cells; the instrument described in 1974 had one laser and two detectors.[^herzenberg]
- **Multicolour cytometry:** more lasers and detectors made compensation central; Roederer's 2001 paper set out its artifacts and the FMO control.[^roederer]
- **Uses:** immunophenotyping of blood cells, apoptosis and cytokine assays,[^adan] DNA content and the cell cycle,[^alberts17] and cell purification for further experiments.[^alberts]

## Exercises

> [!question] Exercise 1 (L2)
> In a sample of 200,000 events, 30 % are in the lymphocyte gate, 70 % of lymphocytes are CD3⁺ T cells and 35 % of T cells are CD8⁺. How many CD8⁺ T cell events are there, and what is their share of all events?

> [!success]- Solution
> $0.30 \times 0.70 \times 0.35 = 0.0735$, so 7.35 % of events, $0.0735 \times 200{,}000 = 14{,}700$ events. The product of percent-of-parent values gives the share of the total.

> [!question] Exercise 2 (L2)
> With the spillover matrix of the code (25 % of FITC into PE, 2 % of PE into FITC), a cell reads 5,000 in the FITC detector and 1,300 in the PE detector. Compensate by hand. Is it CD8⁺ with a cut at 500?

> [!success]- Solution
> Solve $f + 0.02p = 5000$ and $0.25f + p = 1300$: the determinant is $1 - 0.25 \times 0.02 = 0.995$, $f = (5000 - 0.02 \times 1300)/0.995 = 4999.0$ and $p = (1300 - 0.25 \times 5000)/0.995 = 50.3$. Not CD8⁺: almost all of its PE signal was spillover from FITC.

> [!question] Exercise 3 (L3)
> How many events must be acquired to count a population of 1 % with a CV of 10 %, and one of 0.05 % with a CV of 5 %?

> [!success]- Solution
> A CV $c$ needs $n = 1/c^2$ events in the gate: 100 and 400. Total events $n/f$: $100/0.01 = 10{,}000$ and $400/0.0005 = 800{,}000$. Rare populations, not the instrument, set the acquisition size.

> [!question] Exercise 4 (L3, Python)
> A sorter forms 50,000 droplets per second (toy value). For sample rates of 5,000, 20,000 and 50,000 cells per second, compute the share of droplets with exactly one cell and with two or more, and the share of occupied droplets that contain more than one cell.

> [!success]- Solution
> ```python
> import math
>
>
> def droplet_occupancy(event_rate, drop_rate):
>     """Poisson arrivals: mean cells per droplet and the share of droplets with 0, 1, >=2 cells."""
>     lam = event_rate / drop_rate
>     p0 = math.exp(-lam)
>     p1 = lam * p0
>     return lam, p0, p1, 1 - p0 - p1
>
>
> for rate in (5_000, 20_000, 50_000):
>     lam, p0, p1, p2 = droplet_occupancy(rate, 50_000)
>     print(f"{rate} cells/s: lambda {lam:.1f}, P(1) {p1:.3f}, P(>=2) {p2:.4f}, "
>           f"occupied droplets with >=2 cells {p2 / (1 - p0):.3f}")
> ```
> Output: `5000 cells/s: lambda 0.1, P(1) 0.090, P(>=2) 0.0047, occupied droplets with >=2 cells 0.049`, then `lambda 0.4, P(1) 0.268, P(>=2) 0.0616, ... 0.187` and `lambda 1.0, P(1) 0.368, P(>=2) 0.2642, ... 0.418`. Ten times faster sorting makes 42 % instead of 5 % of occupied droplets crowded: purity costs time.

> [!question] Exercise 5 (L3)
> Two cells pass the laser one right after the other and produce a single pulse. Compare its height, width and area with those of a single cell, and with a single cell twice as large. Design a gate that removes doublets.

> [!success]- Solution
> In sequence, the two cells give a pulse about twice as wide with about the same height, so its area is about doubled while its height is not. A single large cell gives a taller pulse, with height and area rising together. On a plot of FSC area against FSC height, singlets lie on a diagonal band and doublets sit above it (more area for their height): gate the diagonal band.

## Mastery checklist

- [ ] 1 Recognized: I can say what a flow cytometer measures (scatter and fluorescence per cell) and what a sorter adds.
- [ ] 2 Understood: I can explain FSC, SSC, fluorescent labelling, spillover, compensation and FMO controls.
- [ ] 3 Practiced: I can read a gating hierarchy, compute percent-of-parent and absolute frequencies, compensate by hand and in code.
- [ ] 4 Applied: I gated a public flow cytometry dataset and reproduced its published population frequencies, then clustered the same events.
- [ ] 5 Explained: I can explain compensation spreading, gate subjectivity and when single-cell sequencing should replace or complement flow.

## References

[^adan]: [[Adan 2017 - Flow Cytometry - Basic Principles and Applications]], *Critical Reviews in Biotechnology* 37(2):163-176 (principles: cells in a stream crossing a laser beam, scatter and fluorescence; applications).
[^roederer]: [[Roederer 2001 - Spectral Compensation for Flow Cytometry - Visualization Artifacts, Limitations, and Caveats]], *Cytometry* 45(3):194-205 (spillover and compensation, visualization artifacts, FMO controls).
[^herzenberg]: [[Herzenberg 2002 - The History and Future of the Fluorescence Activated Cell Sorter and Flow Cytometry]], *Clinical Chemistry* 48(10):1819-1827 (invention of the FACS, the 1974 instrument, clinical and hybridoma sorting).
[^alberts]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), isolation of cells with the fluorescence-activated cell sorter (single-file stream, droplets charged and deflected).
[^alberts17]: [[Molecular Biology of the Cell (Alberts)]], 4th ed. (2002), ch. 17 "The Cell Cycle and Programmed Cell Death" (DNA content per cell measured by flow cytometry).
[^jw]: [[Janeway's Immunobiology (Murphy)]], 10th ed. (2022): lymphocyte subsets and their cell-surface (CD) markers; labelled antibodies as tools for flow cytometry.
