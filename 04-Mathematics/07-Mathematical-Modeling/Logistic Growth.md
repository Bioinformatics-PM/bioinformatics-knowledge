---
aliases:
  - Logistic Equation
  - Logistic Model
  - Verhulst Model
  - Carrying Capacity
  - Sigmoid Growth
  - Croissance logistique
tags:
  - type/concept
  - domain/mathematics
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Exponential Growth]]"
  - "[[Mathematical Model]]"
  - "[[Ordinary Differential Equation]]"
  - "[[Separable Differential Equation]]"
  - "[[Logarithm]]"
related:
  - "[[Bacterial Growth]]"
  - "[[Discrete-Time Model]]"
  - "[[Lotka-Volterra Model]]"
  - "[[Microbial Ecology]]"
  - "[[Fixed Point]]"
  - "[[Phase Line]]"
  - "[[Nonlinear Least Squares]]"
  - "[[Model Calibration]]"
  - "[[Parameter Identifiability]]"
  - "[[Model Selection]]"
  - "[[Cancer]]"
  - "[[Logistic Regression]]"
  - "[[Hill Function]]"
  - "[[Michaelis-Menten Kinetics]]"
projects: []
sources:
  - "[[Mathematical Biology (Murray)]]"
  - "[[Nonlinear Dynamics and Chaos (Strogatz)]]"
  - "[[Zwietering 1990 - Modeling of the Bacterial Growth Curve]]"
  - "[[Benzekry 2014 - Classical Mathematical Models for Description and Prediction of Experimental Tumor Growth]]"
  - "[[Monod 1949 - The Growth of Bacterial Cultures]]"
---

# Logistic Growth

> [!abstract]
> Logistic growth is exponential growth whose per-capita rate falls linearly to zero as the population approaches a carrying capacity $K$: the solution is an S-shaped curve with its fastest growth at $K/2$, fitted by nonlinear least squares to plate-reader growth curves and tumor volumes, and the building block of the interaction models that follow.

## Definition

The **logistic equation** is

$$\frac{dN}{dt} = rN\left(1 - \frac{N}{K}\right),$$

where $N(t)$ is the population size, $r > 0$ the **intrinsic growth rate** (the per-capita rate when $N$ is small) and $K > 0$ the **carrying capacity**, the size at which the per-capita rate falls to zero. It was proposed by Verhulst in 1838 as the simplest correction of [[Exponential Growth]] for limited resources.[^murray] Its solution is a sigmoid that rises from near-exponential growth to a plateau at $K$.[^murray][^strogatz]

> [!tip] In plain words
> The growth is the exponential pace times the fraction of room left. With room for 1000, a population of 100 keeps 90 % of that pace, one of 900 only 10 %, and one of 1000 stops growing. Above 1000, the population shrinks.

## Why it matters

- **Whole growth curves.** A plate reader returns optical density every few minutes for hours; fitting the logistic, or its relatives, to the whole curve gives a growth rate, a plateau (yield) and a maximal slope in one step, where [[Bacterial Growth]] fits only the exponential window. Reparametrized sigmoid models put the maximal growth rate and the lag time directly into the fit.[^zwietering]
- **Tumor growth.** Experimental tumor volumes decelerate as they grow; logistic-type and Gompertz models are standard candidates, and comparing them on real data shows that the model that describes best is not necessarily the one that predicts best.[^benzekry] See [[Cancer]].
- **A building block.** Competition and predator-prey models start from logistic growth of each species ([[Lotka-Volterra Model]], [[Microbial Ecology]]); its discrete-time version is the logistic map, the textbook route to chaos ([[Discrete-Time Model]]).
- **The same sigmoid elsewhere.** The function $1/(1 + e^{-z})$ is the link of [[Logistic Regression]], and a [[Hill Function]] is a logistic function of $\ln x$.

## Core (L2)

![[logistic-growth-curve-and-rate.svg]]

### Density dependence

