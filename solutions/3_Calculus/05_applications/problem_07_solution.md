# Exercise 7. Exponential Growth

## Question

Assume the model

$$
N(t)=N_0e^{kt},\qquad k>0.
$$

1. Verify by differentiation that the model satisfies the relation $N'(t)=kN(t)$.
2. Find the population doubling time.
3. Explain why the doubling time does not depend on $N_0$.

## Solution

For a positive initial population $N_0$, the chain rule gives

$$
N'(t)=kN_0e^{kt}=kN(t).
$$

If $T$ is the time to double from any starting time $t$, then

$$
\frac{N(t+T)}{N(t)}
=\frac{N_0e^{k(t+T)}}{N_0e^{kt}}
=e^{kT}.
$$

The population doubles when $e^{kT}=2$, so $T=\frac{\ln 2}{k}$. The factor $N_0$ cancels in the ratio, which leaves the doubling time dependent only on the growth constant $k$.
