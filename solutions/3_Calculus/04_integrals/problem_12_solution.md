# Exercise 12. Symmetry, Sign, and Absolute Value

## Question

Compare

$$
\int_{-2}^{2}x\,dx
$$

and

$$
\int_{-2}^{2}|x|\,dx.
$$

Before calculating, predict the results from symmetry and a sketch, then carry out the calculation and explain the difference.

## Solution

The line through $(-2,-2)$, $(0,0)$, and $(2,2)$ has two triangles of equal size on opposite sides of the axis. The graph of $|x|$ reflects the part below the axis upward, producing a V through $(-2,2)$, $(0,0)$, and $(2,2)$.

```text
        y = x                     y = |x|
 y                            y
 2        |       /            2  \       |       /
 1        |   /                1      \   |   /
 0 -------+------- x           0 --------+-------- x
-1    /   |
-2 /      |
   -2     0      2                -2     0       2
```

The sketch predicts cancellation for $x$ and a total of two positive triangle areas for $|x|$. Each triangle has base $2$ and height $2$, giving area $2$.

The function $x$ is odd, so

$$
\int_{-2}^{2}x\,dx
=\left[\frac{x^2}{2}\right]_{-2}^{2}
=2-2=0.
$$

The function $|x|$ is even and agrees with $x$ on $[0,2]$. Thus

$$
\int_{-2}^{2}|x|\,dx
=2\int_0^2x\,dx
=2\left[\frac{x^2}{2}\right]_0^2=4.
$$

Taking the absolute value turns the negative contribution of $-2$ into a positive contribution of $2$.
