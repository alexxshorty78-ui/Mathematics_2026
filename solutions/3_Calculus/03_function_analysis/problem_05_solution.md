# Exercise 5. An Exponential Function with a Maximum

## Question

Analyze the monotonicity and extrema of

$$
f(x)=xe^{-x}.
$$

Also examine the behavior as $x\to\infty$ and explain how the limit affects the shape of the graph on the right-hand side.

## Solution

The product rule gives

$$
f'(x)=e^{-x}(1-x).
$$

The exponential factor is positive for every real $x$. Therefore $f'(x)>0$ for $x<1$, $f'(1)=0$, and $f'(x)<0$ for $x>1$. The function increases on $(-\infty,1)$ and decreases on $(1,\infty)$. It has a unique global maximum at $(1,1/e)$.

At the right end, l'Hôpital's rule gives

$$
\lim_{x\to+\infty}\frac{x}{e^x}=
\lim_{x\to+\infty}\frac{1}{e^x}
=0.
$$

For $x>1$ the function is positive and decreasing. Its right branch approaches the horizontal asymptote $y=0$ from above.
