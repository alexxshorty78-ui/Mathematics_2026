# Exercise 12. Recognizing a Surface from Cross-Sections

## Question

A certain surface has the following properties:

- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

A suitable equation is

$$
z=x^2+y^2.
$$

At $z=0$, both squares must vanish, so the section is the origin. For $z=c>0$, the section is the circle $x^2+y^2=c$ of radius $\sqrt c$. This radius increases with $c$.

To describe any vertical plane through the $Oz$ axis, take a horizontal unit direction $(u,v)$ in that plane and write $(x,y)=(tu,tv)$, where $t$ is a signed horizontal coordinate. Then

$$
z=t^2(u^2+v^2)=t^2.
$$

The section in that plane is an upward-opening parabola. The proposed surface is an elliptic paraboloid with equal horizontal scales.
