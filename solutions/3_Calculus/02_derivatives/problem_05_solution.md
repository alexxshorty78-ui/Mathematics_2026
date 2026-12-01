# Exercise 5. The Chain Rule as Working Through Layers

## Question

For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

## Solution

The inner function is $u(x)=3x^2-2x+1$, with $u'(x)=6x-2$. The outer function is $g(u)=u^5$, with $g'(u)=5u^4$. Applying the chain rule gives

$$
\begin{aligned}
f'(x)
&=g'(u(x))\,u'(x) \\
&=5(3x^2-2x+1)^4(6x-2)
\end{aligned}
$$

The factor $6x-2$ is the rate of change of the inner expression with respect to $x$.
