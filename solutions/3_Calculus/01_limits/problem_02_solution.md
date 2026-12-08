### Exercise 2. Different Growth Rates

## Question

Compute

$$\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

For the first limit, divide the numerator and denominator by $n^2$ (the highest power in the denominator):

$$\begin{aligned} \lim_{n\to\infty}\frac{3n+1}{n^2+4} &= \lim_{n\to\infty}\frac{\frac{3}{n}+\frac{1}{n^2}}{1+\frac{4}{n^2}} \\ &= \frac{0+0}{1+0} \\ &= 0 \end{aligned}$$

For the second limit, divide the numerator and denominator by $n^2$:

$$\begin{aligned} \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} &= \lim_{n\to\infty}\frac{2n-\frac{1}{n}}{5+\frac{1}{n^2}} \\ &= +\infty \end{aligned}$$

Because $2n \to +\infty$ while the denominator approaches $5 > 0$, the quotient grows without bound.

**Comparison and general observation:** Let $p$ be the degree of the numerator and $q$ be the degree of the denominator of a rational sequence as $n \to \infty$:
- If $p < q$ (denominator grows faster), the limit is $0$.
- If $p = q$ (equal growth rates), the limit is the ratio of the leading coefficients.
- If $p > q$ (numerator grows faster), the sequence diverges to $+\infty$ or $-\infty$, depending on the signs of the leading coefficients.