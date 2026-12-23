---
aliases:
  - Double Integral
  - Triple Integral
  - Iterated Integral
  - Fubini's Theorem
  - Change of Variables in Multiple Integrals
  - Intégrale multiple
tags:
  - type/concept
  - domain/mathematics
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Integral]]"
  - "[[Improper Integral]]"
  - "[[Integration by Substitution]]"
  - "[[Multivariable Function]]"
  - "[[Jacobian Matrix]]"
related:
  - "[[Joint Distribution]]"
  - "[[Probability Density Function]]"
  - "[[Normal Distribution]]"
  - "[[Multivariate Normal Distribution]]"
  - "[[Transformation of Random Variables]]"
  - "[[Exponential Distribution]]"
  - "[[Correlation]]"
  - "[[Monte Carlo Method]]"
  - "[[Numerical Integration]]"
  - "[[Bayesian Inference]]"
  - "[[Markov Chain Monte Carlo]]"
  - "[[Hessian Matrix]]"
projects: []
sources:
  - "[[Calculus (OpenStax)]]"
  - "[[MIT 18.02SC - Multivariable Calculus]]"
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[Information Theory, Inference, and Learning Algorithms (MacKay)]]"
---

# Multiple Integral

> [!abstract]
> A multiple integral adds up a function of several variables over a region of the plane or of space; it is computed as nested one-variable integrals, often after a change of variables that brings in the factor $|\det J|$, and it is how probabilities, marginals and normalizing constants are obtained from a joint density.

## Definition

For $f(x, y)$ on a rectangle $R = [a, b] \times [c, d]$, cut $R$ into small rectangles of area $\Delta A = \Delta x\,\Delta y$, pick a point $(x_{ij}^*, y_{ij}^*)$ in each, and let the cells shrink:

$$\iint_R f(x, y)\,dA = \lim_{m, n \to \infty}\sum_{i=1}^{m}\sum_{j=1}^{n} f(x_{ij}^*, y_{ij}^*)\,\Delta A.$$

> [!tip] In plain words
> Cover the rectangle with small tiles. On each one, raise a column as tall as the surface, and multiply its height by the area of the tile. The two Σ add up all the columns, and as the tiles shrink the total becomes exact.

For $f \ge 0$ it is the volume under the surface $z = f(x, y)$. **Fubini's theorem**: if $f$ is continuous on $R$, the double integral equals either iterated integral, $\int_a^b\!\left(\int_c^d f(x, y)\,dy\right)dx = \int_c^d\!\left(\int_a^b f(x, y)\,dx\right)dy$. Triple integrals $\iiint_E f\,dV$ over solids are defined and computed the same way.[^os5ch][^1802]

## Why it matters

- **Probabilities from a joint density.** For continuous random variables $X$ and $Y$ with joint density $f$, every probability is a double integral, $P((X, Y) \in A) = \iint_A f(x, y)\,dA$: the chance that two co-regulated genes are both highly expressed, that a cell divides before it dies, that a measured pair falls in a gate of a flow cytometry plot ([[Joint Distribution]]).[^blitz]
- **Marginals and normalizing constants.** Integrating out a variable gives a marginal density; making a density integrate to 1 fixes its constant. The bivariate normal, the model behind correlated traits, co-expression and PCA, gets its $2\pi\sigma_x\sigma_y\sqrt{1 - \rho^2}$ that way ([[Multivariate Normal Distribution]]).[^blitz]
- **Expectations of functions of several variables.** $E[g(X, Y)] = \iint g(x, y)\,f(x, y)\,dA$, for instance the covariance $E[(X - \mu_X)(Y - \mu_Y)]$ ([[Correlation]]).
- **Bayesian inference.** The evidence $p(\text{data}) = \int p(\text{data} \mid \boldsymbol\theta)\,p(\boldsymbol\theta)\,d\boldsymbol\theta$ is an integral over all parameters at once; its difficulty in many dimensions is why Monte Carlo methods exist ([[Bayesian Inference]], Advanced).[^mackay]

## Core (L2)

### Iterated integrals over a rectangle

Fubini turns a double integral into two single [[Integral|integrals]]: hold one variable fixed, integrate in the other, then integrate the result. For $f = x + 2y$ on $[0, 1] \times [0, 2]$:

