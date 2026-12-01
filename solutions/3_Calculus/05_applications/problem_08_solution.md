# Exercise 8. Number of Requests Handled by a Server

## Question

The rate at which requests arrive at a server during the first 5 minutes is described by the function

$$
r(t)=100+20t\quad [\mathrm{requests/min}],\qquad 0\le t\le5.
$$

1. Compute the total number of requests that arrived during this time.
2. Compute the average rate of incoming requests over this interval.
3. Compare the average rate with the values $r(0)$ and $r(5)$.

## Solution

Integrating the arrival rate over the five-minute interval gives the total number of arrivals.

$$
\begin{aligned}
\int_0^5 (100+20t)\,dt
&=[100t+10t^2]_0^5 \\
&=750.
\end{aligned}
$$

Thus $750$ requests arrived. Dividing by the interval length gives an average rate of $150\,\mathrm{requests/min}$. The endpoint rates are $r(0)=100\,\mathrm{requests/min}$ and $r(5)=200\,\mathrm{requests/min}$. The average is exactly halfway between them because the arrival rate is affine in $t$.
