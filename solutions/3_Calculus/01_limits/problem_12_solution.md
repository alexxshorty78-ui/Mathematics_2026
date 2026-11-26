# Exercise 12. Exponential Function Limit

## Question

Compute

$$
\lim_{x\to0}(1+3x)^{1/x}.
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

## Solution

Let $u=3x$, so $u\to0$ and the base $1+u$ is positive sufficiently close to $0$. Then

$$
(1+3x)^{1/x}
=(1+u)^{3/u}
=\left((1+u)^{1/u}\right)^3.
$$

The inner expression evaluated at $u=1/n$ is the sequence from Exercise 5. Its two-sided real-variable limit follows from the same logarithmic argument. The difference quotient $\ln(1+u)/u$ tends to the derivative of $\ln$ at $1$, which equals $1$. Thus

$$
\lim_{x\to0}(1+3x)^{1/x}
=\lim_{u\to0}\exp\left(3\frac{\ln(1+u)}{u}\right)
=e^3.
$$

