# Exercise 6. From a Sequence to a Function — Limit at Infinity

## Question

Compute

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

## Solution

Divide the numerator and denominator by $x^2$.

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}
=\lim_{x\to\infty}\frac{3-1/x+1/x^2}{5+4/x-2/x^2}
=\frac{3}{5}.
$$

As in Exercise 1, the inverse powers tend to $0$ and the scaled denominator has a nonzero limit. Here the argument can take any sufficiently large real value in the domain. The sequence limit in Exercise 1 concerns sufficiently large integer indices.
