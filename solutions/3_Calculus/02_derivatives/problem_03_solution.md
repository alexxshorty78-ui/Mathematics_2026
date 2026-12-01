# Exercise 3. The Product Rule — Why Is It Needed?

## Question

For

$$
f(x)=(x^2+1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x)\stackrel{?}{=}(2x)e^x
$$

and explain which term is missing.

## Solution

Both factors depend on $x$, so the product rule contributes one term for the derivative of each factor.

$$
\begin{aligned}
f'(x)&=(2x)e^x+(x^2+1)e^x \\
     &=e^x(x+1)^2
\end{aligned}
$$

The proposed expression contains only the contribution from differentiating $x^2+1$. The missing term is $(x^2+1)e^x$, which comes from differentiating $e^x$.
