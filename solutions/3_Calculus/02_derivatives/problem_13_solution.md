### Problem 13. A Multi-Layer Composition

## Question

For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

## Solution

The composition is built from the inside out in three layers:

$$
x \longrightarrow u = x^2 \longrightarrow w = \sin(u) \longrightarrow y = e^w
$$

Applying the chain rule moves from the outermost layer inward:
1. Differentiate the outer exponential $e^w$, keeping $\sin(x^2)$ intact: $e^{\sin(x^2)}$.
2. Multiply by the derivative of the middle sine layer $\sin(u)$, keeping $x^2$ intact: $\cos(x^2)$.
3. Multiply by the derivative of the innermost power layer $x^2$: $2x$.

Combining all three factors:

$$
\begin{aligned}
f'(x) &= e^{\sin(x^2)} \cdot \cos(x^2) \cdot 2x \\
&= 2x\cos(x^2)e^{\sin(x^2)}
\end{aligned}
$$

Differentiation moves in reverse order because the function $y$ is directly defined in terms of the outermost operation $e^w$. By the chain rule, $\frac{dy}{dx} = \frac{dy}{dw} \cdot \frac{dw}{du} \cdot \frac{du}{dx}$: you first measure how the final output responds to its immediate input $w$, then how $w$ responds to $u$, and finally how $u$ responds to $x$.