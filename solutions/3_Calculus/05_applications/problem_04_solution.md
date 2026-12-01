# Exercise 4. Area Between Curves

## Question

Find the area of the region bounded by the graphs

$$
y=x
$$

and

$$
y=x^2.
$$

First find the intersection points and justify which function is greater on the relevant interval.

## Solution

At an intersection, $x=x^2$, which is equivalent to $x(1-x)=0$. The intersection points are $(0,0)$ and $(1,1)$. For $0<x<1$, both factors in $x-x^2=x(1-x)$ are positive, so the line is above the parabola between the intersections.

The area is

$$
\begin{aligned}
A &= \int_0^1 (x-x^2)\,dx \\
  &= \left[\frac{x^2}{2}-\frac{x^3}{3}\right]_0^1 \\
  &= \frac{1}{2}-\frac{1}{3}.
\end{aligned}
$$

The bounded area is $\frac{1}{6}$ square units.
