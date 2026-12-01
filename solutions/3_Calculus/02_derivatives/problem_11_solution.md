# Exercise 11. Derivative from the Definition

## Question

Using only

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

## Solution

For $h\ne0$, expand the numerator and simplify the difference quotient.

$$
\begin{aligned}
\frac{f(x+h)-f(x)}{h}
&=\frac{(x+h)^2-x^2}{h} \\
&=\frac{2xh+h^2}{h} \\
&=2x+h
\end{aligned}
$$

The cancellation is valid for each nonzero $h$. The limit is used after simplification, when the term $h$ tends to zero.

$$
f'(x)=\lim_{h\to0}(2x+h)=2x
$$

This agrees with the power rule for $x^2$.
