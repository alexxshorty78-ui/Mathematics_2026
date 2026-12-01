# Exercise 4. A Function with Two Vertical Asymptotes

## Question

Analyze

$$
f(x)=\frac1{x^2-1}.
$$

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

## Solution

The domain is $\mathbb{R}\setminus\{-1,1\}$. The denominator $(x-1)(x+1)$ is positive for $|x|>1$ and negative for $|x|<1$. Since the numerator is $1$, the function has the same signs as the denominator and has no zeros.

The one-sided limits at the excluded points are

$$
\begin{aligned}
\lim_{x\to-1^-}f(x)&=+\infty, &
\lim_{x\to-1^+}f(x)&=-\infty, \\
\lim_{x\to1^-}f(x)&=-\infty, &
\lim_{x\to1^+}f(x)&=+\infty.
\end{aligned}
$$

The lines $x=-1$ and $x=1$ are vertical asymptotes. As $x\to\pm\infty$, the function tends to $0$ from above, so $y=0$ is a horizontal asymptote.

For $x$ in the domain,

$$
f'(x)=-\frac{2x}{(x^2-1)^2}.
$$

The denominator is positive, so the derivative is positive to the left of $0$ and negative to the right of $0$. The domain component determines the interval to which each conclusion applies.

| Interval | Sign of $f(x)$ | Behavior |
| --- | :---: | --- |
| $(-\infty,-1)$ | $+$ | Strictly increasing |
| $(-1,0)$ | $-$ | Strictly increasing |
| $(0,1)$ | $-$ | Strictly decreasing |
| $(1,\infty)$ | $+$ | Strictly decreasing |

The middle branch has a local maximum $f(0)=-1$. The excluded points separate the branches, and a derivative sign argument for monotonicity applies on an interval contained entirely in the domain.
