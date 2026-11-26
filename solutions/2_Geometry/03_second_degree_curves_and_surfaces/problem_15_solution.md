# Exercise 15. Recognition and Sketch Without a Given Name

## Question

Consider the two equations:

$$
4x^2+9y^2-8x+36y+4=0,
$$

$$
4x^2+y^2=z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Solution

### First equation

Completing the square gives

$$
\begin{aligned}
4x^2+9y^2-8x+36y+4
&=4(x-1)^2-4+9(y+2)^2-36+4 \\
&=4(x-1)^2+9(y+2)^2-36.
\end{aligned}
$$

The canonical equation is

$$
\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1.
$$

This is an ellipse centered at $(1,-2)$, with a horizontal semimajor axis of length $3$ and a vertical semiminor axis of length $2$. The four endpoints of the axes are $(-2,-2)$, $(4,-2)$, $(1,-4)$, and $(1,0)$. The foci are $(1\pm\sqrt{5},-2)$. The asterisks mark the axis endpoints.

```text
             y
             |
             |
----------ooooooo*oooooooo--------x
       oooo  |           ooo
      oo     |              oo
     o       |               oo
     *       |                *
     o       |               oo
     oo      |              oo
      ooo    |            ooo
        ooooo|        ooooo
            ooooo*ooooo
             |
             |
```

### Second equation

When $z=c$ and $c\ne0$, the intersection satisfies

$$
\frac{x^2}{c^2/4}+\frac{y^2}{c^2}=1.
$$

The section is an ellipse centered at $(0,0,c)$ with semiaxis $|c|/2$ along $x$ and semiaxis $|c|$ along $y$. At $c=0$, the intersection is the origin.

In the plane $x=0$, the section is $y=z$ and $y=-z$. In the plane $y=0$, the section is $x=z/2$ and $x=-z/2$. At the same height, the section extends twice as far along $y$ as it does along $x$.

These sections identify an **elliptic double cone** with axis $Oz$ and vertex $(0,0,0)$.

The two axial profiles use the same scale to show the difference in width.

```text
          y = 0                         x = 0

             z                             z
       o     ^    o             o          ^         o
       oo    |   oo             ooo        |       ooo
        oo   |  oo                oo       |      oo
         oo  | oo                   oo     |    oo
          oo |oo                     ooo   |  ooo
           o |o                        oo  | oo
           oooo                         oooooo
------------oo---------->x    ------------oo---------->y
           oooo                         oooooo
           o |o                        oo  | oo
          oo |oo                     ooo   |  ooo
         oo  | oo                   oo     |    oo
        oo   |  oo                oo       |      oo
       oo    |   oo             ooo        |       ooo
       o     |    o             o          |         o
             |                             |
```
