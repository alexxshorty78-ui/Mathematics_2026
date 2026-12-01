# Exercise 9. An Oblique Asymptote

## Question

Analyze the asymptotes of

$$
f(x)=\frac{x^2+1}{x-1}.
$$

Perform polynomial division and explain why the remainder term vanishes for large $|x|$.

## Solution

The domain is $\mathbb{R}\setminus\{1\}$. Polynomial division gives $x^2+1=(x-1)(x+1)+2$, so

$$
f(x)=x+1+\frac{2}{x-1}.
$$

The remainder term tends to $0$ as $x\to-\infty$ and as $x\to+\infty$, since the numerator is fixed and the denominator grows without bound in magnitude. Hence the oblique asymptote at both ends is $y=x+1$. The graph lies below it for $x<1$ and above it for $x>1$.

At the excluded point,

$$
\lim_{x\to1^-}f(x)=-\infty,\qquad
\lim_{x\to1^+}f(x)=+\infty.
$$

Therefore $x=1$ is a vertical asymptote. Since the linear term diverges at both infinities, there is no horizontal asymptote.
