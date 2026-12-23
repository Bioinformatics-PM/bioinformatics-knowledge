---
aliases:
  - Model (Science)
  - Idealization
  - All Models Are Wrong
  - Modèle scientifique
tags:
  - type/concept
  - domain/scientific-practice
  - domain/mathematics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Hypothesis]]"
  - "[[Falsifiability]]"
  - "[[Scientific Theory]]"
  - "[[Mathematical Model]]"
  - "[[Occam's Razor]]"
related:
  - "[[Statistical Model]]"
  - "[[Model Organism]]"
  - "[[Model Selection]]"
  - "[[Overfitting]]"
  - "[[Bias-Variance Tradeoff]]"
  - "[[Cross-Validation]]"
  - "[[Hardy-Weinberg Equilibrium]]"
  - "[[Nucleotide Substitution Model]]"
  - "[[In Silico Experiment]]"
projects:
  - "[[07-evolution-simulator]]"
sources:
  - "[[Stanford Encyclopedia of Philosophy]]"
  - "[[Box 1976 - Science and Statistics]]"
  - "[[Watson 1953 - Molecular Structure of Nucleic Acids]]"
  - "[[Meselson 1958 - The Replication of DNA in Escherichia coli]]"
  - "[[Wigginton 2005 - A Note on Exact Tests of Hardy-Weinberg Equilibrium]]"
  - "[[Anders 2010 - Differential Expression Analysis for Sequence Count Data]]"
  - "[[Jukes 1969 - Evolution of Protein Molecules]]"
  - "[[Kimura 1980 - A Simple Method for Estimating Evolutionary Rates of Base Substitutions]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
---

# Scientific Model

> [!abstract]
> A scientific model is a deliberately simplified stand-in for part of the world; it is always wrong in some respects, so it is judged by whether its predictions are good enough for the question asked, not by how realistic it looks.

## Definition

A **scientific model** represents a selected part of the world, its **target system**, so that questions about the target can be answered by working on the model. Models can be material (a scale model), analogical, mathematical or computational, and many are **idealized**: they involve a deliberate simplification or distortion of something complicated, to make it tractable or understandable.[^sep] Because every model leaves something out, none is literally true; Box put it as "all models are wrong", and drew the consequence that a correct model cannot be obtained by ever more elaboration.[^box] A model is therefore evaluated by its **adequacy for a purpose**: whether its predictions agree with new observations to the accuracy the question needs.

## Why it matters

- **Every tool runs on a model.** A phylogeny assumes a [[Nucleotide Substitution Model]]; differential expression tools model read counts as negative binomial, with a variance linked to the mean ([[Statistical Model]]);[^anders] profile searches use [[Hidden Markov Model|hidden Markov models]].[^durbin] Knowing the simplifications tells you when the output can be trusted.
- **A false model can be a precise instrument.** Hardy-Weinberg proportions assume conditions no real population meets, yet departures from them flag genotyping problems in quality control ([[Hardy-Weinberg Equilibrium]]).[^wigginton]
- **Choosing a model is choosing by prediction.** [[Model Selection]] and [[Cross-Validation]] compare models by how well they predict data they did not see.
- **Simulators and model organisms are models.** Conclusions from [[07-evolution-simulator]] hold for the simulated population; results in a mouse hold for humans only as far as the analogy holds ([[Model Organism]], [[In Silico Experiment]]).

## Core (L2)

### Kinds of models

| Kind | What stands in for the target | Example in biology |
|---|---|---|
| Material | a physical object | a ball-and-stick model of a molecule |
| Analogical | another system that shares the relevant features | a [[Model Organism]] or a cell line standing in for human tissue |
| Conceptual | a diagram or verbal scheme | a signalling pathway drawn as boxes and arrows |
| Mathematical | equations derived from assumptions | [[Hardy-Weinberg Equilibrium]], [[Logistic Growth]] ([[Mathematical Model]]) |
| Computational | a program run many times | a [[Wright-Fisher Model]] simulator, an [[Agent-Based Model]] |
| Statistical | a probability distribution for data | a negative binomial model of read counts[^anders] |

