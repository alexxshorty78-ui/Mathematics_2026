# Exercise 14. A 0/0 Limit with Trigonometry

## Question

Compute

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}.
$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

## Solution

Apply $1-\cos x=2\sin^2(x/2)$.

$$
\frac{1-\cos x}{x^2}
=\frac{2\sin^2(x/2)}{x^2}
=\frac{1}{2}\left(\frac{\sin(x/2)}{x/2}\right)^2.
$$

As $x\to0$, the sine quotient tends to $1$ by the fundamental limit. The required limit is $1/2$.