Divide by $N$: the **per-capita growth rate** $\frac{1}{N}\frac{dN}{dt} = r(1 - N/K)$ decreases linearly from $r$ at $N \approx 0$ to $0$ at $N = K$, and is negative above $K$. Each individual reproduces less when there are more of them, through competition for food, space or nutrients.[^murray] When $N \ll K$ the bracket is close to 1 and growth is exponential with rate $r$.

### Equilibria and the phase line

Setting $dN/dt = 0$ gives two **fixed points**: $N = 0$ and $N = K$. The right-hand side $g(N) = rN(1 - N/K)$ is a parabola (figure, right): positive between 0 and $K$, negative above $K$. So every positive starting value moves toward $K$: $N = 0$ is unstable ($g'(0) = r > 0$) and $N = K$ is stable ($g'(K) = -r < 0$) ([[Phase Line]], [[Fixed Point]]).[^strogatz] The growth rate $dN/dt$ is maximal at $N = K/2$, where it equals $rK/4$; that point is the **inflection point** of $N(t)$.

### Solving the equation

The equation is separable ([[Separable Differential Equation]]). With partial fractions,

$$\int \frac{dN}{N(1 - N/K)} = \int \left(\frac{1}{N} + \frac{1}{K - N}\right) dN = \ln\frac{N}{K - N} = rt + C,$$

and with $N(0) = N_0$:

$$N(t) = \frac{K}{1 + \dfrac{K - N_0}{N_0}\, e^{-rt}}.$$

> [!tip] In plain words
> The awkward fraction splits into two easy ones, each giving a logarithm. The result says that the log of "population over room left" climbs in a straight line with time, with slope $r$.
>
> At time 0 the exponential is 1 and the result is $N_0$; later it fades, and $N$ tends to $K$. Starting from 100 with room for 1000 and $r = 1$ per hour, the population is about 451 after 2 hours.

Its features follow directly:

- **Inflection time**: $N(t_i) = K/2$ when $t_i = \dfrac{1}{r}\ln\dfrac{K - N_0}{N_0}$; the curve is symmetric around $t_i$.
- **Steepness**: going from 10 % to 90 % of $K$ takes $\ln 81 / r \approx 4.39/r$, whatever $K$ and $N_0$.
- **Linearization**: if $K$ is known, the **logit** $\ln\dfrac{N}{K - N} = r(t - t_i)$ is a straight line of slope $r$ (Exercise 3), the logistic analogue of the semi-log plot of [[Exponential Growth]].

### Bio: growth curves from plate readers

A blank-subtracted optical-density curve (lag, exponential phase, deceleration, stationary phase; [[Bacterial Growth]]) is close to a sigmoid. Zwietering and colleagues compared logistic, Gompertz, Richards and related sigmoids for bacterial growth curves and reparametrized them so that the **maximum specific growth rate** $\mu_m$ and the **lag time** $\lambda$ are fitted parameters; for their *Lactobacillus plantarum* data the modified Gompertz equation was statistically sufficient.[^zwietering] For a logistic curve the construction is geometric (figure, left): the tangent at the inflection point has slope $\mu_m = rK/4$, and the lag $\lambda$ is where that tangent crosses the baseline (derivation in the Mathematical representation). The same parameters therefore describe the same curve in two languages: $(r, K, N_0)$ for the mechanism, $(\mu_m, \lambda, K)$ for the phenotype.

### Bio: tumor growth

Tumor volume curves in mice also decelerate. Benzekry and colleagues compared nine classical models, including exponential, power law, Gompertz and generalized logistic, on a lung and a breast tumor system: the best-describing model was not always the best predictor, the generalized logistic model predicted the breast data best, and forecasts for the lung data were poor.[^benzekry] The generalized logistic $\dot V = aV[1 - (V/K)^{\nu}]$ contains the logistic ($\nu = 1$) and, as $\nu \to 0$ with $a\nu$ fixed, the Gompertz model $\dot V = a\nu V\ln(K/V)$ (Mathematical representation).

## Advanced (L3)

### Fitting: nonlinear least squares and what the data can tell

