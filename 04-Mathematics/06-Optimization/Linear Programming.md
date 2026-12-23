---
aliases:
  - LP
  - Linear Program
  - Linear Optimization
  - Programmation linéaire
tags:
  - type/concept
  - domain/mathematics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Optimization Problem]]"
  - "[[System of Linear Equations]]"
  - "[[Matrix]]"
  - "[[Dot Product]]"
related:
  - "[[Flux Balance Analysis]]"
  - "[[Stoichiometric Matrix]]"
  - "[[Simplex Algorithm]]"
  - "[[Karush-Kuhn-Tucker Conditions]]"
  - "[[Integer Linear Programming]]"
  - "[[Convex Optimization]]"
  - "[[Convex Function]]"
  - "[[Lagrange Multiplier]]"
projects: []
sources:
  - "[[Convex Optimization (Boyd)]]"
  - "[[Linear Programming and Extensions (Dantzig)]]"
  - "[[Orth 2010 - What Is Flux Balance Analysis]]"
---

# Linear Programming

> [!abstract]
> A linear program optimizes a linear objective over variables that must satisfy linear equalities and inequalities; its feasible set is a polygon (a polyhedron in higher dimension), its optimum sits at a corner, and it is the mathematics of flux balance analysis, which predicts the fluxes of a metabolic network that maximize growth.

## Definition

A **linear program** (LP) is an optimization problem whose objective and constraints are all linear (affine) in the decision variables $\mathbf{x} \in \mathbb{R}^n$:[^boyd-theory]

$$\begin{aligned} \text{minimize}\quad & \mathbf{c}^\top\mathbf{x} \\ \text{subject to}\quad & G\mathbf{x} \le \mathbf{h}, \\ & A\mathbf{x} = \mathbf{b}, \end{aligned}$$

with $\mathbf{c} \in \mathbb{R}^n$ the cost vector, $G\mathbf{x} \le \mathbf{h}$ a set of linear inequalities (read row by row) and $A\mathbf{x} = \mathbf{b}$ linear equalities. Maximizing $\mathbf{c}^\top\mathbf{x}$ is minimizing $-\mathbf{c}^\top\mathbf{x}$. The feasible set, an intersection of half-spaces and hyperplanes, is a **polyhedron** ([[Optimization Problem]]).[^boyd-theory]

> [!tip] In plain words
> Choose the amounts in $\mathbf{x}$ to make the total cost as small as possible: each amount times its unit cost, added up. The choice must respect limits ("at most") and exact requirements ("equal to"), as when looking for the cheapest mix that meets a recipe.

## Why it matters

- **Flux balance analysis.** A metabolic network is written as a stoichiometric matrix $S$ (metabolites by reactions) and a flux vector $\mathbf{v}$. At steady state $S\mathbf{v} = \mathbf{0}$; each flux has lower and upper bounds (irreversibility, measured uptake rates); an objective such as the flux into a biomass reaction is maximized. This is an LP ([[Flux Balance Analysis]], [[Stoichiometric Matrix]]).[^orth]
- **Scale without kinetics.** Genome-scale metabolic models have thousands of reactions. Flux balance analysis needs only their stoichiometry, bounds and an objective, not kinetic parameters, which are rarely known for most enzymes ([[Systems Biology]]).[^orth]
- **Reliability.** An LP is a convex problem: any locally optimal point is globally optimal, and solvers certify optimality ([[Convex Function]]).[^boyd-theory] Integer versions, used for yes/no decisions (which reactions or genes to keep), are much harder ([[Integer Linear Programming]]).

## Core (L2)

### Formulating

1. **Variables**: the quantities you control or want to predict (fluxes, amounts, doses).
2. **Objective**: one linear expression $\mathbf{c}^\top\mathbf{x}$ (yield, cost, growth).
3. **Constraints**: every limit written as a linear equality or inequality (mass balance, capacities, budgets, non-negativity).

