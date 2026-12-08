### Problem 4. A Quotient and Domain Control

## Question

For

$$
f(x)=\frac{x^2+1}{x-1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq 1$ remains important.

## Solution

**Domain:** Division by zero is undefined, so $x - 1 \neq 0$, meaning $x \neq 1$. The domain is $D_f = \mathbb{R} \setminus \{1\}$.

**Derivative:** Since $f(x)$ is a ratio of two functions, apply the quotient rule $\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}$ with $u(x) = x^2 + 1$ and $v(x) = x - 1$:

$$
\begin{aligned}
f'(x) &= \frac{(x^2 + 1)'(x - 1) - (x^2 + 1)(x - 1)'}{(x - 1)^2} \\
&= \frac{2x(x - 1) - (x^2 + 1)(1)}{(x - 1)^2} \\
&= \frac{2x^2 - 2x - x^2 - 1}{(x - 1)^2} \\
&= \frac{x^2 - 2x - 1}{(x - 1)^2}
\end{aligned}
$$

The restriction $x \neq 1$ remains essential for two reasons: the denominator $(x - 1)^2$ of $f'(x)$ is still $0$ at $x = 1$, and a function cannot have a derivative at a point where the original function itself is undefined (here $f$ has a vertical asymptote at $x = 1$).