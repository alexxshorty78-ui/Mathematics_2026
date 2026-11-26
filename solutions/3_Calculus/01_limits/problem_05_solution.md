# Exercise 5. The Classical Limit Leading to the Number e

## Question

Compute

$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Solution

Let $a_n=(1+1/n)^n$. The sample values, rounded to six decimal places, increase toward $e\approx2.718282$.

| Index | Sequence value |
| ---: | ---: |
| 1 | 2.000000 |
| 2 | 2.250000 |
| 5 | 2.488320 |
| 10 | 2.593742 |
| 100 | 2.704814 |
| 1000 | 2.716924 |

Set $t=1/n$. The logarithm of $a_n$ is a difference quotient for $\ln$ at $1$.

$$
\ln a_n
=\frac{\ln(1+t)-\ln 1}{t}
\longrightarrow \left.\frac{d}{du}\ln u\right|_{u=1}=1.
$$

By continuity of the exponential function, $a_n=e^{\ln a_n}\to e$. The table samples finitely many indices. The logarithmic argument establishes convergence for the full tail of the sequence.
