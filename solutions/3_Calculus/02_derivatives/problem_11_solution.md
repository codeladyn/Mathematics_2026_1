### Problem 11. Derivative from the Definition

## Question

Using only

$$
f'(x)=\lim_{h\to 0}\frac{f(x+h)-f(x)}{h},
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

## Solution

Substitute $f(x) = x^2$ into the difference quotient and expand the numerator:

$$
\begin{aligned}
f'(x) &= \lim_{h\to 0}\frac{(x+h)^2 - x^2}{h} \\
&= \lim_{h\to 0}\frac{x^2 + 2xh + h^2 - x^2}{h} \\
&= \lim_{h\to 0}\frac{2xh + h^2}{h}
\end{aligned}
$$

Because the limit considers values of $h$ approaching $0$ with $h \neq 0$, we can factor and cancel $h$:

$$
\begin{aligned}
f'(x) &= \lim_{h\to 0}(2x + h) \\
&= 2x + 0 \\
&= 2x
\end{aligned}
$$

**Comparison and role of the limit:** The result $2x$ matches the power rule $(x^2)' = 2x^{2-1} = 2x$. The limit is used in two key ways: first, working inside a limit as $h \to 0$ ensures $h \neq 0$, which makes canceling $h$ valid; second, taking the limit at the very end ($\lim_{h\to 0}(2x + h) = 2x$) removes the remaining $h$ term to turn the average rate of change into the instantaneous rate of change.