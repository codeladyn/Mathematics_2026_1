### Exercise 6. From a Sequence to a Function — Limit at Infinity

## Question

Compute

$$\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

## Solution

Divide both the numerator and the denominator by the highest power $x^2$:

$$\begin{aligned} \lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2} &= \lim_{x\to\infty}\frac{3-\frac{1}{x}+\frac{1}{x^2}}{5+\frac{4}{x}-\frac{2}{x^2}} \\ &= \frac{3-0+0}{5+0-0} \\ &= \frac{3}{5} \end{aligned}$$

**Comparison with Exercise 1:**
- **What changes:** In Exercise 1, $n$ takes only discrete positive integer values ($1, 2, 3, \ldots$). Here, $x$ is a continuous real variable taking all sufficiently large real values.
- **What stays the same:** The algebraic method is identical—divide by the dominant power ($x^2$), use the fact that terms of the form $\frac{c}{x}$ and $\frac{c}{x^2}$ tend to $0$, and take the ratio of the leading coefficients.