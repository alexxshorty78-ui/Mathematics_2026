# Exercise 9. One-Sided Limits and an Asymptote

## Question

Analyze the left-hand and right-hand limits of

$$
f(x)=\frac{1}{x-2}
$$

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

When $x<2$, the denominator approaches $0$ through negative values as $x\to2^-$. When $x>2$, it approaches $0$ through positive values as $x\to2^+$. Thus

$$
\lim_{x\to2^-}\frac{1}{x-2}=-\infty,\qquad
\lim_{x\to2^+}\frac{1}{x-2}=+\infty.
$$

The two-sided limit does not exist because the one-sided limits differ. The vertical asymptote is $x=2$. The graph falls without bound immediately to its left and rises without bound immediately to its right.

In the sketch, the dotted vertical line is $x=2$ and the horizontal line is $y=0$.

```text
                       : *
                       : *
                       :  *
                       :   **
                       :     ****
  ---------------------+----------------------> x
              ****     :
                  **   :
                    *  :
                     * :
                     * :
                      x=2
```
