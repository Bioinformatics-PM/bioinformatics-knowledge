---
aliases:
  - Jacobian
  - Jacobian Determinant
  - Derivative Matrix
  - Total Derivative
  - Matrice jacobienne
tags:
  - type/concept
  - domain/mathematics
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Partial Derivative]]"
  - "[[Gradient]]"
  - "[[Multivariable Chain Rule]]"
  - "[[Linear Approximation]]"
  - "[[Matrix]]"
  - "[[Determinant]]"
related:
  - "[[Hessian Matrix]]"
  - "[[Multiple Integral]]"
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[Fixed Point]]"
  - "[[Dynamical System]]"
  - "[[Linear Stability Analysis]]"
  - "[[Phase Portrait]]"
  - "[[Bistability]]"
  - "[[SIR Model]]"
  - "[[Basic Reproduction Number]]"
  - "[[Transformation of Random Variables]]"
  - "[[Integration by Substitution]]"
  - "[[Automatic Differentiation]]"
projects: []
sources:
  - "[[Calculus (OpenStax)]]"
  - "[[MIT 18.02SC - Multivariable Calculus]]"
  - "[[MIT 18.03SC - Differential Equations]]"
  - "[[Nonlinear Dynamics and Chaos (Strogatz)]]"
  - "[[MIT 8.591J - Systems Biology]]"
  - "[[Introduction to Probability (Blitzstein)]]"
---

# Jacobian Matrix

> [!abstract]
> The Jacobian matrix collects all first partial derivatives of a vector-valued function: it is the best linear approximation of the function near a point, its eigenvalues at a steady state decide whether a gene circuit or an epidemic returns or runs away after a small push, and its determinant is the factor by which the map stretches areas, which is why $|\det J|$ appears in every change of variables.

## Definition

For $F : \mathbb{R}^n \to \mathbb{R}^m$ with components $F_1, \dots, F_m$, the **Jacobian matrix** at $\mathbf{x}$ is the $m \times n$ matrix of [[Partial Derivative|partial derivatives]]

$$J_F(\mathbf{x}) = \begin{pmatrix} \dfrac{\partial F_1}{\partial x_1} & \cdots & \dfrac{\partial F_1}{\partial x_n} \\ \vdots & & \vdots \\ \dfrac{\partial F_m}{\partial x_1} & \cdots & \dfrac{\partial F_m}{\partial x_n} \end{pmatrix}, \qquad J_{ij} = \frac{\partial F_i}{\partial x_j}.$$

> [!tip] In plain words
> A table of all the slopes of a machine with several inputs and several outputs. The cell in row $i$, column $j$ says how fast output $i$ changes when only input $j$ moves. With 3 inputs and 2 outputs: 2 rows, 3 columns.

Row $i$ is the [[Gradient]] of the component $F_i$; column $j$ is how the whole output moves when input $x_j$ moves. When $m = n$, its determinant $\det J_F$, the **Jacobian determinant** (written $\frac{\partial(x, y)}{\partial(u, v)}$ for a map $(u, v) \mapsto (x, y)$), measures how the map scales areas and volumes; it is the factor that enters a change of variables in a multiple integral.[^os5][^1802]

## Why it matters

- **Stability of steady states.** A gene circuit, a metabolic network or an epidemic model is a system $\mathbf{x}' = F(\mathbf{x})$. Whether a steady state survives small fluctuations (molecular noise, a few imported infections) is read from the eigenvalues of the Jacobian at that state: this is how bistable switches and epidemic thresholds are analyzed ([[Linear Stability Analysis]], [[Bistability]]).[^strogatz][^mit8591]
- **Changes of variables.** Polar coordinates for the Gaussian integral, densities on a log scale, the $(M, A)$ coordinates of an MA plot, sampling normal variables from uniform ones: each time variables are transformed, densities and integrals pick up a factor $|\det J|$ ([[Multiple Integral]], [[Transformation of Random Variables]]).[^blitz]
- **Sensitivity of a model to its parameters.** The Jacobian of a model's predictions with respect to its parameters says which parameters the data can pin down; it drives nonlinear least-squares fitting of kinetic models (Advanced).
- **Chains of functions.** A deep network is a composition of layers; the [[Multivariable Chain Rule]] multiplies their Jacobians, which is what backpropagation computes.

## Core (L2)

### Reading the matrix: the best linear approximation

For $F(x, y) = (xy,\ x^2 - y)$,

