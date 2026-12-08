### Problem 6. Product Rule and Trigonometry

## Question

For

$$
f(x)=x\sin x+\cos x
$$

compute the derivative and simplify the result. Then compute $f'(0)$ and interpret the direction of the tangent line at that point.

## Solution

Use the sum rule to differentiate each term separately. The first term $x\sin x$ is a product, so it requires the product rule:

$$
\begin{aligned}
f'(x) &= (x)'\sin x + x(\sin x)' + (\cos x)' \\
&= 1\cdot\sin x + x\cos x - \sin x \\
&= x\cos x
\end{aligned}
$$

Evaluate at $x = 0$:

$$
f'(0) = 0 \cdot \cos(0) = 0 \cdot 1 = 0
$$

Because $f'(0) = 0$, the tangent line to the graph at $x = 0$ (at the point $(0, 1)$) has slope $0$, meaning it is completely horizontal.