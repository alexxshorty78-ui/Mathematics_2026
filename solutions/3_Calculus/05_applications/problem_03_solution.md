# Exercise 3. A Box Made from Cardboard

## Question

From a $30\,\mathrm{cm}\times40\,\mathrm{cm}$ sheet, squares of side length $x$ are cut from the corners and the edges are folded up to form an open box.

Write the volume as a function of $x$, determine the physically meaningful domain, and find the value of $x$ for which the volume is greatest.

## Solution

After the corners are removed, the base dimensions are $30-2x$ and $40-2x$, and the height is $x$. All three dimensions must be positive, so $0<x<15$, with $x$ measured in centimeters. The volume is

$$
V(x)=x(30-2x)(40-2x)=1200x-140x^2+4x^3.
$$

Differentiating and solving $V'(x)=0$ gives

$$
V'(x)=4(3x^2-70x+300),\qquad
x=\frac{35\pm5\sqrt{13}}{3}.
$$

Only the smaller root lies in $(0,15)$.

$$
x=\frac{35-5\sqrt{13}}{3}\,\mathrm{cm}
\approx 5.66\,\mathrm{cm}.
$$

The quadratic in $V'(x)$ opens upward, so $V'$ is positive before this root and negative after it throughout the physical domain. This cut size therefore gives the greatest volume.
