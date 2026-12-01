# Exercise 14. A Piecewise-Defined Function

## Question

Let

$$
f(x)=
\begin{cases}
x+1,&-1\le x<1, \\
2,&1\le x\le3. \\
\end{cases}
$$

Sketch the graph, decide where to split the integral, compute

$$
\int_{-1}^{3}f(x)\,dx
$$

and verify the result geometrically.

## Solution

The graph rises along the line from $(-1,0)$ to $(1,2)$, then follows the horizontal segment to $(3,2)$. The second piece includes $(1,2)$, so the two pieces meet there and the point belongs to the graph.

```text
          y
          |
2         |     *-----------*
          |  /
1         *
       /  |
0   *-----+-----+-----------+-- x
   -1     0     1           3
```

Split the integral at $x=1$, where the formula changes.

$$
\begin{aligned}
\int_{-1}^{3}f(x)\,dx
&=\int_{-1}^{1}(x+1)\,dx+\int_1^3 2\,dx \\
&=\left[\frac{x^2}{2}+x\right]_{-1}^{1}+[2x]_1^3 \\
&=2+4=6.
\end{aligned}
$$

The rising segment bounds a right triangle of base $2$ and height $2$. The horizontal segment bounds a rectangle of width $2$ and height $2$. Both regions lie above the axis, so the integral equals their combined area, $2+4=6$.