Standard manipulations: an inequality $\mathbf{a}^\top\mathbf{x} \ge b$ becomes $-\mathbf{a}^\top\mathbf{x} \le -b$; an inequality becomes an equality with a **slack variable** $s \ge 0$ ($\mathbf{a}^\top\mathbf{x} + s = b$); a free variable is the difference of two non-negative ones. Products of variables, $\lvert x\rvert$ in the objective or yes/no choices are not linear and need reformulation or another problem class.

### A toy flux model (invented numbers)

```mermaid
flowchart LR
    Gout(("glucose<br/>outside")) -->|"v1: uptake ≤ 10"| G["G"]
    Oout(("oxygen<br/>outside")) -->|"v2: uptake ≤ 12"| O2["O2"]
    G --> F["v3: fermentation<br/>G → 2 ATP"]
    G --> R["v4: respiration<br/>G + 2 O2 → 5 ATP"]
    O2 --> R
    F --> ATP["ATP"]
    R --> ATP
    ATP -->|"v5: ATP use (maximize)"| D(("demand"))
```

Steady state for G, O2 and ATP gives $v_1 = v_3 + v_4$, $v_2 = 2v_4$ and $v_5 = 2v_3 + 5v_4$. Writing $v_f = v_3$, $v_r = v_4$ and eliminating the others, the LP becomes two-dimensional: maximize $z = 2v_f + 5v_r$ subject to $v_f + v_r \le 10$ (glucose), $2v_r \le 12$ (oxygen) and $v_f, v_r \ge 0$. The yields are invented, chosen only so that respiration yields more per glucose than fermentation.

### Reading the solution geometrically

![[linear-programming-feasible-polygon-flux.svg]]

- The feasible set is the polygon with vertices $(0, 0)$, $(10, 0)$, $(4, 6)$, $(0, 6)$.
- The points with the same objective value $z$ lie on a line $2v_f + 5v_r = z$; increasing $z$ slides the line parallel to itself in the direction of $\mathbf{c} = (2, 5)$.
- The optimum is the last point the line touches before leaving the polygon: the vertex $(4, 6)$, $z = 38$. Both the glucose and oxygen constraints are **active** there: oxygen caps respiration at 6, and the remaining 4 units of glucose are fermented.

This is general. A linear function has no interior maximum (its gradient $\mathbf{c}$ never vanishes), so the optimum lies on the boundary, and if an LP has an optimum and its feasible set has at least one vertex, then some vertex is optimal.[^boyd-theory][^dantzig] A vertex of a polyhedron in $\mathbb{R}^n$ is a feasible point where $n$ linearly independent constraints are active, so there are finitely many: at most $\binom{m}{n}$ for $m$ constraints. Checking them all is the brute-force algorithm (code below); following edges from vertex to better vertex is the simplex method, introduced by Dantzig in 1947 ([[Simplex Algorithm]]).[^dantzig]

### Four possible outcomes

| Outcome | Geometry | Bio reading in FBA |
|---|---|---|
| Unique optimum | the objective line last touches a single vertex | one predicted flux distribution |
| Multiple optima | the objective line is parallel to an edge (face) of the polygon | alternative flux distributions with the same growth: the prediction of individual fluxes is not unique |
| Unbounded | the polygon is open in the direction of $\mathbf{c}$ | a missing uptake bound: infinite growth, a model error |
| Infeasible | the constraints have no common point | contradictory bounds, e.g. a required flux that the inputs cannot support |

## Advanced (L3)

### Duality and shadow prices

Every LP has a **dual** LP whose variables are multipliers on the primal constraints, in the spirit of [[Lagrange Multiplier|Lagrange multipliers]]. For the toy problem (maximize $2v_f + 5v_r$ under the glucose and oxygen limits) the dual is: minimize $10y_1 + 12y_2$ subject to $y_1 \ge 2$, $y_1 + 2y_2 \ge 5$, $\mathbf{y} \ge \mathbf{0}$. Its optimum, $\mathbf{y} = (2, 1.5)$ with value $38$, equals the primal optimum (**strong duality**, which holds for every LP with a finite optimum).[^boyd-theory] The optimal dual variables are **shadow prices**: one more unit of glucose uptake adds $y_1 = 2$ units of ATP (it is fermented), one more unit of oxygen adds $y_2 = 1.5$ (it shifts half a glucose from fermentation to respiration: $\frac12(5 - 2)$). In flux balance analysis the duals of the mass-balance and bound constraints say which metabolites and which uptakes limit growth ([[Karush-Kuhn-Tucker Conditions]]).

