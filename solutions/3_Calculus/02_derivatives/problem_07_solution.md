# Exercise 7. A Trigonometric Composition

## Question

For

$$
f(x)=\sin(x^2+1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

## Solution

The outer function is $g(u)=\sin u$, so $g'(u)=\cos u$. The inner function is $u(x)=x^2+1$, with $u'(x)=2x$. The chain rule gives

$$
f'(x)=g'(u(x))u'(x)=2x\cos(x^2+1)
$$

At $x=0$ the factor $2x$ vanishes, so $f'(0)=0$.
