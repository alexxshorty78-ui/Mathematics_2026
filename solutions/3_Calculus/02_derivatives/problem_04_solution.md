# Exercise 4. A Quotient and Domain Control

## Question

For

$$
f(x)=\frac{x^2+1}{x-1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

## Solution

The denominator vanishes at $x=1$, so the domain is $\mathbb R\setminus\{1\}$. Apply the quotient rule on that domain.

$$
\begin{aligned}
f'(x)
&=\frac{2x(x-1)-(x^2+1)}{(x-1)^2} \\
&=\frac{x^2-2x-1}{(x-1)^2} \\
&=1-\frac{2}{(x-1)^2}
\end{aligned}
$$

The simplified derivative still has a denominator that vanishes at $x=1$. The original function is undefined there, so it has no derivative at that point.