$$\int_0^1\!\int_0^2 (x + 2y)\,dy\,dx = \int_0^1 \left[xy + y^2\right]_0^2 dx = \int_0^1 (2x + 4)\,dx = 5,$$

and integrating in $x$ first gives $\int_0^2 (\tfrac12 + 2y)\,dy = 5$ as well.

> [!tip] In plain words
> Work from the inside out. The inner step gives the area of one slice at a fixed $x$, and the outer step adds up the slices. A total of 5 over a rectangle of area 2 means an average height of 2.5.

### General regions

A **type I** region lies between two graphs, $a \le x \le b$ and $g_1(x) \le y \le g_2(x)$; the inner limits depend on the outer variable:

$$\iint_D f\,dA = \int_a^b\!\left(\int_{g_1(x)}^{g_2(x)} f(x, y)\,dy\right)dx.$$

> [!tip] In plain words
> When the region is not a rectangle, the strips have different lengths: at each $x$, start at the lower curve and stop at the upper one. It is like slicing a loaf whose slices are not all the same size, then adding the slices.

Each inner integral sums one vertical strip, and the outer integral sums the strips (panel a). A **type II** region, $c \le y \le d$ and $h_1(y) \le x \le h_2(y)$, is sliced horizontally. Many regions are both; the order is then a choice, and one order may be impossible by hand while the other is easy (Exercise 2).[^os5ch] Draw the region before writing the limits.

![[multiple-integral-region-joint-density.svg]]

### Polar coordinates and change of variables

Discs, rings and wedges are rectangles in polar coordinates, $x = r\cos\theta$, $y = r\sin\theta$, and the area element becomes $dA = r\,dr\,d\theta$, where $r$ is the Jacobian determinant of the map ([[Jacobian Matrix]]). In general, for a one-to-one transformation $T(u, v) = (x, y)$ of a region $S$ onto $D$,

$$\iint_D f(x, y)\,dx\,dy = \iint_S f(T(u, v))\,\left\lvert\frac{\partial(x, y)}{\partial(u, v)}\right\rvert\,du\,dv.$$

> [!tip] In plain words
> Changing coordinates changes the tiles. A small tile in $u$ and $v$ covers a patch of a different size in $x$ and $y$, and the factor between vertical bars is the ratio of the two areas. Multiplying by it gives each tile its true area.

Triple integrals use $dV = r\,dr\,d\theta\,dz$ in cylindrical and $dV = \rho^2\sin\varphi\,d\rho\,d\varphi\,d\theta$ in spherical coordinates.[^os57]

**The Gaussian integral.** $I = \int_{-\infty}^{\infty} e^{-x^2/2}\,dx$ has no elementary antiderivative ([[Improper Integral]]), but its square is a double integral that polar coordinates solve:

$$I^2 = \iint_{\mathbb{R}^2} e^{-(x^2 + y^2)/2}\,dx\,dy = \int_0^{2\pi}\!\int_0^{\infty} e^{-r^2/2}\,r\,dr\,d\theta = 2\pi\left[-e^{-r^2/2}\right]_0^{\infty} = 2\pi,$$

so $I = \sqrt{2\pi}$: the constant of the [[Normal Distribution]]. The factor $r$ is what makes the inner integral elementary.

> [!tip] In plain words
> The integral times itself is the volume under a round hill. Cut the hill into thin rings around its center instead of square tiles: a ring at distance $r$ is longer when $r$ is larger, which brings the factor $r$. The volume is exactly $2\pi$.

### Bio: probabilities from a joint density

A joint density $f(x, y) \ge 0$ with $\iint_{\mathbb{R}^2} f\,dA = 1$ gives probabilities as integrals over regions, the marginal density of $X$ as $f_X(x) = \int f(x, y)\,dy$, and, when $X$ and $Y$ are independent, factorizes as $f(x, y) = f_X(x)\,f_Y(y)$.[^blitz]

*Which comes first, division or death?* Suppose a cell's waiting times to division, $T_1$, and to death, $T_2$, are independent exponential variables with rates $\lambda_1 = 1/20$ and $\lambda_2 = 1/100$ per hour (invented; densities $\lambda e^{-\lambda t}$, [[Exponential Distribution]]).[^blitz] The event "division first" is the region $0 \le t_1 < t_2$, a type I region with $t_2$ from $t_1$ to $\infty$:

