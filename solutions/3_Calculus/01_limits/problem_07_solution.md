# Exercise 7. Limit at a Point and Canceling a Factor

## Question

Compute

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

## Solution

Factor the numerator. For $x\ne3$,

$$
\frac{x^2-4x+3}{x-3}
=\frac{(x-1)(x-3)}{x-3}
=x-1.
$$

The limit depends on the function values in a punctured neighborhood of $3$. The quotient agrees there with the continuous function $x-1$. Therefore its limit is $3-1=2$, even though the original quotient is undefined at $x=3$.
