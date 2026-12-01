# Exercise 10. Definite Integral and Checking the Result

## Question

Before carrying out the exact calculation, estimate the possible range of values of the integral

$$
\int_0^2(x^2+1)\,dx,
$$

using

$$
1\le x^2+1\le5
$$

on $[0,2]$. Only then compute the integral exactly, compare the result with the earlier estimate, and explain what type of computational error such a check can detect.

## Solution

The interval has length $2$. Integrating the lower and upper bounds of the integrand gives the estimate

$$
2\le\int_0^2(x^2+1)\,dx\le10.
$$

The exact calculation is

$$
\int_0^2(x^2+1)\,dx
=\left[\frac{x^3}{3}+x\right]_0^2
=\frac83+2=\frac{14}{3}.
$$

Since $2<14/3<10$, the value is consistent with the estimate. A sign error that produces a negative result, or an arithmetic error that produces a value greater than $10$, would be detected by these bounds.
