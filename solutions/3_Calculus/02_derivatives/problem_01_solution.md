### Problem 1. Derivative of a Polynomial and the Slope of a Tangent Line

## Question

For

$$
f(x)=3x^5-2x^3+7x-4
$$

find $f'(x)$. Then compute $f'(0)$ and $f'(1)$, determine the signs of the obtained values, and explain what they say about the slope of the tangent line to the graph at these two points.

## Solution

Using the sum rule, constant multiple rule, and power rule $(x^n)' = nx^{n-1}$ (with the derivative of a constant being $0$), differentiate term by term:

$$
\begin{aligned}
f'(x) &= 3(5x^4) - 2(3x^2) + 7(1) - 0 \\
&= 15x^4 - 6x^2 + 7
\end{aligned}
$$

Evaluate the derivative at $x = 0$ and $x = 1$:

$$
f'(0) = 15(0)^4 - 6(0)^2 + 7 = 7
$$

$$
f'(1) = 15(1)^4 - 6(1)^2 + 7 = 15 - 6 + 7 = 16
$$

Both values are positive ($f'(0) = 7 > 0$ and $f'(1) = 16 > 0$). Because the derivative gives the slope of the tangent line, the tangent line slopes upward from left to right at both $x = 0$ and $x = 1$ (the function is increasing at both points). Since $16 > 7$, the graph rises more steeply at $x = 1$ than at $x = 0$.