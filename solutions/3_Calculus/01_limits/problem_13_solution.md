# Exercise 13. Fundamental Trigonometric Limit

## Question

Using

$$
\lim_{x\to0}\frac{\sin x}{x}=1,
$$

compute

$$
\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.
$$

In each case, show how you reduce the expression to the fundamental limit.

## Solution

For the first quotient, normalize the denominator to the argument of the sine.

$$
\lim_{x\to0}\frac{\sin 5x}{x}
=5\lim_{x\to0}\frac{\sin 5x}{5x}
=5.
$$

For the second quotient, normalize both sine factors. Since $2x,3x\to0$, both normalized expressions tend to $1$.

$$
\lim_{x\to0}\frac{\sin 2x}{\sin 3x}
=\frac{2}{3}\lim_{x\to0}
\frac{\sin(2x)/(2x)}{\sin(3x)/(3x)}
=\frac{2}{3}.
$$