The philosophy of science discusses scale, analogical and idealized models among its categories.[^sep] The categories overlap: a statistical model is mathematical, a simulation implements one.

### Two ways to simplify

- **Leaving out.** A pathway diagram omits most proteins of the cell; a substitution model ignores selection on each site. What is omitted is silent, not denied.
- **Distorting on purpose.** Hardy-Weinberg assumes an infinite, randomly mating population; a compartment model treats the cell as well mixed. These assumptions are false and known to be false; they buy equations that can be solved.[^sep]

Both are choices made for a question. The same cell can be a well-mixed bag (enough for average protein levels) or a spatial structure (needed for a gradient in an embryo).

### Judged by predictions

```mermaid
flowchart LR
    T["Target system"] -- "leave out, distort" --> M["Model"]
    M -- "deduce or simulate" --> P["Predictions"]
    T -- "new observations" --> C{"Close enough<br/>for the question?"}
    P --> C
    C -- "yes, for now" --> U["Use it, keep testing"]
    C -- "no" --> R["Find what is<br/>importantly wrong"]
    R --> M
```

Box describes science as this kind of iteration between theory and practice, and gives the rule for the revision step: worry selectively, about what is importantly wrong, because "it is inappropriate to be concerned about mice when there are tigers abroad".[^box] Three consequences:

1. **The question sets the standard.** A model adequate for one question can fail for another; adequacy is not a property of the model alone.
2. **New data judge, old data calibrate.** A prediction counts as a test only if the data were not used to build the model ([[Falsifiability]], [[Hypothetico-Deductive Method]]).
3. **Model, theory, hypothesis.** A theory is broad ([[Scientific Theory]]); a model applies it to one target with explicit simplifications; a [[Hypothesis]] states that a model's prediction holds.

**A model judged by its consequence.** Watson and Crick's double helix left out almost everything about real chromosomes, but its specific pairing immediately suggested a copying mechanism for the genetic material.[^watson] That mechanism predicted one hybrid-density DNA band after one generation in light nitrogen, which Meselson and Stahl observed ([[Deductive Reasoning]]).[^meselson]

## Advanced (L3)

### More realistic is not more predictive