### Algorithms

The simplex method moves along edges of the polyhedron between adjacent vertices, never decreasing the objective, until no neighbor is better; it is fast in practice.[^dantzig] Interior-point methods instead follow a path through the interior of the feasible set toward the optimum.[^boyd-alg] Modern solvers (HiGHS, used by SciPy; the solvers called by the COBRA Toolbox for constraint-based models[^orth]) implement both and also report dual values.

### Beyond the basic LP

- **Flux variability analysis**: when the optimum is not unique, solve one LP per reaction to find its minimum and maximum flux over the set of optimal solutions.
- **Integer variables**: requiring some variables to be integers (a reaction on or off, a gene kept or deleted) gives an integer linear program. Rounding the LP solution does not, in general, give the integer optimum ([[Integer Linear Programming]]).
- **Quadratic objectives**: replacing $\mathbf{c}^\top\mathbf{x}$ by a convex quadratic (for example, minimizing the total squared flux among optimal solutions) gives a quadratic program, still convex ([[Convex Optimization]]).

## Mathematical representation

- Standard form used by solvers: minimize $\mathbf{c}^\top\mathbf{x}$ s.t. $G\mathbf{x} \le \mathbf{h}$, $A\mathbf{x} = \mathbf{b}$, $\mathbf{l} \le \mathbf{x} \le \mathbf{u}$.
- Feasible set $P = \{\mathbf{x} : G\mathbf{x} \le \mathbf{h},\ A\mathbf{x} = \mathbf{b}\}$, a convex polyhedron; $\mathbf{c}^\top\mathbf{x}$ is both convex and concave, so an LP is a convex problem.[^boyd-theory]
- Vertex: $\mathbf{x} \in P$ with $n$ linearly independent active constraints; at most $\binom{m}{n}$ vertices for $m$ constraints.
- Duality (inequality form): the dual of $\max\{\mathbf{c}^\top\mathbf{x} : G\mathbf{x} \le \mathbf{h},\ \mathbf{x} \ge \mathbf{0}\}$ is $\min\{\mathbf{h}^\top\mathbf{y} : G^\top\mathbf{y} \ge \mathbf{c},\ \mathbf{y} \ge \mathbf{0}\}$; weak duality $\mathbf{c}^\top\mathbf{x} \le \mathbf{h}^\top\mathbf{y}$ for any feasible pair, equality at the optima.[^boyd-theory]
- Flux balance analysis: maximize $\mathbf{c}^\top\mathbf{v}$ s.t. $S\mathbf{v} = \mathbf{0}$, $\mathbf{v}_{lb} \le \mathbf{v} \le \mathbf{v}_{ub}$.[^orth]

## Computational representation

First the brute force on the two-dimensional toy (every pair of constraint lines, keep feasible intersections), then the same model in flux balance form, solved by SciPy's `linprog`, with its dual values, a knockout and an oxygen sweep:

