# Exercise 5. Distance from Velocity

## Question

The velocity of a car during the first five seconds is described by the function

$$
v(t)=4t+2\quad [\mathrm{m/s}].
$$

Compute the distance traveled and explain why the integral of velocity gives the change in position.

Then answer what would have to be changed in the reasoning if the velocity also took negative values.

## Solution

If $s(t)$ is the position, then $s'(t)=v(t)$. The fundamental theorem of calculus therefore gives $s(5)-s(0)=\int_0^5v(t)\,dt$. Since $v(t)=4t+2>0$ for $0\le t\le5$, the distance equals the displacement.

$$
\begin{aligned}
\int_0^5 (4t+2)\,dt
&= [2t^2+2t]_0^5 \\
&= 60\,\mathrm{m}.
\end{aligned}
$$

If the velocity also took negative values, $\int_0^5v(t)\,dt$ would still give the signed displacement. The distance would be $\int_0^5|v(t)|\,dt$. Equivalently, one can split the integral at the times where the velocity changes sign and add the magnitudes of the displacements on those subintervals.
