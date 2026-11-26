# Exercise 3. A Square Root and Removing an Indeterminate Form

## Question

Compute

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

Both terms grow without bound. Multiplying by the conjugate over itself combines their squares.

$$
\begin{aligned}
\sqrt{n^2+5n}-n
&=\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n} \\
&=\frac{5n}{\sqrt{n^2+5n}+n}
=\frac{5}{\sqrt{1+5/n}+1}.
\end{aligned}
$$

The $n^2$ terms cancel in the numerator. Since $n>0$, dividing by $n$ leaves a denominator tending to $2$. The limit is $5/2$.