```python
from itertools import combinations

import numpy as np
from scipy.optimize import linprog

# 1. By hand: maximize z = 2 v_f + 5 v_r over the polygon of a toy network (invented numbers).
#    Constraints a . v <= b: glucose uptake, oxygen uptake, non-negativity.
cons = [((1, 1), 10), ((0, 2), 12), ((-1, 0), 0), ((0, -1), 0)]
c = (2, 5)

def feasible(v, tol=1e-9):
    return all(a[0] * v[0] + a[1] * v[1] <= b + tol for a, b in cons)

vertices = []
for (a1, b1), (a2, b2) in combinations(cons, 2):        # each vertex: two active constraints
    det = a1[0] * a2[1] - a1[1] * a2[0]
    if abs(det) < 1e-12:
        continue                                          # parallel lines, no intersection
    v = ((b1 * a2[1] - a1[1] * b2) / det, (a1[0] * b2 - b1 * a2[0]) / det)
    if feasible(v):
        vertices.append((v[0] + 0.0, v[1] + 0.0))
for v in sorted(set(vertices)):
    print(v, "z =", c[0] * v[0] + c[1] * v[1])

# 2. The same model as flux balance analysis: S v = 0, bounds, maximize the ATP drain v5
#    reactions: v1 glucose uptake, v2 O2 uptake, v3 fermentation G -> 2 ATP,
#               v4 respiration G + 2 O2 -> 5 ATP, v5 ATP use (objective)
S = np.array([[1, 0, -1, -1, 0],     # G
              [0, 1, 0, -2, 0],      # O2
              [0, 0, 2, 5, -1]])     # ATP
bounds = [(0, 10), (0, 12), (0, None), (0, None), (0, None)]
obj = np.array([0, 0, 0, 0, -1.0])   # linprog minimizes, so minimize -v5

def fba(bounds):
    res = linprog(obj, A_eq=S, b_eq=np.zeros(3), bounds=bounds, method="highs")
    return res, -res.fun

res, growth = fba(bounds)
print("fluxes:", res.x, "objective:", growth)
print("bound marginals d(objective)/d(upper bound):", np.round(-res.upper.marginals, 4) + 0.0)

ko = list(bounds); ko[3] = (0, 0)                       # knock out respiration
print("respiration knockout:", fba(ko)[1])
for o2 in (0, 6, 12, 18, 24):                           # oxygen availability sweep
    b = list(bounds); b[1] = (0, o2)
    print(f"O2 uptake <= {o2:2d}: objective {fba(b)[1]:.0f}")
```

```text
(0.0, 0.0) z = 0.0
(0.0, 6.0) z = 30.0
(4.0, 6.0) z = 38.0
(10.0, 0.0) z = 20.0
fluxes: [10. 12.  4.  6. 38.] objective: 38.0
bound marginals d(objective)/d(upper bound): [2.  1.5 0.  0.  0. ]
respiration knockout: 20.0
O2 uptake <=  0: objective 20
O2 uptake <=  6: objective 29
O2 uptake <= 12: objective 38
O2 uptake <= 18: objective 47
O2 uptake <= 24: objective 50
```

The brute force and the solver agree on $(v_f, v_r) = (4, 6)$ and $z = 38$. The marginals of the upper bounds are the shadow prices of the dual (2 per glucose, 1.5 per oxygen). Fixing the respiration flux at zero, a crude model of knocking out its enzyme, drops the objective to the fermentation-only value 20. Brute-force vertex enumeration is exponential in the dimension; real models are solved only by LP algorithms. Genome-scale analyses use the same three ingredients, a stoichiometric matrix, bounds and an objective, in dedicated packages such as the COBRA Toolbox.[^orth]

## Worked example

> [!example] Solving the toy model by hand
> Maximize $z = 2v_f + 5v_r$ subject to $v_f + v_r \le 10$, $v_r \le 6$, $v_f \ge 0$, $v_r \ge 0$.
>
> 1. **Draw** the boundary lines $v_f + v_r = 10$ and $v_r = 6$, and the axes. The feasible region is the quadrilateral below both lines in the first quadrant.
> 2. **Vertices**: $(0, 0)$; $(10, 0)$ (glucose line meets $v_r = 0$); $(4, 6)$ (glucose meets oxygen: $v_f = 10 - 6$); $(0, 6)$. The other intersections are infeasible ($(0, 10)$, where the glucose line meets $v_f = 0$, violates the oxygen limit) or absent (the oxygen line and $v_r = 0$ are parallel).
> 3. **Evaluate**: $z = 0, 20, 38, 30$. Optimum $(4, 6)$, $z = 38$.
> 4. **Check by the objective line**: the slope of $2v_f + 5v_r = z$ is $-2/5$, flatter than the glucose line (slope $-1$) and steeper than the oxygen line (slope 0). The optimal vertex is where the boundary slope changes from flatter to steeper than the objective's: between the oxygen edge and the glucose edge.
> 5. **Bio reading**: with limited oxygen the model predicts mixed metabolism, respiration at its oxygen-limited maximum plus fermentation of the excess glucose, the kind of qualitative prediction flux balance analysis is used for.

