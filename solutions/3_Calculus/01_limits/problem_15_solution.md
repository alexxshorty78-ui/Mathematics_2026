# Exercise 15. Observation Versus Proof

## Question

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Solution

### Sequence from Exercise 4

Take $a_n=(2/3)^n$. The sample values are rounded to six decimal places.

| Index | Sequence value |
| ---: | ---: |
| 1 | 0.666667 |
| 2 | 0.444444 |
| 3 | 0.296296 |
| 5 | 0.131687 |
| 10 | 0.017342 |
| 20 | 0.000301 |

The sample points descend toward $0$. They are shown as discrete points in the sketch.

```text
 a_n
  ^
  | *
  |  *
  |   *
  |     *
  |          *
  |                    *
  +------------------------> n
```

Analytically, $a_{n+1}=(2/3)a_n$, so the positive sequence decreases and is bounded below by $0$. It therefore has a limit $L$. Passing to the limit in the recurrence gives $L=(2/3)L$, hence $L=0$.

### Function from Exercise 7

Take $f(x)=(x^2-4x+3)/(x-3)$ as $x\to3$.

| Input from the left | Function value | Input from the right | Function value |
| ---: | ---: | ---: | ---: |
| 2.9 | 1.9 | 3.1 | 2.1 |
| 2.99 | 1.99 | 3.01 | 2.01 |
| 2.999 | 1.999 | 3.001 | 2.001 |

The values approach $2$ from both sides. In the sketch, the open circle marks the missing point $(3,2)$.

```text
 y
 ^
 |               /
 |             /
 2            o
 |          /
 |        /
 +------------+-------> x
              3
```

For every $x\ne3$, canceling the factor $x-3$ gives $f(x)=x-1$. Therefore $|f(x)-2|=|x-3|$ in the punctured neighborhood. For each $\varepsilon>0$, taking $\delta=\varepsilon$ proves the two-sided limit is $2$.

The samples and sketches agree with both analytical results. A finite sample leaves every untested index or input open. The proofs control all sufficiently large indices and all sufficiently close arguments, respectively.
