# Exercise 6. A Logarithmic Function

## Question

Analyze the domain, zero, and monotonicity of

$$
f(x)=\ln x-x+1.
$$

Explain why the analysis must begin with the domain.

## Solution

The logarithm requires $x>0$, so the domain is $(0,\infty)$. This restriction comes before any sign analysis because the function and its derivative must be evaluated where the original formula is defined.

On the domain,

$$
f'(x)=\frac{1}{x}-1=\frac{1-x}{x}.
$$

The derivative is positive on $(0,1)$ and negative on $(1,\infty)$. Thus the function increases on $(0,1)$ and decreases on $(1,\infty)$. At the turning point, $f(1)=\ln 1-1+1=0$. Strict monotonicity on both sides implies $f(x)<0$ for every $x\ne1$ in the domain. Therefore $x=1$ is the only zero and $(1,0)$ is the global maximum.
