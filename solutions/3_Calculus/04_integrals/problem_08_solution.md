# Exercise 8. Choosing the Factors in Integration by Parts

## Question

Compute

$$
\int x\cos x\,dx.
$$

Before calculating, justify why it is convenient to differentiate $x$ and integrate $\cos x$, rather than the other way around.

## Solution

Differentiating $x$ gives the constant $1$, and integrating $\cos x$ gives $\sin x$. This leaves a single trigonometric function in the remaining integral. Integrating $x$ would give $x^2/2$, increasing the polynomial degree in the remaining product.

With $u=x$, $du=dx$, $dv=\cos x\,dx$, and $v=\sin x$, integration by parts gives

$$
\int x\cos x\,dx
=x\sin x-\int\sin x\,dx
=x\sin x+\cos x+C.
$$

The derivatives of the first two terms add to $\sin x+x\cos x-\sin x=x\cos x$.