[[Occam's Razor]] shows that flexible polynomials fit noise. The stronger point is that even the **true** structure can lose. In the simulation below, an invented phenotype depends on 10 genes, 2 strongly and 8 weakly. With 15 training samples, a simple model with the 2 strong genes predicts new samples with mean squared error 1.62; the model with all 10 genes, the true structure, gives 4.61. With 200 samples the ranking reverses (1.32 against 1.06). The realistic model has no bias but must estimate 8 extra coefficients from few data; the simple one is biased but stable ([[Bias-Variance Tradeoff]], [[Overfitting]]).[^islr] Which model is better depends on the data available, which is exactly what prediction on held-out data measures.

### Prediction is not intervention

A model fitted to observational data predicts new samples from the same population; it need not predict what happens when the system is changed. Expression of a marker gene can predict a phenotype because both follow a third factor, and forcing the marker up then changes nothing ([[Causality]]). Mechanistic models aim to predict under intervention, which is why their assumptions must describe how the system works, not only how its variables co-vary ([[Mathematical Model#Deeper (L2)]]).

### Families of models of one system

Models often come nested. Jukes and Cantor let every nucleotide change into each other at the same rate;[^jc69] Kimura's two-parameter model lets transitions and transversions have different rates.[^kimura] Richer models fit better by construction, so the choice uses a penalty or held-out data ([[Substitution Model Selection]], [[Model Selection]]). Box's rule applies: for close sequences the choice barely matters; for distant ones it changes the answer (Exercise 2).

## Mathematical representation

- **A model as a predictive map.** For conditions $x$, a model $M$ with parameters $\theta$ gives a predicted distribution $p_\theta(y \mid x)$; $\hat\theta$ is estimated from training data $D$.
- **Predictive error.** On a new observation $(x, Y)$ with $Y = f(x) + \varepsilon$, $\operatorname{Var}(\varepsilon) = \sigma^2$, the expected squared error of a prediction $\hat f(x)$ decomposes as[^islr]
$$E\big[(Y - \hat f(x))^2\big] = \sigma^2 + \big(E[\hat f(x)] - f(x)\big)^2 + \operatorname{Var}\big(\hat f(x)\big),$$
irreducible noise plus squared bias plus variance, the expectation taken over training sets and noise.
  > [!tip] In plain words
  > Three sources of error add up: noise that no prediction can remove, a consistent miss because the predictions are off on average, and instability, because another training set would have given another prediction.
- **The cost of leaving out.** In the simulation, $Y = \sum_{j=1}^{10} \beta_j x_j + \varepsilon$ with independent standard normal $x_j$. A model restricted to genes 1 and 2 can at best predict $\beta_1 x_1 + \beta_2 x_2$, and its error is at least $\sigma^2 + \sum_{j=3}^{10} \beta_j^2 = 1.2975$, since $\operatorname{Var}(\sum_j \beta_j x_j) = \sum_j \beta_j^2$ for independent unit-variance $x_j$. The full model can reach $\sigma^2 = 1$, but only with enough data to make its variance term small.

## Computational representation

Invented data; least squares with an intercept; error measured on 5,000 new samples and averaged over 400 training sets:

```python
import numpy as np

BETA = np.array([2.0, -1.5, 0.3, 0.25, -0.2, 0.2, 0.15, -0.15, 0.1, 0.1])  # invented true effects
SIGMA = 1.0                                                                  # residual noise


def simulate(n: int, rng: np.random.Generator) -> tuple[np.ndarray, np.ndarray]:
    """Invented data: expression of 10 genes (columns of x) and a phenotype y."""
    x = rng.normal(size=(n, BETA.size))
    return x, x @ BETA + rng.normal(scale=SIGMA, size=n)


def test_error(genes: list[int], n_train: int, rng: np.random.Generator) -> float:
    """Fit a linear model on `genes` by least squares; mean squared error on new data."""
    x, y = simulate(n_train, rng)
    design = np.column_stack([np.ones(n_train), x[:, genes]])
    coef, *_ = np.linalg.lstsq(design, y, rcond=None)
    x_new, y_new = simulate(5000, rng)
    pred = np.column_stack([np.ones(len(y_new)), x_new[:, genes]]) @ coef
    return float(np.mean((y_new - pred) ** 2))


rng = np.random.default_rng(1976)
models = {"simple (2 genes)": [0, 1], "realistic (10 genes)": list(range(10))}
for n_train in (15, 30, 200):
    row = {name: np.mean([test_error(g, n_train, rng) for _ in range(400)]) for name, g in models.items()}
    print(f"n = {n_train:3d}: " + ", ".join(f"{k} {v:.2f}" for k, v in row.items()))

omitted = BETA[2:]
print("noise + omitted effects:", round(SIGMA**2 + float(np.sum(omitted**2)), 4))
```

```text
n =  15: simple (2 genes) 1.62, realistic (10 genes) 4.61
n =  30: simple (2 genes) 1.45, realistic (10 genes) 1.60
n = 200: simple (2 genes) 1.32, realistic (10 genes) 1.06
noise + omitted effects: 1.2975
```

The simple model's error approaches its floor 1.2975 from above; the realistic model's error approaches 1. Neither number says which model is "true"; both say which one to use with the data at hand.

## Worked example

> [!example] A false model used as an instrument (invented genotype counts)
> Two SNPs typed in 1,000 people. SNP 1: AA 360, Aa 480, aa 160. SNP 2: AA 450, Aa 300, aa 250.
> 1. **Allele frequency.** Both SNPs have $p_A = (2 \times 360 + 480)/2000 = (2 \times 450 + 300)/2000 = 0.6$, $q = 0.4$.
> 2. **The model's prediction.** Hardy-Weinberg proportions $p^2, 2pq, q^2$ give 360, 480 and 160 expected genotypes for both.
> 3. **Compare.** SNP 1 matches exactly. SNP 2 has a heterozygote deficit: $X^2 = \frac{90^2}{360} + \frac{180^2}{480} + \frac{90^2}{160} = 22.5 + 67.5 + 50.625 = 140.6$ on 1 degree of freedom ([[Chi-Square Test]]).
> 4. **Read the misfit with Box's rule.** No population is infinite or mates at random, so small departures are mice. A departure this large is a tiger worth chasing: heterozygotes called as homozygotes are one classic cause ([[Hardy-Weinberg Equilibrium#What the assumptions mean]]).[^wigginton]
> 5. **Conclude.** The model is known to be false and is still the right tool: its prediction is accurate enough that a large miss points to a problem in the data, not in the model.

## Common misconceptions

> [!warning] "A good model is a realistic model"
> Realism has a price in parameters to estimate. With 15 samples the true 10-gene structure predicted almost three times worse than a 2-gene simplification (Computational representation). Box's advice is an economical description, not an exhaustive one.[^box]

> [!warning] "A model that fits the data has been validated"
> A model with as many parameters as data points fits them exactly and has predicted nothing. Validation needs data the model did not use ([[Cross-Validation]], [[Overfitting]]).

> [!warning] "If an assumption is false, the conclusions are worthless"
> Every model has false assumptions.[^box] What matters is whether a false assumption changes the answer to the question at hand: Hardy-Weinberg's infinite population does not stop it from detecting genotyping errors (Worked example).

> [!warning] "Models are equations"
> A mouse strain, a cell line, a pathway diagram and a simulator are models too.[^sep] The same questions apply: what was left out, what was distorted, and how were the predictions checked.

## Exercises

> [!question] Exercise 1 (L2)
> Leaving out or distorting? (a) A metabolic map that shows only central carbon metabolism. (b) A population-genetics model with an infinite population. (c) Treating a bacterial cell as a well-mixed volume. (d) A regression on 2 of the 10 genes that affect a phenotype.

> [!success]- Solution
> (a) Leaving out: the other pathways are omitted, not denied. (b) Distorting: no population is infinite; the assumption removes drift. (c) Distorting: concentrations are assumed uniform in space. (d) Leaving out: the 8 weak genes are absorbed into the noise, which raises the error floor to $\sigma^2 + \sum_{\text{omitted}} \beta_j^2$.

> [!question] Exercise 2 (L2)
> The Jukes-Cantor correction turns the proportion $p$ of differing sites into an estimated number of substitutions per site, $d = -\frac{3}{4}\ln\big(1 - \frac{4}{3}p\big)$, under the assumption that all substitutions occur at the same rate.[^jc69] Compute $d$ for $p = 0.01$ and $p = 0.40$. In which case is the equal-rates assumption a mouse, and in which a tiger?

> [!success]- Solution
> ```python
> import math
>
>
> def jc_distance(p: float) -> float:
>     """Jukes-Cantor distance from the proportion p of differing sites."""
>     return -0.75 * math.log(1 - 4 * p / 3)
>
>
> for p in (0.01, 0.40):
>     print(p, round(jc_distance(p), 4), f"correction {jc_distance(p) / p - 1:+.1%}")
> ```
> Output: `0.01 0.0101 correction +0.7%` and `0.4 0.5716 correction +42.9%`. At 1 % divergence multiple hits are rare and every model gives $d \approx p$: the rate assumption is a mouse. At 40 % the correction is 43 % and depends on how substitutions are modelled: a tiger. Compare richer models, such as Kimura's,[^kimura] with [[Substitution Model Selection]].

> [!question] Exercise 3 (L2)
> A lab fits a 12-parameter model of a signalling pathway to 12 measured time points and reports a perfect fit; a rival 3-parameter model leaves visible residuals. Which model has more support? What would you ask for?

> [!success]- Solution
> Neither fit is evidence yet: 12 free parameters can match 12 points whatever the mechanism, so the perfect fit was guaranteed. Ask for predictions of data not used in fitting (new time points, a new condition, a perturbation), stated before the measurement, and compare the errors of both models there ([[Cross-Validation]]).

> [!question] Exercise 4 (L3, Python)
> With `test_error`, find the training size at which the realistic model starts to predict better. Run $n = 40, 60, 100$.

> [!success]- Solution
> ```python
> for n_train in (40, 60, 100):
>     errs = [np.mean([test_error(g, n_train, rng) for _ in range(400)]) for g in models.values()]
>     print(f"n = {n_train:3d}: simple {errs[0]:.2f}, realistic {errs[1]:.2f}")
> ```
> Output: `n =  40: simple 1.40, realistic 1.40`, `n =  60: simple 1.37, realistic 1.23`, `n = 100: simple 1.34, realistic 1.12`. The crossover is near 40 samples, about four per coefficient of the full model. Below it, the variance of 11 estimated coefficients costs more than the bias of ignoring 8 weak effects; above it, the reverse.

> [!question] Exercise 5 (L3)
> A model trained on 500 tumours predicts drug response from the expression of gene G with high accuracy on 200 held-out tumours. A team proposes raising G's expression to make resistant tumours respond. What does the validation support, and what experiment is missing?

> [!success]- Solution
> Held-out accuracy supports prediction within the same population: G is a good marker. It says nothing about intervention, because G and response may both follow a third factor (tumour subtype, proliferation). The missing test is an intervention: perturb G (overexpression, knockdown) in otherwise comparable tumours or cell lines and measure response ([[Causality]], [[Controlled Experiment]]).

## Mastery checklist

- [ ] 1 Recognized: I can define a scientific model and give a material, an analogical, a mathematical and a statistical example from biology.
- [ ] 2 Understood: I can explain leaving out versus distorting, why all models are wrong, and why adequacy depends on the question.
- [ ] 3 Practiced: I can show by simulation that a simpler, wrong model can predict better than the true structure, and explain it with the bias-variance decomposition.
- [ ] 4 Applied: I chose between models for a real analysis (a substitution model, a count model, a simulator setting) by predictive performance on data not used for fitting.
- [ ] 5 Explained: I can explain Box's "worrying selectively", the difference between prediction and intervention, and when a model organism stops being a good model.

## References

[^sep]: [[Stanford Encyclopedia of Philosophy]], entry "Models in Science" (Roman Frigg and Stephan Hartmann).
[^box]: [[Box 1976 - Science and Statistics]], *Journal of the American Statistical Association*, sections 2.3 "Parsimony" and 2.4 "Worrying Selectively".
[^watson]: [[Watson 1953 - Molecular Structure of Nucleic Acids]], *Nature*.
[^meselson]: [[Meselson 1958 - The Replication of DNA in Escherichia coli]], *PNAS*.
[^wigginton]: [[Wigginton 2005 - A Note on Exact Tests of Hardy-Weinberg Equilibrium]], *American Journal of Human Genetics*.
[^anders]: [[Anders 2010 - Differential Expression Analysis for Sequence Count Data]], *Genome Biology*.
[^jc69]: [[Jukes 1969 - Evolution of Protein Molecules]], in *Mammalian Protein Metabolism*, vol. III, Academic Press.
[^kimura]: [[Kimura 1980 - A Simple Method for Estimating Evolutionary Rates of Base Substitutions]], *Journal of Molecular Evolution*.
[^islr]: [[An Introduction to Statistical Learning (James)]].
[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 5 "Profile HMMs for sequence families".