$$P(T_1 < T_2) = \int_0^\infty \lambda_1 e^{-\lambda_1 t_1}\left(\int_{t_1}^\infty \lambda_2 e^{-\lambda_2 t_2}\,dt_2\right)dt_1 = \int_0^\infty \lambda_1 e^{-(\lambda_1 + \lambda_2)t_1}\,dt_1 = \frac{\lambda_1}{\lambda_1 + \lambda_2} = 0.833.$$

> [!tip] In plain words
> Two clocks race, and each wins in proportion to its share of the total rate. Here the rates are 0.05 and 0.01 per hour, so division has 5 parts out of 6: it comes first in about 83 % of cells.

The inner integral is the probability that death has not happened by $t_1$; the outer one averages it over the division time.

### Bio: the bivariate normal

Two co-regulated genes measured across samples have log-expression values $(X, Y)$ that are often modeled as bivariate normal with means $\mu_x, \mu_y$, standard deviations $\sigma_x, \sigma_y$ and correlation $\rho$:[^blitz]

$$f(x, y) = \frac{1}{2\pi\sigma_x\sigma_y\sqrt{1 - \rho^2}}\exp\!\left(-\frac{u^2 - 2\rho uv + v^2}{2(1 - \rho^2)}\right), \qquad u = \frac{x - \mu_x}{\sigma_x},\ v = \frac{y - \mu_y}{\sigma_y}.$$

> [!tip] In plain words
> Measure how far each gene is from its mean, in standard deviations: $u$ and $v$. The density is highest at the center and falls off around it, like a hill. With a positive $\rho$, the hill stretches along the direction where both genes rise together.

The worked example derives the constant with two changes of variables and polar coordinates. In panel (b), the elliptical contours lean along the diagonal because $\rho = 0.6$, and the probability that both genes are above their means is the integral over the shaded quadrant, $\frac14 + \frac{\arcsin\rho}{2\pi} = 0.352$ instead of $0.25$ for independent genes (Exercise 5).

## Advanced (L3)

- **When the order of integration matters.** For $f(x, y) = \frac{x^2 - y^2}{(x^2 + y^2)^2}$ on $[0, 1]^2$, since $\frac{\partial}{\partial y}\frac{y}{x^2 + y^2} = f$, integrating in $y$ first gives $\int_0^1 \frac{dx}{1 + x^2} = \frac\pi4$; by the antisymmetry $f(y, x) = -f(x, y)$ the other order gives $-\frac\pi4$. Fubini's theorem does not apply because $f$ is not continuous on the closed square: near the origin $|f|$ behaves like $|\cos 2\theta|/r^2$, and $\iint |f|\,r\,dr\,d\theta$ diverges. Densities are nonnegative and integrate to 1, so swapping the order in probability calculations does not run into this.
- **The curse of dimension.** A grid with $k$ points per axis needs $k^d$ evaluations in $d$ dimensions: $10^{10}$ for $k = 10$ and $d = 10$ parameters. Monte Carlo estimates an integral as an average over $N$ random points, with a standard error $\sigma/\sqrt N$ whatever the dimension (the standard error of a mean), which is why high-dimensional integrals are simulated rather than gridded ([[Monte Carlo Method]], [[Numerical Integration]]).
- **Normalizing constants in many dimensions.** For a $d$-dimensional normal with covariance matrix $\Sigma$, diagonalizing $\Sigma$ turns $\int \exp(-\frac12\mathbf{x}^\top\Sigma^{-1}\mathbf{x})\,d\mathbf{x}$ into a product of $d$ Gaussian integrals: the constant is $(2\pi)^{d/2}(\det\Sigma)^{1/2}$ ([[Multivariate Normal Distribution]], [[Covariance Matrix]]). A Bayesian posterior has no such closed form in general; its normalizing integral is approximated by the Gaussian of the [[Hessian Matrix]] at the mode (Laplace approximation) or avoided altogether by sampling ([[Markov Chain Monte Carlo]]), which needs the posterior only up to its constant.[^mackay]

