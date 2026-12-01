# Exercise 14. Reconstructing Information from the Derivative

## Question

It is known that

$$
f'(x)=(x-1)(x+2).
$$

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function. Then, for

$$
g(x)=\frac{x^3}{3}+\frac{x^2}{2}-2x
$$

verify that $g'(x)=(x-1)(x+2)$, and compare the specific graph with the earlier qualitative sketch.

## Solution

The two factors of $f'(x)=(x-1)(x+2)$ have the same sign for $x<-2$ and for $x>1$, and opposite signs for $-2<x<1$.

| Interval | Sign of $f'(x)$ | Behavior of $f$ |
| --- | :---: | --- |
| $(-\infty,-2)$ | $+$ | Strictly increasing |
| $(-2,1)$ | $-$ | Strictly decreasing |
| $(1,\infty)$ | $+$ | Strictly increasing |

Thus $x=-2$ is the location of a local maximum and $x=1$ is the location of a local minimum. A qualitative sketch rises to the maximum, falls to the minimum, and then rises again. Their heights depend on the choice of additive constant.

For the specified polynomial,

$$
g'(x)=x^2+x-2=(x-1)(x+2).
$$

It has the predicted shape, with local maximum $(-2,10/3)$ and local minimum $(1,-7/6)$. The sketch uses $g$ as one example and labels these points $A$ and $B$. Every differentiable function on $\mathbb{R}$ with this derivative differs from $g$ by a constant, so each possible graph is a vertical translation of this sketch.

```text
                        y
                        |                *
                        |                *
                        |               **
        ****A***        |              **
       **       ***     |              *
     **           ***   |             **
    **              *** |            **
    *                 ***           **
---*--------------------***-------***------> x
  **                    | ****B****
  *                     |
 **                     |
 *                      |
**                      |
*                       |
```
