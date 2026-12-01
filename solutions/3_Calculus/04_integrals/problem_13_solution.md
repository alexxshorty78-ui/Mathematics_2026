# Exercise 13. An Integral Depending on the Upper Limit

## Question

Let

$$
F(x)=\int_0^x(t^2+1)\,dt.
$$

Determine $F(x)$, compute $F'(x)$, and compare the result with the integrand. Explain in your own words why the height of the function describes the local rate of increase of the accumulated area.

## Solution

Evaluating the integral at its upper and lower limits gives

$$
F(x)=\left[\frac{t^3}{3}+t\right]_0^x
=\frac{x^3}{3}+x.
$$

Hence $F'(x)=x^2+1$, which equals the integrand evaluated at $t=x$.

Increasing the upper limit from $x$ to $x+h$ adds the area under the curve across an interval of width $h$. The change divided by $h$ is the average height over that interval.

$$
\frac{F(x+h)-F(x)}{h}=\frac1h\int_x^{x+h}(t^2+1)\,dt.
$$

As the interval shrinks, continuity makes that average approach the height $x^2+1$. The height therefore gives the local rate of increase of the accumulated area.
