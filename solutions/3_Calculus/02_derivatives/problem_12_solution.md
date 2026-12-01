# Exercise 12. Several Rules at Once

## Question

For

$$
f(x)=(x^2+1)^3e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

## Solution

Use the product rule for the whole expression. Its factor $(x^2+1)^3$ is a composition, so differentiate that factor by the chain rule.

$$
\begin{aligned}
f'(x)
&=3(x^2+1)^2(2x)e^x+(x^2+1)^3e^x \\
&=e^x(x^2+1)^2(x^2+6x+1)
\end{aligned}
$$

Both contributions contain the common factor $e^x(x^2+1)^2$.
