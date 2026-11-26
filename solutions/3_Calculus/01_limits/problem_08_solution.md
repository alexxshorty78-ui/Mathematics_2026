# Exercise 8. A Square Root in a Function Limit

## Question

Compute

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Solution

For $x\ge0$ with $x\ne4$, multiply by $(\sqrt{x}+2)/(\sqrt{x}+2)$.

$$
\frac{\sqrt{x}-2}{x-4}
=\frac{x-4}{(x-4)(\sqrt{x}+2)}
=\frac1{\sqrt{x}+2}.
$$

The final expression is continuous at $4$, so the limit is $1/4$. Both here and in Exercise 3, conjugation turns the difference involving the square root into a difference of squares. Here it exposes the cancelable factor $x-4$. In Exercise 3 it cancels the leading $n^2$ terms.