The solution is nonlinear in $r$, $K$ and $N_0$, so parameters are estimated by [[Nonlinear Least Squares]]: minimize $\sum_i [y_i - N(t_i; r, K, N_0)]^2$ numerically from a starting guess. Two practical lessons (Computational representation, invented data):

- **The plateau determines $K$.** Fitted on the whole curve, $K = 1.189 \pm 0.013$; fitted only up to 5 h, before the inflection, $K = 1.48 \pm 0.34$. Before the inflection the data are nearly exponential and say almost nothing about where growth will stop ([[Parameter Identifiability]]).
- **$r$ is not the observed doubling rate late in the curve.** $\ln 2 / r$ is the doubling time at low density only; near $K$ the population barely grows.

Report the fitted window, the error model and parameter uncertainties ([[Model Calibration]]).

### Logistic, Gompertz and model choice

The Gompertz model $\dot N = rN\ln(K/N)$ has solution $N(t) = K\exp[\ln(N_0/K)\,e^{-rt}]$ and an inflection at $N = K/e \approx 0.37K$ instead of $K/2$: it is asymmetric, with a long slow approach to the plateau (Exercise 4). Choosing between such models is [[Model Selection]]: compare residuals and an information criterion, then check whether the parameters are plausible (Exercise 5). Many sigmoids fit a single curve almost equally well,[^zwietering][^benzekry] so a good fit does not identify the mechanism.

### Where does logistic growth come from?

The logistic is phenomenological, but a mechanism can produce it. In a batch culture, let a nutrient $S$ be consumed with yield $Y$ (cells per unit nutrient), so $S = (N_{\max} - N)/Y$ with $N_{\max} = N_0 + YS_0$, and let growth follow Monod's law $\mu = \mu_{\max} S/(K_s + S)$ ([[Bacterial Growth]], [[Michaelis-Menten Kinetics]]).[^monod] When $S \ll K_s$ throughout, $\mu \approx \mu_{\max} S/K_s$ and

$$\frac{dN}{dt} \approx \frac{\mu_{\max}}{K_s Y}(N_{\max} - N)\,N = rN\left(1 - \frac{N}{N_{\max}}\right), \qquad r = \frac{\mu_{\max} N_{\max}}{K_s Y}:$$

logistic growth, with the carrying capacity set by the initial nutrient (Exercise 6). When $S_0 \gg K_s$, growth instead stays near-exponential until the nutrient runs out and stops abruptly, which the logistic does not capture. Adding a time delay to density dependence, or making generations discrete, can turn the monotone approach into oscillations ([[Discrete-Time Model]]).[^murray]

> [!tip] In plain words
> The nutrient left in the flask shrinks in step with the growth of the population. If the cells grow in proportion to the nutrient left, their speed is proportional to cells times remaining room: exactly the logistic equation.

## Mathematical representation

- **ODE**: $\dot N = rN(1 - N/K)$; per-capita rate $r(1 - N/K)$; fixed points $0$ (unstable) and $K$ (stable).
- **Solution**: $N(t) = K / [1 + ((K - N_0)/N_0)e^{-rt}] = K / [1 + e^{-r(t - t_i)}]$, $t_i = r^{-1}\ln[(K - N_0)/N_0]$.
- **Inflection**: $\ddot N = r\dot N(1 - 2N/K)$ vanishes at $N = K/2$; maximal rate $\dot N_{\max} = rK/4$.
- **Tangent lag**: the tangent at the inflection, $N = K/2 + (rK/4)(t - t_i)$, crosses $N = 0$ at $\lambda = t_i - 2/r$. Writing $\mu_m = rK/4$, one has $r = 4\mu_m/K$ and $t_i = \lambda + K/(2\mu_m)$, so

$$N(t) = \frac{K}{1 + \exp\!\left[\dfrac{4\mu_m}{K}(\lambda - t) + 2\right]},$$

the logistic written with maximal slope and lag as parameters (applied to the logarithm of counts, $\mu_m$ becomes a maximum specific growth rate).[^zwietering]

> [!tip] In plain words
> The same S-shaped curve, set by two quantities readable on a plot: $\mu_m$, its steepest slope, and $\lambda$, the time where the line along that steepest part meets zero. At $t = \lambda$, the population is about 12 % of $K$.

