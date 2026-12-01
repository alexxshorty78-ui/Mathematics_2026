# Exercise 12. Complete Model and Computer Verification

## Question

A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The remaining three sides are to be constructed to two different standards: the two sides perpendicular to the wall cost $300\ \mathrm{PLN/m}$ each, while the side parallel to the wall costs $500\ \mathrm{PLN/m}$. The budget is $30\,000\ \mathrm{PLN}$.

Build a model that maximizes the area of the room and prepare a complete analysis containing:

- definition of variables and units,
- mathematical model,
- domain resulting from the problem statement,
- computation of the derivative,
- determination and verification of the optimum,
- interpretation of the result,
- graph of the objective function,
- numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation. Produce the graph and computer calculations only after completing the mathematical solution, and treat them as verification.

## Solution

### Model and analytical optimum

Let $x$ be the depth perpendicular to the existing wall and $y$ the length parallel to it, both measured in meters. Two new sides have length $x$, and one new side has length $y$. The cost constraint and the area are

$$
600x+500y\le30{,}000,\qquad A=xy,\qquad x>0,\quad y>0.
$$

For every feasible fixed depth, increasing $y$ increases $A$. Therefore the budget is used in full at the maximum. Solving the budget equation for $y$ gives

$$
y=60-\frac{6}{5}x,\qquad
A(x)=60x-\frac{6}{5}x^2,\qquad 0<x<50.
$$

The domain follows from the positivity of both side lengths. The derivatives are

$$
A'(x)=60-\frac{12}{5}x,\qquad
A''(x)=-\frac{12}{5}.
$$

The only stationary point is $x=25$. The first derivative is positive on $(0,25)$ and negative on $(25,50)$, so this is the unique global maximum. The corresponding length is $y=30$. The room extends $25\,\mathrm{m}$ from the wall and runs $30\,\mathrm{m}$ along it. Its maximum area is $750\,\mathrm{m}^2$, at total cost $600(25)+500(30)=30{,}000\,\mathrm{PLN}$.

### Computer verification

The graph plots the objective at a spacing of $1\,\mathrm{m}$ in depth and rounds each plotted height to the nearest $50\,\mathrm{m}^2$. The asterisk marks $(25,750)$. The zero-area endpoints of the plotted curve mark the limiting dimensions.

```text
Area A(x) (square meters)
750 |                     oooo*oooo
700 |                  ooo         ooo
650 |               ooo               ooo
600 |             oo                     oo
550 |            o                         o
500 |          oo                           oo
450 |         o                               o
400 |        o                                 o
350 |       o                                   o
300 |      o                                     o
250 |     o                                       o
200 |    o                                         o
150 |   o                                           o
100 |  o                                             o
 50 | o                                               o
  0 |o                                                 o
    +---------------------------------------------------
     0         10        20        30        40        50
                         Depth x (m)
```

Evaluating both dimensions and the area at nearby feasible depths gives the following values.

| Depth $x$ (m) | Length $y$ (m) | Area (square meters) |
| ---: | ---: | ---: |
| 23.0 | 32.4 | 745.2 |
| 24.0 | 31.2 | 748.8 |
| 24.5 | 30.6 | 749.7 |
| 25.0 | 30.0 | 750.0 |
| 25.5 | 29.4 | 749.7 |
| 26.0 | 28.8 | 748.8 |
| 27.0 | 27.6 | 745.2 |

The model comes from assigning dimensions, counting the new sides, translating their costs into a budget constraint, and identifying the feasible domain. Differentiating the resulting objective and finding its critical point are the calculation steps. The graph and the numerical evaluations confirm the analytical result.
