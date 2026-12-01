# Exercise 15. Find the Error in the Monotonicity Analysis

## Question

For the function

$$
f(x)=x^3-3x
$$

the derivative was correctly computed as

$$
f'(x)=3(x-1)(x+1).
$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty,-1)\cup(1,\infty)$, increasing on $(-1,1)$, has a local minimum at $x=-1$, and a local maximum at $x=1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

## Solution

The zeros $x=-1$ and $x=1$ partition the line into intervals on which the continuous derivative has constant sign. The zeros alone do not assign those signs. For example, on $(-1,1)$ the factor $x-1$ is negative and $x+1$ is positive, so their product is negative. The student's sign choices are reversed.

| Interval | Sign of $x-1$ | Sign of $x+1$ | Sign of $f'(x)$ | Test point | Derivative value |
| --- | :---: | :---: | :---: | ---: | ---: |
| $(-\infty,-1)$ | $-$ | $-$ | $+$ | $-2$ | $3(-3)(-1)=9$ |
| $(-1,1)$ | $-$ | $+$ | $-$ | $0$ | $3(-1)(1)=-3$ |
| $(1,\infty)$ | $+$ | $+$ | $+$ | $2$ | $3(1)(3)=9$ |

The function is strictly increasing on $(-\infty,-1)$ and $(1,\infty)$ and strictly decreasing on $(-1,1)$. The sign change from positive to negative gives a local maximum at $(-1,2)$. The sign change from negative to positive gives a local minimum at $(1,-2)$.
