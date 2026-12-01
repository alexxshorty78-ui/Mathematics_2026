# Exercise 11. Volume of a Solid of Revolution

## Question

The region under the graph

$$
y=\sqrt{x},\qquad x\in[0,4],
$$

is rotated about the $x$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $\pi y^2$ in the integral comes from.

## Solution

At coordinate $x$, rotating the vertical segment from $0$ to $\sqrt{x}$ around the $x$-axis gives a circular disk. Its radius is $y=\sqrt{x}$, so its cross-sectional area is $\pi y^2=\pi x$. Integrating these areas along the axis gives

$$
\begin{aligned}
V &= \int_0^4 \pi(\sqrt{x})^2\,dx \\
  &= \pi\left[\frac{x^2}{2}\right]_0^4 \\
  &= 8\pi.
\end{aligned}
$$

The volume is $8\pi$ cubic units.
