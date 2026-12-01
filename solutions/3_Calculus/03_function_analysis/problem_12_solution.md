# Exercise 12. A Function with an Absolute Value

## Question

Analyze

$$
f(x)=|x^2-4|.
$$

First sketch $x^2-4$, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

## Solution

The parabola $y=x^2-4$ opens upward, with vertex $(0,-4)$ and zeros at $x=\pm2$. Its sketch shows the portion below the horizontal axis between $-2$ and $2$. Both sketches label the left and right zeros $L$ and $R$ and the point on the vertical axis $V$.

```text
                     y
*                    |                    *
**                   |                   **
 **                  |                  **
  **                 |                 **
   *                 |                 *
    **               |                *
     **              |              **
------L*-------------+-------------*R------> x
       **            |            **
        **           |           **
          **         |         ***
           ***       |       ***
             ***     |     ***
               ******V******
                     |
```

Taking the absolute value reflects that portion across the horizontal axis and leaves the outer branches in place. The resulting even function has the piecewise expression

$$
f(x)=
\begin{cases}
x^2-4, & |x|\ge2, \\
4-x^2, & |x|<2. \\
\end{cases}
$$

The reflected graph has global minima at $(-2,0)$ and $(2,0)$ and a local maximum at $(0,4)$.

```text
                     y
                     |
*                    |                    *
*                ****V****                *
 *             ***   |   ***             *
 **          ***     |     ***           *
  *         **       |       **         *
  **       **        |        **       **
   *      **         |         **      *
   **    **          |          **    **
    *   **           |           **   *
     * **            |            ** **
     ***             |             ***
------L*-------------+-------------*R------> x
                     |
                     |
```

For $|x|>2$, the derivative is $2x$. For $|x|<2$, it is $-2x$. Therefore the function decreases on $(-\infty,-2)$ and $(0,2)$ and increases on $(-2,0)$ and $(2,\infty)$.

At both $x=-2$ and $x=2$, the left-hand slope is $-4$ and the right-hand slope is $4$. Each reflected arc meets an outer branch with a different tangent slope, producing a corner. These are the only points where the derivative does not exist.