$$J_F(x, y) = \begin{pmatrix} y & x \\ 2x & -1 \end{pmatrix}, \qquad J_F(1, 2) = \begin{pmatrix} 2 & 1 \\ 2 & -1 \end{pmatrix}.$$

> [!tip] In plain words
> Each column follows one input. At the point (1, 2), raising $x$ by 0.01 raises both outputs by about 0.02. Raising $y$ by 0.01 instead raises the first output by 0.01 and lowers the second by 0.01.

Near $(1, 2)$, $F(\mathbf{x} + \mathbf{h}) \approx F(\mathbf{x}) + J_F(\mathbf{x})\,\mathbf{h}$, the vector version of [[Linear Approximation]]. With $\mathbf{h} = (0.1, -0.1)$: $F(1, 2) + J\mathbf{h} = (2, -1) + (0.1, 0.3) = (2.1, -0.7)$, against the true $F(1.1, 1.9) = (2.09, -0.69)$. Two special cases are familiar: for $m = 1$, $J$ is the gradient written as a row; for $m = n = 1$, it is the [[Derivative]] $f'(x)$.

### Steady states and their stability

For a system $\mathbf{x}' = F(\mathbf{x})$, a steady state ([[Fixed Point]]) satisfies $F(\mathbf{x}^*) = \mathbf{0}$. Write a small deviation $\mathbf{h} = \mathbf{x} - \mathbf{x}^*$. Since $F(\mathbf{x}^*) = \mathbf{0}$,

$$\mathbf{h}' = F(\mathbf{x}^* + \mathbf{h}) \approx J(\mathbf{x}^*)\,\mathbf{h},$$

a linear system whose solutions are combinations of $e^{\lambda t}\mathbf{v}$, with $\lambda$ and $\mathbf{v}$ the [[Eigenvalues and Eigenvectors|eigenvalues and eigenvectors]] of $J(\mathbf{x}^*)$. If every eigenvalue has a negative real part, small deviations decay: the state is **stable**. If one eigenvalue has a positive real part, deviations along it grow: the state is **unstable**. For a $2 \times 2$ Jacobian, the eigenvalues are the roots of $\lambda^2 - \tau\lambda + \Delta = 0$, with trace $\tau = J_{11} + J_{22}$ and determinant $\Delta = \det J$, so the state is stable exactly when $\tau < 0$ and $\Delta > 0$; $\Delta < 0$ means one positive and one negative eigenvalue, a **saddle**.[^strogatz][^1803] The finer classification (nodes, spirals, centers) is in [[Phase Portrait]].

> [!tip] In plain words
> Very close to a steady state, the details of the curves hardly matter: their slopes at that point do almost all the work. The speed of the deviation is then nearly a fixed table of numbers times the deviation, a much easier system.

```mermaid
flowchart LR
    A["Model x' = F(x)"] --> B["Solve F(x*) = 0<br/>(steady states)"]
    B --> C["Jacobian at x*<br/>J_ij = ∂F_i/∂x_j"]
    C --> D["Eigenvalues of J(x*)<br/>(2x2: trace τ, det Δ)"]
    D -->|"all Re λ < 0<br/>(τ < 0 and Δ > 0)"| E["Stable:<br/>small pushes decay"]
    D -->|"some Re λ > 0<br/>(Δ < 0: saddle)"| F["Unstable:<br/>small pushes grow"]
    D -->|"some Re λ = 0"| G["Linearization<br/>inconclusive"]
```

**The signs of $J$ are the wiring diagram.** In a gene circuit, $J_{ij} > 0$ when regulator $j$ raises the production rate of $i$, $J_{ij} < 0$ when it represses it, and degradation puts negative terms on the diagonal. Whether those signs add up to stability is decided by the eigenvalues, not by any single entry: the worked example shows a state with negative diagonal that is nevertheless unstable.

### Bio: does an epidemic take off?

In the SIR model with fractions $S$ (susceptible) and $I$ (infected), $S' = -\beta SI$ and $I' = \beta SI - \gamma I$, where $\beta$ is the transmission rate and $\gamma$ the recovery rate ([[SIR Model]]).[^strogatz] Then

$$J = \begin{pmatrix} -\beta I & -\beta S \\ \beta I & \beta S - \gamma \end{pmatrix}, \qquad J(1, 0) = \begin{pmatrix} 0 & -\beta \\ 0 & \beta - \gamma \end{pmatrix}.$$

> [!tip] In plain words
> Each cell says how a small rise in $S$ or $I$ alters the speed of $S$ or $I$. When everyone is susceptible, the bottom right cell is the balance per infected person: new infections, $\beta$, minus recoveries, $\gamma$.