## Mathematical representation

- Double integral: $\iint_R f\,dA = \lim\sum_{i,j} f(x_{ij}^*, y_{ij}^*)\,\Delta A$; Fubini for continuous $f$ on a rectangle.[^os5ch]
- Type I region: $\iint_D f\,dA = \int_a^b\int_{g_1(x)}^{g_2(x)} f\,dy\,dx$; type II: $\int_c^d\int_{h_1(y)}^{h_2(y)} f\,dx\,dy$; area of $D$: $\iint_D 1\,dA$.
- Change of variables: $\iint_{T(S)} f\,dx\,dy = \iint_S (f \circ T)\,\lvert\det J_T\rvert\,du\,dv$; polar $r$, cylindrical $r$, spherical $\rho^2\sin\varphi$.[^os57]
- Probability: $P((X, Y) \in A) = \iint_A f_{X,Y}\,dA$; $f_X(x) = \int f_{X,Y}(x, y)\,dy$; $E[g(X, Y)] = \iint g\,f_{X,Y}\,dA$; independence $\iff f_{X,Y} = f_Xf_Y$.[^blitz]
- Gaussian integrals: $\int_{\mathbb{R}} e^{-x^2/2}\,dx = \sqrt{2\pi}$; $\iint_{\mathbb{R}^2} e^{-\frac{u^2 - 2\rho uv + v^2}{2(1 - \rho^2)}}\,du\,dv = 2\pi\sqrt{1 - \rho^2}$.

## Computational representation

Midpoint sums over a rectangle and over a type I region; the division-versus-death probability by iterated sums and by simulation; the Gaussian integral in Cartesian and polar coordinates (and what forgetting $r$ does); the normalization of an invented bivariate normal for two genes and the probability that both are above their means; a SciPy check:

```python
import math
import random


def midpoint_2d(f, ax, bx, ay, by, n=400):
    """Double midpoint sum over the rectangle [ax, bx] x [ay, by]."""
    hx, hy = (bx - ax) / n, (by - ay) / n
    return sum(f(ax + (i + 0.5) * hx, ay + (j + 0.5) * hy) for i in range(n) for j in range(n)) * hx * hy


def iterated(f, a, b, g1, g2, n=400):
    """Type I region a <= x <= b, g1(x) <= y <= g2(x): inner sum over y, outer over x."""
    hx = (b - a) / n
    total = 0.0
    for i in range(n):
        x = a + (i + 0.5) * hx
        lo, hi = g1(x), g2(x)
        hy = (hi - lo) / n
        total += sum(f(x, lo + (j + 0.5) * hy) for j in range(n)) * hy * hx
    return total


# 1. a rectangle, both orders give 5
print("rectangle:", round(midpoint_2d(lambda x, y: x + 2 * y, 0, 1, 0, 2), 6))

# 2. which comes first? division (rate 1/20 per h) or death (1/100 per h): invented rates
l1, l2 = 1 / 20, 1 / 100
joint = lambda t1, t2: l1 * math.exp(-l1 * t1) * l2 * math.exp(-l2 * t2)   # independent exponentials
T = 1500.0                                                                 # truncation of [0, infinity)
p_num = iterated(joint, 0, T, lambda t1: t1, lambda t1: T, n=1200)
random.seed(2)
draws = [(random.expovariate(l1), random.expovariate(l2)) for _ in range(100_000)]
p_mc = sum(t1 < t2 for t1, t2 in draws) / len(draws)
print("P(divide first): iterated", round(p_num, 4), "Monte Carlo", round(p_mc, 4), "exact", round(l1 / (l1 + l2), 4))

# 3. the Gaussian integral: Cartesian square vs polar coordinates (with and without the Jacobian r)
cart = midpoint_2d(lambda x, y: math.exp(-(x * x + y * y) / 2), -8, 8, -8, 8)
polar = midpoint_2d(lambda r, th: math.exp(-r * r / 2) * r, 0, 8, 0, 2 * math.pi)
no_jac = midpoint_2d(lambda r, th: math.exp(-r * r / 2), 0, 8, 0, 2 * math.pi)
print("Gaussian: cartesian", round(cart, 4), "polar", round(polar, 4), "2 pi", round(2 * math.pi, 4),
      "forgetting r", round(no_jac, 4))

# 4. a bivariate normal: log2 expression of two co-regulated genes (invented parameters)
mx, my, sx, sy, rho = 8.0, 6.0, 1.0, 0.5, 0.6
const = 2 * math.pi * sx * sy * math.sqrt(1 - rho ** 2)


def bvn(x, y):
    u, v = (x - mx) / sx, (y - my) / sy
    return math.exp(-(u * u - 2 * rho * u * v + v * v) / (2 * (1 - rho ** 2))) / const


total = midpoint_2d(bvn, mx - 8 * sx, mx + 8 * sx, my - 8 * sy, my + 8 * sy)
both_high = midpoint_2d(bvn, mx, mx + 8 * sx, my, my + 8 * sy)
print("constant", round(const, 4), "total probability", round(total, 6))
print("P(both above their means)", round(both_high, 4), "formula", round(0.25 + math.asin(rho) / (2 * math.pi), 4))

from scipy import integrate

val, err = integrate.dblquad(lambda y, x: bvn(x, y), mx, mx + 8 * sx, my, my + 8 * sy)  # inner variable first
print("scipy dblquad", round(val, 6), f"{err:.0e}")
```