- **Gompertz**: $\dot N = rN\ln(K/N)$, $N(t) = K\exp[\ln(N_0/K)e^{-rt}]$, inflection at $K/e$, maximal rate $rK/e$.
- **Generalized logistic**: $\dot V = aV[1 - (V/K)^{\nu}]$; since $[1 - (V/K)^{\nu}]/\nu \to \ln(K/V)$ as $\nu \to 0$, it tends to Gompertz with rate $a\nu$.

## Computational representation

```python
import math
import numpy as np
from scipy.optimize import curve_fit


def logistic(t, r, K, n0):
    """Solution of dN/dt = r N (1 - N/K) with N(0) = n0."""
    return K / (1 + (K - n0) / n0 * np.exp(-r * t))


def gompertz(t, r, K, n0):
    """Solution of dN/dt = r N ln(K/N) with N(0) = n0."""
    return K * np.exp(np.log(n0 / K) * np.exp(-r * t))


# Invented plate-reader curve: blank-subtracted OD600 every 30 min, true r = 0.9/h, K = 1.2, N0 = 0.01
rng = np.random.default_rng(4)
t = np.arange(0, 14.01, 0.5)
od = logistic(t, 0.9, 1.2, 0.01) * np.exp(rng.normal(0, 0.04, t.size)) + rng.normal(0, 0.003, t.size)

for label, keep in (("whole curve (0-14 h)", t <= 14), ("before inflection (0-5 h)", t <= 5)):
    p, cov = curve_fit(logistic, t[keep], od[keep], p0=(1.0, od[keep].max(), 0.02), maxfev=20000)
    se = np.sqrt(np.diag(cov))
    print(f"{label}: r = {p[0]:.3f} +/- {se[0]:.3f} /h, K = {p[1]:.3f} +/- {se[1]:.3f}, "
          f"N0 = {p[2]:.4f}; doubling time ln2/r = {math.log(2) / p[0]:.2f} h")

# Derived quantities of the whole-curve fit
r, K, n0 = curve_fit(logistic, t, od, p0=(1.0, 1.2, 0.02))[0]
t_i = math.log((K - n0) / n0) / r
print(f"inflection t_i = {t_i:.2f} h, max rate rK/4 = {r * K / 4:.3f} OD/h, "
      f"10% to 90% of K in ln(81)/r = {math.log(81) / r:.2f} h")
```

```text
whole curve (0-14 h): r = 0.925 +/- 0.052 /h, K = 1.189 +/- 0.013, N0 = 0.0092; doubling time ln2/r = 0.75 h
before inflection (0-5 h): r = 0.864 +/- 0.050 /h, K = 1.482 +/- 0.335, N0 = 0.0106; doubling time ln2/r = 0.80 h
inflection t_i = 5.25 h, max rate rK/4 = 0.275 OD/h, 10% to 90% of K in ln(81)/r = 4.75 h
```

`curve_fit` returns the estimates and their covariance matrix, computed from the local curvature of the residual sum of squares; the standard errors assume the model is right and the noise independent. Starting values matter for nonlinear fits: use the maximum OD for $K$ and a log-scale slope for $r$.

## Worked example

