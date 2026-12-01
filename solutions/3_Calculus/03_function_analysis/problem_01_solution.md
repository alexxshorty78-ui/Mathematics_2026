# Exercise 1. A Cubic Polynomial

## Question

Analyze the monotonicity and extrema of

$$
f(x)=x^3-3x^2+2.
$$

Sketch the graph based on the results and mark the critical points.

## Solution

The first derivative factors as

$$
f'(x)=3x^2-6x=3x(x-2).
$$

It is positive for $x<0$ and $x>2$ and negative for $0<x<2$. Thus the function is strictly increasing on $(-\infty,0)$ and $(2,\infty)$ and strictly decreasing on $(0,2)$. The change from positive to negative gives a local maximum at $(0,2)$. The change from negative to positive gives a local minimum at $(2,-2)$.

For the sketch, factor $f(x)=(x-1)((x-1)^2-3)$ to locate the three intercepts at $1-\sqrt{3}$, $1$, and $1+\sqrt{3}$. The cubic tends to $-\infty$ on the left and $+\infty$ on the right. The sketch marks the maximum by $A$ and the minimum by $B$.

```text
             y
             |                          *
             |                          *
             |                         **
             |                        **
             |                        *
         ****A****                   **
       ***   |   ****               **
------**-----+------***------------**------> x
     **      |        ****       ***
    **       |           ****B****
    *        |
   **        |
   *         |
  *          |
  *          |
```
