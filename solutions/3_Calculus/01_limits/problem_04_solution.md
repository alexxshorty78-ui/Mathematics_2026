# Exercise 4. Powers and Oscillation

## Question

Analyze

$$
\left(\frac{2}{3}\right)^n,\qquad \left(\frac{3}{2}\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

## Solution

Bernoulli's inequality gives $(3/2)^n=(1+1/2)^n\ge1+n/2$ for $n\ge1$.

1. $\left(\frac{2}{3}\right)^n$ is positive and strictly decreasing. As the reciprocal of $(3/2)^n$, it is at most $1/(1+n/2)$, so it converges to $0$.
2. $\left(\frac{3}{2}\right)^n$ is strictly increasing and tends to $+\infty$ by that lower bound.
3. $(-1)^n$ alternates between $1$ for even $n$ and $-1$ for odd $n$. These two subsequences have distinct limits, so the sequence diverges by oscillation.
4. $\frac{(-1)^n}{n}$ also alternates in sign. Its absolute value is $1/n$, which tends to $0$, so the squeeze theorem gives limit $0$.
