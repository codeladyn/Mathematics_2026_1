### Problem 5. The Chain Rule as Working Through Layers

## Question

For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

## Solution

The function is a composition $f(x) = g(h(x))$ with two layers:
- **Outer function:** $g(u) = u^5$, with derivative $g'(u) = 5u^4$.
- **Inner function:** $u = h(x) = 3x^2 - 2x + 1$, with derivative $h'(x) = 6x - 2$.

Apply the chain rule $f'(x) = g'(h(x)) \cdot h'(x)$:

$$
\begin{aligned}
f'(x) &= 5(3x^2 - 2x + 1)^4 \cdot (6x - 2) \\
&= 10(3x - 1)(3x^2 - 2x + 1)^4
\end{aligned}
$$

The additional factor $(6x - 2)$ is the derivative of the inner layer $h(x)$. When $x$ changes slightly, the inner quantity $u$ does not change at a $1:1$ rate with $x$—it changes at the rate $h'(x) = 6x - 2$. Multiplying by this factor scales the outer rate of change $g'(u)$ so that the final derivative measures the rate of change with respect to $x$, not $u$.