---
aliases:
  - Classifier
  - Statistical Classification
  - Classification supervisée
tags:
  - type/concept
  - domain/statistics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Supervised Learning]]"
  - "[[Conditional Probability]]"
  - "[[Bayes' Theorem]]"
  - "[[Bernoulli Distribution]]"
  - "[[Normal Distribution]]"
related:
  - "[[Logistic Regression]]"
  - "[[K-Nearest Neighbors Algorithm]]"
  - "[[Loss Function]]"
  - "[[Sensitivity and Specificity]]"
  - "[[Confusion Matrix]]"
  - "[[Receiver Operating Characteristic Curve]]"
  - "[[Precision and Recall]]"
  - "[[Linear Discriminant Analysis]]"
  - "[[Naive Bayes Classifier]]"
  - "[[Support Vector Machine]]"
  - "[[Unsupervised Learning]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Stanford - Statistical Learning with Python]]"
  - "[[MIT 6.036 - Introduction to Machine Learning]]"
  - "[[Golub 1999 - Molecular Classification of Cancer - Class Discovery and Class Prediction by Gene Expression Monitoring]]"
  - "[[Wang 2013 - CPAT - Coding-Potential Assessment Tool Using an Alignment-Free Logistic Regression Model]]"
  - "[[Whalen 2022 - Navigating the Pitfalls of Applying Machine Learning in Genomics]]"
---

# Classification

> [!abstract]
> Classification predicts a category (tumor or normal, coding or non-coding) from measurements; good classifiers first estimate how probable each category is, then turn that probability into a decision.

## Definition

**Classification** is [[Supervised Learning]] with a qualitative response: $Y$ takes one of $K$ unordered values (classes), and a **classifier** is a rule $\hat C(x)$ that assigns a class to each input $x$. Most classification methods first estimate the probability of each class, $P(Y = k \mid X = x)$, and use these probabilities as the basis for the assignment.[^isl4] The usual measure of performance is the **error rate**, the fraction of observations whose predicted class differs from the true class, computed on observations not used for training.[^isl2]

## Why it matters

- **Tumor versus normal, subtype A versus B.** The leukemia study of Golub and colleagues built a class predictor from 50 genes on 38 samples (ALL or AML) and tested it on independent samples.[^golub]
- **Coding versus non-coding transcripts.** CPAT classifies an assembled transcript as protein-coding or non-coding with a [[Logistic Regression|logistic regression]] on four sequence features: ORF size, ORF coverage, the Fickett TESTCODE statistic and hexamer usage bias. Its authors report a sensitivity of 0.96 and a specificity of 0.97 on their test data.[^cpat] The output is a coding probability, to which a cutoff is applied ([[Open Reading Frame]], [[Non-Coding RNA]]).
- **Rare positives.** Pathogenic variants, binding sites and true homologs are a small minority of candidates. Under such imbalance, metrics behave differently, and the precision-recall curve is generally preferred when the rare positive class is the one of interest ([[Precision and Recall]]).[^whalen]

## Core (L2)

### Why not regression on 0/1 codes

Coding the classes as numbers and fitting [[Linear Regression]] fails for two reasons. With three or more classes, the coding $1, 2, 3$ imposes an order and equal spacing that unordered classes do not have. With two classes, the fitted values estimate a probability but can fall below 0 or above 1.[^isl4] Classification methods model the class probabilities directly instead.

### From probabilities to decisions

```mermaid
flowchart LR
    A["Features x<br/>(expression, ORF statistics)"] --> B["Model"]
    B --> C["Class probabilities<br/>P(Y = k | x)"]
    C --> D["Decision rule<br/>threshold, costs, prevalence"]
    D --> E["Predicted class"]
```

Separating the two steps matters. With two classes and equal costs of errors, the rule "predict class 1 if $\hat p(x) = \hat P(Y = 1 \mid x) \ge 0.5$" minimizes the error rate. When missing a positive is worse than a false alarm (a missed tumor, a missed pathogenic variant), lowering the threshold trades specificity for sensitivity.[^isl4] The model stays the same; only the decision rule changes ([[Sensitivity and Specificity]]).

