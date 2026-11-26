# Exercise 5. Hyperbola and Asymptotes

## Question

For

$$
\frac{x^2}{16}-\frac{y^2}{9}=1,
$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

Setting $y=0$ gives $x^2=16$, so the $x$-intercepts are $(-4,0)$ and $(4,0)$. The corresponding homogeneous equation gives the asymptotes

$$
\frac{x^2}{16}-\frac{y^2}{9}=0
\qquad\Longrightarrow\qquad
y=\pm\frac34x.
$$

For $|x|\ge4$, the curve has $|y|=\frac{3}{4}\sqrt{x^2-16}$. At fixed $x$, the vertical gap to the corresponding asymptote is

$$
\frac{3}{4}\bigl(|x|-\sqrt{x^2-16}\bigr)
=\frac{12}{|x|+\sqrt{x^2-16}}
\longrightarrow 0
\qquad (|x|\to\infty).
$$

The branches therefore approach the dotted asymptotes as they extend away from the center.

```text
..                 y                ..
ooo.               |              .ooo
  ooo..            |           ..ooo
    oo...          |         ...oo
      oo...        |       ...oo
       ooo....     |    ....ooo
         oo  ...   |  ...  oo
          oo   ... |...   oo
-----------o-------+------o----------x
          oo   ... |...   oo
         oo  ...   |  ...  oo
       ooo....     |    ....ooo
      oo...        |       ...oo
    oo...          |         ...oo
  ooo..            |           ..ooo
ooo.               |              .ooo
..                 |                ..
```
