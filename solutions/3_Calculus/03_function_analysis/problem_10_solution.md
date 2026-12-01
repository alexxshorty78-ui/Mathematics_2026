# Exercise 10. Complete Function Analysis

## Question

Perform a complete analysis of

$$
f(x)=\frac{x}{x^2+1}.
$$

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

## Solution

The denominator $x^2+1$ is positive for all real $x$, so the domain is $\mathbb{R}$. Since $f(-x)=-f(x)$, the graph has symmetry about the origin. Its only zero is $x=0$, and its sign is the sign of $x$.

At both infinities $f(x)\to0$. The graph approaches the horizontal asymptote $y=0$ from below on the left and from above on the right. The function is continuous throughout its domain, with no vertical asymptotes.

### Monotonicity and extrema

The first derivative is

$$
f'(x)=\frac{1-x^2}{(x^2+1)^2}.
$$

It is negative for $|x|>1$ and positive for $|x|<1$. The function decreases on $(-\infty,-1)$, increases on $(-1,1)$, and decreases on $(1,\infty)$. Together with the end limits this gives the global minimum $(-1,-1/2)$ and global maximum $(1,1/2)$. The range is $[-1/2,1/2]$.

### Curvature and sketch

The second derivative is

$$
f''(x)=\frac{2x(x^2-3)}{(x^2+1)^3}.
$$

It is negative on $(-\infty,-\sqrt{3})$ and $(0,\sqrt{3})$, so the graph is concave down on those intervals. It is positive on $(-\sqrt{3},0)$ and $(\sqrt{3},\infty)$, so the graph is strictly convex there. The second derivative changes sign at all three zeros. The inflection points are

$$
\left(-\sqrt{3},-\frac{\sqrt{3}}{4}\right),\quad
(0,0),\quad
\left(\sqrt{3},\frac{\sqrt{3}}{4}\right).
$$

The sketch marks the minimum by $A$, the maximum by $B$, and the nonzero inflection points by $C$ and $D$. The origin is also an inflection point. The horizontal axis is the asymptote for both tails.

```text
                     y
                     |
                     |  *B
                     | ****D*
                     |**    ****
                     |*        ******
                     |*             *******
                     *
---------------------*---------------------> x
                     *
*******             **
      ******        *|
           ****    **|
              *C**** |
                 *A  |
                     |
```
