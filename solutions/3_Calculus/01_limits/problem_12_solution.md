### Exercise 12. Exponential Function Limit

## Question

Compute

$$\lim_{x\to 0}(1+3x)^{1/x}.$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

## Solution

Direct substitution produces the indeterminate form $1^\infty$. Rewrite the exponent so that the reciprocal of $3x$ appears inside the parentheses:

$$(1+3x)^{1/x} = \left((1+3x)^{1/(3x)}\right)^3$$

Introduce the substitution $t = 3x$. As $x \to 0$, we also have $t \to 0$. Using the continuous version of the classical limit from Exercise 5, $\lim_{t\to 0}(1+t)^{1/t} = e$ (which matches $\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n = e$ under $n = \frac{1}{t}$):

$$\begin{aligned} \lim_{x\to 0}(1+3x)^{1/x} &= \lim_{t\to 0}\left((1+t)^{1/t}\right)^3 \\ &= e^3 \end{aligned}$$