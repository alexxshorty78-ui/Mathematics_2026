# Exercise 11. A Parameter and the Number of Extrema

## Question

For

$$
f_a(x)=x^3-3ax
$$

depending on $a$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

## Solution

The derivatives are

$$
f_a'(x)=3(x^2-a),\qquad f_a''(x)=6x.
$$

Since the polynomial is differentiable on $\mathbb{R}$, all critical points satisfy $x^2=a$.

- **If $a<0$**, then $x^2-a>0$ for all $x$. There are no critical points, and the function is strictly increasing on $\mathbb{R}$.
- **If $a=0$**, there is one critical point at $x=0$. The function $f_0(x)=x^3$ is strictly increasing through it. Since $f_0''$ changes from negative to positive there, $(0,0)$ is a stationary inflection point.
- **If $a>0$**, there are two critical points at $x=-\sqrt{a}$ and $x=\sqrt{a}$. The sign of $f_a'$ is positive for $|x|>\sqrt{a}$ and negative for $|x|<\sqrt{a}$. Consequently the local maximum is $(-\sqrt{a},2a^{3/2})$, and the local minimum is $(\sqrt{a},-2a^{3/2})$.

The minimum of the derivative parabola is $-3a$ at $x=0$. As $a$ increases through $0$, that minimum moves from above the horizontal axis to below it. A negative interval of the derivative appears between the two new roots, producing the maximum and minimum.
