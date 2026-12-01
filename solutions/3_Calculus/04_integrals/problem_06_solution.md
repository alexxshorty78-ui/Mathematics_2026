# Exercise 6. When Does a Logarithm Appear from an Integral?

## Question

Compute

$$
\int\frac{2x}{x^2+5}\,dx.
$$

Identify the denominator as a candidate for substitution, compare the numerator with its derivative, and explain the source of the logarithm in the result.

## Solution

The denominator $u=x^2+5$ has derivative $2x$, which is exactly the numerator. Thus $du=2x\,dx$, and substitution gives

$$
\int\frac{2x}{x^2+5}\,dx
=\int\frac{1}{u}\,du
=\ln(x^2+5)+C.
$$

The logarithm appears because the derivative of $\ln|u|$ is $1/u$ for $u\ne 0$. Here $u=x^2+5$ is positive for every real $x$, so its absolute value can be omitted. Differentiating $\ln(x^2+5)+C$ gives the original integrand by the chain rule.
