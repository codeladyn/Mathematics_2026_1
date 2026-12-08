### Exercise 13. Fundamental Trigonometric Limit

## Question

Using

$$\lim_{x\to 0}\frac{\sin x}{x}=1,$$

compute

$$\lim_{x\to 0}\frac{\sin 5x}{x},\qquad \lim_{x\to 0}\frac{\sin 2x}{\sin 3x}.$$

In each case, show how you reduce the expression to the fundamental limit.

## Solution

1. For $\lim_{x\to 0}\frac{\sin 5x}{x}$, multiply and divide by $5$ so the denominator matches the argument $5x$:

$$\begin{aligned} \lim_{x\to 0}\frac{\sin 5x}{x} &= \lim_{x\to 0}\left(5\cdot\frac{\sin 5x}{5x}\right) \\ &= 5\cdot\lim_{u\to 0}\frac{\sin u}{u} \\ &= 5\cdot 1 \\ &= 5 \end{aligned}$$

Here $u = 5x \to 0$ as $x \to 0$.

2. For $\lim_{x\to 0}\frac{\sin 2x}{\sin 3x}$, rewrite each sine term paired with its own argument:

$$\begin{aligned} \lim_{x\to 0}\frac{\sin 2x}{\sin 3x} &= \lim_{x\to 0}\frac{\frac{\sin 2x}{2x}\cdot 2x}{\frac{\sin 3x}{3x}\cdot 3x} \\ &= \frac{2}{3}\cdot\frac{\lim_{x\to 0}\frac{\sin 2x}{2x}}{\lim_{x\to 0}\frac{\sin 3x}{3x}} \\ &= \frac{2}{3}\cdot\frac{1}{1} \\ &= \frac{2}{3} \end{aligned}$$