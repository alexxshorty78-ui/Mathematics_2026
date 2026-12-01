# Exercise 8. The Second Derivative

## Question

For

$$
f(x)=x^4-4x^2
$$

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

## Solution

The first and second derivatives are

$$
f'(x)=4x(x^2-2),\qquad f''(x)=12x^2-8.
$$

The sign of $f'$ on the successive intervals cut by $-\sqrt{2}$, $0$, and $\sqrt{2}$ is $-,+,-,+$. Thus $(0,0)$ is a local maximum, and $(-\sqrt{2},-4)$ and $(\sqrt{2},-4)$ are local minima. They are also global minima because $f(x)=(x^2-2)^2-4$.

Set $a=\sqrt{2/3}$. The graph is strictly convex, or concave up, on $(-\infty,-a)$ and $(a,\infty)$, where $f''>0$. It is concave down on $(-a,a)$, where $f''<0$. The second derivative changes sign at both roots, and their common function value is

$$
f(\pm a)=\frac{4}{9}-\frac{8}{3}=-\frac{20}{9}.
$$

The inflection points are $(-a,-20/9)$ and $(a,-20/9)$. The even graph is symmetric about the vertical axis, meets the horizontal axis at $x=-2,0,2$, and rises toward $+\infty$ on both ends. The sketch marks the local maximum by $A$, the minima by $B$ and $C$, and the inflection points by $D$ and $E$.

```text
                     y
 *                   |                   *
 *                   |                   *
 *                   |                   *
 **                  |                  **
  *                  |                  *
  *                  |                  *
  *                  |                  *
   *                 |                 *
---*--------------***A***--------------*---> x
   **           ***  |  ***           **
    *          **    |    ***         *
    **       *D      |      E*       **
     **    ***       |       ***    **
      **B***         |         ***C**
                     |
```