## Common misconceptions

> [!warning] "The optimum is somewhere inside the feasible region"
> A linear objective always improves in the direction $\mathbf{c}$, so an LP optimum is on the boundary, at a vertex when the optimum is unique. Interior points are never optimal unless $\mathbf{c} = \mathbf{0}$.

> [!warning] "The LP solution is the flux distribution of the cell"
> Flux balance analysis returns one optimal vertex of the feasible set under an assumed objective (often maximal growth). If optimal solutions form an edge or a face, the solver picks one arbitrarily, and the cell need not be optimizing that objective at all. Predictions of growth rates are more robust than predictions of individual internal fluxes.

> [!warning] "Round the LP solution to get an integer solution"
> For yes/no or count decisions, the rounded LP optimum may be infeasible or far from the integer optimum. Integer programs need their own algorithms ([[Integer Linear Programming]]).

> [!warning] "Any optimization with linear constraints is an LP"
> The objective must be linear too. Least squares under linear constraints is a quadratic program; maximizing a ratio, such as a yield per unit of substrate, needs a reformulation.

## Exercises

> [!question] Exercise 1 (L2)
> Write in the form "minimize $\mathbf{c}^\top\mathbf{x}$ subject to $G\mathbf{x} \le \mathbf{h}$, $A\mathbf{x} = \mathbf{b}$": maximize $3x_1 + x_2$ subject to $x_1 + x_2 \ge 2$, $x_1 - x_2 = 1$, $x_1 \le 4$, $x_2 \ge 0$.

> [!success]- Solution
> $\mathbf{c} = (-3, -1)$ (maximize becomes minimize the negative). Inequalities $G\mathbf{x} \le \mathbf{h}$: $-x_1 - x_2 \le -2$, $x_1 \le 4$, $-x_2 \le 0$, so $G = \begin{pmatrix} -1 & -1 \\ 1 & 0 \\ 0 & -1 \end{pmatrix}$, $\mathbf{h} = (-2, 4, 0)$. Equality: $A = (1\ \ {-1})$, $b = 1$. (The optimum: on $x_1 - x_2 = 1$, the objective $3x_1 + x_1 - 1 = 4x_1 - 1$ is maximized at $x_1 = 4$, $x_2 = 3$, value 15.)

> [!question] Exercise 2 (L2)
> Solve graphically: maximize $x + y$ subject to $x + 2y \le 8$, $3x + y \le 9$, $x, y \ge 0$.

> [!success]- Solution
> Vertices: $(0, 0)$; $(3, 0)$; $(0, 4)$; and the intersection of $x + 2y = 8$ with $3x + y = 9$: from the second, $y = 9 - 3x$, so $x + 18 - 6x = 8$, $x = 2$, $y = 3$. Objective values $0, 3, 4, 5$: optimum $(2, 3)$, $z = 5$, with both resource constraints active.

> [!question] Exercise 3 (L2)
> In the toy flux model, what happens (a) if fermentation yielded 5 ATP per glucose, like respiration; (b) if the glucose uptake bound were removed; (c) if respiration were required to carry at least 7 units of flux? Name the outcome and its biological reading.

> [!success]- Solution
> (a) Objective $5v_f + 5v_r = 5(v_f + v_r)$ is parallel to the glucose edge: every point of the edge from $(4, 6)$ to $(10, 0)$ gives $z = 50$. **Multiple optima**: the model cannot say how glucose is split between the pathways. (b) $v_f$ can grow without limit and so can $z$: **unbounded**, the signature of a missing uptake constraint. (c) $v_r \ge 7$ contradicts $2v_r \le 12$: **infeasible**, the oxygen supply cannot support that respiration flux.

> [!question] Exercise 4 (L3)
> Write the dual of the toy LP (maximize $2v_f + 5v_r$ subject to $v_f + v_r \le 10$, $2v_r \le 12$, $\mathbf{v} \ge \mathbf{0}$), solve it graphically or with `linprog`, and check strong duality and the shadow prices of the code.

