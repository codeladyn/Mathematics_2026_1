### Exercise 1. Dominant Terms in a Sequence

## Question

Compute

$$\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.$$

Explain why the highest-degree terms determine the result.

## Solution

Divide both the numerator and the denominator by the highest power of $n$ appearing in the expression, which is $n^2$:

$$\begin{aligned} \lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7} &= \lim_{n\to\infty}\frac{4-\frac{3}{n}+\frac{1}{n^2}}{2+\frac{5}{n}-\frac{7}{n^2}} \\ &= \frac{4-0+0}{2+0-0} \\ &= 2 \end{aligned}$$

As $n$ becomes arbitrarily large, $n^2$ grows much faster than $n$ or constant terms. After dividing by $n^2$, all lower-degree terms become fractions with $n$ or $n^2$ in the denominator, which shrink to $0$. Only the coefficients of the highest-degree terms ($4$ and $2$) remain, so their ratio determines the limit.