```text
rectangle: 5.0
P(divide first): iterated 0.8331 Monte Carlo 0.8349 exact 0.8333
Gaussian: cartesian 6.2832 polar 6.2833 2 pi 6.2832 forgetting r 7.8748
constant 2.5133 total probability 1.0
P(both above their means) 0.3524 formula 0.3524
scipy dblquad 0.352416 1e-08
```

The iterated sum is short of the exact 0.8333 by the midpoint error of steps of 1.25 h; the simulation is within 1.5 Monte Carlo standard errors ($\sqrt{0.833 \times 0.167/10^5} = 0.0012$). Infinite ranges are truncated where the integrand is negligible ($e^{-15}$ for the death time at 1500 h, eight standard deviations for the normals). `scipy.integrate.dblquad` expects the integrand as `f(y, x)`, inner variable first: a frequent source of silent errors.

## Worked example

> [!example] Normalizing the bivariate normal
> Show that $C = \iint_{\mathbb{R}^2}\exp\!\left(-\frac{u^2 - 2\rho uv + v^2}{2(1 - \rho^2)}\right)dx\,dy = 2\pi\sigma_x\sigma_y\sqrt{1 - \rho^2}$, with $u = (x - \mu_x)/\sigma_x$, $v = (y - \mu_y)/\sigma_y$ and $|\rho| < 1$.
> 1. **Standardize.** $x = \mu_x + \sigma_x u$, $y = \mu_y + \sigma_y v$ has Jacobian $\operatorname{diag}(\sigma_x, \sigma_y)$, so $dx\,dy = \sigma_x\sigma_y\,du\,dv$.
> 2. **Complete the square in $v$.** $u^2 - 2\rho uv + v^2 = (v - \rho u)^2 + (1 - \rho^2)u^2$, so the exponent is $-\frac{u^2}{2} - \frac{(v - \rho u)^2}{2(1 - \rho^2)}$.
> 3. **Decorrelate.** Set $w = (v - \rho u)/\sqrt{1 - \rho^2}$, i.e. $v = \rho u + \sqrt{1 - \rho^2}\,w$. The map $(u, w) \mapsto (u, v)$ has Jacobian $\begin{pmatrix} 1 & 0 \\ \rho & \sqrt{1 - \rho^2} \end{pmatrix}$, determinant $\sqrt{1 - \rho^2}$, so $du\,dv = \sqrt{1 - \rho^2}\,du\,dw$.
> 4. **Polar coordinates.** The exponent is now $-(u^2 + w^2)/2$, whose integral over the plane is $2\pi$ (the Gaussian integral above).
> 5. **Collect the factors.** $C = \sigma_x\sigma_y \times \sqrt{1 - \rho^2} \times 2\pi$. With the invented gene parameters $\sigma_x = 1$, $\sigma_y = 0.5$, $\rho = 0.6$: $C = 2\pi \times 0.5 \times 0.8 = 2.513$, and the grid sum of $f$ in the code is 1.000000.
> 6. **A bonus.** Integrating out $w$ in step 3 leaves $\frac{1}{\sqrt{2\pi}}e^{-u^2/2}$: the marginal of $X$ is $\mathcal N(\mu_x, \sigma_x^2)$, whatever $\rho$ (Exercise 4 checks it numerically). Strong correlation squeezes the ellipses ($\sqrt{1 - \rho^2} \to 0$) without changing the marginals.

