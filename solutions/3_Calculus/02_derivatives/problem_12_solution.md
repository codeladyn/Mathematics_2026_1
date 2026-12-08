### Problem 12. Several Rules at Once

## Question

For

$$
f(x)=(x^2+1)^3e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

## Solution

**Plan:**
1. At the top level, $f(x)$ is the product of two functions, $u(x) = (x^2 + 1)^3$ and $v(x) = e^x$, so apply the **product rule** to the whole expression.
2. When differentiating the first factor $u(x) = (x^2 + 1)^3$, apply the **chain rule** (outer function $w^3$, inner function $x^2 + 1$).

**Calculation:**

First find the derivative of the first factor using the chain rule:

$$
\begin{aligned}
u'(x) &= 3(x^2 + 1)^2 \cdot (x^2 + 1)' \\
&= 3(x^2 + 1)^2 \cdot 2x \\
&= 6x(x^2 + 1)^2
\end{aligned}
$$

For the second factor, $v'(x) = (e^x)' = e^x$. Now combine using the product rule $f'(x) = u'(x)v(x) + u(x)v'(x)$:

$$
f'(x) = 6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x
$$

Factor out the common factors $(x^2 + 1)^2$ and $e^x$:

$$
\begin{aligned}
f'(x) &= (x^2 + 1)^2 e^x \left[6x + (x^2 + 1)\right] \\
&= (x^2 + 1)^2 (x^2 + 6x + 1) e^x
\end{aligned}
$$