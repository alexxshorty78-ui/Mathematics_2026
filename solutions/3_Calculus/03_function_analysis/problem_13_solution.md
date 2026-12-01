# Exercise 13. A Logarithm and an Asymptote

## Question

Perform a complete analysis of

$$
f(x)=\frac{\ln x}{x},\qquad x>0.
$$

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

## Solution

The domain is $(0,\infty)$. The function has its only zero at $x=1$, is negative on $(0,1)$, and is positive on $(1,\infty)$.

### Limits and asymptotes

As $x\to0^+$, $\ln x\to-\infty$ and $1/x\to+\infty$, so their product tends to $-\infty$. Hence $x=0$ is a vertical asymptote from the right. By l'Hôpital's rule,

$$
\lim_{x\to+\infty}\frac{\ln x}{x}=
\lim_{x\to+\infty}\frac{1}{x}
=0.
$$

The horizontal asymptote is $y=0$, approached from above.

### Monotonicity and curvature

The first derivative is

$$
f'(x)=\frac{1-\ln x}{x^2}.
$$

It is positive on $(0,e)$ and negative on $(e,\infty)$. Thus the function first increases and then decreases, with a unique absolute maximum $f(e)=1/e$. Continuity, the maximum, and the left-end limit give the range $(-\infty,1/e]$.

The second derivative is

$$
f''(x)=\frac{2\ln x-3}{x^3}.
$$

The graph is concave down on $(0,e^{3/2})$ and strictly convex on $(e^{3/2},\infty)$. Its inflection point is $\left(e^{3/2},3/(2e^{3/2})\right)$.

A correct sketch needs the positive domain, the end behavior at both asymptotes, the crossing at $x=1$, the maximum, and the change in curvature. The sketch labels these last three points $Z$, $A$, and $I$, respectively.

```text
 y
 :
 :      ***A*****
 :    ***       *I*************
 :   **                       *************
 :   *
 :   *
-:--*Z-------------------------------------> x
 :  *
 :  *
 :  *
 :  *
 :  *
 : **
 : *
 :
```