> [!success]- Solution
> Dual: minimize $10y_1 + 12y_2$ subject to $y_1 \ge 2$ (column of $v_f$), $y_1 + 2y_2 \ge 5$ (column of $v_r$), $y_1, y_2 \ge 0$.
> ```python
> r = linprog([10, 12], A_ub=[[-1, 0], [-1, -2]], b_ub=[-2, -5], bounds=[(0, None)] * 2, method="highs")
> print(r.x, r.fun)   # [2.  1.5] 38.0
> ```
> The dual optimum $38$ equals the primal optimum, and $\mathbf{y} = (2, 1.5)$ equals the marginals reported for the glucose and oxygen bounds. Both constraints are active in the primal, and both dual variables are positive; a slack constraint would have a zero shadow price (complementary slackness, [[Karush-Kuhn-Tucker Conditions]]).

> [!question] Exercise 5 (L3, Python)
> With `fba` from the code, sweep the oxygen bound over 16, 18, 19, 20, 21, 22 and print the objective, the fluxes and the shadow prices of the two uptakes. Where does the slope of the objective change, and why do the shadow prices switch?

> [!success]- Solution
> ```python
> for o2 in (16, 18, 19, 20, 21, 22):
>     b = list(bounds); b[1] = (0, o2)
>     r, z = fba(b)
>     print(o2, round(z, 3), np.round(r.x, 3) + 0.0, np.round(-r.upper.marginals[:2], 3) + 0.0)
> ```
> ```text
> 16 44.0 [10. 16.  2.  8. 44.] [2.  1.5]
> 18 47.0 [10. 18.  1.  9. 47.] [2.  1.5]
> 19 48.5 [10.  19.   0.5  9.5 48.5] [2.  1.5]
> 20 50.0 [10. 20.  0. 10. 50.] [2.  1.5]
> 21 50.0 [10. 20.  0. 10. 50.] [5. 0.]
> 22 50.0 [10. 20.  0. 10. 50.] [5. 0.]
> ```
> Below 20 units of oxygen, the objective rises by 1.5 per unit of oxygen (the shadow price), as each extra O2 converts half a glucose from fermentation to respiration. At 20, all 10 glucose are respired ($2 \times 10$ O2): beyond it oxygen is in excess (slack constraint, shadow price 0) and glucose becomes the only limit, worth 5 ATP per unit. At exactly 20 both constraints are active and the dual is degenerate; the solver reports one of the valid shadow-price pairs. Plotting the optimum against two nutrient bounds at once divides the plane into regions with different limiting nutrients, each with its own shadow prices ([[Flux Balance Analysis]]).

## Mastery checklist

- [ ] 1 Recognized: I can say whether a problem is an LP and write it with a cost vector, inequality and equality constraints.
- [ ] 2 Understood: I can explain why the optimum is at a vertex, and recognize unique, multiple, unbounded and infeasible cases on a drawing.
- [ ] 3 Practiced: I solve two-variable LPs by hand and larger ones with `linprog`, and read their dual values.
- [ ] 4 Applied: I can build a small flux balance model from a reaction list (stoichiometric matrix, bounds, objective), simulate knockouts and nutrient limits, and interpret the shadow prices.
- [ ] 5 Explained: I can teach LP duality and shadow prices, the limits of flux balance predictions (alternative optima, assumed objective), and why integer programs are harder.

## References

[^boyd-theory]: [[Convex Optimization (Boyd)]], theory part (linear programs as convex optimization problems: polyhedra, standard and inequality forms; duality: the dual of an LP, weak and strong duality, sensitivity interpretation of dual variables).
[^boyd-alg]: [[Convex Optimization (Boyd)]], algorithms part (interior-point methods).
[^dantzig]: [[Linear Programming and Extensions (Dantzig)]], Princeton University Press, 1963: theory of linear inequalities and the simplex method, which Dantzig developed in 1947.
[^orth]: [[Orth 2010 - What Is Flux Balance Analysis]], *Nature Biotechnology*: stoichiometric matrix, steady-state mass balance $S\mathbf{v} = \mathbf{0}$, flux bounds and an objective function optimized by linear programming; software for constraint-based models (the COBRA Toolbox).
