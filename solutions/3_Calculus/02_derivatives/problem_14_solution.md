# Exercise 14. Continuity and Differentiability of a Piecewise Function

## Question

Investigate the behavior at $x=0$ of

$$
f(x)=
\begin{cases}
x^2,&x\ge0, \\
ax,&x<0. \\
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

## Solution

The value at zero is $f(0)=0$. For every real $a$, both one-sided limits of $f$ are zero.

$$
\lim_{x\to0^-}ax=0,\qquad \lim_{x\to0^+}x^2=0
$$

Thus $f$ is continuous at zero for every real $a$. The one-sided difference quotients give

$$
\begin{aligned}
f'_-(0)&=\lim_{h\to0^-}\frac{ah}{h}=a \\
f'_+(0)&=\lim_{h\to0^+}\frac{h^2}{h}=\lim_{h\to0^+}h=0
\end{aligned}
$$

Both one-sided derivatives exist for every $a$. They agree exactly when $a=0$, and then $f'(0)=0$. If $a\ne0$, both branches approach the same point with different slopes, so continuity at that point is insufficient for differentiability.
