### Problem 2. Powers, Roots, and the Domain

## Question

For

$$
f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

## Solution

1. **Rewrite using powers:** Replace $\sqrt{x}$ with $x^{1/2}$ and $\frac{1}{x^2}$ with $x^{-2}$ so the power rule applies directly:

$$
f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}
$$

2. **Domain of $f$:** The terms $\sqrt{x}$ and $x^{3/2}$ require $x \ge 0$, while $-\frac{3}{x^2}$ requires $x \neq 0$. Combining both conditions gives:

$$
D_f = (0, +\infty)
$$

3. **Compute the derivative:** Apply the sum rule and power rule to each term:

$$
\begin{aligned}
f'(x) &= 2\left(\frac{1}{2}x^{-1/2}\right) - 3(-2x^{-3}) + \frac{3}{2}x^{1/2} \\
&= x^{-1/2} + 6x^{-3} + \frac{3}{2}x^{1/2} \\
&= \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}
\end{aligned}
$$

4. **Domain comparison:** In $f'(x)$, the term $\frac{1}{\sqrt{x}}$ requires $x > 0$, $\frac{6}{x^3}$ requires $x \neq 0$, and $\sqrt{x}$ requires $x \ge 0$. Thus $D_{f'} = (0, +\infty)$, which is identical to $D_f$. Note that even if $-\frac{3}{x^2}$ had not already excluded $x = 0$ from $D_f$, differentiating $2\sqrt{x}$ produces $\frac{1}{\sqrt{x}}$, which excludes $x = 0$ from $D_{f'}$ anyway.