## Common misconceptions

> [!warning] "The limits are the same whichever variable comes first"
> Only on rectangles. Over the triangle $0 \le x \le y \le 1$, $\int_0^1\int_x^1 \cdots dy\,dx$ becomes $\int_0^1\int_0^y \cdots dx\,dy$: the inner limits change, and they may depend on the outer variable, never on the inner one. Sketch the region and slice it.

> [!warning] "In polar coordinates, $dx\,dy = dr\,d\theta$"
> The area element is $r\,dr\,d\theta$. Without $r$ the Gaussian integral comes out as 7.87 instead of $2\pi = 6.28$ (the code).

> [!warning] "A density value is a probability"
> $f(x, y)$ is a probability per unit area: it can exceed 1 (the bivariate normal of the example has a peak value of $1/2.513 = 0.40$, and halving both $\sigma$ would quadruple it). Probabilities come only from integrating over a region; a single point has probability 0.

> [!warning] "Uncorrelated means the joint probability factorizes"
> $P(X > a, Y > b) = P(X > a)\,P(Y > b)$ requires independence. With $\rho = 0.6$, both genes above one standard deviation has probability 0.0725, almost three times the 0.0252 that independence predicts (Exercise 4). For jointly normal variables, $\rho = 0$ does imply independence; in general it does not.[^blitz]

## Exercises

> [!question] Exercise 1 (L2)
> Compute $\iint_R (x + 2y)\,dA$ over $R = [0, 1] \times [0, 2]$ in both orders, and $\iint_D xy\,dA$ over the triangle $D$ with vertices $(0, 0)$, $(1, 0)$, $(1, 1)$.

> [!success]- Solution
> Both orders give 5 (Core). The triangle is $0 \le x \le 1$, $0 \le y \le x$: $\int_0^1\int_0^x xy\,dy\,dx = \int_0^1 \frac{x^3}{2}\,dx = \frac18$. As type II ($0 \le y \le 1$, $y \le x \le 1$): $\int_0^1 y\,\frac{1 - y^2}{2}\,dy = \frac12\left(\frac12 - \frac14\right) = \frac18$.

> [!question] Exercise 2 (L2)
> Evaluate $\int_0^1\!\int_x^1 e^{y^2}\,dy\,dx$. (The inner integral has no elementary antiderivative.)

> [!success]- Solution
> The region is $0 \le x \le y \le 1$. Sliced horizontally it is $0 \le y \le 1$, $0 \le x \le y$, so the integral equals $\int_0^1\int_0^y e^{y^2}\,dx\,dy = \int_0^1 y\,e^{y^2}\,dy = \left[\frac12 e^{y^2}\right]_0^1 = \frac{e - 1}{2} \approx 0.859$. Reversing the order made the factor $y$ appear, and with it a substitution ([[Integration by Substitution]]).

> [!question] Exercise 3 (L2)
> Two independent mutations arise at exponential waiting times with rates $\lambda_1$ and $\lambda_2$. Derive $P(T_1 < T_2)$ as a double integral and give its value for $\lambda_1 = 2\lambda_2$. Then compute $P(\min(T_1, T_2) > t)$ and identify the distribution of the first waiting time.

> [!success]- Solution
> As in Core, $P(T_1 < T_2) = \int_0^\infty \lambda_1 e^{-\lambda_1 t_1}e^{-\lambda_2 t_1}\,dt_1 = \frac{\lambda_1}{\lambda_1 + \lambda_2} = \frac23$ when $\lambda_1 = 2\lambda_2$. The event $\min > t$ is the quadrant $t_1 > t$, $t_2 > t$, and the joint density factorizes, so $P = \int_t^\infty \lambda_1 e^{-\lambda_1 t_1}\,dt_1 \int_t^\infty \lambda_2 e^{-\lambda_2 t_2}\,dt_2 = e^{-(\lambda_1 + \lambda_2)t}$: the first event is exponential with the summed rate $\lambda_1 + \lambda_2$, the rule behind simulating competing reactions or mutations ([[Exponential Distribution]]).

