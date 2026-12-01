# Exercise 9. A Logarithm and the Chain Rule

## Question

For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

## Solution

Apply the chain rule to the logarithm with inner function $x^2+1$.

$$
f'(x)=\frac{2x}{x^2+1}
$$

The denominator is positive for every real $x$, so the sign of $f'(x)$ is determined by $x$.

| Values of $x$ | Sign of $f'(x)$ | Behavior of $f$ |
| --- | --- | --- |
| $x<0$ | Negative | Decreasing |
| $x=0$ | Zero | Horizontal tangent |
| $x>0$ | Positive | Increasing |

The transition from decreasing to increasing gives a minimum at $x=0$, where $f(0)=0$.
