# Exercise 2. Different Growth Rates

## Question

Compute

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

In the first quotient, divide both polynomials by $n^2$ to obtain

$$
\lim_{n\to\infty}\frac{3/n+1/n^2}{1+4/n^2}
=\frac{0}{1}=0.
$$

In the second quotient, the same scaling leaves a growing factor $n$.

$$
\frac{2n^3-n}{5n^2+1}
=n\frac{2-1/n^2}{5+1/n^2}.
$$

The second factor tends to the positive value $2/5$. The quotient therefore tends to $+\infty$.

In general, let $p$ and $q$ be the degrees of two nonzero polynomials, with leading coefficients $a$ and $b$ respectively. The quotient divided by $n^{p-q}$ tends to $a/b$. Thus the quotient tends to $0$ if $p<q$, to $a/b$ if $p=q$, and to the infinity with the sign of $a/b$ if $p>q$.
