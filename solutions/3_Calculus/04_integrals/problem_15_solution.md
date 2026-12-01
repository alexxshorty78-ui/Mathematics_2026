# Exercise 15. Recovering a Function from Its Derivative and a Condition

## Question

The function $F$ satisfies

$$
F'(x)=2xe^{x^2}
$$

and

$$
F(0)=3.
$$

1. Recognize the method needed to find the function $F$.
2. Determine the entire family of functions with the given derivative.
3. Use the condition $F(0)=3$ to determine the correct constant.
4. Verify the final result by differentiation and substitution of $x=0$.

## Solution

The exponent $u=x^2$ has derivative $2x$, which also appears as a factor. Use the substitution $u=x^2$, $du=2x\,dx$. The family of antiderivatives is

$$
F(x)=\int 2xe^{x^2}\,dx
=\int e^u\,du
=e^{x^2}+C.
$$

The initial condition gives $F(0)=1+C=3$, so $C=2$. Thus

$$
F(x)=e^{x^2}+2.
$$

The chain rule gives $F'(x)=2xe^{x^2}$, and substitution of $x=0$ gives $F(0)=e^0+2=3$.
