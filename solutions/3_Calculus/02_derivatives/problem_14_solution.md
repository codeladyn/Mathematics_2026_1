### Problem 14. Continuity and Differentiability of a Piecewise Function

## Question

Investigate the behavior at $x=0$ of

$$
f(x)=
\begin{cases}
x^2, & x\ge 0, \\
ax, & x<0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

## Solution

**1. Continuity at $x = 0$:**

Compute the function value and both one-sided limits at $x = 0$:

$$
f(0) = 0^2 = 0
$$

$$
\lim_{x\to 0^+} f(x) = \lim_{x\to 0^+} x^2 = 0
$$

$$
\lim_{x\to 0^-} f(x) = \lim_{x\to 0^-} ax = a(0) = 0
$$

Because $\lim_{x\to 0^-} f(x) = \lim_{x\to 0^+} f(x) = f(0) = 0$ regardless of $a$, the function is continuous at $x = 0$ for **all real values $a \in \mathbb{R}$**.

**2. One-sided derivatives at $x = 0$:**

Compute the right-hand derivative using $h > 0$:

$$
f'_+(0) = \lim_{h\to 0^+}\frac{f(0+h) - f(0)}{h} = \lim_{h\to 0^+}\frac{h^2 - 0}{h} = \lim_{h\to 0^+} h = 0
$$

Compute the left-hand derivative using $h < 0$:

$$
f'_-(0) = \lim_{h\to 0^-}\frac{f(0+h) - f(0)}{h} = \lim_{h\to 0^-}\frac{ah - 0}{h} = \lim_{h\to 0^-} a = a
$$

Both one-sided derivatives exist for **all $a \in \mathbb{R}$**, and they agree if and only if $a = 0$.

**3. Differentiability at $x = 0$:**

A function is differentiable at $x = 0$ if and only if both one-sided derivatives exist and are equal. Therefore, $f$ is differentiable at $x = 0$ only for **$a = 0$** (where $f'(0) = 0$).

**Why continuity alone is not sufficient:** Continuity only guarantees that the two branches connect at $(0, 0)$ with no break or jump. For any $a \neq 0$, the line $y = ax$ arrives at the origin with slope $a$, while the parabola $y = x^2$ leaves with slope $0$, forming a sharp corner where no single tangent line can exist.