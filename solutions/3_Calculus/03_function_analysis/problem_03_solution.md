# Exercise 3. A Rational Function

## Question

Analyze the domain, zeros, asymptotes, and monotonicity of

$$
f(x)=\frac{x+1}{x-2}.
$$

Finally, sketch a graph consistent with all the information obtained.

## Solution

The denominator vanishes at $x=2$, so the domain is $\mathbb{R}\setminus\{2\}$. The only zero is $x=-1$ because the numerator is zero there and the denominator is nonzero. The vertical intercept is $(0,-1/2)$.

Rewrite the quotient as

$$
f(x)=1+\frac{3}{x-2}.
$$

The limits at $2$ are

$$
\lim_{x\to2^-}f(x)=-\infty,\qquad
\lim_{x\to2^+}f(x)=+\infty.
$$

Thus $x=2$ is a vertical asymptote. At both infinities the limit is $1$, so $y=1$ is a horizontal asymptote. The left branch is entirely below $y=1$, and the right branch is entirely above it.

For $x\ne2$,

$$
f'(x)=-\frac{3}{(x-2)^2}<0.
$$

The function is strictly decreasing on each of $(-\infty,2)$ and $(2,\infty)$. The sketch marks the zero by $Z$. Dots in a horizontal line and colons in a vertical line indicate the two asymptotes.

```text
                 y
                 |    :*
                 |    :**
                 |    : *
                 |    : *
                 |    : **
                 |    :  ***
                 |    :    ***********
********.........|....:..............******
-------********Z**----:--------------------> x
                 ***  :
                 | ** :
                 |  **:
                 |   *:
                 |   *:
                 |   *:
```
