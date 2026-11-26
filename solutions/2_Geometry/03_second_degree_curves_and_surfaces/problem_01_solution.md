# Exercise 1. Recognizing Curves from Canonical Form

## Question

Recognize the curves

$$
x^2+y^2=9,
$$

$$
\frac{x^2}{16}+\frac{y^2}{9}=1,
$$

$$
y^2=8x,
$$

$$
\frac{x^2}{9}-\frac{y^2}{4}=1.
$$

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

## Solution

**Circle.** The squares have equal coefficients and their sum is $3^2$. The center is $(0,0)$, and the radius is $3$. The intercepts are $(\pm3,0)$ and $(0,\pm3)$.

```text
                y
           oooooooooo
       oooo     |    oooo
      oo        |       oo
    oo          |         oo
    o           |          o
----o-----------+----------o---x
    o           |          o
    oo          |         oo
     ooo        |       ooo
       oooo     |    oooo
           oooooooooo
                |
```

**Ellipse.** Both squared terms are positive, with different denominators. The center is $(0,0)$. The semiaxes have lengths $4$ along the $x$-axis and $3$ along the $y$-axis. The intercepts are $(\pm4,0)$ and $(0,\pm3)$.

```text
                   y
               oooooooo
          oooooo   |  oooooo
       ooo         |        ooo
     ooo           |          ooo
    oo             |            oo
    o              |             o
----o--------------+-------------o---x
    o              |             o
    oo             |            oo
     ooo           |          ooo
       ooo         |        ooo
          oooooo   |  oooooo
               oooooooo
                   |
```

**Parabola.** Only $y$ is squared, and the equation has the form $y^2=4px$ with $p=2$. Its vertex is $(0,0)$ and its axis is $y=0$. It opens toward positive $x$, with focus $(2,0)$ and directrix $x=-2$. The points $(2,\pm4)$ lie on it.

```text
    y                    oo
    |              ooooooo
    |         oooooo
    |     ooooo
    |  oooo
    |ooo
    oo
----o---------------------x
    oo
    |ooo
    |  oooo
    |     ooooo
    |         oooooo
    |              ooooooo
    |                    oo
```

**Hyperbola.** One square is subtracted from the other. The center is $(0,0)$ and the positive $x^2$ term gives branches opening left and right. The vertices are $(\pm3,0)$ and the asymptotes are $y=\pm\frac23x$. The dotted lines in the sketch are the asymptotes.

```text
o.                 y                .o
oooo.              |             .oooo
   ooo.            |           .ooo
     ooo..         |        ..ooo
       ooo...      |     ...ooo
          oo...    |   ...oo
           oo .... |.... oo
------------oo-----+----oo-----------x
           oo .... |.... oo
          oo...    |   ...oo
       ooo...      |     ...ooo
     ooo..         |        ..ooo
   ooo.            |           .ooo
oooo.              |             .oooo
o.                 |                .o
```
