# Exercise 9. Minimizing the Material Used for a Can

## Question

A closed cylinder has fixed volume $V$.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius $r$.
4. Find the relation between the height $h$ and the radius $r$ for which the material usage is minimal.

Interpret the obtained relation geometrically.

## Solution

The volume constraint is $V=\pi r^2h$, where $V>0$, $r>0$, and $h>0$. It gives $h=\frac{V}{\pi r^2}$. The closed cylinder has two circular ends and a lateral surface, so its total surface area is

$$
S(r)=2\pi r^2+2\pi rh
    =2\pi r^2+\frac{2V}{r},\qquad r>0.
$$

Differentiating gives

$$
S'(r)=4\pi r-\frac{2V}{r^2},\qquad
S''(r)=4\pi+\frac{4V}{r^3}>0.
$$

The only critical radius is $r=\left(\frac{V}{2\pi}\right)^{1/3}$. Since $S'$ is strictly increasing and vanishes at this radius, $S$ decreases before it and increases after it. This proves that the critical radius yields the global minimum. At this radius $V=2\pi r^3$, so $h=\frac{V}{\pi r^2}=2r$. The height of the optimal can equals the diameter of its base.
