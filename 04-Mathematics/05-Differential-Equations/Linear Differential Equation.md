---
aliases:
  - First-Order Linear Differential Equation
  - Linear ODE
  - Integrating Factor
  - Production-Degradation Kinetics
  - Équation différentielle linéaire
tags:
  - type/concept
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Ordinary Differential Equation]]"
  - "[[Separable Differential Equation]]"
  - "[[Integral]]"
  - "[[Exponential Function]]"
  - "[[Differentiation Rules]]"
related:
  - "[[Second-Order Linear Differential Equation]]"
  - "[[System of Differential Equations]]"
  - "[[Fixed Point]]"
  - "[[Direction Field]]"
  - "[[Euler Method]]"
  - "[[Messenger RNA]]"
  - "[[Gene Expression]]"
  - "[[Steady-State Approximation]]"
  - "[[Compartmental Model]]"
  - "[[Rate Law]]"
  - "[[Vector Space]]"
  - "[[RNA Velocity]]"
projects: []
sources:
  - "[[Calculus (OpenStax)]]"
  - "[[MIT 18.03SC - Differential Equations]]"
  - "[[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]]"
  - "[[La Manno 2018 - RNA Velocity of Single Cells]]"
---

# Linear Differential Equation

> [!abstract]
> A first-order linear ODE, $y' + p(t)\,y = q(t)$, is always solvable with one integral (the integrating factor); its solutions add up (superposition), and in biology it is the law of every quantity that is produced and degraded, which settles to steady state on a time scale set by its degradation rate.

## Definition

A **first-order linear ODE** is one that can be written in the **standard form**

$$y' + p(t)\,y = q(t),$$

with $p$ and $q$ functions of $t$ only; it is **homogeneous** if $q \equiv 0$.[^os45] Multiplying by the **integrating factor** $\mu(t) = e^{\int p(t)\,dt}$ turns the left side into an exact derivative, $(\mu y)' = \mu q$, which is integrated directly.[^os45][^1803] Linear equations of higher order, $a_n(t)y^{(n)} + \dots + a_0(t)y = g(t)$, share the superposition structure below; the second-order case is [[Second-Order Linear Differential Equation]].

> [!tip] In plain words
> The slope of $y$, plus $y$ times a factor $p$, equals a given input $q$. Factor and input may change with time, but $y$ and its slope only appear multiplied by such factors and added: never squared, never inside another function.

## Why it matters

- **Production and degradation.** An mRNA transcribed at rate $k$ and degraded at rate $\gamma$, a protein translated from its mRNA, a drug infused into plasma, a label washing out of a compartment: all obey $y' + \gamma y = q(t)$ ([[Messenger RNA]], [[Compartmental Model]]). Per-gene synthesis and degradation models of this kind were fitted genome-wide by Schwanhäusser and colleagues.[^schwan]
- **Timing experiments.** How long after induction to wait before measuring, and why stable transcripts respond slowly, follow from one number: $1/\gamma$.
- **Expression time courses are filtered inputs.** The solution is a weighted sum (a convolution) of past production, so an mRNA level is a delayed, smoothed record of transcription: the reason a rhythm in RNA-seq lags and flattens the rhythm of transcription.
- **Single-cell dynamics.** RNA velocity applies the same equation to unspliced and spliced reads to infer where each cell's expression is heading ([[RNA Velocity]]).[^lamanno]

## Core (L2)

### The integrating factor

Start from $y' + p\,y = q$ and choose $\mu$ with $\mu' = p\,\mu$, i.e. $\mu = e^{P(t)}$ with $P' = p$. By the product rule ([[Differentiation Rules]]),

$$(\mu y)' = \mu y' + \mu' y = \mu\,(y' + p\,y) = \mu\,q.$$

> [!tip] In plain words
> Multiplying by the well-chosen $\mu$ turns the left side into the derivative of one single product, $\mu y$. Its rate of change is then known at every moment, so undoing one derivative is enough to find $y$.

Integrating ([[Integral]]) and dividing by $\mu > 0$:

$$y(t) = e^{-P(t)}\left(\int e^{P(t)}q(t)\,dt + C\right).$$

> [!tip] In plain words
> Multiply the input by the factor $e^{P(t)}$ and add it up over time (∫), add a constant $C$ that the starting value will fix, then divide by the factor. This last division is the $e^{-P(t)}$ in front.

