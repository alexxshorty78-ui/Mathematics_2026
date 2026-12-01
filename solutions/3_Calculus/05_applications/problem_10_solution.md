# Exercise 10. A Cable Through Water and Land

## Question

Point $A$ lies on one bank of a river of width $100$ m, and point $B$ lies on the other bank, $500$ m along the bank from the point directly opposite $A$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

## Solution

Let $C$ be the point on the far bank opposite $A$. Measure the signed exit coordinate $x$ in meters from $C$ in the direction of $B$, and let $c>0$ denote the land cost per meter. The straight underwater segment has length $\sqrt{100^2+x^2}$ meters, and the land segment has length $|500-x|$ meters. The cost is

$$
K(x)=c\left(2\sqrt{100^2+x^2}+|500-x|\right).
$$

On an idealized straight bank the exit coordinate can be any real number. An exit at $x<0$ has both segments longer than the corresponding segments at $x=0$. An exit at $x>500$ has both segments longer than those at $x=500$. Thus the search for the minimum reduces to $0\le x\le500$, where the cost is $c(2\sqrt{100^2+x^2}+500-x)$.

On the interior of this interval,

$$
K'(x)=c\left(\frac{2x}{\sqrt{100^2+x^2}}-1\right),\qquad
K''(x)=\frac{2c\,100^2}{(100^2+x^2)^{3/2}}>0.
$$

The equation $K'(x)=0$ yields $2x=\sqrt{100^2+x^2}$ and hence $3x^2=100^2$. The positive solution $x=\frac{100}{\sqrt{3}}$ lies inside the interval. The derivative is negative before this point and positive after it, so it is the global minimum.

The cable should emerge $\frac{100}{\sqrt{3}}\,\mathrm{m}\approx57.74\,\mathrm{m}$ from $C$ toward $B$. Substituting this exit coordinate gives the minimum cost $c(500+100\sqrt{3})$.
