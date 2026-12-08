### Exercise 11. An n-th Root

## Question

Compute

$$\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

## Solution

The exponential term $5^n$ dominates $2^n$ because $5 > 2$. Factor $5^n$ out from inside the $n$-th root:

$$\begin{aligned} \sqrt[n]{5^n+2^n} &= \sqrt[n]{5^n\left(1+\left(\frac{2}{5}\right)^n\right)} \\ &= 5\sqrt[n]{1+\left(\frac{2}{5}\right)^n} \end{aligned}$$

Because $0 < \left(\frac{2}{5}\right)^n \le 1$ for all $n \ge 1$, we can bound the remaining root:

$$1 \le \sqrt[n]{1+\left(\frac{2}{5}\right)^n} \le \sqrt[n]{2}$$

Since $\lim_{n\to\infty}\sqrt[n]{2} = 1$, the squeeze theorem implies $\lim_{n\to\infty}\sqrt[n]{1+\left(\frac{2}{5}\right)^n} = 1$. Therefore:

$$\lim_{n\to\infty}\sqrt[n]{5^n+2^n} = 5 \cdot 1 = 5$$

This transformation differs from a quotient of polynomials because there is no denominator to divide simultaneously. Instead of dividing numerator and denominator by a power of $n$, we factor the fastest-growing base ($5^n$) out of the $n$-th root and use the squeeze theorem to show that the remaining factor approaches $1$.