> [!question] Exercise 4 (L2, Python)
> With `midpoint_2d` and `bvn` from the code, (a) write `marginal_x(x)` that integrates the joint density over $y$ and compare it with the $\mathcal N(8, 1)$ density at $x = 6.5, 8, 9$; (b) compute $P(X > 9, Y > 6.5)$, both genes one standard deviation above their means, and compare with the product of the two marginal probabilities.

> [!success]- Solution
> ```python
> def marginal_x(x, n=2000):
>     """f_X(x): integrate the joint density over y (midpoint rule on my +- 8 sy)."""
>     lo, hi = my - 8 * sy, my + 8 * sy
>     h = (hi - lo) / n
>     return sum(bvn(x, lo + (j + 0.5) * h) for j in range(n)) * h
>
> for x in (6.5, 8.0, 9.0):
>     normal_pdf = math.exp(-((x - mx) / sx) ** 2 / 2) / (sx * math.sqrt(2 * math.pi))
>     print(x, round(marginal_x(x), 6), round(normal_pdf, 6))
> p_joint = midpoint_2d(bvn, 9.0, mx + 8 * sx, 6.5, my + 8 * sy)
> p_x = 0.5 * math.erfc((9.0 - mx) / (sx * math.sqrt(2)))
> p_y = 0.5 * math.erfc((6.5 - my) / (sy * math.sqrt(2)))
> print("P(X > 9, Y > 6.5)", round(p_joint, 4), "if independent", round(p_x * p_y, 4))
> ```
> Output: `6.5 0.129518 0.129518`, `8.0 0.398942 0.398942`, `9.0 0.241971 0.241971`, then `P(X > 9, Y > 6.5) 0.0725 if independent 0.0252`. The marginal is exactly the normal density, as the worked example predicts. Each gene alone exceeds its threshold with probability 0.159, but co-regulation makes joint high expression 2.9 times more frequent than independence would: joint tails are where correlation matters most.

> [!question] Exercise 5 (L3)
> For a standard bivariate normal with correlation $\rho$, prove $P(X > 0, Y > 0) = \frac14 + \frac{\arcsin\rho}{2\pi}$. Hint: write $X = Z_1$, $Y = \rho Z_1 + \sqrt{1 - \rho^2}\,Z_2$ with $Z_1, Z_2$ independent standard normal, and use polar coordinates in the $(z_1, z_2)$ plane.

> [!success]- Solution
> This is step 3 of the worked example read backwards, so $(Z_1, Z_2)$ has density $\frac{1}{2\pi}e^{-(z_1^2 + z_2^2)/2}$, which depends only on $r$. The event is $\{z_1 > 0\} \cap \{\rho z_1 + \sqrt{1 - \rho^2}\,z_2 > 0\}$. With $z = r(\cos\theta, \sin\theta)$ and $\alpha = \arcsin\rho$ (so $\cos\alpha = \sqrt{1 - \rho^2}$), the second condition is $\sin(\theta + \alpha) > 0$, i.e. $-\alpha < \theta < \pi - \alpha$; the first is $-\frac\pi2 < \theta < \frac\pi2$. The intersection is the wedge $-\alpha < \theta < \frac\pi2$, of angle $\frac\pi2 + \alpha$. Integrating, $\int_{-\alpha}^{\pi/2}\int_0^\infty \frac{1}{2\pi}e^{-r^2/2}\,r\,dr\,d\theta = \frac{\pi/2 + \alpha}{2\pi} = \frac14 + \frac{\arcsin\rho}{2\pi}$. Checks: $\rho = 0$ gives $\frac14$, $\rho \to 1$ gives $\frac12$, $\rho \to -1$ gives 0; $\rho = 0.6$ gives 0.352, as the code finds.

