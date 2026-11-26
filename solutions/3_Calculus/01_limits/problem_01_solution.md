# Exercise 1. Dominant Terms in a Sequence

## Question

Compute

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
$$

Explain why the highest-degree terms determine the result.

## Solution

The denominator factors as $(n-1)(2n+7)$ and is nonzero for every integer $n\ge2$. Divide the numerator and denominator by $n^2$.

$$
\frac{4n^2-3n+1}{2n^2+5n-7}
=\frac{4-3/n+1/n^2}{2+5/n-7/n^2}.
$$

The lower-degree terms become multiples of $1/n$ or $1/n^2$ and tend to $0$. The scaled denominator tends to the nonzero leading coefficient $2$, so

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}
=\frac{4}{2}=2.
$$

