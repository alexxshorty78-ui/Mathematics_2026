# Exercise 10. Continuity of a Piecewise Function

## Question

Find $a$ so that

$$
f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2 \\
\end{cases}
$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

## Solution

Taking the limits on the corresponding branches gives

$$
\lim_{x\to2^-}f(x)=2a+1,\qquad
\lim_{x\to2^+}f(x)=2^2-1=3.
$$

The second branch contains $x=2$, so $f(2)=3$. Continuity requires $2a+1=3$, which has the unique solution $a=1$. For this value, both one-sided limits and $f(2)$ equal $3$.
