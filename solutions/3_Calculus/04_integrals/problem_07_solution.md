# Exercise 7. Integration by Parts as Reversing the Product Rule

## Question

Compute

$$
\int xe^x\,dx.
$$

First write the product differentiation rule and, on that basis, explain the meaning of the integration-by-parts formula. Verify the result by differentiation.

## Solution

For differentiable functions $u$ and $v$, the product rule gives

$$
(uv)'=u'v+uv'.
$$

Integrating the rearranged rule $uv'=(uv)'-u'v$ gives the integration-by-parts formula $\int u\,dv=uv-\int v\,du$. This replaces an integral of a product with a product of two functions and another integral.

Take $u=x$ and $dv=e^x\,dx$. Then $du=dx$ and $v=e^x$, so

$$
\int xe^x\,dx=xe^x-\int e^x\,dx=(x-1)e^x+C.
$$

Differentiating confirms the result.

$$
\frac{d}{dx}\bigl((x-1)e^x+C\bigr)
=e^x+(x-1)e^x=xe^x.
$$