> [!example] Reading a logistic curve ($r = 1$ h⁻¹, $K = 1$, $N_0 = 0.01$, the figure's curve)
> 1. **Inflection**: $t_i = \ln[(1 - 0.01)/0.01] = \ln 99 = 4.60$ h, where $N = 0.5$.
> 2. **Fastest growth**: $rK/4 = 0.25$ units per hour, at $t_i$.
> 3. **Tangent lag**: $\lambda = t_i - 2/r = 2.60$ h. The curve is not flat before 2.6 h (it grows exponentially from the start); the lag is a geometric summary of when growth becomes visible on a linear axis.
> 4. **Steepness**: from 10 % to 90 % of $K$ in $\ln 81 = 4.39$ h.
> 5. **Comparison with exponential**: at $t = 4$ h the exponential model predicts $0.01e^4 = 0.55$, the logistic $1/(1 + 99e^{-4}) = 0.36$: by then density dependence has already cut growth noticeably, although $N$ is still below $K/2$.

## Common misconceptions

> [!warning] "$r$ is the growth rate of the culture"
> It is the per-capita rate in the limit $N \to 0$. The observed per-capita rate is $r(1 - N/K)$, which halves at $K/2$ and vanishes at the plateau; a doubling time computed late in the curve underestimates $r$.

> [!warning] "A good sigmoid fit shows that growth is logistic"
> Logistic, Gompertz, Richards and other sigmoids often fit one curve almost equally well,[^zwietering] and the best descriptive model need not predict best.[^benzekry] Treat the fit as a summary (rate, lag, plateau), not as evidence for a mechanism.

> [!warning] "The carrying capacity can be estimated from the early part of the curve"
> Before the inflection the logistic is nearly exponential and $K$ is barely constrained: on the invented data its standard error grows 25-fold when only the first 5 h are used. Grow cultures into stationary phase if $K$ matters.

## Exercises

> [!question] Exercise 1 (L2)
> A culture follows the logistic model with $r = 0.6$ h⁻¹, $K = 10^9$ cells/mL and $N_0 = 10^6$ cells/mL. When is growth fastest, how fast is it, and how long does it take to go from 10 % to 90 % of $K$?

> [!success]- Solution
> $t_i = \ln[(10^9 - 10^6)/10^6]/0.6 = \ln 999/0.6 = 6.91/0.6 = 11.5$ h. Maximal rate $rK/4 = 1.5 \times 10^8$ cells/mL/h. From 10 % to 90 %: $\ln 81/0.6 = 7.3$ h.

> [!question] Exercise 2 (L2)
> Derive the logistic solution from $\dot N = rN(1 - N/K)$ by separation of variables, and check that it satisfies $N(0) = N_0$ and $N \to K$.

> [!success]- Solution
> $\frac{K\,dN}{N(K - N)} = r\,dt$ and $\frac{K}{N(K - N)} = \frac1N + \frac1{K - N}$, so $\ln\frac{N}{K - N} = rt + \ln\frac{N_0}{K - N_0}$. Exponentiate and solve for $N$: $N = K/[1 + \frac{K - N_0}{N_0}e^{-rt}]$. At $t = 0$ the denominator is $K/N_0$, giving $N_0$; as $t \to \infty$, $e^{-rt} \to 0$ and $N \to K$.

> [!question] Exercise 3 (L2)
> With $K = 1$ known, invented measurements give $N(0) = 0.05$, $N(2) = 0.28$, $N(4) = 0.74$. Estimate $r$ from the logit.

> [!success]- Solution
> Logits $\ln[N/(1 - N)]$: $-2.944$, $-0.944$, $1.046$. Slopes: $(-0.944 + 2.944)/2 = 1.00$ and $(1.046 + 0.944)/2 = 0.995$, so $r \approx 1.0$ h⁻¹ and $t_i = 2.944/1.0 \approx 2.9$ h (logit 0).

> [!question] Exercise 4 (L3)
> For the Gompertz model $\dot N = rN\ln(K/N)$, find the size at the inflection point and the maximal growth rate. Compare with the logistic.

> [!success]- Solution
> $g(N) = rN\ln(K/N)$, $g'(N) = r[\ln(K/N) - 1] = 0$ at $N = K/e \approx 0.37K$; $g(K/e) = rK/e \approx 0.37rK$. The logistic inflects at $0.5K$ with rate $0.25rK$. Gompertz curves accelerate over a shorter range and approach the plateau more slowly.

> [!question] Exercise 5 (L3, Python)
> Fit the logistic and the Gompertz model to the invented curve of the Computational representation and compare them with the residual sum of squares (RSS) and $\mathrm{AIC} = n\ln(\mathrm{RSS}/n) + 2k$ for $k = 3$ parameters. Are the Gompertz parameters plausible?

> [!success]- Solution
> ```python
> n = t.size
> for name, model in (("logistic", logistic), ("Gompertz", gompertz)):
>     p, _ = curve_fit(model, t, od, p0=(0.8, 1.2, 0.02), bounds=([0, 0, 1e-9], [10, 10, 1]))
>     rss = float(np.sum((od - model(t, *p)) ** 2))
>     aic = n * math.log(rss / n) + 2 * 3
>     print(f"{name:9s}: r = {p[0]:.3f}, K = {p[1]:.3f}, N0 = {p[2]:.1e}, RSS = {rss:.5f}, AIC = {aic:.1f}")
> # logistic : r = 0.925, K = 1.189, N0 = 9.2e-03, RSS = 0.04391, AIC = -182.3
> # Gompertz : r = 0.613, K = 1.212, N0 = 8.2e-08, RSS = 0.05878, AIC = -173.8
> ```
> The logistic wins by 8.5 AIC units, as it should on data simulated from it. The Gompertz fit also betrays itself through its parameters: an initial OD of $8 \times 10^{-8}$ and an initial specific growth rate $r\ln(K/N_0) \approx 10$ h⁻¹ are implausible. Fitting the data on the log scale, as in [[Bacterial Growth]], would weight the early points more and can change the ranking; state the error model with the comparison.

> [!question] Exercise 6 (L3)
> Starting from Monod growth $\dot N = \mu_{\max}\frac{S}{K_s + S}N$ with nutrient consumption $S = (N_{\max} - N)/Y$, show that logistic growth is recovered when $S_0 \ll K_s$, and give $r$ and $K$. What happens when $S_0 \gg K_s$?

> [!success]- Solution
> If $S \le S_0 \ll K_s$, then $S/(K_s + S) \approx S/K_s$ and $\dot N \approx \frac{\mu_{\max}}{K_sY}(N_{\max} - N)N$, which is logistic with $K = N_{\max} = N_0 + YS_0$ and $r = \mu_{\max}N_{\max}/(K_sY)$. If $S_0 \gg K_s$, the cells grow at nearly $\mu_{\max}$ (exponential) until $S$ falls to the order of $K_s$, then stop within a few generations: a sharper corner than the logistic, which is why other sigmoids sometimes fit growth curves better.

## Mastery checklist

- [ ] 1 Recognized: I can write the logistic equation, define $r$ and $K$, and sketch the S-shaped solution.
- [ ] 2 Understood: I can explain density dependence, find and classify the equilibria, and locate the inflection at $K/2$ with rate $rK/4$.
- [ ] 3 Practiced: I can solve the equation, linearize it with the logit, and fit logistic and Gompertz models with nonlinear least squares in Python.
- [ ] 4 Applied: I fitted real plate-reader or tumor-volume curves and reported rate, lag, plateau and their uncertainties.
- [ ] 5 Explained: I can teach why $K$ needs data past the inflection, why sigmoid fits do not identify mechanisms, and how Monod kinetics can produce logistic growth.

## References

[^murray]: [[Mathematical Biology (Murray)]], 3rd ed. (2002), Volume I, continuous population models for a single species (the Verhulst logistic equation, carrying capacity, delay models).
[^strogatz]: [[Nonlinear Dynamics and Chaos (Strogatz)]], 3rd ed. (2024), one-dimensional flows (fixed points, stability, the logistic equation for population growth).
[^zwietering]: [[Zwietering 1990 - Modeling of the Bacterial Growth Curve]], *Applied and Environmental Microbiology* 56(6):1875-1881 (logistic, Gompertz, Richards, Schnute and Stannard models; reparametrization with maximum specific growth rate and lag time; modified Gompertz sufficient for *L. plantarum*).
[^benzekry]: [[Benzekry 2014 - Classical Mathematical Models for Description and Prediction of Experimental Tumor Growth]], *PLoS Computational Biology* 10(8):e1003800 (nine models on two mouse tumor systems; descriptive versus predictive power; generalized logistic best for the breast data).
[^monod]: [[Monod 1949 - The Growth of Bacterial Cultures]], *Annual Review of Microbiology* 3:371-394 (hyperbolic dependence of the growth rate on a limiting nutrient).
