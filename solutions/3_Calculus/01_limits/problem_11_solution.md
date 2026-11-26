# Exercise 11. An n-th Root

## Question

Compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

## Solution

The term $5^n$ dominates because $2^n/5^n=(2/5)^n\to0$. Factor $5^n$ inside the root.

$$
\sqrt[n]{5^n+2^n}
=5\sqrt[n]{1+(2/5)^n}.
$$

For $n\ge1$, the factor inside the remaining root is between $1$ and $2$. Hence

$$
1\le\sqrt[n]{1+(2/5)^n}\le2^{1/n}\longrightarrow1.
$$

The squeeze theorem gives the limit $5$. In a quotient of polynomials, both polynomials are scaled by the same power. Here the dominant exponential is extracted from the sum using the $n$-th root, which turns $5^n$ into the constant $5$.