Recipe: (1) put the equation in standard form, coefficient of $y'$ equal to 1; (2) compute $\mu = e^{\int p}$ (any antiderivative works); (3) integrate $\mu q$; (4) divide by $\mu$; (5) fix $C$ with $y(t_0)$.[^os45]

### Superposition

Write $L[y] = y' + p\,y$. Because $L[c_1y_1 + c_2y_2] = c_1L[y_1] + c_2L[y_2]$:

- The general solution is **particular + homogeneous**: $y = y_p + C\,e^{-P(t)}$, where $y_p$ is any one solution and $Ce^{-P}$ is the general solution of $L[y] = 0$ (solutions of the homogeneous equation form a one-dimensional [[Vector Space]]).
- **Inputs add, responses add**: if $L[y_1] = q_1$ and $L[y_2] = q_2$, then $L[y_1 + y_2] = q_1 + q_2$. A pulse of transcription is a step up minus a delayed step up, so its response is the difference of two step responses (verified in the code below).

Superposition fails for nonlinear equations: the sum of two logistic curves is not a logistic curve ([[Ordinary Differential Equation#Exercises]]).

### Bio: production-degradation kinetics

For constant $p = \gamma$ and $q = k$, $\mu = e^{\gamma t}$ and

$$m' + \gamma m = k \quad\Longrightarrow\quad m(t) = m^* + (m_0 - m^*)e^{-\gamma t}, \qquad m^* = \frac{k}{\gamma}.$$

> [!tip] In plain words
> The level starts at $m_0$ and closes its gap to the final value $m^*$, fast at first, then more and more slowly. With $k = 10$ and $\gamma = 2$, it settles at 5, whatever the start.

| Quantity | Set by | Meaning |
|---|---|---|
| steady state $m^* = k/\gamma$ | production **and** degradation | doubling $k$ or halving $\gamma$ doubles the level |
| time scale $\tau = 1/\gamma$ | degradation only | after $\tau$, 63 % of the gap to $m^*$ is closed |
| response half-time $\ln 2/\gamma$ | degradation only | equals the molecule's half-life |
| 90 % response $\ln 10/\gamma$ | degradation only | 3.32 half-lives |

![[production-degradation-steady-state-approach.svg]]

With the median half-lives measured in NIH3T3 cells, about 9 h for mRNAs and 46 h for proteins,[^schwan] a typical mRNA needs about 30 h and a typical protein about 6 days to complete 90 % of a change in production. These are medians over one cell line in steady-state culture; individual genes span a wide range.

**Steady state is a balance, not rest.** At $m^*$, molecules are still made at rate $k$ and destroyed at rate $\gamma m^* = k$; only the net change is zero ([[Fixed Point]], [[Steady-State Approximation]]).

### The convolution form

For constant $\gamma$ and any input $q(t)$, the integrating factor gives

$$m(t) = m_0e^{-\gamma t} + \int_0^t e^{-\gamma(t - s)}\,q(s)\,ds.$$

> [!tip] In plain words
> Two parts to add: what is left of the starting stock, and what is left of everything made since (∫ adds up all past moments). Old production counts little. With $\gamma = 0.1$ per hour, molecules made 10 hours ago count for 37 %.

Reading: the $q(s)\,ds$ molecules made around time $s$ each survive to $t$ with probability $e^{-\gamma(t - s)}$ (first-order decay has exponential lifetimes, [[Exponential Distribution]]). The level today is the sum of past production weighted by survival: recent production counts fully, production older than a few $1/\gamma$ is forgotten.

## Advanced (L3)

**Global existence.** If $p$ and $q$ are continuous on an interval $I$, the formula above defines a solution on all of $I$, and every solution satisfies $(\mu y)' = \mu q$, so the solution through $(t_0, y_0)$ is unique. Linear equations cannot blow up in finite time, unlike $y' = y^2$ ([[Ordinary Differential Equation#Advanced (L3)]]).

**Dilution by growth.** In a growing cell, the concentration $c = n/V$ falls as the volume grows even without degradation. With $V' = \mu V$ (exponential growth at rate $\mu$) and molecule number $n' = k - \gamma n$,

$$c' = \frac{n'}{V} - \frac{n V'}{V^2} = \frac{k}{V} - (\gamma + \mu)\,c.$$

> [!tip] In plain words
> A concentration falls for two reasons: molecules are destroyed, and the cell grows, so the same molecules fill more space. The two rates add up. With $\gamma = 0.1$ and $\mu = 0.4$ per hour, the total removal rate is 0.5 per hour.

The effective removal rate is $\gamma + \mu$. For a stable protein ($\gamma \ll \mu$), dilution dominates and the response time is about one doubling time $\ln 2/\mu$ (Exercise 4).

**A two-stage cascade.** A protein translated from the mRNA above, $p' + \alpha p = \beta m(t)$, is again linear, with the mRNA as input. After induction from zero ($m_0 = p_0 = 0$, $\alpha \neq \gamma$):

$$p(t) = p^*\left[1 - \frac{\alpha e^{-\gamma t} - \gamma e^{-\alpha t}}{\alpha - \gamma}\right], \qquad p^* = \frac{\beta k}{\gamma\alpha}.$$

> [!tip] In plain words
> The protein climbs from zero to its final level $p^*$, and the bracket says what fraction of the way is done: 0 at the start, close to 1 once both decays have had time to act. The slower decay sets the pace.

The protein starts with zero slope (no mRNA yet) and lags both its own decay time and that of its mRNA (Exercise 5).

**Rhythmic input.** For $m' + \gamma m = k_0 + k_1\cos\omega t$, try $m_p = k_0/\gamma + \operatorname{Re}(Ce^{i\omega t})$: $(i\omega + \gamma)C = k_1$, so

$$m_p(t) = \frac{k_0}{\gamma} + \frac{k_1}{\sqrt{\gamma^2 + \omega^2}}\cos(\omega t - \varphi), \qquad \tan\varphi = \frac{\omega}{\gamma}.$$

> [!tip] In plain words
> The input goes up and down like a wave. The level follows at the same rhythm around its average $k_0/\gamma$, but late and with softened swings. The faster the rhythm $\omega$ compared with the decay $\gamma$, the smaller the swings.

Every solution converges to $m_p$ (the homogeneous part decays). Compared with an instantly equilibrating molecule (amplitude $k_1/\gamma$), the relative amplitude is $\gamma/\sqrt{\gamma^2 + \omega^2}$ and the delay is $\varphi/\omega$. For a 24 h rhythm ($\omega = 2\pi/24$ h⁻¹): half-life 1 h gives relative amplitude 0.935 and delay 1.38 h; 9 h gives 0.282 and 4.91 h; 46 h gives 0.057 and 5.78 h. Stable transcripts flatten a transcriptional rhythm and delay it by up to a quarter period (6 h).

## Frontier (M1)

**RNA velocity.** La Manno and colleagues model each gene with unspliced ($u$) and spliced ($s$) mRNA, transcription rate $\alpha$, splicing rate $\beta$ and degradation rate $\gamma$:[^lamanno]

$$u' = \alpha - \beta u, \qquad s' = \beta u - \gamma s.$$

> [!tip] In plain words
> Splicing takes $\beta u$ out of the unspliced pool and puts it into the spliced pool, so the term appears twice with opposite signs. If more arrives than is degraded, $s'$ is positive: spliced mRNA is rising. The prime means "how fast it changes".

This is the two-stage cascade above with $u$ in the role of the mRNA and $s$ in that of the protein. At steady state $u^* = \alpha/\beta$ and $s^* = \alpha/\gamma$, so $u^* = (\gamma/\beta)\,s^*$: cells at equilibrium lie on a line through the origin in the $(s, u)$ plane. The velocity $v = s' = \beta u - \gamma s$ is positive for a cell above that line (more unspliced RNA than equilibrium predicts: the gene is being induced) and negative below it (being repressed). Unspliced reads, 15-25 % of the reads in the protocols the authors examined, make this estimable from a single snapshot, and combining genes extrapolates each cell's expression a few hours ahead.[^lamanno] The inference rests on the model's assumptions (rates constant per gene and shared across the cells compared), which is where its known failures come from ([[RNA Velocity]], [[Single-Cell RNA Sequencing]]).

## Mathematical representation

Let $p, q$ be continuous on an interval $I$, $t_0 \in I$, $y_0 \in \mathbb{R}$, and $P(t) = \int_{t_0}^{t}p(s)\,ds$. The unique solution of $y' + p(t)y = q(t)$, $y(t_0) = y_0$ on $I$ is

$$y(t) = e^{-P(t)}\left(y_0 + \int_{t_0}^{t}e^{P(s)}q(s)\,ds\right).$$

> [!tip] In plain words
> Start from $y_0$, add up all the input received since $t_0$, each bit with its own weight, then multiply by $e^{-P(t)}$. At time $t_0$, nothing has been added yet and this factor is 1, so $y$ is exactly $y_0$.

With $L[y] = y' + p\,y$, the solution set of $L[y] = q$ is the affine set $y_p + \{Ce^{-P} : C \in \mathbb{R}\}$. For constant $p = \gamma$ and $t_0 = 0$ the formula is the convolution $y = y_0e^{-\gamma t} + (G * q)(t)$ with kernel $G(t) = e^{-\gamma t}$, $t \geq 0$: the response to a unit impulse of production.

## Computational representation

The constant-coefficient formula needs only one integral, computed here with the trapezoid rule ([[Numerical Integration]]); the same function checks the closed form and demonstrates superposition.

```python
import math

def solve_linear(gamma, q, y0, t_end, n=20_000):
    """y' + gamma*y = q(t), y(0) = y0, via y(t) = y0 e^{-gamma t} + int_0^t e^{-gamma (t-s)} q(s) ds.
    Trapezoid rule on n intervals; returns y(t_end)."""
    h = t_end / n
    vals = [math.exp(-gamma * (t_end - i * h)) * q(i * h) for i in range(n + 1)]
    integral = h * (sum(vals) - (vals[0] + vals[-1]) / 2)
    return y0 * math.exp(-gamma * t_end) + integral

gamma = math.log(2) / 9.0                    # median mRNA half-life, 9 h
k = 20.0                                     # transcription, molecules/h (invented)
step = lambda T: (lambda s: k if s >= T else 0.0)        # transcription switched on at T
for t in (9.0, 29.9):
    exact = k / gamma * (1 - math.exp(-gamma * t))
    print(f"step:  m({t}) = {solve_linear(gamma, step(0), 0.0, t):.2f}   closed form {exact:.2f}")

# Superposition: a 6 h pulse of transcription = step at 0 minus step at 6 h
pulse = lambda s: k if 0 <= s < 6 else 0.0
for t in (6.0, 12.0, 24.0):
    direct = solve_linear(gamma, pulse, 0.0, t)
    sup = solve_linear(gamma, step(0), 0.0, t) - solve_linear(gamma, step(6), 0.0, t)
    print(f"pulse: m({t:4.1f}) = {direct:7.2f}   step(0) - step(6) = {sup:7.2f}")
```

Output:

```text
step:  m(9.0) = 129.84   closed form 129.84
step:  m(29.9) = 233.72   closed form 233.72
pulse: m( 6.0) =   96.09   step(0) - step(6) =   96.09
pulse: m(12.0) =   60.54   step(0) - step(6) =   60.54
pulse: m(24.0) =   24.03   step(0) - step(6) =   24.03
```

After the 6 h pulse, the mRNA decays with its 9 h half-life (96.09 → 24.03 over 18 h, two half-lives). For time-varying $p(t)$ or nonlinear terms, a general solver is used instead ([[Euler Method]], [[Runge-Kutta Method]]).

## Worked example

> [!example] Induction of a gene
> An mRNA with the median half-life of 9 h[^schwan] sits at a basal level of 20 molecules per cell. At $t = 0$ its transcription rate increases tenfold (invented values).
>
> 1. **Parameters**: $\gamma = \ln 2/9 = 0.077$ h⁻¹; basal $k_0 = \gamma \cdot 20 = 1.54$ molecules/h; induced $k = 15.4$ molecules/h; new steady state $m^* = k/\gamma = 200$.
> 2. **Solution**: $m(t) = 200 + (20 - 200)e^{-\gamma t} = 200 - 180e^{-\gamma t}$.
> 3. **Half-way** (110 molecules): $180e^{-\gamma t} = 90 \Rightarrow t = \ln 2/\gamma = 9.0$ h.
> 4. **90 % of the change** (182 molecules): $180e^{-\gamma t} = 18 \Rightarrow t = \ln 10/\gamma = 29.9$ h.
> 5. **Design consequence**: an RNA-seq sample taken 4 h after induction sees only $1 - e^{-0.077 \cdot 4} = 26.5$ % of the eventual change. With a 2 h half-life the same gene would reach 90 % in 6.6 h. Fold changes measured early under-report stable transcripts.

## Common misconceptions

> [!warning] "Stronger production gives a faster response"
> Production sets the level ($k/\gamma$), not the speed. The time scale $1/\gamma$ depends on degradation (plus dilution) only: to respond fast, a cell needs unstable molecules, not stronger promoters.

> [!warning] "Compute the integrating factor from the equation as written"
> $\mu = e^{\int p}$ is valid only in standard form. For $t\,y' + 2y = t^2$, the factor is $e^{\int 2/t\,dt} = t^2$, not $e^{\int 2\,dt}$.

> [!warning] "The steady state is reached after a few half-lives"
> It is approached, never reached: the gap shrinks by half every half-life. "Reached" must be given a tolerance (90 % at 3.32 half-lives, 99 % at 6.64).

> [!warning] "An mRNA level measures transcription"
> It is transcription filtered by decay: past production weighted by $e^{-\gamma(t - s)}$. Two genes with the same transcription and different half-lives differ in level, in fold change after induction, and in the timing of their rhythms ([[Gene Expression]]).

## Exercises

> [!question] Exercise 1 (L2)
> Solve $y' + 2y = 6$, $y(0) = 0$ with an integrating factor. Give the steady state, the time scale and the time to reach 2.7.

> [!success]- Solution
> $\mu = e^{2t}$, $(e^{2t}y)' = 6e^{2t}$, $e^{2t}y = 3e^{2t} + C$, $y = 3 + Ce^{-2t}$; $y(0) = 0$ gives $C = -3$: $y = 3(1 - e^{-2t})$. Steady state 3, time scale $1/2$. $y = 2.7 \Leftrightarrow e^{-2t} = 0.1 \Leftrightarrow t = \ln 10/2 = 1.15$.

> [!question] Exercise 2 (L2)
> Solve $t\,y' + 2y = t^2$ for $t > 0$ with $y(1) = 0$.

> [!success]- Solution
> Standard form $y' + (2/t)y = t$; $\mu = e^{2\ln t} = t^2$; $(t^2y)' = t^3$; $t^2y = t^4/4 + C$; $y = t^2/4 + C/t^2$. $y(1) = 0$ gives $C = -1/4$: $y = \frac{1}{4}(t^2 - t^{-2})$. The homogeneous part $C/t^2$ is a power, not an exponential, because $p$ is not constant.

> [!question] Exercise 3 (L2)
> Transcription is on at rate $k$ during $[0, T]$ and off afterwards; $m(0) = 0$. Use superposition to write $m(t)$ for all $t \geq 0$, and show that the maximum is at $t = T$.

> [!success]- Solution
> The input is $k\,H(t) - k\,H(t - T)$ ($H$ the unit step). The step response is $\frac{k}{\gamma}(1 - e^{-\gamma t})$ for $t \geq 0$, so $m(t) = \frac{k}{\gamma}(1 - e^{-\gamma t})$ for $t \leq T$ and $m(t) = \frac{k}{\gamma}(1 - e^{-\gamma t}) - \frac{k}{\gamma}(1 - e^{-\gamma(t - T)}) = m(T)\,e^{-\gamma(t - T)}$ for $t \geq T$. $m$ increases while production exceeds degradation and decreases once $k = 0$, so the peak is at $T$. The code's 6 h pulse gives $m(6) = 96.09$, then $m(24) = 96.09 \cdot 2^{-2} = 24.03$.

> [!question] Exercise 4 (L3)
> A stable protein ($\gamma \approx 0$) is expressed in bacteria growing exponentially with a doubling time of 30 min (invented value). After its production rate per cell volume is suddenly doubled, how long does its concentration take to complete half the change? What if the protein also had a 30 min half-life?

> [!success]- Solution
> The effective rate is $\gamma + \mu$ with $\mu = \ln 2/0.5 = 1.386$ h⁻¹. With $\gamma = 0$, the half-time is $\ln 2/\mu = 30$ min, one doubling time: dilution alone sets the response. With a 30 min half-life too, $\gamma + \mu = 2.77$ h⁻¹ and the half-time drops to 15 min, at the cost of making (and destroying) twice as many molecules for the same concentration.

> [!question] Exercise 5 (L3, Python)
> Derive the cascade formula for $p(t)$ given above (integrating factor $e^{\alpha t}$, input $\beta m^*(1 - e^{-\gamma t})$). Then, with the median half-lives of 9 h (mRNA) and 46 h (protein), compute $m/m^*$ and $p/p^*$ at 24, 72 and 168 h after induction from zero, and the time at which the protein reaches half its steady state.

> [!success]- Solution
> $(e^{\alpha t}p)' = \beta m^*(e^{\alpha t} - e^{(\alpha - \gamma)t})$, so $e^{\alpha t}p = \beta m^*\left(\frac{e^{\alpha t}}{\alpha} - \frac{e^{(\alpha - \gamma)t}}{\alpha - \gamma}\right) + C$; $p(0) = 0$ fixes $C$, and simplifying gives the formula, with $p^* = \beta m^*/\alpha$.
>
> ```python
> alpha, beta = math.log(2) / 46, 50.0       # protein: 46 h; beta proteins per mRNA per hour (invented)
> def p_closed(t):
>     pss = beta * k / (gamma * alpha)
>     return pss * (1 - (alpha * math.exp(-gamma * t) - gamma * math.exp(-alpha * t)) / (alpha - gamma))
> pss = beta * k / (gamma * alpha)
> for t in (24, 72, 168):
>     print(f"t = {t:3d} h  m/m* = {1 - math.exp(-gamma*t):.3f}  p/p* = {p_closed(t)/pss:.3f}")
> lo, hi = 0, 1000                           # bisection for p/p* = 0.5
> for _ in range(100):
>     mid = (lo + hi) / 2
>     lo, hi = (mid, hi) if p_closed(mid) / pss < 0.5 else (lo, mid)
> print("protein half-way time", round(lo, 1), "h; protein alone ln2/alpha =", 46)
> # t =  24 h  m/m* = 0.843  p/p* = 0.172
> # t =  72 h  m/m* = 0.996  p/p* = 0.581
> # t = 168 h  m/m* = 1.000  p/p* = 0.901
> # protein half-way time 60.1 h; protein alone ln2/alpha = 46
> ```
>
> The protein needs 60 h to get half-way, 14 h more than its own half-life, because its input (the mRNA) itself takes time to rise. One day after induction the mRNA has made 84 % of its change and the protein 17 %: comparing transcriptome and proteome at a single early time point confounds regulation with kinetics.

> [!question] Exercise 6 (M1)
> In the RNA velocity model with $\alpha = 4$, $\beta = 1$, $\gamma = 0.5$ (arbitrary time units), find the steady state $(u^*, s^*)$ and the slope $\gamma/\beta$ of the equilibrium line, then the velocity $v = \beta u - \gamma s$ of three cells: $(u, s) = (4, 8)$, $(4, 3)$, $(1, 8)$. Interpret each.

> [!success]- Solution
> $u^* = \alpha/\beta = 4$, $s^* = \alpha/\gamma = 8$, slope $\gamma/\beta = 0.5$. Velocities: $(4, 8)$: $4 - 4 = 0$, at steady state; $(4, 3)$: $4 - 1.5 = 2.5 > 0$, unspliced RNA in excess of equilibrium, the gene was recently induced and spliced mRNA is rising; $(1, 8)$: $1 - 4 = -3 < 0$, little new transcription for the mRNA present, the gene is being shut down. The sign comes from the cell's position relative to the line $u = (\gamma/\beta)s$; estimating that slope from data is the step where the model's assumptions enter.[^lamanno]

## Mastery checklist

- [ ] 1 Recognized: I can recognize a first-order linear ODE and put it in standard form.
- [ ] 2 Understood: I can derive the integrating factor, explain superposition, and say why $1/\gamma$, not $k$, sets the response time.
- [ ] 3 Practiced: I can solve production-degradation, pulse, cascade and rhythmic-input problems by hand and check them in Python.
- [ ] 4 Applied: I can use measured half-lives to decide sampling times after an induction, or to interpret lags between mRNA and protein time courses.
- [ ] 5 Explained: I can teach the convolution form, dilution by growth, the damping of rhythms, and the assumptions behind RNA velocity.

## References

[^os45]: [[Calculus (OpenStax)]], Volume 2, section 4.5 "First-order Linear Equations" (standard form $y' + p(x)y = q(x)$; integrating factors).
[^1803]: [[MIT 18.03SC - Differential Equations]], Unit I "First Order Differential Equations" (first-order constant-coefficient linear ODEs).
[^schwan]: [[Schwanhäusser 2011 - Global Quantification of Mammalian Gene Expression Control]], *Nature* 473:337-342: per-gene synthesis and degradation models of mRNA and protein; median half-lives of about 9 h for mRNAs and 46 h for proteins in mouse NIH3T3 cells (one cell line in steady-state culture).
[^lamanno]: [[La Manno 2018 - RNA Velocity of Single Cells]], *Nature* 560:494-498: kinetic model of transcription ($\alpha$), splicing ($\beta$) and degradation ($\gamma$) linking unspliced and spliced mRNA; 15-25 % unspliced reads; predictions on a time scale of hours.