> [!question] Exercise 6 (L3)
> A diffusing protein's displacement after a fixed time has three independent $\mathcal N(0, 1)$ coordinates (in units of their standard deviation; [[Brownian Motion]]). Using spherical coordinates, (a) verify $\iiint_{\mathbb{R}^3} e^{-(x^2 + y^2 + z^2)/2}\,dV = (2\pi)^{3/2}$; (b) find the density of the distance $R$ from the start; (c) compute $P(R < 1)$ and compare with a molecule diffusing in a membrane (two coordinates).

> [!success]- Solution
> (a) $\int_0^{2\pi}\!\int_0^\pi\!\int_0^\infty e^{-\rho^2/2}\rho^2\sin\varphi\,d\rho\,d\varphi\,d\theta = 2\pi \times 2 \times \sqrt{\pi/2} = (2\pi)^{3/2}$, using $\int_0^\infty \rho^2 e^{-\rho^2/2}\,d\rho = \frac12\sqrt{2\pi}$ ([[Integration by Parts]]). (b) Integrating out the two angles leaves $f_R(r) = \frac{4\pi r^2 e^{-r^2/2}}{(2\pi)^{3/2}} = \sqrt{\frac2\pi}\,r^2 e^{-r^2/2}$: the $r^2$ from the Jacobian makes very short displacements rare. (c) Numerically, $P(R < 1) = 0.1987$ in three dimensions (a simulation of $10^5$ displacements with `random.seed(3)` gives 0.1967), against $1 - e^{-1/2} = 0.3935$ in two dimensions (Jacobian $r$, [[Jacobian Matrix]] Exercise 5). The more dimensions, the less volume lies near the origin.
> ```python
> g3 = lambda r: math.exp(-r * r / 2) * r * r                        # radial part, spherical coordinates
> h = 1 / 10000
> inside = sum(g3((k + 0.5) * h) for k in range(10000)) * h           # integral of r^2 e^{-r^2/2} on [0, 1]
> p3 = 4 * math.pi * inside / (2 * math.pi) ** 1.5
> print("3D: P(R < 1)", round(p3, 4), "  2D: P(R < 1)", round(1 - math.exp(-0.5), 4))   # 0.1987, 0.3935
> random.seed(3)
> pts = [(random.gauss(0, 1), random.gauss(0, 1), random.gauss(0, 1)) for _ in range(100_000)]
> print("simulation", round(sum(x * x + y * y + z * z < 1 for x, y, z in pts) / len(pts), 4))   # 0.1967
> ```

## Mastery checklist

- [ ] 1 Recognized: I can say what a double or triple integral computes and write one as an iterated integral.
- [ ] 2 Understood: I can set up limits for type I and type II regions, explain where $r\,dr\,d\theta$ comes from, and explain why a probability for two continuous variables is a double integral.
- [ ] 3 Practiced: I compute double integrals by hand in both orders and in polar coordinates, normalize a joint density, derive marginals, and check results with midpoint sums or simulation.
- [ ] 4 Applied: I computed a real joint probability (co-expression, a two-dimensional gate, competing event times) from a fitted joint density and checked it against the data.
- [ ] 5 Explained: I can teach the normalization of the bivariate normal, when the order of integration may not be swapped, and why high-dimensional integrals are done by Monte Carlo.

## References

[^os5ch]: [[Calculus (OpenStax)]], Volume 3, ch. 5 "Multiple Integration" (double integrals over rectangular and general regions as limits of Riemann sums, iterated integrals and Fubini's theorem, double integrals in polar coordinates, triple integrals).
[^os57]: [[Calculus (OpenStax)]], Volume 3, ch. 5, section 5.7 "Change of Variables in Multiple Integrals" (the Jacobian of a transformation, change of variables in double and triple integrals), with the cylindrical and spherical coordinates of the same chapter.
[^1802]: [[MIT 18.02SC - Multivariable Calculus]], integral calculus part (double and triple integrals, polar coordinates, change of variables).
[^blitz]: [[Introduction to Probability (Blitzstein)]], treatment of joint distributions (joint, marginal and conditional densities, independence, the bivariate normal), and of the exponential distribution.
[^mackay]: [[Information Theory, Inference, and Learning Algorithms (MacKay)]], inference part (Bayesian model comparison and the evidence, Laplace's method, Monte Carlo methods).
