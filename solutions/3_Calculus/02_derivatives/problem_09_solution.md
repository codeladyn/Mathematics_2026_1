### Problem 9. A Logarithm and the Chain Rule

## Question

For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

## Solution

Because $x^2 + 1 > 0$ for all real $x$, the function is defined on all of $\mathbb{R}$. Apply the chain rule with outer function $\ln u$ (derivative $\frac{1}{u}$) and inner function $u = x^2 + 1$ (derivative $2x$):

$$
\begin{aligned}
f'(x) &= \frac{1}{x^2 + 1} \cdot 2x \\
&= \frac{2x}{x^2 + 1}
\end{aligned}
$$

Since the denominator $x^2 + 1$ is strictly positive for all $x$, the sign of $f'(x)$ is determined solely by the numerator $2x$:
- For $x < 0$: $f'(x) < 0$ (negative).
- For $x = 0$: $f'(0) = 0$ (zero).
- For $x > 0$: $f'(x) > 0$ (positive).

**Qualitative behavior around zero:** The function decreases as $x$ approaches $0$ from the left, levels off with a horizontal tangent at $(0, \ln 1) = (0, 0)$, and then increases as $x$ moves to the right. Thus, $f$ has a smooth minimum at $x = 0$.