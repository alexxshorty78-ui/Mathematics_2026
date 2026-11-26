# Exercise 11. Two Similar Surfaces

## Question

Compare

$$
x^2+y^2-z^2=1
$$

and

$$
x^2+y^2-z^2=-1.
$$

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Solution

At height $z=c$, the first equation gives $x^2+y^2=1+c^2$, and the second gives $x^2+y^2=c^2-1$.

| Section height | First surface | Second surface |
| --- | --- | --- |
| 0 | Circle of radius 1 | Empty |
| −1 or 1 | Circle with radius equal to the square root of 2 | One point at each height |
| −2 or 2 | Circle with radius equal to the square root of 5 | Circle with radius equal to the square root of 3 |

The first surface has circular sections for every $c$. Their smallest radius is $1$ at $c=0$, and the radii grow as $|c|$ increases. This gives a connected **hyperboloid of one sheet**.

The axial profile in the plane $y=0$ shows the narrowest section at $z=0$.

```text
               z
 oo            ^            oo
  ooo          |          ooo
    oo         |         oo
     ooo       |       ooo
       oo      |      oo
        ooo    |    ooo
          o    |    o
----------o----+----o-------->x
          o    |    o
        ooo    |    ooo
       oo      |      oo
     ooo       |       ooo
    oo         |         oo
  ooo          |          ooo
 oo            |            oo
               |
```

The second surface has circular sections only for $|c|>1$. The sections at $c=\pm1$ are the points $(0,0,\pm1)$, and the region $-1<c<1$ contains no points of the surface. This gives a **hyperboloid of two sheets**.

The axial profile shows the gap between the two sheets.

```text
               z
   oo          ^          oo
    ooo        |        ooo
      ooo      |      ooo
        ooo    |    ooo
          ooooo|ooooo
              ooo
               |
---------------+------------->x
               |
              ooo
          ooooo|ooooo
        ooo    |    ooo
      ooo      |      ooo
    ooo        |        ooo
   oo          |          oo
               |
```
