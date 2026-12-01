# Exercise 1. Motion — from Position to Velocity

## Question

The position of a point is described by

$$
s(t)=t^3-6t^2+9t+2,\qquad t\ge0.
$$

1. Determine the velocity and acceleration.
2. Find the times at which the point stops.
3. Determine on which intervals the point moves in the positive direction of the axis and on which intervals it moves in the negative direction.

## Solution

The velocity is the first derivative of the position, and the acceleration is the derivative of the velocity.

$$
\begin{aligned}
v(t) &= s'(t)=3t^2-12t+9=3(t-1)(t-3), \\
a(t) &= v'(t)=6t-12.
\end{aligned}
$$

The point stops at $t=1$ and $t=3$. The two factors of $v(t)$ have the same sign for $0\le t<1$ and for $t>3$, and opposite signs for $1<t<3$. The point therefore moves in the positive direction for $t\in[0,1)\cup(3,\infty)$ and in the negative direction for $t\in(1,3)$.
