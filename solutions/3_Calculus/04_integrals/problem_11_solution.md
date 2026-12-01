# Exercise 11. Choose the Method First

## Question

For each integral, first write which method you choose and how you recognize it, and then compute:

1. $\int\sin(3x)\,dx$,
2. $\int x\ln x\,dx$,
3. $\int\frac{x}{\sqrt{x^2+1}}\,dx$.

## Solution

### 1. Substitution for the sine of a linear expression

The inner expression $u=3x$ has constant derivative $3$, so $dx=du/3$. Substitution gives

$$
\int\sin(3x)\,dx
=\frac13\int\sin u\,du
=-\frac13\cos(3x)+C.
$$

### 2. Integration by parts for the logarithmic product

The integrand is defined for $x>0$. Differentiating $\ln x$ gives $1/x$, which simplifies when multiplied by the antiderivative $x^2/2$ of the other factor. Set $u=\ln x$ and $dv=x\,dx$. Then $du=dx/x$ and $v=x^2/2$, so

$$
\begin{aligned}
\int x\ln x\,dx
&=\frac{x^2}{2}\ln x-\int\frac{x^2}{2}\frac{dx}{x} \\
&=\frac{x^2}{2}\ln x-\frac{x^2}{4}+C.
\end{aligned}
$$

### 3. Substitution for the expression under the square root

The derivative of the inner expression $u=x^2+1$ is $2x$, so $x\,dx=du/2$. Therefore

$$
\int\frac{x}{\sqrt{x^2+1}}\,dx
=\frac12\int u^{-1/2}\,du
=\sqrt{x^2+1}+C.
$$
