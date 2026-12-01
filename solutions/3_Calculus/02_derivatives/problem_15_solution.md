# Exercise 15. The Difference Quotient as a Check of the Derivative

## Question

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}h
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Solution

Use $f(x)=x^2-3x+1$ from Exercise 10 at $x_0=2$. Then $f'(2)=2(2)-3=1$ and $f(2)=-1$. For any $h\ne0$,

$$
\begin{aligned}
\frac{f(2+h)-f(2)}{h}
&=\frac{(-1+h+h^2)-(-1)}{h} \\
&=1+h
\end{aligned}
$$

| $h$ | Difference quotient |
| ---: | ---: |
| $1$ | $2$ |
| $0.1$ | $1.1$ |
| $0.01$ | $1.01$ |

The sampled quotients approach the exact slope $1$. A finite table checks only the displayed values. Since the exact expression is $1+h$ for every nonzero $h$, its limit as $h\to0$ from either side is $1$.