The **decision boundary** is the set of $x$ where the classifier is undecided, $\hat p(x) = $ threshold. Logistic regression gives a linear boundary in the features; [[K-Nearest Neighbors Algorithm|k-nearest neighbors]] can give a very irregular one.

### Two ways to estimate class probabilities

- **Discriminative**: model $P(Y = k \mid X = x)$ directly. [[Logistic Regression]] models the log-odds as linear in $x$; with $K > 2$ classes, multinomial logistic regression uses the softmax function.[^isl4]
- **Generative**: model the distribution of the features within each class, $f_k(x) = P(X = x \mid Y = k)$, and the class frequencies (priors) $\pi_k$, then invert with [[Bayes' Theorem]]. [[Linear Discriminant Analysis]] (Gaussian classes, shared covariance) and the [[Naive Bayes Classifier]] (independent features within a class) are generative.[^isl4]

Many methods (trees, [[Support Vector Machine|support vector machines]], [[Neural Network|neural networks]]) fit neither description exactly, but most can output a score that is turned into a class.

### Accuracy under imbalance

If 1 % of candidate variants are pathogenic, the classifier that always answers "benign" is 99 % accurate and useless. With imbalanced classes, report the error separately in each class (sensitivity, specificity) or precision and recall, never accuracy alone ([[Confusion Matrix]]).[^whalen]

## Advanced (L3)

### The Bayes classifier and its error

If the true class probabilities were known, assigning each $x$ to $\arg\max_k P(Y = k \mid X = x)$ would minimize the expected error rate. This **Bayes classifier** is the ideal that real classifiers approximate, and its error, the **Bayes error rate**, is the floor set by class overlap: no method does better.[^isl2] Two leukemia samples with identical expression but different diagnoses make the Bayes error positive.

### Costs and thresholds

Let $c_{\mathrm{FN}}$ be the cost of calling a positive negative and $c_{\mathrm{FP}}$ the cost of the reverse. Predicting positive at $x$ costs $c_{\mathrm{FP}}(1 - p)$ in expectation, predicting negative costs $c_{\mathrm{FN}}\, p$, with $p = P(Y = 1 \mid x)$. Predict positive when

$$p > \frac{c_{\mathrm{FP}}}{c_{\mathrm{FP}} + c_{\mathrm{FN}}},$$

which is $0.5$ for equal costs. A missed tumor nine times as costly as a false alarm gives a threshold of $0.1$.

> [!tip] In plain words
> Predict positive as soon as a miss would cost more, on average, than a false alarm. The more expensive a miss, the lower the bar. If a miss costs 4 and a false alarm 1, a probability above 1/5 is enough.

### Prevalence shift

A classifier trained on a balanced set (half tumors, half normals) and deployed in a screening population with 1 % tumors returns probabilities that are far too high. By Bayes' theorem in odds form, posterior odds = prior odds × likelihood ratio, so the posterior odds of the trained model must be multiplied by $\frac{0.01/0.99}{0.5/0.5}$ before thresholding. Generative models make this correction explicit; for any model, the probabilities are only as valid as the class frequencies they were trained on.

### Calibration and multi-label problems

A classifier is **calibrated** if, among the inputs to which it assigns probability $q$, a fraction $q$ is positive. A model can rank inputs well (high AUC, [[Receiver Operating Characteristic Curve]]) and still be miscalibrated, which matters as soon as its probabilities feed a decision or a clinical report. Some biological problems are **multi-label** rather than multi-class: a gene can carry several Gene Ontology terms, so one binary classifier per label replaces a single softmax over mutually exclusive classes.

## Mathematical representation

- **Classes and probabilities.** $Y \in \{1, \dots, K\}$; $p_k(x) = P(Y = k \mid X = x)$ with $\sum_k p_k(x) = 1$.
- **Error rate.** $\frac{1}{n}\sum_{i=1}^n I(y_i \neq \hat y_i)$ on test observations.[^isl2]
- **Generative classifier.** With priors $\pi_k = P(Y = k)$ and class densities $f_k$, Bayes' theorem gives[^isl4]

$$p_k(x) = \frac{\pi_k f_k(x)}{\sum_{l=1}^{K} \pi_l f_l(x)}.$$

> [!tip] In plain words
> For each class, multiply how common it is by how well it explains $x$, then divide by the total. A rare class can win: 0.1 × 6 = 0.6 beats 0.9 × 0.2 = 0.18, and gives the rare class 77 %.

- **Logistic model** ($K = 2$). $p(x) = \sigma(\beta_0 + \beta^\top x)$ with $\sigma(t) = 1/(1 + e^{-t})$, equivalently $\log\frac{p(x)}{1 - p(x)} = \beta_0 + \beta^\top x$: the log-odds are linear in $x$.[^isl4] Fitting it is the subject of [[Logistic Regression]] and of the cross-entropy [[Loss Function]].
- **Softmax** ($K \ge 2$). From real-valued scores $z_1, \dots, z_K$: $p_k = e^{z_k} / \sum_{l} e^{z_l}$. Adding a constant to every score leaves the probabilities unchanged.
- **Decision.** $\hat C(x) = \arg\max_k p_k(x)$, or for two classes $\hat C(x) = 1$ if $p(x) \ge t$.

## Computational representation

A generative classifier with one feature, by hand: estimate a prior, a mean and a standard deviation per class on training data, combine them with Bayes' theorem, threshold, and evaluate on held-out data. Toy data invented: $x$ is the $\log_{10}$ length (in codons) of a transcript's longest ORF.

```python
import math
import random

random.seed(3)
def simulate(n, mu, sd):
    return [random.gauss(mu, sd) for _ in range(n)]

# invented toy data: x = log10(length of the longest ORF, in codons) of a transcript
train = [(x, 1) for x in simulate(60, 2.5, 0.3)] + [(x, 0) for x in simulate(60, 1.9, 0.3)]
test = [(x, 1) for x in simulate(40, 2.5, 0.3)] + [(x, 0) for x in simulate(40, 1.9, 0.3)]

def fit_gaussian_classes(data):
    """Per class: prior, mean, standard deviation of the feature."""
    model = {}
    for k in (0, 1):
        xs = [x for x, y in data if y == k]
        m = sum(xs) / len(xs)
        s = math.sqrt(sum((x - m) ** 2 for x in xs) / (len(xs) - 1))
        model[k] = (len(xs) / len(data), m, s)
    return model

def normal_pdf(x, m, s):
    return math.exp(-0.5 * ((x - m) / s) ** 2) / (s * math.sqrt(2 * math.pi))

def prob_coding(model, x):
    """P(Y = 1 | x) by Bayes' theorem."""
    joint = {k: pi * normal_pdf(x, m, s) for k, (pi, m, s) in model.items()}
    return joint[1] / (joint[0] + joint[1])

def evaluate(model, data, threshold=0.5):
    tp = fp = tn = fn = 0
    for x, y in data:
        pred = int(prob_coding(model, x) >= threshold)
        tp += pred and y; fp += pred and not y
        tn += (not pred) and (not y); fn += (not pred) and y
    return {"error": (fp + fn) / len(data), "sens": tp / (tp + fn), "spec": tn / (tn + fp)}

model = fit_gaussian_classes(train)
print({k: tuple(round(v, 3) for v in t) for k, t in model.items()})
for x in (2.0, 2.2, 2.4):
    print(x, round(prob_coding(model, x), 3))
print("threshold 0.5:", evaluate(model, test, 0.5))
print("threshold 0.2:", evaluate(model, test, 0.2))
print("train error:", round(evaluate(model, train)["error"], 3))

# class imbalance: 1 % positives, a classifier that always says "negative"
labels = [1] * 10 + [0] * 990
print("always-negative accuracy:", sum(y == 0 for y in labels) / len(labels))
```

Output:

```text
{0: (0.5, 1.894, 0.322), 1: (0.5, 2.414, 0.32)}
2.0 0.315
2.2 0.558
2.4 0.776
threshold 0.5: {'error': 0.1, 'sens': 0.925, 'spec': 0.875}
threshold 0.2: {'error': 0.3, 'sens': 0.975, 'spec': 0.425}
train error: 0.192
always-negative accuracy: 0.99
```

The model returns probabilities, not just labels. Lowering the threshold from 0.5 to 0.2 raises sensitivity and costs much more specificity. The test error (0.10) happens to be lower than the training error (0.19): with 80 test transcripts, an error estimate moves by several points from one sample to the next ([[Train-Test Split]]).

## Worked example

> [!example] A one-gene classifier by Bayes' theorem (invented numbers)
> A marker gene is "high" in 80 % of tumors and 10 % of normal tissues. In the clinic where the classifier is used, 30 % of biopsies are tumors.
>
> 1. **Posterior if high**: $P(T \mid \text{high}) = \frac{0.8 \times 0.3}{0.8 \times 0.3 + 0.1 \times 0.7} = \frac{0.24}{0.31} = 0.774$.
> 2. **Posterior if low**: $P(T \mid \text{low}) = \frac{0.2 \times 0.3}{0.2 \times 0.3 + 0.9 \times 0.7} = \frac{0.06}{0.69} = 0.087$.
> 3. **Rule at 0.5**: high → tumor, low → normal.
> 4. **Error rate of the rule**: tumors called normal, $0.2 \times 0.3 = 0.06$, plus normals called tumor, $0.1 \times 0.7 = 0.07$: total $0.13$. With only this gene, no rule can do better: $0.13$ is the Bayes error rate of this one-feature problem.

## Common misconceptions

> [!warning] "A classifier outputs a class"
> A good classifier outputs probabilities or scores; the class comes from a threshold that encodes costs and prevalence.[^isl4] Reporting only labels throws away the information needed to move the threshold.

> [!warning] "99 % accuracy means an excellent classifier"
> Not when 99 % of the cases belong to one class: the constant classifier achieves it. Report per-class errors or precision and recall.[^whalen]

> [!warning] "Logistic regression is a regression method"
> It models a probability and is used to classify; the name refers to the regression on the log-odds scale.[^isl4]

> [!warning] "The predicted probability is the probability for my patient"
> It is the probability under the class frequencies of the training data, if the model is calibrated. A model trained on balanced cases and controls overstates risk in a low-prevalence population (Advanced).

## Exercises

> [!question] Exercise 1 (L2)
> A classifier predicts `T T N T N N T N` for eight samples whose true classes are `T N N T N T T N` (T = tumor, N = normal). Compute the error rate, the sensitivity and the specificity.

> [!success]- Solution
> Compare position by position: errors at positions 2 (predicted T, true N) and 6 (predicted N, true T): error rate $2/8 = 0.25$. True tumors at positions 1, 4, 6, 7: three detected, sensitivity $3/4 = 0.75$. True normals at positions 2, 3, 5, 8: three called normal, specificity $3/4 = 0.75$ ([[Sensitivity and Specificity]]).

> [!question] Exercise 2 (L2)
> Redo the worked example in a screening population where only 1 % of samples are tumors. What does the 0.5 rule predict for every sample, and what are its accuracy and its sensitivity?

> [!success]- Solution
> $P(T \mid \text{high}) = \frac{0.8 \times 0.01}{0.8 \times 0.01 + 0.1 \times 0.99} = \frac{0.008}{0.107} = 0.075 < 0.5$. Every sample, high or low, is called normal. Accuracy $0.99$, sensitivity $0$: the rule never finds a tumor. The probability model is fine; the threshold must reflect the cost of a missed tumor (Advanced), and the result should be reported with sensitivity and predictive values, not accuracy.

> [!question] Exercise 3 (L2)
> A colleague codes leukemia subtypes as ALL = 1, AML = 2, CLL = 3 and fits a linear regression on expression. Give two reasons why this is a bad classifier.

> [!success]- Solution
> (1) The coding imposes an order (AML between ALL and CLL) and equal distances that do not exist; another coding would give a different model and different predictions. (2) The fitted values are not probabilities: they can fall outside the range of the codes and do not say how confident the prediction is.[^isl4] Use a method that models $P(Y = k \mid x)$, such as multinomial logistic regression.

> [!question] Exercise 4 (L3)
> Derive the cost-sensitive threshold of the Advanced section. If a false positive leads to an extra biopsy (cost 1) and a false negative to a missed cancer (cost 19), what threshold should be used?

> [!success]- Solution
> Expected cost of predicting positive: $c_{\mathrm{FP}}(1 - p)$; of predicting negative: $c_{\mathrm{FN}}\,p$. Positive is better when $c_{\mathrm{FN}}\,p > c_{\mathrm{FP}}(1 - p)$, that is $p > c_{\mathrm{FP}}/(c_{\mathrm{FP}} + c_{\mathrm{FN}})$. Here $1/(1 + 19) = 0.05$: biopsy whenever the predicted probability of cancer exceeds 5 %. The threshold is a decision about consequences, not a property of the model.

> [!question] Exercise 5 (L3, Python)
> Write a softmax function that is numerically stable for large scores, apply it to the scores $(2, 1, -1)$ of three classes, then to the same scores plus 100. Explain the result.

> [!success]- Solution
> ```python
> def softmax(z):
>     m = max(z)
>     e = [math.exp(v - m) for v in z]
>     return [v / sum(e) for v in e]
> scores = [2.0, 1.0, -1.0]
> print([round(p, 3) for p in softmax(scores)])
> print([round(p, 3) for p in softmax([v + 100 for v in scores])])
> # [0.705, 0.259, 0.035]
> # [0.705, 0.259, 0.035]
> ```
>
> $e^{z_k + c} / \sum_l e^{z_l + c} = e^{z_k} / \sum_l e^{z_l}$: only differences between scores matter. Subtracting the maximum before exponentiating uses this to avoid overflow ($e^{102}$ is fine, $e^{1000}$ is not representable as a float). It also means a $K$-class model has one redundant score: multinomial logistic regression fixes one class as baseline.

## Mastery checklist

- [ ] 1 Recognized: I can define a classifier, the error rate and the difference between a class probability and a class label.
- [ ] 2 Understood: I can explain why linear regression on class codes fails, how thresholds trade sensitivity for specificity, and why accuracy misleads under imbalance.
- [ ] 3 Practiced: I can build a generative classifier with Bayes' theorem, threshold it and evaluate it on held-out data in Python.
- [ ] 4 Applied: I can train and evaluate a classifier on real labeled data (coding potential, tumor versus normal), choosing the threshold and the metrics from the biological costs.
- [ ] 5 Explained: I can teach the Bayes classifier and error, generative versus discriminative models, prevalence shift and calibration.

## References

[^isl2]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 2 "Statistical Learning": the classification setting, training and test error rates, the Bayes classifier and the Bayes error rate (chapter number checked against the ISLP lab notebooks, as in [[Statistical Learning]]).
[^isl4]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 4 "Classification": why not linear regression, logistic and multinomial logistic regression, generative models (linear discriminant analysis, naive Bayes), changing the threshold to trade error types (chapter number as in [[Statistical Learning]]). Taught in the classification module of [[Stanford - Statistical Learning with Python]]; multiclass outputs are also covered in [[MIT 6.036 - Introduction to Machine Learning]].
[^golub]: [[Golub 1999 - Molecular Classification of Cancer - Class Discovery and Class Prediction by Gene Expression Monitoring]], Golub TR et al., *Science* 286(5439):531-537.
[^cpat]: [[Wang 2013 - CPAT - Coding-Potential Assessment Tool Using an Alignment-Free Logistic Regression Model]], Wang L et al., *Nucleic Acids Research* 41(6):e74.
[^whalen]: [[Whalen 2022 - Navigating the Pitfalls of Applying Machine Learning in Genomics]], Whalen S et al., *Nature Reviews Genetics* 23(3) (class imbalance and the choice of performance metrics).
