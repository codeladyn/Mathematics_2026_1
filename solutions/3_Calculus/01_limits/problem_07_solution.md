### Exercise 7. Limit at a Point and Canceling a Factor

## Question

Compute

$$\lim_{x\to 3}\frac{x^2-4x+3}{x-3}.$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

## Solution

Substituting $x=3$ directly produces the indeterminate form $\frac{0}{0}$. Factor the quadratic numerator:

$$x^2-4x+3 = (x-3)(x-1)$$

For all $x \neq 3$, cancel the common factor $x-3$:

$$\begin{aligned} \lim_{x\to 3}\frac{x^2-4x+3}{x-3} &= \lim_{x\to 3}\frac{(x-3)(x-1)}{x-3} \\ &= \lim_{x\to 3}(x-1) \\ &= 3-1 \\ &= 2 \end{aligned}$$

The value of the function at $x=3$ is not needed because a limit only describes how $f(x)$ behaves for values of $x$ arbitrarily close to $3$, with $x \neq 3$. Even though the function has a hole and is undefined at $x=3$, its values approach $2$ from both sides.