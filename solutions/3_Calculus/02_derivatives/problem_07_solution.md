### Problem 7. A Trigonometric Composition

## Question

For

$$
f(x)=\sin(x^2+1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

## Solution

Identify the composition layers $f(x) = g(h(x))$:
- **Outer function:** $g(u) = \sin u$, with $g'(u) = \cos u$.
- **Inner function:** $h(x) = x^2 + 1$.
- **Derivative of the inner function:** $h'(x) = 2x$.

Apply the chain rule $f'(x) = g'(h(x)) \cdot h'(x)$:

$$
\begin{aligned}
f'(x) &= \cos(x^2 + 1) \cdot 2x \\
&= 2x\cos(x^2 + 1)
\end{aligned}
$$

Evaluate at $x = 0$:

$$
f'(0) = 2(0)\cos(0^2 + 1) = 0 \cdot \cos(1) = 0
$$

The value $f'(0)$ is $0$, so it is neither positive nor negative (the graph has a horizontal tangent at $x = 0$).