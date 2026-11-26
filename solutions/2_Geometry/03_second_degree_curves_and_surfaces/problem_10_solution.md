# Exercise 10. Paraboloids

## Question

Compare

$$
z=x^2+y^2
$$

and

$$
z=x^2-y^2.
$$

For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, then make a qualitative sketch.

## Solution

### Elliptic paraboloid

For $z=x^2+y^2$, the plane $x=0$ cuts out $z=y^2$ and the plane $y=0$ cuts out $z=x^2$. Both parabolas open upward from the origin.

At height $z=c$, the section is $x^2+y^2=c$. For $c>0$ it is a circle of radius $\sqrt c$. For $c=0$ it is the origin, and for $c<0$ it is empty. The surface forms a bowl whose radius grows with height.

The axial profile in the plane $y=0$ sketches the bowl.

```text
               z
               ^
     o         |         o
     oo        |        oo
      oo       |       oo
       oo      |      oo
        oo     |     oo
         oo    |    oo
          oo   |   oo
           oooo|oooo
--------------ooo------------>x
               |
```

### Hyperbolic paraboloid

For $z=x^2-y^2$, the plane $x=0$ cuts out the downward parabola $z=-y^2$. The plane $y=0$ cuts out the upward parabola $z=x^2$.

The sections $z=c$ satisfy $x^2-y^2=c$.

- For $c>0$, the section is a hyperbola opening in the positive and negative $x$-directions.
- For $c=0$, it is the pair of lines $y=x$ and $y=-x$.
- For $c<0$, the equation is $y^2-x^2=-c$, so it is a hyperbola opening in the positive and negative $y$-directions.

The surface is a saddle. The rising direction is $x$ and the falling direction is $y$.

The two perpendicular axial profiles show the saddle shape.

```text
          y = 0                         x = 0

             z                             z
   oo        ^       oo                    ^
    o        |       o                     |
    oo       |      oo                     |
     oo      |     oo                      |
      ooo    |   ooo                       |
        ooo  | ooo                         |
----------oooooo-------->x    ----------oooooo-------->y
             |                        ooo  | ooo
             |                      ooo    |   ooo
             |                     oo      |     oo
             |                    oo       |      oo
             |                    o        |       o
             |                   oo        |       oo
             |                             |
```
