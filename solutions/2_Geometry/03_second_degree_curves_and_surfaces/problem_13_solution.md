# Exercise 13. Intersection of a Sphere and a Plane

## Question

Given the sphere

$$
x^2+y^2+z^2=25
$$

and the plane $z=3$, find the equation of the intersection curve and its radius. Then describe what happens for $z=c$ depending on $c$.

## Solution

With $z=3$, the sphere equation becomes $x^2+y^2=25-9=16$. The intersection is the circle

$$
x^2+y^2=16,\qquad z=3,
$$

with center $(0,0,3)$ and radius $4$.

For a general height $z=c$, the equation in the plane is $x^2+y^2=25-c^2$.

- If $|c|<5$, the intersection is a circle centered at $(0,0,c)$ with radius $\sqrt{25-c^2}$.
- If $|c|=5$, the plane is tangent to the sphere at the single point $(0,0,c)$.
- If $|c|>5$, the right-hand side is negative and the intersection is empty.