At the disease-free state $(S, I) = (1, 0)$, $J$ is triangular, so its eigenvalues are its diagonal entries: $0$ and $\beta - \gamma$. A few infections grow when $\beta > \gamma$, that is when $R_0 = \beta/\gamma > 1$ ([[Basic Reproduction Number]]). With invented rates $\beta = 0.3$ and $\gamma = 0.1$ per day, $R_0 = 3$ and early cases grow like $e^{0.2t}$, doubling every $\ln 2/0.2 \approx 3.5$ days. The eigenvalue $0$ is not an accident: every state $(S, 0)$ is a steady state, a whole line of them, and moving along that line changes nothing (Exercise 3).

### The determinant: how a map stretches area

When $m = n$, a small rectangle of sides $\Delta u$, $\Delta v$ is mapped onto a curved patch close to the parallelogram spanned by the columns of $J$ times $\Delta u$ and $\Delta v$, whose area is $|\det J|\,\Delta u\,\Delta v$. For polar coordinates, $T(r, \theta) = (r\cos\theta, r\sin\theta)$,

$$J_T = \begin{pmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{pmatrix}, \qquad \det J_T = r\cos^2\theta + r\sin^2\theta = r,$$

so $dx\,dy = r\,dr\,d\theta$: rectangles far from the origin are stretched more.[^os5]

> [!tip] In plain words
> Turning by the same small angle sweeps a longer arc when far from the center. A patch 0.1 long and 0.1 in angle covers about 0.01 at distance 1, but about 0.1 at distance 10. The determinant $r$ is this stretching factor.

![[jacobian-polar-area-scaling.svg]]

Two consequences, both worked out in [[Multiple Integral]] and [[Transformation of Random Variables]]:[^os5][^blitz]

- **Integrals**: $\iint_{T(D)} g(x, y)\,dx\,dy = \iint_D g(T(u, v))\,\lvert\det J_T(u, v)\rvert\,du\,dv$, for $T$ one-to-one on $D$.
- **Densities**: if $\mathbf{Y} = T(\mathbf{X})$ with $T$ invertible, $f_{\mathbf{Y}}(\mathbf{y}) = f_{\mathbf{X}}(T^{-1}(\mathbf{y}))\,\lvert\det J_{T^{-1}}(\mathbf{y})\rvert$: probability is conserved, so where the map stretches area the density thins out. In one dimension this is the $|g'|$ of [[Integration by Substitution]].

## Advanced (L3)

- **Chain rule and inverses.** $J_{F \circ G}(\mathbf{x}) = J_F(G(\mathbf{x}))\,J_G(\mathbf{x})$ ([[Multivariable Chain Rule]]), so determinants multiply. Differentiating $T^{-1}(T(\mathbf{u})) = \mathbf{u}$ gives $J_{T^{-1}} = (J_T)^{-1}$: a map is locally invertible where $\det J_T \ne 0$, and the inverse stretches by $1/|\det J_T|$ (Exercise 6).
- **When linearization fails.** The eigenvalue test says nothing when an eigenvalue has zero real part: the nonlinear terms then decide. The neutral cycles of the [[Lotka-Volterra Model]] (purely imaginary eigenvalues) and the SIR line of steady states are the classic cases; when no eigenvalue has zero real part, the linearization gives the correct local picture.[^strogatz]
- **Sensitivity and identifiability.** Fit a model with parameters $\boldsymbol\theta \in \mathbb{R}^p$ to $m$ measurements $y_k$ with predictions $\hat y_k(\boldsymbol\theta)$. The sensitivity matrix $S = \partial\hat{\mathbf{y}}/\partial\boldsymbol\theta$ ($m \times p$) is a Jacobian. The gradient of the loss $\frac12\lVert\hat{\mathbf{y}}(\boldsymbol\theta) - \mathbf{y}\rVert^2$ is $S^\top(\hat{\mathbf{y}} - \mathbf{y})$, and $S^\top S$ approximates its [[Hessian Matrix]]. If two columns of $S$ are proportional, the data cannot separate the two parameters: when a prediction depends on $k_1$ and $k_2$ only through $k_1 k_2$, $\partial\hat y/\partial k_1 = k_2\,g'$ and $\partial\hat y/\partial k_2 = k_1\,g'$ for every data point, and only the product is estimable.
- **Backpropagation.** For a network $L = \ell(f_K(\cdots f_1(\mathbf{x})))$ with scalar loss, $\nabla L^\top = \nabla\ell^\top J_{f_K} \cdots J_{f_1}$. Multiplying from the left turns every step into a vector-matrix product, so the gradient is obtained without ever forming the large Jacobians ([[Automatic Differentiation]]).

## Mathematical representation

- $F$ is differentiable at $\mathbf{x}$ when $F(\mathbf{x} + \mathbf{h}) = F(\mathbf{x}) + J_F(\mathbf{x})\,\mathbf{h} + o(\lVert\mathbf{h}\rVert)$; $J_F(\mathbf{x}) \in \mathbb{R}^{m \times n}$, $J_{ij} = \partial F_i/\partial x_j$.
- Chain rule: $J_{F \circ G} = (J_F \circ G)\,J_G$; for square matrices $\det(AB) = \det A\,\det B$ ([[Determinant]]).
- Linear stability: if $F(\mathbf{x}^*) = \mathbf{0}$ and every eigenvalue of $J_F(\mathbf{x}^*)$ has $\operatorname{Re}\lambda < 0$, $\mathbf{x}^*$ is locally stable; if one has $\operatorname{Re}\lambda > 0$, it is unstable.[^strogatz]
- $2 \times 2$: $\lambda_{1,2} = \frac{\tau}{2} \pm \sqrt{\frac{\tau^2}{4} - \Delta}$, with $\tau = \operatorname{tr}J = \lambda_1 + \lambda_2$ and $\Delta = \det J = \lambda_1\lambda_2$.
- Change of variables, $T : D \to T(D)$ one-to-one: $\int_{T(D)} g(\mathbf{x})\,d\mathbf{x} = \int_D g(T(\mathbf{u}))\,\lvert\det J_T(\mathbf{u})\rvert\,d\mathbf{u}$. Standard factors: polar and cylindrical $r$, spherical $\rho^2\sin\varphi$.[^os5]
- Densities: $f_{\mathbf{Y}}(\mathbf{y}) = f_{\mathbf{X}}(T^{-1}(\mathbf{y}))\,\lvert\det J_{T^{-1}}(\mathbf{y})\rvert$.[^blitz]

## Computational representation

The Jacobian of the toggle switch of [[Cell Differentiation]] (regulators A and B repress each other; $\alpha = 4$, $n = 2$, arbitrary units), analytic and by central differences; eigenvalues at both kinds of steady state; the linear prediction against the true rates; small perturbations followed by Euler integration; the SIR Jacobian; the polar area factor; a NumPy check:

```python
import math

ALPHA, N = 4.0, 2          # toggle switch of Cell Differentiation (arbitrary units)


def toggle(u, v):
    """Rates (du/dt, dv/dt): regulators A (level u) and B (level v) repress each other."""
    return ALPHA / (1 + v ** N) - u, ALPHA / (1 + u ** N) - v


def jacobian_toggle(u, v):
    """Analytic Jacobian: row i = gradient of rate i."""
    dhill = lambda x: -ALPHA * N * x ** (N - 1) / (1 + x ** N) ** 2   # d/dx of alpha / (1 + x^n)
    return [[-1.0, dhill(v)],
            [dhill(u), -1.0]]


def jacobian_numeric(F, x, h=1e-6):
    """Central differences: column j is (F(x + h e_j) - F(x - h e_j)) / 2h."""
    n = len(x)
    cols = []
    for j in range(n):
        up, down = list(x), list(x)
        up[j] += h
        down[j] -= h
        cols.append([(a - b) / (2 * h) for a, b in zip(F(*up), F(*down))])
    return [[cols[j][i] for j in range(n)] for i in range(len(cols[0]))]


def trace_det_eig(J):
    """Trace, determinant and eigenvalues of a 2x2 matrix (roots of l^2 - tr l + det)."""
    tr = J[0][0] + J[1][1]
    det = J[0][0] * J[1][1] - J[0][1] * J[1][0]
    disc = tr * tr / 4 - det
    root = math.sqrt(abs(disc))
    lam = (tr / 2 + root, tr / 2 - root) if disc >= 0 else (complex(tr / 2, root), complex(tr / 2, -root))
    return tr, det, lam


lo, hi = 0.0, ALPHA                      # symmetric fixed point: s (1 + s^2) = alpha, by bisection
for _ in range(60):
    mid = (lo + hi) / 2
    lo, hi = (mid, hi) if mid * (1 + mid ** 2) < ALPHA else (lo, mid)
s = (lo + hi) / 2
points = {"A on": (2 + math.sqrt(3), 2 - math.sqrt(3)), "symmetric": (s, s)}
for name, p in points.items():
    J = jacobian_toggle(*p)
    tr, det, lam = trace_det_eig(J)
    print(name, [round(c, 4) for c in p], "rates", [abs(round(r, 9)) for r in toggle(*p)])
    print("  J", [[round(a, 4) for a in row] for row in J],
          "numeric", [[round(a, 4) for a in row] for row in jacobian_numeric(toggle, p)])
    print("  trace", round(tr, 4), "det", round(det, 4), "eigenvalues", [round(l, 4) for l in lam])

p = points["symmetric"]                  # linearization near the saddle
h = (0.05, -0.05)
J = jacobian_toggle(*p)
true = toggle(p[0] + h[0], p[1] + h[1])
lin = [J[i][0] * h[0] + J[i][1] * h[1] for i in range(2)]
print("rates at p + h: true", [round(t, 4) for t in true], "linear", [round(l, 4) for l in lin])


def simulate(u, v, t_end=3.0, dt=0.001):
    """Euler integration of the toggle."""
    for _ in range(round(t_end / dt)):
        du, dv = toggle(u, v)
        u, v = u + dt * du, v + dt * dv
    return u, v


for name, p in points.items():             # a small push (+0.01, -0.01), followed for t = 3
    u, v = simulate(p[0] + 0.01, p[1] - 0.01)
    print(name, "deviation after t = 3:", round(math.hypot(u - p[0], v - p[1]) / math.hypot(0.01, 0.01), 3),
          "x initial")
print("e^(0.3106 x 3) =", round(math.exp(0.3106 * 3), 3))

beta, gamma = 0.3, 0.1                   # SIR per day (invented), S and I as fractions
S, I = 1.0, 0.0                          # disease-free equilibrium
J_sir = [[-beta * I, -beta * S], [beta * I, beta * S - gamma]]
print("SIR J", [[round(a, 4) + 0.0 for a in row] for row in J_sir],
      "eigenvalues", [round(l, 4) + 0.0 for l in trace_det_eig(J_sir)[2]], "R0 =", round(beta / gamma, 4))

r, th, dr, dth = 1.6, 0.5, 0.4, 0.25     # polar map: image of a small rectangle (the figure)
exact = 0.5 * ((r + dr) ** 2 - r ** 2) * dth
print("polar patch: exact", round(exact, 4), "r dr dth at r", round(r * dr * dth, 4),
      "at midpoint r", round((r + dr / 2) * dr * dth, 4))
J_pol = jacobian_numeric(lambda a, b: (a * math.cos(b), a * math.sin(b)), (r, th))
print("polar J", [[round(a, 4) for a in row] for row in J_pol], "det", round(trace_det_eig(J_pol)[1], 4))

import numpy as np

for name, p in points.items():
    print(name, np.linalg.eigvals(np.array(jacobian_toggle(*p))).round(4))
```

```text
A on [3.7321, 0.2679] rates [0.0, 0.0]
  J [[-1.0, -1.866], [-0.134, -1.0]] numeric [[-1.0, -1.866], [-0.134, -1.0]]
  trace -2.0 det 0.75 eigenvalues [-0.5, -1.5]
symmetric [1.3788, 1.3788] rates [0.0, 0.0]
  J [[-1.0, -1.3106], [-1.3106, -1.0]] numeric [[-1.0, -1.3106], [-1.3106, -1.0]]
  trace -2.0 det -0.7177 eigenvalues [0.3106, -2.3106]
rates at p + h: true [0.0175, -0.0136] linear [0.0155, -0.0155]
A on deviation after t = 3: 0.374 x initial
symmetric deviation after t = 3: 2.539 x initial
e^(0.3106 x 3) = 2.539
SIR J [[0.0, -0.3], [0.0, 0.2]] eigenvalues [0.2, 0.0] R0 = 3.0
polar patch: exact 0.18 r dr dth at r 0.16 at midpoint r 0.18
polar J [[0.8776, -0.7671], [0.4794, 1.4041]] det 1.6
A on [-0.5+0.j -1.5+0.j]
symmetric [ 0.3106+0.j -2.3106+0.j]
```

The push $(+0.01, -0.01)$ at the symmetric state lies along the eigenvector $(1, -1)$ of the eigenvalue $0.3106$, so it grows by exactly $e^{0.3106 \times 3}$. Near the saddle, a step of size 0.07 already leaves a visible gap between the true and the linear rates: the approximation is local. The polar rectangle evaluated at its corner underestimates the exact area (0.160 against 0.180); evaluated at its middle radius it is exact here, because the area of an annular sector is linear in $r$.

## Worked example

> [!example] Is the "A on" state of the toggle stable? ($\alpha = 4$, $n = 2$)
> The model: $u' = \frac{4}{1 + v^2} - u$, $v' = \frac{4}{1 + u^2} - v$.
> 1. **The steady state.** $(u, v) = (2 + \sqrt3,\ 2 - \sqrt3) = (3.732, 0.268)$ has $u + v = 4$ and $uv = 1$. Then $1 + v^2 = 1 + 7 - 4\sqrt3 = 4v$, so $\frac{4}{1 + v^2} = \frac1v = u$: $u' = 0$, and symmetrically $v' = 0$. A is on, B is off.
> 2. **Partial derivatives.** $\frac{\partial u'}{\partial u} = -1$, $\frac{\partial u'}{\partial v} = -\frac{8v}{(1 + v^2)^2}$, $\frac{\partial v'}{\partial u} = -\frac{8u}{(1 + u^2)^2}$, $\frac{\partial v'}{\partial v} = -1$.
> 3. **Evaluate.** With $(1 + v^2)^2 = 16v^2$: $\frac{\partial u'}{\partial v} = -\frac{1}{2v} = -\frac u2 = -1.866$; likewise $\frac{\partial v'}{\partial u} = -\frac v2 = -0.134$. So $J = \begin{pmatrix} -1 & -1.866 \\ -0.134 & -1 \end{pmatrix}$.
> 4. **Decide.** $\tau = -2 < 0$ and $\Delta = 1 - \frac{uv}{4} = 0.75 > 0$: stable. The eigenvalues are $-1 \pm 0.5$, so a push decays like $e^{-0.5t}$ in the slow direction (the code: a push shrinks to 0.374 of its size by $t = 3$).
> 5. **Compare with the symmetric state.** $s(1 + s^2) = 4$ gives $s = 1.3788$ and off-diagonal entries $-s^3/2 = -1.311$. Now $\Delta = 1 - 1.311^2 = -0.718 < 0$: a saddle, although the diagonal is the same. The product of the off-diagonal entries is the gain of the mutual-repression loop (the $g$ of [[Cell Differentiation]]); above 1, the loop overrides degradation and the cell must commit to one side ([[Bistability]]).[^mit8591]

## Common misconceptions

> [!warning] "Every species degrades, so the steady state is stable"
> Negative diagonal entries are not enough. The symmetric state of the toggle has $-1$ on the diagonal and is a saddle, because the feedback loop between the off-diagonal entries makes $\det J < 0$. Stability is a property of the eigenvalues of the whole matrix.

> [!warning] "$dx\,dy = dr\,d\theta$"
> Forgetting the factor $|\det J| = r$ changes the answer, not just the bookkeeping: $\int_0^{2\pi}\!\int_0^\infty e^{-r^2/2}\,dr\,d\theta = 2\pi\sqrt{\pi/2} \approx 7.88$, whereas the correct $\int_0^{2\pi}\!\int_0^\infty e^{-r^2/2}\,r\,dr\,d\theta = 2\pi \approx 6.28$. For densities, use the Jacobian of the inverse map, from the new variables back to the old ones.

> [!warning] "The Jacobian is a determinant"
> The word names both the matrix and, when the matrix is square, its determinant. The sensitivity matrix of a model with 12 measured time points and 3 parameters is a $12 \times 3$ Jacobian with no determinant.

> [!warning] "Linearization always tells"
> With an eigenvalue of zero real part (the SIR line of steady states, the centers of the Lotka-Volterra model) the linear terms cannot decide, and the nonlinear terms take over.[^strogatz]

## Exercises

> [!question] Exercise 1 (L2)
> For $F(x, y) = (xy,\ x^2 - y)$, compute $J_F(1, 2)$ and $\det J_F(1, 2)$, then use the linear approximation to predict $F(1.1, 1.9)$ and compare with the exact value.

> [!success]- Solution
> $J_F = \begin{pmatrix} y & x \\ 2x & -1 \end{pmatrix}$, so $J_F(1, 2) = \begin{pmatrix} 2 & 1 \\ 2 & -1 \end{pmatrix}$ and $\det J_F = -2 - 2 = -4$ (near $(1, 2)$ the map multiplies areas by 4 and flips orientation). Prediction: $(2, -1) + J(0.1, -0.1)^\top = (2 + 0.2 - 0.1,\ -1 + 0.2 + 0.1) = (2.1, -0.7)$. Exact: $(1.1 \times 1.9,\ 1.21 - 1.9) = (2.09, -0.69)$. The errors (0.01 in each component) are second order in the step: $h_1h_2 = -0.01$ and $h_1^2 = 0.01$.

> [!question] Exercise 2 (L2)
> A two-channel microarray gives intensities $R$ and $G$ per spot; an MA plot uses $M = \log_2 R - \log_2 G$ and $A = \frac12(\log_2 R + \log_2 G)$. (a) Compute the Jacobian of $(L_R, L_G) \mapsto (M, A)$ with $L_R = \log_2 R$, $L_G = \log_2 G$, and its determinant. What does the value mean for a joint density of the log-intensities? (b) Compute the determinant for the map $(R, G) \mapsto (M, A)$.

> [!success]- Solution
> (a) $J = \begin{pmatrix} 1 & -1 \\ 1/2 & 1/2 \end{pmatrix}$, $\det J = \frac12 + \frac12 = 1$. The map preserves area (it shears and rotates the scatter plot), so the joint density of $(M, A)$ at a point equals the density of $(L_R, L_G)$ at the corresponding point: no factor appears. (b) $\partial M/\partial R = \frac{1}{R\ln 2}$, $\partial M/\partial G = -\frac{1}{G\ln 2}$, $\partial A/\partial R = \frac{1}{2R\ln 2}$, $\partial A/\partial G = \frac{1}{2G\ln 2}$, so $\det J = \frac{1}{2RG(\ln 2)^2} + \frac{1}{2RG(\ln 2)^2} = \frac{1}{RG(\ln 2)^2}$. The logarithm compresses large intensities: the factor shrinks as $RG$ grows.

> [!question] Exercise 3 (L2)
> In the SIR model $S' = -\beta SI$, $I' = \beta SI - \gamma I$, evaluate the Jacobian at a disease-free state $(S_0, 0)$ with $S_0 < 1$ (part of the population already immune). Find the eigenvalues and the condition for an outbreak. Why is one eigenvalue always 0?

> [!success]- Solution
> $J(S_0, 0) = \begin{pmatrix} 0 & -\beta S_0 \\ 0 & \beta S_0 - \gamma \end{pmatrix}$, triangular, with eigenvalues $0$ and $\beta S_0 - \gamma$. Infections grow iff $\beta S_0 > \gamma$, that is $R_0 S_0 > 1$: immunity lowers the effective reproduction number, and the outbreak is prevented once $S_0 < 1/R_0$ (for $R_0 = 3$, once more than two thirds are immune; [[Basic Reproduction Number]]). The eigenvalue 0 has eigenvector $(1, 0)$: moving along the line $I = 0$ goes from one steady state to another, so nothing pushes back or away.

> [!question] Exercise 4 (L2, Python)
> With `toggle`, `jacobian_numeric` and `trace_det_eig` from the code above, set `ALPHA = 1.5`, find the symmetric steady state $s(1 + s^2) = 1.5$ by bisection and decide its stability. Compare with the conclusion of [[Cell Differentiation]] for $\alpha = 1.5$.

> [!success]- Solution
> ```python
> ALPHA = 1.5
> lo, hi = 0.0, ALPHA
> for _ in range(60):
>     mid = (lo + hi) / 2
>     lo, hi = (mid, hi) if mid * (1 + mid ** 2) < ALPHA else (lo, mid)
> s = (lo + hi) / 2
> J = jacobian_numeric(toggle, (s, s))
> tr, det, lam = trace_det_eig(J)
> print(round(s, 4), [[round(a, 4) for a in row] for row in J], round(tr, 4), round(det, 4), [round(l, 4) for l in lam])
> ```
> Output: `0.8612 [[-1.0, -0.8517], [-0.8517, -1.0]] -2.0 0.2746 [-0.1483, -1.8517]`. Trace negative, determinant positive: stable, and the loop gain $0.85 < 1$. With weak synthesis the symmetric state is the only steady state and it attracts everything: no switch, in agreement with Cell Differentiation.

> [!question] Exercise 5 (L3)
> $X$ and $Y$ are independent standard normal variables (for instance, two standardized measurement errors). Using $x = r\cos\theta$, $y = r\sin\theta$, find the joint density of $(R, \Theta)$. Deduce $P(R > 1)$ and the distribution of $\Theta$, and check by simulation.

> [!success]- Solution
> $f_{X,Y}(x, y) = \frac{1}{2\pi}e^{-(x^2 + y^2)/2}$, and the inverse map $(r, \theta) \mapsto (x, y)$ has $|\det J| = r$, so $f_{R,\Theta}(r, \theta) = \frac{1}{2\pi}\,r e^{-r^2/2}$ on $r > 0$, $0 \le \theta < 2\pi$. It factorizes: $\Theta$ is uniform on $[0, 2\pi)$ and independent of $R$, whose density is $r e^{-r^2/2}$. Then $P(R > 1) = \int_1^\infty r e^{-r^2/2}\,dr = e^{-1/2} = 0.6065$. Reading the argument backwards (a uniform angle and $R = \sqrt{-2\ln U}$) is how normal variables are generated from uniform ones. A simulation with 100,000 pairs (`random.seed(1)`) gives a fraction 0.6097 with $R > 1$ and 0.2505 in the first quadrant, as a uniform angle predicts (0.25).
> ```python
> import random
> random.seed(1)
> draws = [(random.gauss(0, 1), random.gauss(0, 1)) for _ in range(100_000)]
> r_gt_1 = sum(math.hypot(x, y) > 1 for x, y in draws) / len(draws)
> first_quadrant = sum(x > 0 and y > 0 for x, y in draws) / len(draws)
> print(round(r_gt_1, 4), round(math.exp(-0.5), 4), round(first_quadrant, 4))   # 0.6097 0.6065 0.2505
> ```

> [!question] Exercise 6 (L3)
> Compute the Jacobian of the inverse polar map $(x, y) \mapsto (r, \theta) = \left(\sqrt{x^2 + y^2},\ \operatorname{atan2}(y, x)\right)$ and its determinant. Check that its product with $J_T$ of the polar map is the identity.

> [!success]- Solution
> $\frac{\partial r}{\partial x} = \frac xr$, $\frac{\partial r}{\partial y} = \frac yr$, $\frac{\partial\theta}{\partial x} = -\frac{y}{r^2}$, $\frac{\partial\theta}{\partial y} = \frac{x}{r^2}$, so $\det = \frac{x^2 + y^2}{r^3} = \frac1r$, the reciprocal of $\det J_T = r$. With $x = r\cos\theta$, $y = r\sin\theta$: $\begin{pmatrix} \cos\theta & \sin\theta \\ -\sin\theta/r & \cos\theta/r \end{pmatrix}\begin{pmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$, as the chain rule applied to $T^{-1} \circ T = \mathrm{id}$ requires.

## Mastery checklist

- [ ] 1 Recognized: I can write the Jacobian of a vector-valued function and say what its rows, columns and determinant mean.
- [ ] 2 Understood: I can explain why the eigenvalues of $J$ at a steady state decide stability, and why $|\det J|$ appears in a change of variables.
- [ ] 3 Practiced: I compute Jacobians by hand and by finite differences, classify the steady states of 2-variable models with trace and determinant, and transform joint densities.
- [ ] 4 Applied: I analyzed the steady states of a real circuit, epidemic or population model, or used a sensitivity matrix to see which parameters of a fitted model the data constrain.
- [ ] 5 Explained: I can teach when linearization fails, how the Jacobian relates to identifiability and to the Hessian of a least-squares fit, and how backpropagation chains Jacobians.

## References

[^os5]: [[Calculus (OpenStax)]], Volume 3, ch. 5 "Multiple Integration", section 5.7 "Change of Variables in Multiple Integrals" (transformations of regions, the Jacobian as a determinant of partial derivatives for two and three variables, change of variables in double and triple integrals).
[^1802]: [[MIT 18.02SC - Multivariable Calculus]], differential calculus part (partial derivatives) and integral calculus part (multiple integrals).
[^1803]: [[MIT 18.03SC - Differential Equations]], Unit IV "First Order Systems" (autonomous 2x2 systems, phase portraits).
[^strogatz]: [[Nonlinear Dynamics and Chaos (Strogatz)]], two-dimensional flows part (fixed points and linearization, classification by trace and determinant, the cases where linearization is inconclusive), and the SIR epidemic model among the biological examples.
[^mit8591]: [[MIT 8.591J - Systems Biology]], lecture "Autoregulation, Feedback and Bistability".
[^blitz]: [[Introduction to Probability (Blitzstein)]], treatment of transformations of random variables (change of variables in several dimensions with the Jacobian).
