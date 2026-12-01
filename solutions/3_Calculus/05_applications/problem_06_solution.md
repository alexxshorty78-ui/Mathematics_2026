# Exercise 6. Average Value of a Function

## Question

Compute the average value of the function

$$
f(x)=x^2
$$

on the interval $[0,3]$.

Find a point $c\in[0,3]$ for which $f(c)$ is equal to this average value, and interpret the result geometrically.

## Solution

For a continuous function on $[a,b]$, its average value is $\frac{1}{b-a}\int_a^b f(x)\,dx$. Here,

$$
\begin{aligned}
f_{\mathrm{avg}}
&=\frac{1}{3}\int_0^3 x^2\,dx \\
&=\frac{1}{3}\left[\frac{x^3}{3}\right]_0^3
=3.
\end{aligned}
$$

The equation $f(c)=f_{\mathrm{avg}}$ becomes $c^2=3$. Its unique solution in $[0,3]$ is $c=\sqrt{3}$. Geometrically, the rectangle of width $3$ and height $3$ has area $9$, equal to the area under $y=x^2$ on the interval. Its top edge meets the graph at $(\sqrt{3},3)$.
